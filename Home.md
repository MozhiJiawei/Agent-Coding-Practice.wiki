Welcome to the Agent-Coding-Practice wiki!
────────────────────────────────────────────────────────────
  Env Check
────────────────────────────────────────────────────────────
  USER_ID (env)    : 'l00933108'
  USER_ID (loaded) : 'l00933108'

────────────────────────────────────────────────────────────
  Case 1: 与 main.py 相同配置 (timeout=30.0s, base_url)
────────────────────────────────────────────────────────────
  base_url : http://7.197.86.219:8080
  endpoint : /api/houses/init
  headers  : {'X-User-ID': 'l00933108'}
  ERROR    : ConnectError: All connection attempts failed  (2.18s)

────────────────────────────────────────────────────────────
  Case 2: 更长超时 (connect=10s, read=120.0s)
────────────────────────────────────────────────────────────
  ERROR    : ConnectError: All connection attempts failed  (2.11s)

────────────────────────────────────────────────────────────
  Case 3: 完整 URL（不使用 base_url）
────────────────────────────────────────────────────────────
  ERROR    : ConnectError: All connection attempts failed  (2.11s)

────────────────────────────────────────────────────────────
  Case 4: 通过 tools.init_houses() 调用
────────────────────────────────────────────────────────────
  elapsed  : 2.13s
  result   : {'error': 'init_houses failed: All connection attempts failed'}

────────────────────────────────────────────────────────────
  完成
────────────────────────────────────────────────────────────
