import multiprocessing
import os
import time
import queue
from typing import List

from vllm import RequestOutput
from vllm import LLMEngine, EngineArgs, SamplingParams
from vllm.config import CompilationConfig, CUDAGraphMode
from vllm.inputs import TokensPrompt
import threading
import time

class AudioVllm:
    def __init__(self, model_path, eos_token_id=151645):
        # compilation_config = CompilationConfig(custom_ops=["none", "+rms_norm", "+rotary_embedding"])
        # compilation_config = CompilationConfig(cudagraph_mode=CUDAGraphMode.FULL_DECODE_ONLY, cudagraph_capture_sizes=[1])
        compilation_config = CompilationConfig(cudagraph_mode=CUDAGraphMode.FULL, cudagraph_capture_sizes=[6])
        engine_args = EngineArgs(
            model=model_path,
            tensor_parallel_size=1,
            enforce_eager=True,
            dtype="float16",
            skip_tokenizer_init=True,
            #additional_config={"ascend_compilation_config": {"fuse_norm_quant": False}},
            #compilation_config=compilation_config,
            gpu_memory_utilization=0.5,
        )
        self.llm = LLMEngine.from_engine_args(engine_args)
        self.eos_token_ids = [eos_token_id]

        self.vllm_output_queue = {}

        self.lock = threading.Lock()

    def stream_query(self, request_id: str, llm_input_ids: list, top_k=5, top_p=0.5, temp=0.3):
        # logger.info(f"stream_query request_id: {request_id}, input ids: {llm_input_ids}")

        sampling_params = SamplingParams(
            temperature=temp,
            top_p=top_p,
            top_k=top_k,
            stop_token_ids=self.eos_token_ids,
            min_tokens=30,
            max_tokens=40,
            logprobs=10,
        )
        inputs = TokensPrompt(prompt_token_ids=llm_input_ids)

        with self.lock:
            self.llm.add_request(request_id, prompt=inputs, params=sampling_params)
            self.vllm_output_queue[request_id] = queue.Queue()

        start = time.time()
        vllm_step_cost_total_time = 0
        while True:
            with self.lock:
                if self.vllm_output_queue[request_id].empty() is True:
                    request_outputs: List[RequestOutput] = self.llm.step()
                    for request_output in request_outputs:
                        self.vllm_output_queue[request_output.request_id].put(request_output)
            if self.vllm_output_queue[request_id].empty() is False:
                request_output = self.vllm_output_queue[request_id].get()
                top_ids = list(request_output.outputs[0].token_ids)[-1]

                # ---------- 新增：打印当前 token 的对数概率 ----------
                # if request_output.outputs[0].logprobs is not None:
                #     # 获取最后一步的 logprobs 字典
                #     last_logprobs = request_output.outputs[0].logprobs[-1]
                #     # 提取当前生成的 token 的 logprob
                #     logger.info(f"选中token: {top_ids}")
                #     print(f"选中token: {top_ids}")
                #     for token_id, logprob in last_logprobs.items():
                #         import math
                #         logger.info(f'可能token: {token_id}, rank: {logprob.rank}, logprob: {math.exp(logprob.logprob)}')
                #         print(f'可能token: {token_id}, rank: {logprob.rank}, logprob: {math.exp(logprob.logprob)}')
                # else:
                #     logger.info(f'Step token: {top_ids}, logprob: None (logprobs not requested)')
                # -------------------------------------------------

                yield top_ids, request_output.finished
                vllm_step_cost_total_time += (time.time() - start)
                #print(f'vllm step cost {time.time() - start} seconds, request_id: {request_id}, token: {top_ids}, finished: {request_output.finished}')
                start = time.time()
                if request_output.finished:
                    #print(f'vllm step request_id: {request_id}, token: {top_ids} LLM推理结束, time: {vllm_step_cost_total_time} seconds')

                    break

        with self.lock:
            self.vllm_output_queue.pop(request_id)
def run_performance_test(cube_core, vector_core, item_cnt, return_dict):
    """
    该函数将在独立进程中运行
    """
    # 显式设置环境变量，确保 NPUWorker 初始化时能读到
    os.environ['VLLM_CUBE_CORE_NUM'] = str(cube_core)
    os.environ['VLLM_VECTOR_CORE_NUM'] = str(vector_core)

    print(f"\n[Process] Testing Cube={cube_core}, Vector={vector_core}")

    try:
        model_path = "Qwen2.5-0.5B-Instruct-with-audio-tokens"
        # 此时初始化，会触发你修改后的 _init_device，读取上面设置的 os.environ
        audio_vllm = AudioVllm(model_path)

        input_ids_list = [
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 38433, 230, 19403, 9370, 102439, 104719, 715, 151645, 198, 151644, 77091, 198, 151683,
             156357,
             155943, 155943, 167495, 152637, 161593, 160859, 155601, 167488, 166735, 167549, 166516, 152792, 158132,
             158431,
             157291, 166150, 153267, 155603, 164291, 153890, 155894, 160078, 165102, 165093, 152590, 159195, 165821,
             158997,
             154618, 153058, 154688, 167622, 156758, 166772, 161178, 167495, 156852, 152335, 160859, 157840, 167488,
             166735,
             167549, 156163, 162219, 166746, 158431, 157291, 166150, 159552, 156155, 164291, 153890, 167303, 160078,
             156565,
             165093, 152590, 163344, 165821, 156048, 166874, 153058, 153136],
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 8908, 112, 113, 23384, 50511, 42140, 101118, 115327, 715, 151645, 198, 151644, 77091, 198,
             151683, 161669, 161753, 160255, 159457, 166931, 155992, 155684, 166502, 152223, 154518, 158857, 156791,
             163451,
             165898, 155875, 157469, 167029, 152658, 155244, 159284, 166723, 160003, 158947, 152002, 160975, 161825,
             160195,
             160526, 164228, 167060, 166572, 160494, 157579, 160369, 153136, 156430, 157602, 157347, 154838, 157599,
             161246,
             161896, 165568, 160191, 165138, 159552, 157767, 166210, 163369, 157599, 153795, 155316, 153418, 160003,
             161464,
             155934, 159693, 160114, 162198, 155608, 156008, 167060, 155359, 152490],
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 8908, 22597, 108965, 94237, 18947, 101057, 101037, 715, 151645, 198, 151644, 77091, 198,
             151683,
             155029, 152490, 160494, 165518, 154749, 165978, 165252, 151816, 162478, 165577, 166762, 159861, 166236,
             167927,
             167755, 159195, 165038, 156824, 164708, 164000, 157158, 163591, 164411, 154618, 167926, 155924, 167079,
             154118,
             152091, 156583, 164115, 153371, 152881, 162226, 162300, 165040, 156843],
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 3496, 498, 1549, 13, 715, 151645, 198, 151644, 77091, 198, 151683, 158808, 164504, 165606,
             160963, 167984, 156957, 164646, 162566, 163991, 158798, 161176, 151706, 151916, 164979, 153759, 163713,
             166952,
             164410, 155794, 164960, 158425, 168002, 167528, 153047, 166157, 154715, 152389, 167866, 165518, 162206,
             166021,
             167984, 156957, 165127, 152694, 164664, 158798, 156378, 163266, 152644, 164979, 163228, 163713, 166952,
             164410,
             155794, 158204, 158425, 168002, 159298, 153047, 166157, 164564, 164887, 167866, 164168, 167605, 159109,
             167984,
             156957, 165127, 152694, 164664, 158798, 153888, 163266, 151952],
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 10967, 311, 1490, 264, 10668, 715, 151645, 198, 151644, 77091, 198, 151683, 153380, 160053,
             162300, 157688, 154173, 166060, 161751, 167518, 163365, 164108, 164065, 160975, 159203, 154155, 156176,
             167866,
             155269, 158461, 167495, 152484, 161555, 166290, 162963, 157395, 164087, 164992, 164480, 151791, 164508,
             159049,
             163228, 151722, 156584, 157579, 165967, 163764, 165541, 158789, 164183, 158943, 162011, 152860, 161695,
             166693,
             164508, 160138, 163228, 151722, 152110, 165332, 165967, 167960, 155540, 165141, 155957, 161166, 153266,
             165529,
             167793, 167213, 152434, 156176],
            [151644, 8948, 198, 2610, 525, 264, 7988, 15235, 17847, 369, 8806, 9471, 13, 1446, 1184, 311, 6468, 279,
             3897,
             1467, 2701, 279, 7600, 13, 151645, 198, 151644, 872, 198, 54974, 25, 67201, 279, 2701, 1467, 438, 3738, 13,
             715, 1318, 25, 38433, 236, 104330, 22704, 715, 151645, 198, 151644, 77091, 198, 151683, 161669, 160053,
             161195,
             160639, 159999, 165798, 156214, 162035, 163217, 163677, 153162, 167088, 151925, 157579, 167495, 161195,
             153166,
             163069, 153036, 165260, 155099, 155613, 158477, 160533, 156839, 162378, 151925, 152049, 167495, 167605,
             156155,
             159999, 165798, 163189, 162035, 164579, 156825, 153162, 159876, 152644, 156758, 167495, 167495, 159340,
             161391,
             153036, 160256, 166242, 155613, 152041, 160533, 156839, 162378, 151925, 157081, 161495, 167605, 155370,
             159999,
             165798, 163189, 162035, 163217, 156825, 153162, 159876, 152644],
        ]

        # 预热一次（可选，消除首次推理延迟影响）
        for token in audio_vllm.stream_query("warmup", input_ids_list[0]): pass

        start_time = time.time()
        for _ in range(item_cnt):
            for i, llm_input_ids in enumerate(input_ids_list):
                for _ in audio_vllm.stream_query(f"{_}_{i}", llm_input_ids):
                    pass

        elapsed_time = (time.time() - start_time) / item_cnt
        return_dict[f"{cube_core}_{vector_core}"] = elapsed_time
        print(f"[Process] Finished. Avg cost: {elapsed_time:.2f}s")

    except Exception as e:
        print(f"[Process] Failed: {e}")
        return_dict[f"{cube_core}_{vector_core}"] = float('inf')


if __name__ == '__main__':
    # 必须使用 spawn 模式以确保环境变量和 NPU 状态完全重置
    multiprocessing.set_start_method('spawn', force=True)

    print("=" * 80)
    print("Audio VLLM Performance Test with Different Core Configurations")
    print("=" * 80)

    manager = multiprocessing.Manager()
    return_dict = manager.dict()
    item_cnt = 5  # 测试次数

    # 定义你想测试的组合 (Cube, Vector)
    test_configs = [
        (1, 1),
        (2, 2),
        (3, 3),
        (4, 4),
        (5, 5),
        (6, 6),
        (7, 7),
        (8, 8)
    ]

    for c_core, v_core in test_configs:
        p = multiprocessing.Process(
            target=run_performance_test,
            args=(c_core, v_core, item_cnt, return_dict)
        )
        p.start()
        p.join()  # 等待当前配置测试完，释放 NPU 资源后再进行下一个

    # 打印汇总
    print("\n" + "=" * 80)
    print("Performance Summary")
    print("=" * 80)
    print(f"{'Cube':<10} {'Vector':<10} {'Time(s)':<15}")
    for c_core, v_core in test_configs:
        t = return_dict.get(f"{c_core}_{v_core}", 0)
        print(f"{c_core:<10} {v_core:<10} {t:<15.2f}")
