[root@localhost test]# python test_llm_ljw.py 
INFO 04-13 13:06:42 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 04-13 13:06:42 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 04-13 13:06:42 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-13 13:06:42 [__init__.py:239] Platform plugin ascend is activated
INFO 04-13 13:06:50 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
INFO 04-13 13:06:50 [__init__.py:110] Registered model loader `<class 'vllm_ascend.model_loader.rfork.rfork_loader.RForkModelLoader'>` with load format `rfork`
WARNING 04-13 13:06:51 [__init__.py:80] The quantization method 'ascend' already exists and will be overwritten by the quantization config <class 'vllm_ascend._310p.quantization.modelslim_config.AscendModelSlimConfig310'>.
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
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 449, in <module>
    audio_vllm = AudioVllm(args.model_path)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 45, in __init__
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
[ERROR] 2026-04-13-13:06:51 (PID:75670, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
[root@localhost test]# 


sed -n '1,80p' test_llm_ljw.py
sed -n '420,470p' test_llm_ljw.py
pwd
ls -l ./models/Qwen2.5-0.5B-Instruct-with-audio-tokens
ls -l ./models/Qwen2.5-0.5B-Instruct-with-audio-tokens/config.json
