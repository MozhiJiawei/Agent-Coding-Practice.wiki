[root@localhost test]# python test_llm_ljw.py 
INFO 04-13 10:05:00 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 04-13 10:05:00 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 04-13 10:05:00 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-13 10:05:00 [__init__.py:239] Platform plugin ascend is activated
Traceback (most recent call last):
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 7, in <module>
    from vllm import RequestOutput
  File "/vllm-workspace/vllm/vllm/__init__.py", line 70, in __getattr__
    module = import_module(module_name, __package__)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.11.14/lib/python3.11/importlib/__init__.py", line 126, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/vllm-workspace/vllm/vllm/outputs.py", line 16, in <module>
    from vllm.v1.metrics.stats import RequestStateStats
  File "/vllm-workspace/vllm/vllm/v1/metrics/stats.py", line 10, in <module>
    from vllm.compilation.cuda_graph import CUDAGraphStat
  File "/vllm-workspace/vllm/vllm/compilation/cuda_graph.py", line 16, in <module>
    from vllm.compilation.monitor import validate_cudagraph_capturing_enabled
  File "/vllm-workspace/vllm/vllm/compilation/monitor.py", line 8, in <module>
    from vllm.config import CompilationMode, VllmConfig
  File "/vllm-workspace/vllm/vllm/config/__init__.py", line 19, in <module>
    from vllm.config.model import (
  File "/vllm-workspace/vllm/vllm/config/model.py", line 24, in <module>
    from vllm.transformers_utils.config import (
  File "/vllm-workspace/vllm/vllm/transformers_utils/config.py", line 37, in <module>
    from .gguf_utils import (
  File "/vllm-workspace/vllm/vllm/transformers_utils/gguf_utils.py", line 13, in <module>
    from transformers import Gemma3Config, PretrainedConfig, SiglipVisionConfig
ImportError: cannot import name 'Gemma3Config' from 'transformers' (/usr/local/python3.11.14/lib/python3.11/site-packages/transformers/__init__.py)
[ERROR] 2026-04-13-10:05:02 (PID:64307, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
