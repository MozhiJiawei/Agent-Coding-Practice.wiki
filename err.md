[root@localhost test]# python test_llm_ljw.py 
INFO 04-13 13:15:42 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 04-13 13:15:42 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 04-13 13:15:42 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-13 13:15:42 [__init__.py:239] Platform plugin ascend is activated
INFO 04-13 13:15:49 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
INFO 04-13 13:15:50 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
WARNING 04-13 13:15:51 [__init__.py:80] The quantization method 'ascend' already exists and will be overwritten by the quantization config <class 'vllm_ascend._310p.quantization.modelslim_config.AscendModelSlimConfig310'>.
INFO 04-13 13:15:51 [model.py:533] Resolved architecture: Qwen2ForCausalLM
INFO 04-13 13:15:51 [model.py:1582] Using max model len 32768
INFO 04-13 13:15:51 [scheduler.py:231] Chunked prefill is enabled with max_num_batched_tokens=2048.
INFO 04-13 13:15:51 [vllm.py:754] Asynchronous scheduling is enabled.
WARNING 04-13 13:15:51 [platform.py:749] Parameter '--disable-cascade-attn' is a GPU-specific feature. Resetting to False for Ascend.
WARNING 04-13 13:15:51 [platform.py:838] Ignored parameter 'disable_flashinfer_prefill'. This is a GPU-specific feature not supported on Ascend. Resetting to False.
INFO 04-13 13:15:51 [ascend_config.py:425] Dynamic EPLB is False
INFO 04-13 13:15:51 [ascend_config.py:426] The number of redundant experts is 0
INFO 04-13 13:15:51 [platform.py:354] PIECEWISE compilation enabled on NPU. use_inductor not supported - using only ACL Graph mode
INFO 04-13 13:15:51 [utils.py:549] Calculated maximum supported batch sizes for ACL graph: 72
WARNING 04-13 13:15:51 [utils.py:550] Currently, communication is performed using FFTS+ method, which reduces the number of available streams and, as a result, limits the range of runtime shapes that can be handled. To both improve communication performance and increase the number of supported shapes, set HCCL_OP_EXPANSION_MODE=AIV.
INFO 04-13 13:15:51 [utils.py:582] No adjustment needed for ACL graph batch sizes: Qwen2ForCausalLM model (layers: 24) with 19 sizes
INFO 04-13 13:15:51 [utils.py:1114] Block size is set to 128 if prefix cache or chunked prefill is enabled.
INFO 04-13 13:15:51 [platform.py:502] Set PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
INFO 04-13 13:15:51 [compilation.py:289] Enabled custom fusions: norm_quant, act_quant
(EngineCore pid=75703) INFO 04-13 13:15:52 [core.py:103] Initializing a V1 LLM engine (v0.18.0) with config: model='/home/h00950844/hwtts_engine_pytorch2/src/test/Qwen2.5-0.5B-Instruct-with-audio-tokens', speculative_config=None, tokenizer='/home/h00950844/hwtts_engine_pytorch2/src/test/Qwen2.5-0.5B-Instruct-with-audio-tokens', skip_tokenizer_init=True, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.float16, max_seq_len=32768, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=/home/h00950844/hwtts_engine_pytorch2/src/test/Qwen2.5-0.5B-Instruct-with-audio-tokens, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': ['vllm::unified_attention', 'vllm::unified_attention_with_output', 'vllm::unified_mla_attention', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::mamba_mixer', 'vllm::short_conv', 'vllm::linear_attention', 'vllm::plamo2_mamba_mixer', 'vllm::gdn_attention_core', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::kda_attention', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update', 'vllm::mla_forward'], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_endpoints': [2048], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.PIECEWISE: 1>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 128, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': True, 'static_all_moe_layers': []}
(EngineCore pid=75703) `Qwen2VLImageProcessorFast` is deprecated. The `Fast` suffix for image processors has been removed; use `Qwen2VLImageProcessor` instead.
(EngineCore pid=75703) WARNING 04-13 13:15:53 [warnings.py:110] /vllm-workspace/vllm-ascend/vllm_ascend/patch/worker/patch_weight_utils.py:80: DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html
(EngineCore pid=75703) WARNING 04-13 13:15:53 [warnings.py:110] /usr/local/python3.11.14/lib/python3.11/site-packages/pkg_resources/__init__.py:3147: DeprecationWarning: Deprecated call to `pkg_resources.declare_namespace('google')`.
(EngineCore pid=75703) WARNING 04-13 13:15:53 [warnings.py:110] Implementing implicit namespace packages (as specified in PEP 420) is preferred to `pkg_resources.declare_namespace`. See https://setuptools.pypa.io/en/latest/references/keywords.html#keyword-namespace-packages
(EngineCore pid=75703) WARNING 04-13 13:15:54 [camem.py:66] Failed to import vllm_ascend_C:/vllm-workspace/vllm-ascend/vllm_ascend/vllm_ascend_C.cpython-311-aarch64-linux-gnu.so: undefined symbol: _ZN9pp_matmul17GetPpMatmulTilingERKNS_10MatMulInfoERKNS_12HardwareInfoERjRNS_18PpMatmulTilingDataE. Sleep mode will be disabled. 
(EngineCore pid=75703) INFO 04-13 13:15:59 [worker.py:305] 310P core limits set -> Cube: 4, Vector: 4
.(EngineCore pid=75703) INFO 04-13 13:16:10 [parallel_state.py:1395] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://141.51.61.156:50227 backend=hccl
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
(EngineCore pid=75703) INFO 04-13 13:16:18 [parallel_state.py:1717] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank N/A, EPLB rank N/A
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:320] [cpu_bind_mode] mode=topo_affinity rank=0 visible_npus=[0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:367] The CPU allocation plan is as follows:
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:372] NPU0: main=[2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125]  acl=[126]  release=[[127]]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) INFO 04-13 13:16:22 [cpu_binding.py:394] [migrate] NPU:0 -> NUMA [0]
(EngineCore pid=75703) WARNING 04-13 13:16:24 [cpu_binding.py:485] The sq_send_trigger_irq of NPU0 is not found.
(EngineCore pid=75703) INFO 04-13 13:16:24 [model_runner_v1.py:2562] Starting to load model /home/h00950844/hwtts_engine_pytorch2/src/test/Qwen2.5-0.5B-Instruct-with-audio-tokens...
(EngineCore pid=75703) INFO 04-13 13:16:25 [compilation.py:942] Using OOT custom backend for compilation.
Loading safetensors checkpoint shards:   0% Completed | 0/1 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:02<00:00,  2.44s/it]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:02<00:00,  2.44s/it]
(EngineCore pid=75703) 
(EngineCore pid=75703) INFO 04-13 13:16:27 [default_loader.py:384] Loading weights took 2.51 seconds
(EngineCore pid=75703) INFO 04-13 13:16:29 [model_runner_v1.py:2589] Loading model weights took 1.2397 GB
.(EngineCore pid=75703) INFO 04-13 13:16:34 [backends.py:988] Using cache directory: /root/.cache/vllm/torch_compile_cache/983fc6734e/rank_0_0/backbone for vLLM's torch.compile
(EngineCore pid=75703) INFO 04-13 13:16:34 [backends.py:1048] Dynamo bytecode transform time: 4.85 s
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] EngineCore failed to start.
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] Traceback (most recent call last):
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1073, in run_engine_core
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 839, in __init__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     super().__init__(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 245, in _initialize_kv_caches
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 136, in determine_available_memory
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self.collective_rpc("determine_available_memory")
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 78, in collective_rpc
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 459, in run_method
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 69, in determine_available_memory
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     self.model_runner.profile_run()
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2550, in profile_run
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     super().profile_run()
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 5516, in profile_run
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                                         ^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 170, in _dummy_run
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return super()._dummy_run(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2492, in _dummy_run
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     outputs = self._model_forward(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]               ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1818, in _model_forward
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     hidden_states = self.model(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                     ^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1775, in _wrapped_call_impl
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._call_impl(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1786, in _call_impl
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return forward_call(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen2.py", line 583, in forward
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     hidden_states = self.model(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                     ^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 597, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     output = TorchCompileWithNoGuardsWrapper.__call__(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/compilation/wrapper.py", line 182, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._call_with_optional_nvtx_range(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/compilation/wrapper.py", line 76, in _call_with_optional_nvtx_range
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return callable_fn(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 845, in compile_wrapper
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     raise e.remove_dynamo_frames() from None  # see TORCHDYNAMO_VERBOSE=1
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 2196, in _call_user_compiler
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     raise BackendCompilerFailed(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 2171, in _call_user_compiler
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     compiled_fn = compiler_fn(gm, example_inputs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/repro/after_dynamo.py", line 156, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     compiled_gm = compiler_fn(gm, example_inputs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/__init__.py", line 2437, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self.compiler_fn(model_, inputs_, **self.kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwds)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/compilation/backends.py", line 1063, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     self.configure_post_pass()
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm/vllm/compilation/backends.py", line 847, in configure_post_pass
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     self.pass_manager.configure(self.vllm_config)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/graph_fusion_pass_manager.py", line 55, in configure
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     self.passes.append(AddRMSNormQuantFusionPass(config))
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/norm_quant_fusion_pass.py", line 493, in __init__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     AddRMSNormDynamicQuantPattern(vllm_config, eps=eps).register(self.pattern_match_passes)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/base_pattern.py", line 49, in register
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     pm.register_replacement(pattern_fn, replacement_fn, example_inputs, pm.fwd_only, pm_pass)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 1552, in register_replacement
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     pattern, gm = gen_pattern_and_search_gm(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwds)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 1760, in gen_pattern_and_search_gm
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     search_gm = trace_fn(search_fn, flat_inputs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 2115, in fwd_only
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     gm = make_fx(fn, decompositions, tracing_mode="real")(*args)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2429, in wrapped
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return make_fx_tracer.trace(f, *args)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2356, in trace
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._trace_inner(f, *args)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2318, in _trace_inner
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     t = dispatch_trace(
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         ^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_compile.py", line 53, in inner
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return disable_fn(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 1044, in _fn
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return fn(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1303, in dispatch_trace
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     graph = tracer.trace(root, concrete_args)  # type: ignore[arg-type]
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 1044, in _fn
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return fn(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/_symbolic_trace.py", line 868, in trace
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     (self.create_arg(fn(*args)),),
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                      ^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1361, in wrapped
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     out = f(*tensors)  # type:ignore[call-arg]
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]           ^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/norm_quant_fusion_pass.py", line 300, in pattern
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     quantized_output = torch.ops.npu.npu_dynamic_quant(out0)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1255, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._op(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1409, in __torch_function__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1255, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._op(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_stats.py", line 28, in wrapper
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return fn(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1534, in __torch_dispatch__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return proxy_call(self, func, self.pre_dispatch, args, kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 994, in proxy_call
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     out = func(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]           ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 841, in __call__
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]     return self._op(*args, **kwargs)
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] torch._dynamo.exc.BackendCompilerFailed: backend='<vllm.compilation.backends.VllmBackend object at 0xfffe6e7b0790>' raised:
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] RuntimeError: npu_dynamic_quant:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:82 NPU function error: call aclnnDynamicQuantV2 failed, error code is 561103
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] [ERROR] 2026-04-13-13:16:35 (PID:75703, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] [PID: 75703] 2026-04-13-13:16:35.571.333 AclNN_Parameter_Error(EZ1001): DynamicQuant launch kernel failed.
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         TraceBack (most recent call last):
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         Tiling failed
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         Tiling Failed.
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         Kernel GetWorkspace failed. opType: 21
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099]         DynamicQuant launch kernel failed.
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] 
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] 
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore pid=75703) ERROR 04-13 13:16:35 [core.py:1099] 
(EngineCore pid=75703) Process EngineCore:
(EngineCore pid=75703) Traceback (most recent call last):
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore pid=75703)     self.run()
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore pid=75703)     self._target(*self._args, **self._kwargs)
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1103, in run_engine_core
(EngineCore pid=75703)     raise e
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 1073, in run_engine_core
(EngineCore pid=75703)     engine_core = EngineCoreProc(*args, engine_index=dp_rank, **kwargs)
(EngineCore pid=75703)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 839, in __init__
(EngineCore pid=75703)     super().__init__(
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 122, in __init__
(EngineCore pid=75703)     kv_cache_config = self._initialize_kv_caches(vllm_config)
(EngineCore pid=75703)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/engine/core.py", line 245, in _initialize_kv_caches
(EngineCore pid=75703)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore pid=75703)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/executor/abstract.py", line 136, in determine_available_memory
(EngineCore pid=75703)     return self.collective_rpc("determine_available_memory")
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/executor/uniproc_executor.py", line 78, in collective_rpc
(EngineCore pid=75703)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore pid=75703)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/serial_utils.py", line 459, in run_method
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/worker_310p.py", line 69, in determine_available_memory
(EngineCore pid=75703)     self.model_runner.profile_run()
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2550, in profile_run
(EngineCore pid=75703)     super().profile_run()
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/v1/worker/gpu_model_runner.py", line 5516, in profile_run
(EngineCore pid=75703)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore pid=75703)                                         ^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/_310p/model_runner_310p.py", line 170, in _dummy_run
(EngineCore pid=75703)     return super()._dummy_run(
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2492, in _dummy_run
(EngineCore pid=75703)     outputs = self._model_forward(
(EngineCore pid=75703)               ^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1818, in _model_forward
(EngineCore pid=75703)     hidden_states = self.model(
(EngineCore pid=75703)                     ^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1775, in _wrapped_call_impl
(EngineCore pid=75703)     return self._call_impl(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1786, in _call_impl
(EngineCore pid=75703)     return forward_call(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/model_executor/models/qwen2.py", line 583, in forward
(EngineCore pid=75703)     hidden_states = self.model(
(EngineCore pid=75703)                     ^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/compilation/decorators.py", line 597, in __call__
(EngineCore pid=75703)     output = TorchCompileWithNoGuardsWrapper.__call__(
(EngineCore pid=75703)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/compilation/wrapper.py", line 182, in __call__
(EngineCore pid=75703)     return self._call_with_optional_nvtx_range(
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/compilation/wrapper.py", line 76, in _call_with_optional_nvtx_range
(EngineCore pid=75703)     return callable_fn(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 845, in compile_wrapper
(EngineCore pid=75703)     raise e.remove_dynamo_frames() from None  # see TORCHDYNAMO_VERBOSE=1
(EngineCore pid=75703)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 2196, in _call_user_compiler
(EngineCore pid=75703)     raise BackendCompilerFailed(
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 2171, in _call_user_compiler
(EngineCore pid=75703)     compiled_fn = compiler_fn(gm, example_inputs)
(EngineCore pid=75703)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/repro/after_dynamo.py", line 156, in __call__
(EngineCore pid=75703)     compiled_gm = compiler_fn(gm, example_inputs)
(EngineCore pid=75703)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/__init__.py", line 2437, in __call__
(EngineCore pid=75703)     return self.compiler_fn(model_, inputs_, **self.kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore pid=75703)     return func(*args, **kwds)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/compilation/backends.py", line 1063, in __call__
(EngineCore pid=75703)     self.configure_post_pass()
(EngineCore pid=75703)   File "/vllm-workspace/vllm/vllm/compilation/backends.py", line 847, in configure_post_pass
(EngineCore pid=75703)     self.pass_manager.configure(self.vllm_config)
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/graph_fusion_pass_manager.py", line 55, in configure
(EngineCore pid=75703)     self.passes.append(AddRMSNormQuantFusionPass(config))
(EngineCore pid=75703)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/norm_quant_fusion_pass.py", line 493, in __init__
(EngineCore pid=75703)     AddRMSNormDynamicQuantPattern(vllm_config, eps=eps).register(self.pattern_match_passes)
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/base_pattern.py", line 49, in register
(EngineCore pid=75703)     pm.register_replacement(pattern_fn, replacement_fn, example_inputs, pm.fwd_only, pm_pass)
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 1552, in register_replacement
(EngineCore pid=75703)     pattern, gm = gen_pattern_and_search_gm(
(EngineCore pid=75703)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore pid=75703)     return func(*args, **kwds)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 1760, in gen_pattern_and_search_gm
(EngineCore pid=75703)     search_gm = trace_fn(search_fn, flat_inputs)
(EngineCore pid=75703)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/pattern_matcher.py", line 2115, in fwd_only
(EngineCore pid=75703)     gm = make_fx(fn, decompositions, tracing_mode="real")(*args)
(EngineCore pid=75703)          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2429, in wrapped
(EngineCore pid=75703)     return make_fx_tracer.trace(f, *args)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2356, in trace
(EngineCore pid=75703)     return self._trace_inner(f, *args)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 2318, in _trace_inner
(EngineCore pid=75703)     t = dispatch_trace(
(EngineCore pid=75703)         ^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_compile.py", line 53, in inner
(EngineCore pid=75703)     return disable_fn(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 1044, in _fn
(EngineCore pid=75703)     return fn(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1303, in dispatch_trace
(EngineCore pid=75703)     graph = tracer.trace(root, concrete_args)  # type: ignore[arg-type]
(EngineCore pid=75703)             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 1044, in _fn
(EngineCore pid=75703)     return fn(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/_symbolic_trace.py", line 868, in trace
(EngineCore pid=75703)     (self.create_arg(fn(*args)),),
(EngineCore pid=75703)                      ^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1361, in wrapped
(EngineCore pid=75703)     out = f(*tensors)  # type:ignore[call-arg]
(EngineCore pid=75703)           ^^^^^^^^^^^
(EngineCore pid=75703)   File "/vllm-workspace/vllm-ascend/vllm_ascend/compilation/passes/norm_quant_fusion_pass.py", line 300, in pattern
(EngineCore pid=75703)     quantized_output = torch.ops.npu.npu_dynamic_quant(out0)
(EngineCore pid=75703)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1255, in __call__
(EngineCore pid=75703)     return self._op(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1409, in __torch_function__
(EngineCore pid=75703)     return func(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1255, in __call__
(EngineCore pid=75703)     return self._op(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_stats.py", line 28, in wrapper
(EngineCore pid=75703)     return fn(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 1534, in __torch_dispatch__
(EngineCore pid=75703)     return proxy_call(self, func, self.pre_dispatch, args, kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py", line 994, in proxy_call
(EngineCore pid=75703)     out = func(*args, **kwargs)
(EngineCore pid=75703)           ^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 841, in __call__
(EngineCore pid=75703)     return self._op(*args, **kwargs)
(EngineCore pid=75703)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore pid=75703) torch._dynamo.exc.BackendCompilerFailed: backend='<vllm.compilation.backends.VllmBackend object at 0xfffe6e7b0790>' raised:
(EngineCore pid=75703) RuntimeError: npu_dynamic_quant:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:82 NPU function error: call aclnnDynamicQuantV2 failed, error code is 561103
(EngineCore pid=75703) [ERROR] 2026-04-13-13:16:35 (PID:75703, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore pid=75703) [PID: 75703] 2026-04-13-13:16:35.571.333 AclNN_Parameter_Error(EZ1001): DynamicQuant launch kernel failed.
(EngineCore pid=75703)         TraceBack (most recent call last):
(EngineCore pid=75703)         Tiling failed
(EngineCore pid=75703)         Tiling Failed.
(EngineCore pid=75703)         Kernel GetWorkspace failed. opType: 21
(EngineCore pid=75703)         DynamicQuant launch kernel failed.
(EngineCore pid=75703) 
(EngineCore pid=75703) 
(EngineCore pid=75703) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore pid=75703) 
Traceback (most recent call last):
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 449, in <module>
    audio_vllm = AudioVllm(args.model_path)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 45, in __init__
    self.llm = LLMEngine.from_engine_args(engine_args)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/v1/engine/llm_engine.py", line 177, in from_engine_args
    return cls(
           ^^^^
  File "/vllm-workspace/vllm/vllm/v1/engine/llm_engine.py", line 111, in __init__
    self.engine_core = EngineCoreClient.make_client(
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/v1/engine/core_client.py", line 99, in make_client
    return SyncMPClient(vllm_config, executor_class, log_stats)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/v1/engine/core_client.py", line 747, in __init__
    super().__init__(
  File "/vllm-workspace/vllm/vllm/v1/engine/core_client.py", line 583, in __init__
    with launch_core_engines(
  File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 144, in __exit__
    next(self.gen)
  File "/vllm-workspace/vllm/vllm/v1/engine/utils.py", line 972, in launch_core_engines
    wait_for_engine_startup(
  File "/vllm-workspace/vllm/vllm/v1/engine/utils.py", line 1031, in wait_for_engine_startup
    raise RuntimeError(
RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
[ERROR] 2026-04-13-13:16:36 (PID:75686, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
[root@localhost test]# 
