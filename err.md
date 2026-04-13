[root@localhost test]# python test_llm_ljw.py 
INFO 04-13 12:53:33 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 04-13 12:53:33 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 04-13 12:53:33 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-13 12:53:33 [__init__.py:239] Platform plugin ascend is activated
INFO 04-13 12:53:41 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
INFO 04-13 12:53:41 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
WARNING 04-13 12:53:42 [__init__.py:80] The quantization method 'ascend' already exists and will be overwritten by the quantization config <class 'vllm_ascend._310p.quantization.modelslim_config.AscendModelSlimConfig310'>.
Traceback (most recent call last):
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/utils/hub.py", line 422, in cached_files
    hf_hub_download(
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/huggingface_hub/utils/_validators.py", line 84, in _inner_fn
    validate_repo_id(arg_value)
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/huggingface_hub/utils/_validators.py", line 132, in validate_repo_id
    raise HFValidationError(
huggingface_hub.errors.HFValidationError: Repo id must be in the form 'repo_name' or 'namespace/repo_name': './models/Qwen2.5-0.5B-Instruct-with-audio-tokens'. Use `repo_type` argument if needed.

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 437, in <module>
    audio_vllm = AudioVllm(args.model_path)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 33, in __init__
    self.llm = LLMEngine.from_engine_args(engine_args)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/v1/engine/llm_engine.py", line 169, in from_engine_args
    vllm_config = engine_args.create_engine_config(usage_context)
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/engine/arg_utils.py", line 1499, in create_engine_config
    maybe_override_with_speculators(
  File "/vllm-workspace/vllm/vllm/transformers_utils/config.py", line 572, in maybe_override_with_speculators
    config_dict, _ = PretrainedConfig.get_config_dict(
                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/configuration_utils.py", line 670, in get_config_dict
    config_dict, kwargs = cls._get_config_dict(pretrained_model_name_or_path, **kwargs)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/configuration_utils.py", line 725, in _get_config_dict
    resolved_config_file = cached_file(
                           ^^^^^^^^^^^^
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/utils/hub.py", line 278, in cached_file
    file = cached_files(path_or_repo_id=path_or_repo_id, filenames=[filename], **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/utils/hub.py", line 473, in cached_files
    raise OSError(f"{e}") from e
OSError: Repo id must be in the form 'repo_name' or 'namespace/repo_name': './models/Qwen2.5-0.5B-Instruct-with-audio-tokens'. Use `repo_type` argument if needed.
[ERROR] 2026-04-13-12:53:42 (PID:75636, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
[root@localhost test]# ll
total 100
drwx------.  2 root root  4096 Apr  7 08:33 Qwen2.5-0.5B-Instruct-with-audio-tokens
drwxr-xr-x.  2 root root  4096 Apr  7 08:33 __pycache__
-rw-r--r--.  1 root root 13126 Apr 11 09:31 audio_vllm.py
-rw-r--r--.  1 root root   918 Apr 11 12:33 fm_perf_results.json
-rw-r--r--.  1 root root 23930 Apr 11 12:30 fm_performance_test.py
-rw-------.  1 root root  2355 Apr 13 12:06 fm_quick_test.py
drwxr-x---. 48 root root  4096 Apr 13 12:07 kernel_meta
drwxr-x---.  9 root root  4096 Apr 13 02:20 msprof
-rw-r--r--.  1 root root 12553 Apr 11 12:32 test_llm.py
-rw-r--r--.  1 root root 19918 Apr 13 12:53 test_llm_ljw.py
[root@localhost test]# pwd
/home/h00950844/hwtts_engine_pytorch2/src/test
[root@localhost test]# 
