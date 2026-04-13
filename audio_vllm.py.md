import queue
from typing import List
from dataclasses import dataclass
import argparse
import statistics
import logging
import os

from vllm import RequestOutput
from vllm import LLMEngine, EngineArgs, SamplingParams
from vllm.config import CompilationConfig, CUDAGraphMode
from vllm.inputs import TokensPrompt
import threading
import time
import asyncio

logger = logging.getLogger(__name__)


def resolve_model_path(model_path: str) -> str:
    """Prefer an absolute local model path when the target exists on disk."""
    expanded_path = os.path.expanduser(model_path)
    absolute_path = os.path.abspath(expanded_path)
    if os.path.exists(absolute_path):
        return absolute_path
    return model_path

class AudioVllm:
    def __init__(self, model_path, eos_token_id=151645):
        resolved_model_path = resolve_model_path(model_path)
        # compilation_config = CompilationConfig(custom_ops=["none", "+rms_norm", "+rotary_embedding"])
        # compilation_config = CompilationConfig(cudagraph_mode=CUDAGraphMode.FULL_DECODE_ONLY, cudagraph_capture_sizes=[1])
        compilation_config = CompilationConfig(cudagraph_mode=CUDAGraphMode.FULL, cudagraph_capture_sizes=[6])
        engine_args = EngineArgs(
            model=resolved_model_path,
            tensor_parallel_size=1,
            # enforce_eager=True,
            dtype="float16",
            skip_tokenizer_init=True,
            # additional_config={"ascend_compilation_config": {"fuse_norm_quant": False}},
            # compilation_config=compilation_config,
            gpu_memory_utilization=0.5,
        )
        logger.info("Loading model from %s", resolved_model_path)
        self.llm = LLMEngine.from_engine_args(engine_args)
        self.eos_token_ids = [eos_token_id]

        self.vllm_output_queue = {}

        self.lock = threading.Lock()

        # Start the background polling thread
        self._running = True
        self._poll_thread = threading.Thread(target=self._poll_loop, daemon=True)
        self._poll_thread.start()

    def _poll_loop(self):
        """Background thread: continuously call llm.step() and dispatch outputs."""
        while self._running:
            with self.lock:
                request_outputs: List[RequestOutput] = self.llm.step()
                for request_output in request_outputs:
                    if request_output.request_id in self.vllm_output_queue:
                        self.vllm_output_queue[request_output.request_id].put(request_output)
            time.sleep(0.001)  # Avoid busy spinning on CPU

    def add_request(self, request_id: str, llm_input_ids: list, top_k=5, top_p=0.5, temp=0.3, max_tokens=1, min_tokens=1):
        """Add a new request to the vLLM engine."""
        sampling_params = SamplingParams(
            temperature=temp,
            top_p=top_p,
            top_k=top_k,
            stop_token_ids=self.eos_token_ids,
            min_tokens=min_tokens,
            max_tokens=max_tokens,
            logprobs=10,
        )
        inputs = TokensPrompt(prompt_token_ids=llm_input_ids)

        with self.lock:
            self.llm.add_request(request_id, prompt=inputs, params=sampling_params)
            self.vllm_output_queue[request_id] = queue.Queue()

    async def get_stream_response(self, request_id: str):
        """Asynchronously get a streaming response."""
        if request_id not in self.vllm_output_queue:
            raise ValueError(f"Request ID {request_id} not found")

        q = self.vllm_output_queue[request_id]

        # Wait asynchronously until output is available
        while True:
            try:
                request_output = q.get_nowait()

                top_ids = list(request_output.outputs[0].token_ids)[-1]
                finished = request_output.finished

                if finished:
                    with self.lock:
                        self.vllm_output_queue.pop(request_id, None)

                return top_ids, finished
            except queue.Empty:
                await asyncio.sleep(0.001)

    def try_get_response(self, request_id: str):
        """Non-blocking streaming response fetch; returns None when no output is available."""
        if request_id not in self.vllm_output_queue:
            return None

        q = self.vllm_output_queue[request_id]
        try:
            request_output = q.get_nowait()
        except queue.Empty:
            return None

        top_ids = list(request_output.outputs[0].token_ids)[-1]
        finished = request_output.finished

        if finished:
            with self.lock:
                self.vllm_output_queue.pop(request_id, None)

        return top_ids, finished

    def stop(self):
        """Stop the background polling thread."""
        self._running = False
        if self._poll_thread.is_alive():
            self._poll_thread.join(timeout=1)

    def stream_query(self, request_id: str, llm_input_ids: list, top_k=5, top_p=0.5, temp=0.3):
        # logger.info(f"stream_query request_id: {request_id}, input ids: {llm_input_ids}")

        sampling_params = SamplingParams(
            temperature=temp,
            top_p=top_p,
            top_k=top_k,
            stop_token_ids=self.eos_token_ids,
            min_tokens=1,
            max_tokens=1,
            logprobs=10,
        )
        inputs = TokensPrompt(prompt_token_ids=llm_input_ids)

        with self.lock:
            self.llm.add_request(request_id, prompt=inputs, params=sampling_params)
            self.vllm_output_queue[request_id] = queue.Queue()

        start = time.time()
        while True:
            with self.lock:
                if self.vllm_output_queue[request_id].empty() is True:
                    request_outputs: List[RequestOutput] = self.llm.step()
                    for request_output in request_outputs:
                        self.vllm_output_queue[request_output.request_id].put(request_output)
            if self.vllm_output_queue[request_id].empty() is False:
                request_output = self.vllm_output_queue[request_id].get()
                top_ids = list(request_output.outputs[0].token_ids)[-1]

                # ---------- Optional: print the logprob of the current token ----------
                # if request_output.outputs[0].logprobs is not None:
                #     # Get the logprobs dictionary for the last decoding step
                #     last_logprobs = request_output.outputs[0].logprobs[-1]
                #     # Extract the logprob of the selected token
                #     logger.info(f"selected token: {top_ids}")
                #     print(f"selected token: {top_ids}")
                #     for token_id, logprob in last_logprobs.items():
                #         import math
                #         logger.info(f'candidate token: {token_id}, rank: {logprob.rank}, prob: {math.exp(logprob.logprob)}')
                #         print(f'candidate token: {token_id}, rank: {logprob.rank}, prob: {math.exp(logprob.logprob)}')
                # else:
                #     logger.info(f'Step token: {top_ids}, logprob: None (logprobs not requested)')
                # -------------------------------------------------

                yield top_ids, request_output.finished
                logger.info(f'vllm step cost {time.time() - start} seconds, request_id: {request_id}, token: {top_ids}, finished: {request_output.finished}')
                start = time.time()
                if request_output.finished:
                    logger.info(f'vllm step request_id: {request_id}, token: {top_ids}, inference finished')
                    break

        with self.lock:
            self.vllm_output_queue.pop(request_id)


@dataclass
class RequestMetrics:
    request_id: str
    input_tokens: int
    start_time: float
    first_token_time: float = 0.0
    end_time: float = 0.0
    output_tokens: int = 0

    @property
    def ttft(self) -> float:
        if self.first_token_time == 0.0:
            return 0.0
        return self.first_token_time - self.start_time

    @property
    def decode_time(self) -> float:
        if self.first_token_time == 0.0 or self.end_time == 0.0:
            return 0.0
        return max(0.0, self.end_time - self.first_token_time)

    @property
    def tpot(self) -> float:
        if self.output_tokens <= 1:
            return 0.0
        return self.decode_time / (self.output_tokens - 1)


def build_input_ids_list():
    return [
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 38433, 230, 19403, 9370, 102439, 104719, 715, 151645, 198, 151644, 77091, 198, 151683, 156357,
         155943, 155943, 167495, 152637, 161593, 160859, 155601, 167488, 166735, 167549, 166516, 152792, 158132, 158431,
         157291, 166150, 153267, 155603, 164291, 153890, 155894, 160078, 165102, 165093, 152590, 159195, 165821, 158997,
         154618, 153058, 154688, 167622, 156758, 166772, 161178, 167495, 156852, 152335, 160859, 157840, 167488, 166735,
         167549, 156163, 162219, 166746, 158431, 157291, 166150, 159552, 156155, 164291, 153890, 167303, 160078, 156565,
         165093, 152590, 163344, 165821, 156048, 166874, 153058, 153136],
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 8908, 112, 113, 23384, 50511, 42140, 101118, 115327, 715, 151645, 198, 151644, 77091, 198,
         151683, 161669, 161753, 160255, 159457, 166931, 155992, 155684, 166502, 152223, 154518, 158857, 156791, 163451,
         165898, 155875, 157469, 167029, 152658, 155244, 159284, 166723, 160003, 158947, 152002, 160975, 161825, 160195,
         160526, 164228, 167060, 166572, 160494, 157579, 160369, 153136, 156430, 157602, 157347, 154838, 157599, 161246,
         161896, 165568, 160191, 165138, 159552, 157767, 166210, 163369, 157599, 153795, 155316, 153418, 160003, 161464,
         155934, 159693, 160114, 162198, 155608, 156008, 167060, 155359, 152490],
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 8908, 22597, 108965, 94237, 18947, 101057, 101037, 715, 151645, 198, 151644, 77091, 198, 151683,
         155029, 152490, 160494, 165518, 154749, 165978, 165252, 151816, 162478, 165577, 166762, 159861, 166236, 167927,
         167755, 159195, 165038, 156824, 164708, 164000, 157158, 163591, 164411, 154618, 167926, 155924, 167079, 154118,
         152091, 156583, 164115, 153371, 152881, 162226, 162300, 165040, 156843],
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 3496, 498, 1549, 13, 715, 151645, 198, 151644, 77091, 198, 151683, 158808, 164504, 165606,
         160963, 167984, 156957, 164646, 162566, 163991, 158798, 161176, 151706, 151916, 164979, 153759, 163713, 166952,
         164410, 155794, 164960, 158425, 168002, 167528, 153047, 166157, 154715, 152389, 167866, 165518, 162206, 166021,
         167984, 156957, 165127, 152694, 164664, 158798, 156378, 163266, 152644, 164979, 163228, 163713, 166952, 164410,
         155794, 158204, 158425, 168002, 159298, 153047, 166157, 164564, 164887, 167866, 164168, 167605, 159109, 167984,
         156957, 165127, 152694, 164664, 158798, 153888, 163266, 151952],
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 10967, 311, 1490, 264, 10668, 715, 151645, 198, 151644, 77091, 198, 151683, 153380, 160053,
         162300, 157688, 154173, 166060, 161751, 167518, 163365, 164108, 164065, 160975, 159203, 154155, 156176, 167866,
         155269, 158461, 167495, 152484, 161555, 166290, 162963, 157395, 164087, 164992, 164480, 151791, 164508, 159049,
         163228, 151722, 156584, 157579, 165967, 163764, 165541, 158789, 164183, 158943, 162011, 152860, 161695, 166693,
         164508, 160138, 163228, 151722, 152110, 165332, 165967, 167960, 155540, 165141, 155957, 161166, 153266, 165529,
         167793, 167213, 152434, 156176],
        [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279, 3897,
         1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
         715, 1318, 25, 38433, 236, 104330, 22704, 715, 151645, 198, 151644, 77091, 198, 151683, 161669, 160053, 161195,
         160639, 159999, 165798, 156214, 162035, 163217, 163677, 153162, 167088, 151925, 157579, 167495, 161195, 153166,
         163069, 153036, 165260, 155099, 155613, 158477, 160533, 156839, 162378, 151925, 152049, 167495, 167605, 156155,
         159999, 165798, 163189, 162035, 164579, 156825, 153162, 159876, 152644, 156758, 167495, 167495, 159340, 161391,
         153036, 160256, 166242, 155613, 152041, 160533, 156839, 162378, 151925, 157081, 161495, 167605, 155370, 159999,
         165798, 163189, 162035, 163217, 156825, 153162, 159876, 152644],
    ]


def percentile(values, pct):
    if not values:
        return 0.0
    if len(values) == 1:
        return values[0]
    ordered = sorted(values)
    index = (len(ordered) - 1) * pct
    lower = int(index)
    upper = min(lower + 1, len(ordered) - 1)
    weight = index - lower
    return ordered[lower] * (1 - weight) + ordered[upper] * weight


def run_warmup(audio_vllm, warmup_input_ids, max_output_tokens):
    warmup_request_id = "warmup-0"
    print("=" * 80)
    print("Warmup Start")
    print("=" * 80)
    print(f"warmup_input_tokens: {len(warmup_input_ids)}")
    print(f"warmup_max_output_tokens: {max_output_tokens}")

    audio_vllm.add_request(
        request_id=warmup_request_id,
        llm_input_ids=warmup_input_ids,
        max_tokens=max_output_tokens,
        min_tokens=1,
    )

    warmup_start = time.perf_counter()
    warmup_output_tokens = 0
    while True:
        response = audio_vllm.try_get_response(warmup_request_id)
        if response is None:
            time.sleep(0.001)
            continue

        _, finished = response
        warmup_output_tokens += 1
        if finished:
            break

    warmup_end = time.perf_counter()
    print(f"warmup_output_tokens: {warmup_output_tokens}")
    print(f"warmup_time: {warmup_end - warmup_start:.4f} s")
    print("Warmup Finished")
    print("=" * 80)


def run_benchmark(audio_vllm, input_ids_list, request_rate, max_concurrency, total_requests, max_output_tokens):
    active_requests = {}
    completed_requests = []

    launched = 0
    next_launch_time = time.perf_counter()
    launch_interval = 0.0 if request_rate <= 0 else 1.0 / request_rate
    benchmark_start = time.perf_counter()

    while launched < total_requests or active_requests:
        now = time.perf_counter()

        while launched < total_requests and len(active_requests) < max_concurrency and now >= next_launch_time:
            request_id = f"req-{launched}"
            llm_input_ids = input_ids_list[launched % len(input_ids_list)]
            start_time = time.perf_counter()

            audio_vllm.add_request(
                request_id=request_id,
                llm_input_ids=llm_input_ids,
                max_tokens=max_output_tokens,
                min_tokens=1,
            )
            active_requests[request_id] = RequestMetrics(
                request_id=request_id,
                input_tokens=len(llm_input_ids),
                start_time=start_time,
            )
            launched += 1
            next_launch_time = next_launch_time + launch_interval if request_rate > 0 else time.perf_counter()
            now = time.perf_counter()

        finished_request_ids = []
        for request_id, metrics in list(active_requests.items()):
            response = audio_vllm.try_get_response(request_id)
            if response is None:
                continue

            _, finished = response
            current_time = time.perf_counter()

            metrics.output_tokens += 1
            if metrics.first_token_time == 0.0:
                metrics.first_token_time = current_time

            if finished:
                metrics.end_time = current_time
                completed_requests.append(metrics)
                finished_request_ids.append(request_id)

        for request_id in finished_request_ids:
            active_requests.pop(request_id, None)

        if launched < total_requests or active_requests:
            time.sleep(0.001)

    benchmark_end = time.perf_counter()
    total_time = benchmark_end - benchmark_start

    ttfts = [item.ttft for item in completed_requests if item.first_token_time > 0]
    tpots = [item.tpot for item in completed_requests if item.output_tokens > 1]
    total_input_tokens = sum(item.input_tokens for item in completed_requests)
    total_output_tokens = sum(item.output_tokens for item in completed_requests)

    print("=" * 80)
    print("Benchmark Summary")
    print("=" * 80)
    print(f"configured_request_rate: {request_rate:.2f} req/s")
    print(f"configured_max_concurrency: {max_concurrency}")
    print(f"configured_total_requests: {total_requests}")
    print(f"configured_max_output_tokens: {max_output_tokens}")
    print(f"completed_requests: {len(completed_requests)}")
    print(f"end_to_end_time: {total_time:.4f} s")
    if ttfts:
        print(
            "TTFT: "
            f"avg={statistics.mean(ttfts):.4f} s, "
            f"p50={percentile(ttfts, 0.5):.4f} s, "
            f"p95={percentile(ttfts, 0.95):.4f} s"
        )
    else:
        print("TTFT: no data")

    if tpots:
        print(
            "TPOT: "
            f"avg={statistics.mean(tpots):.4f} s/token, "
            f"p50={percentile(tpots, 0.5):.4f} s/token, "
            f"p95={percentile(tpots, 0.95):.4f} s/token"
        )
    else:
        print("TPOT: no data (set --max-output-tokens > 1 to measure decode latency)")

    print(f"input_token_throughput: {total_input_tokens / total_time:.4f} tokens/s")
    print(f"output_token_throughput: {total_output_tokens / total_time:.4f} tokens/s")


def parse_args():
    parser = argparse.ArgumentParser(description="vLLM add_request benchmark")
    parser.add_argument(
        "--model-path",
        default="./models/Qwen2.5-0.5B-Instruct-with-audio-tokens",
        help="Model path",
    )
    parser.add_argument(
        "--request-rate",
        type=float,
        default=5.0,
        help="Request launch rate in req/s. Values <= 0 mean unlimited rate and fill concurrency as fast as possible.",
    )
    parser.add_argument(
        "--max-concurrency",
        type=int,
        default=10,
        help="Maximum number of concurrent requests",
    )
    parser.add_argument(
        "--total-requests",
        type=int,
        default=100,
        help="Total number of requests to send",
    )
    parser.add_argument(
        "--max-output-tokens",
        type=int,
        default=16,
        help="Maximum generated tokens per request. Use a value greater than 1 to measure TPOT.",
    )
    return parser.parse_args()



if __name__ == '__main__':
    args = parse_args()
    audio_vllm = AudioVllm(args.model_path)
    input_ids_list = build_input_ids_list()

    try:
        run_warmup(
            audio_vllm=audio_vllm,
            warmup_input_ids=input_ids_list[0],
            max_output_tokens=args.max_output_tokens,
        )
        run_benchmark(
            audio_vllm=audio_vllm,
            input_ids_list=input_ids_list,
            request_rate=args.request_rate,
            max_concurrency=args.max_concurrency,
            total_requests=args.total_requests,
            max_output_tokens=args.max_output_tokens,
        )
    finally:
        audio_vllm.stop()
