[root@localhost test]# python test_llm_ljw.py
INFO 04-13 12:09:35 [__init__.py:44] Available plugins for group vllm.platform_plugins:
INFO 04-13 12:09:35 [__init__.py:46] - ascend -> vllm_ascend:register
INFO 04-13 12:09:35 [__init__.py:49] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-13 12:09:35 [__init__.py:239] Platform plugin ascend is activated
Traceback (most recent call last):
  File "/home/h00950844/hwtts_engine_pytorch2/src/test/test_llm_ljw.py", line 15, in <module>
    from src.util.logger import logger
ModuleNotFoundError: No module named 'src'
[ERROR] 2026-04-13-12:09:42 (PID:75582, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
