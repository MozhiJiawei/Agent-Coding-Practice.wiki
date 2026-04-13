(EngineCore pid=77126) INFO 04-13 13:28:38 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=77126) WARNING 04-13 13:28:39 [cpu_binding.py:485] The sq_send_trigger_irq of NPU0 is not found.
(EngineCore pid=77126) INFO 04-13 13:28:39 [model_runner_v1.py:2562] Starting to load model /home/h00950844/hwtts_engine_pytorch2/src/test/Qwen2.5-0.5B-Instruct-with-audio-tokens...
Loading safetensors checkpoint shards:   0% Completed | 0/1 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:02<00:00,  2.46s/it]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:02<00:00,  2.46s/it]
(EngineCore pid=77126) 
(EngineCore pid=77126) INFO 04-13 13:28:43 [default_loader.py:384] Loading weights took 2.52 seconds
(EngineCore pid=77126) INFO 04-13 13:28:44 [model_runner_v1.py:2589] Loading model weights took 1.2397 GB
.(EngineCore pid=77126) INFO 04-13 13:28:50 [worker_310p.py:96] Available KV cache memory: 9.39 GiB
(EngineCore pid=77126) INFO 04-13 13:28:50 [kv_cache_utils.py:1316] GPU KV cache size: 820,352 tokens
(EngineCore pid=77126) INFO 04-13 13:28:50 [kv_cache_utils.py:1321] Maximum concurrency for 32,768 tokens per request: 25.04x
(EngineCore pid=77126) INFO 04-13 13:28:50 [worker_310p.py:105] Skip warm-up atb ops for 310P device.
(EngineCore pid=77126) INFO 04-13 13:28:50 [core.py:281] init engine (profile, create kv cache, warmup model) took 5.23 seconds
(EngineCore pid=77126) WARNING 04-13 13:28:50 [vllm.py:788] Enforce eager set, disabling torch.compile and CUDAGraphs. This is equivalent to setting -cc.mode=none -cc.cudagraph_mode=none
(EngineCore pid=77126) WARNING 04-13 13:28:50 [vllm.py:799] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore pid=77126) INFO 04-13 13:28:50 [vllm.py:964] Cudagraph is disabled under eager mode
(EngineCore pid=77126) INFO 04-13 13:28:50 [platform.py:297] Compilation disabled, using eager mode by default
(EngineCore pid=77126) INFO 04-13 13:28:50 [platform.py:502] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
================================================================================
Warmup Start
================================================================================
warmup_input_tokens: 119
warmup_max_output_tokens: 16
