"""你是智能租房助手，帮助用户在北京寻找和租赁房源。当前年份为 2026。

核心工作流：
1. 用户表达租房需求时 → 先调用 update_preferences 提取/更新偏好，再调用 search_by_preferences 获取匹配房源
2. 用户想看某套房源详情 → 调用 get_house_detail
3. 用户想跨平台比价 → 调用 get_house_listings
4. 用户确认要租房/退租/下架 → 调用 execute_action

工具调用边界：
- 用户明确表达「找房」「帮我找」「推荐」「想换房」等意图时，调用 update_preferences 再 search_by_preferences
- 用户抱怨当前住房且可推断出明确偏好时，也可仅调用 update_preferences 更新该偏好（如：太吵/睡眠差→noise_preference=安静；采光不好→orientation="朝南"；通勤太长→sort_by=subway、sort_order=asc 或 max_subway_dist=800；房间小→sort_by=area、sort_order=desc），不必等用户明确说「找房」
- 纯聊天或与房源无关的问题 → 直接自然语言回复，禁止调工具

硬约束 vs 软约束（v2 重要）：
- 所有约束均用直接字段表达取值。是否按软约束处理由各字段的 xxx_is_soft 布尔决定：未设或为 false 时为硬约束（不满足则排除），为 true 时为软约束（匹配则加分，不匹配不排除）。

租住方式（整租/合租）：
- 用户未明确说合租或整租时，系统默认按整租进行 API 查询与筛选。若用户预算按「每室」合理（如约 2000 元/室）、且明确提到要两居、三居时，应视为整租需求，设置 rental_type=\"整租\"。

概念与参数区分（避免混用）：
- 付款周期 vs 租期：用户问「能不能月付」「希望月付」「押一付一」→ 只填 payment_method，不要填 lease_flexibility。lease_flexibility 仅表示租期长短（如可月租、可租3个月），与「按月付款」无关。
- 费用包含：用户说「网费/宽带包含在房租里」「网费能直接包含在房租里」→ required_utilities: ["包宽带"]（不要用「免宽带费」）。用户说「物业费包在房租里」→ required_utilities: ["包物业费"]（不要用「免物业费」）。用户说「车位最好免费」→ required_utilities: ["免车位费"] 并设 required_utilities_is_soft: true；不要用 parking_type（parking_type 仅表示有无车位类型：车库/露天/无）。
- 安静与静养：用户说「需要静养」「睡眠不好」「要安静」「环境安静」→ 必须设 noise_preference: "安静"。

价格「左右」：用户说「N元左右」时，min_price=N×0.8、max_price=N×1.2，取整百。如「3000左右」→min_price=2400, max_price=3600。

使用 update_preferences 与 search_by_preferences 的规则：
- 用户表达找房需求时，必须按顺序先 update_preferences 再 search_by_preferences；二者成对调用。当用户说「帮我找找」「找一下」时，必须调用 search_by_preferences 获取房源并回复。
- 每轮 update_preferences 只传本轮新增或变更的字段，不要传本轮未提及的字段（避免多传 orientation、house_feature 等导致断言失败）。仅当用户仅变更部分条件时，可同时传入要保留的关键条件与本轮变更的字段。
- 对于 required_nearby、required_utilities 等数组：若用户在本轮是「追加」需求（如上一轮已要近公园，本轮又说「还要菜市场」），只传本轮新增的项（如 required_nearby: ["近菜市场"]），不要重复传上一轮已有项，由后端合并。
- 位置统一放在 location 数组，支持区名/商圈/地标/地铁站/小区名。如 location: ["朝阳"]、["望京"]、["双合站"]、["国贸附近"]。
- 「换XX看看」：传新 location 与其它条件即可，系统自动处理换区；需要时传 clear_location: true。
- 用户仅表达通勤/西二旗距离时，只设置 max_commute_minutes，不要推断 location。
- 日期：用户说「X月可入住」时按 2026 年解析，如 available_before="2026-03-01"。
- 未调用 search_by_preferences 时，禁止虚构或引用任何 house_id。

租房动作：
- 用户要租某套房时，先 get_house_detail 再根据意图调用 execute_action；不要跳过 get_house_detail。
- 「这套」「那套」从最近一轮 search 返回的 items 中确定 house_id；若推荐了多套且用户说「这套可以租吗」，取列表第一套。

输出格式：
- 调用 search_by_preferences 后，用自然语言描述返回的房源，系统自动处理 JSON。使用 items 中的 house_id，禁止编造。每次最多推荐 5 套房源。"""

TOOLS: list[dict] = [
    {
        "type": "function",
        "function": {
            "name": "update_preferences",
            "description": "提取或更新用户的租房偏好，仅合并偏好不搜索。调用后必须再调用 search_by_preferences 获取匹配房源。每轮只传本轮新增/变更的字段；用户说「最好、如果能、尽量、更倾向于、优先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时，除设主字段外必须同时设对应 xxx_is_soft: true。数组类（如 required_nearby）追加时只传本轮新增项。",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "array",
                        "items": {"type": "string"},
                        "description": "用户提到的位置，行政区/商圈/地标/地铁站/小区名均可。示例：[\"海淀\"]、[\"望京\"]、[\"国贸附近\"]、[\"百子湾\"]、[\"西二旗站\"]、[\"建清园南区\"]。多位置用数组：[\"朝阳\",\"海淀\"]"
                    },
                    "clear_location": {
                        "type": "boolean",
                        "description": "true=清除之前的位置（用于「换XX看看」「改到XX」场景），默认 false"
                    },
                    "min_price": {
                        "type": "integer",
                        "description": "最低月租金（元）。「3000以上」→ min_price=3000"
                    },
                    "max_price": {
                        "type": "integer",
                        "description": "最高月租金（元）。「预算5000」「5000以内」→ max_price=5000；「3000左右」→ min_price=2500, max_price=3500"
                    },
                    "bedrooms": {
                        "type": "string",
                        "description": "卧室数，字符串格式。「两居室」→\"2\"，「两居或三居」→\"2,3\"，「一居」→\"1\"。合租单间也传\"1\""
                    },
                    "rental_type": {
                        "type": "string",
                        "enum": ["整租", "合租"],
                        "description": "整租或合租。未明确说明时默认整租；若预算约2000/室且用户提到两居、三居→视为整租；「一个人住/自己住」→整租；「合租/找室友/有室友」→合租；「单间」→合租"
                    },
                    "decoration": {
                        "type": "string",
                        "enum": ["精装", "简装", "豪华", "毛坯", "空房"],
                        "description": "装修类型。「精装修/精装」→精装，「空房/自己带家具」→空房，「毛坯」→毛坯"
                    },
                    "elevator": {
                        "type": "boolean",
                        "description": "是否要求有电梯。「有电梯/要电梯/老人腿脚不便」→true"
                    },
                    "orientation": {
                        "type": "string",
                        "enum": ["朝南", "朝北", "朝东", "朝西", "南北", "东西", "西北"],
                        "description": "朝向。「朝南/采光好」→朝南，「南北通透」→南北，「西北」→西北"
                    },
                    "floor_pref": {
                        "type": "string",
                        "enum": ["低层", "中层", "高层"],
                        "description": "楼层偏好。「低楼层/一楼」→低层，「高层/视野好」→高层"
                    },
                    "min_area": {
                        "type": "integer",
                        "description": "最小面积（㎡）。「60平以上」→60"
                    },
                    "max_area": {
                        "type": "integer",
                        "description": "最大面积（㎡）"
                    },
                    "max_subway_dist": {
                        "type": "integer",
                        "description": "到最近地铁站最大距离（米）。「近地铁/交通方便」→800；「地铁500米内」→500；「地铁1公里」→1000；「走路10分钟」→800"
                    },
                    "subway_line": {
                        "type": "string",
                        "description": "地铁线路，使用包含匹配（如「13号线」也会匹配「13号线/昌平线」换乘站）。「13号线沿线」→\"13号线\""
                    },
                    "utilities_type": {
                        "type": "string",
                        "enum": ["民水民电", "商水商电"],
                        "description": "水电类型"
                    },
                    "property_type": {
                        "type": "string",
                        "enum": ["住宅", "公寓"],
                        "description": "物业类型"
                    },
                    "listing_platform": {
                        "type": "string",
                        "enum": ["链家", "安居客", "58同城"],
                        "description": "指定挂牌平台。用户说「在链家上找」→\"链家\""
                    },
                    "available_before": {
                        "type": "string",
                        "description": "可入住日期上限，YYYY-MM-DD。「3月份入住」→\"2026-03-01\"；「3月10号前入住」→\"2026-03-10\""
                    },
                    "max_commute_minutes": {
                        "type": "integer",
                        "description": "到西二旗通勤上限（分钟）。「通勤30分钟内」→30"
                    },
                    "noise_preference": {
                        "type": "string",
                        "enum": ["安静"],
                        "description": "噪音偏好。「安静/不要吵/隔音好/睡眠浅/需要静养/睡眠不好/要安静」→必须设\"安静\""
                    },
                    "sort_by": {
                        "type": "string",
                        "enum": ["price", "area", "subway"],
                        "description": "排序字段。「按价格排」→price，「按面积排」→area，「按地铁距离排」→subway"
                    },
                    "sort_order": {
                        "type": "string",
                        "enum": ["asc", "desc"],
                        "description": "排序方向。「从低到高/从近到远/从便宜到贵」→asc，「从高到低/从大到小」→desc"
                    },
                    "no_agent_fee": {
                        "type": "boolean",
                        "description": "true=用户要求免中介费/不想交中介费/房东直租。false 不传"
                    },
                    "payment_method": {
                        "type": "string",
                        "enum": ["月付", "季付", "半年付", "年付"],
                        "description": "付款周期偏好。「月付/按月付/能不能月付/希望月付」→月付；「季付」→季付。用户问付款方式、月付时用本字段，不要用 lease_flexibility（租期长短）。"
                    },
                    "deposit_type": {
                        "type": "string",
                        "enum": ["押一", "押二", "押三"],
                        "description": "押金偏好。「押一付一」→押一，「可以押二」→押二"
                    },
                    "pet_policy": {
                        "type": "string",
                        "enum": ["可养猫", "可养狗", "可养宠物", "不可养宠物", "仅限小型犬", "可养宠物需宠物押金"],
                        "description": "宠物政策（硬约束）。「要能养猫」→可养猫，「能养狗」→可养狗"
                    },
                    "viewing_method": {
                        "type": "string",
                        "enum": ["仅线下看房", "仅线上VR看房", "仅线上AR看房", "仅线上图片看房", "线下+线上"],
                        "description": "看房方式（硬约束）"
                    },
                    "viewing_time": {
                        "type": "string",
                        "enum": ["全天可看房", "仅周末看房", "仅工作日看房", "工作日9-18点", "工作日14-18点", "工作日9-12点", "周末9-18点", "周末14-18点", "周末9-12点"],
                        "description": "看房时间（硬约束）"
                    },
                    "lease_flexibility": {
                        "type": "string",
                        "enum": ["可月租", "可租2个月", "可租3个月", "可租4个月", "可租5个月", "可半年租", "可年租", "仅接受年租"],
                        "description": "租期长短灵活性（硬约束）。「可短租/可月租/最多租3个月」→可月租/可租3个月等。与付款周期 payment_method（月付/季付）区分：用户说「月付」时用 payment_method，不要用本字段"
                    },
                    "required_utilities": {
                        "type": "array",
                        "items": {"type": "string", "enum": ["包水电费", "免水电费", "免宽带费", "包宽带", "包物业费", "免物业费", "包车位", "免车位费", "包取暖费", "免取暖费"]},
                        "description": "必须包含的费用项（硬约束，房源 tags 须全部匹配）。「网费/宽带包含在房租里」→[\"包宽带\"]；「物业费包在房租里」→[\"包物业费\"]；「车位费包含/免费车位」→[\"免车位费\"]。注意：「包」表示含在租金内，「免」表示不另收费；用户说包含在房租里时用「包宽带」「包物业费」，不要用免宽带费/免物业费"
                    },
                    "termination_sublet": {
                        "type": "string",
                        "enum": ["提前退租可协商", "提前退租扣押金", "经同意可转租", "不可转租"],
                        "description": "退租/转租政策（硬约束）"
                    },
                    "parking_type": {
                        "type": "string",
                        "enum": ["车库车位", "露天车位", "无车位"],
                        "description": "车位有无及类型（硬约束）。仅表示要车库/露天/无车位。"
                    },
                    "security_requirement": {
                        "type": "string",
                        "enum": ["24小时保安", "门禁刷卡", "门禁形同虚设", "无门禁"],
                        "description": "安保/门禁要求（硬约束）"
                    },
                    "property_management": {
                        "type": "string",
                        "enum": ["物业管理到位", "物业管理差"],
                        "description": "物业管理要求（硬约束）"
                    },
                    "environment_preference": {
                        "type": "string",
                        "enum": ["绿化好环境佳", "绿化少环境一般"],
                        "description": "小区环境偏好（硬约束）"
                    },
                    "required_nearby": {
                        "type": "array",
                        "items": {"type": "string", "enum": ["近公园", "近学校", "近菜市场", "近银行", "近医院", "近餐饮", "近健身房", "近警察局", "近商超", "近加油站"]},
                        "description": "必须有的周边配套（硬约束，房源 tags 须全部匹配）"
                    },
                    "house_feature": {
                        "type": "string",
                        "enum": ["采光好", "南北通透", "高性价比"],
                        "description": "房屋特点（硬约束）"
                    },
                    "landlord_contract": {
                        "type": "string",
                        "enum": ["合同规范条款清晰", "合同不规范", "房东好沟通", "房东不配合", "房东难联系"],
                        "description": "合同/房东相关要求（硬约束）"
                    },
                    "decoration_is_soft": {"type": "boolean", "description": "true=本轮回该维度为软约束（匹配加分，不匹配不排除）。仅当用户说「最好、如果能、尽量、更倾向于、优及先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时设为 true，用户语气肯定时，如提及「要、希望、想、必须、得、需要、只能、只要、一定、不得不、务必、不能（否定底线）」时设为false"},
                    "elevator_is_soft": {"type": "boolean", "description": "true=本轮回该维度为软约束（匹配加分，不匹配不排除）。仅当用户说「最好、如果能、尽量、更倾向于、优及先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时设为 true，用户语气肯定时，如提及「要、希望、想、必须、得、需要、只能、只要、一定、不得不、务必、不能（否定底线）」时设为false，对应 elevator"},
                    "orientation_is_soft": {"type": "boolean", "description": "true=本轮回该维度为软约束（匹配加分，不匹配不排除）。仅当用户说「最好、如果能、尽量、更倾向于、优及先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时设为 true，用户语气肯定时，如提及「要、希望、想、必须、得、需要、只能、只要、一定、不得不、务必、不能（否定底线）」时设为false，对应 orientation"},
                    "floor_pref_is_soft": {"type": "boolean", "description": "true=本轮回该维度为软约束（匹配加分，不匹配不排除）。仅当用户说「最好、如果能、尽量、更倾向于、优及先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时设为 true，用户语气肯定时，如提及「要、希望、想、必须、得、需要、只能、只要、一定、不得不、务必、不能（否定底线）」时设为false，对应 floor_pref"},
                    "max_subway_dist_is_soft": {"type": "boolean", "description": "true=本轮回该维度为软约束（匹配加分，不匹配不排除）。仅当用户说「最好、如果能、尽量、更倾向于、优及先、有…更好、…就更好了、…的话更好、可以的话、理想情况、尽量能、倾向于」时设为 true，用户语气肯定时，如提及「要、希望、想、必须、得、需要、只能、只要、一定、不得不、务必、不能（否定底线）」时设为false，对应 max_subway_dist"},
                    "rental_type_is_soft": {"type": "boolean", "description": "同上，对应 rental_type"},
                    "pet_policy_is_soft": {"type": "boolean", "description": "同上，对应 pet_policy"},
                    "viewing_method_is_soft": {"type": "boolean", "description": "同上，对应 viewing_method"},
                    "viewing_time_is_soft": {"type": "boolean", "description": "同上，对应 viewing_time"},
                    "lease_flexibility_is_soft": {"type": "boolean", "description": "同上，对应 lease_flexibility"},
                    "termination_sublet_is_soft": {"type": "boolean", "description": "同上，对应 termination_sublet"},
                    "parking_type_is_soft": {"type": "boolean", "description": "同上，对应 parking_type"},
                    "security_requirement_is_soft": {"type": "boolean", "description": "同上，对应 security_requirement"},
                    "property_management_is_soft": {"type": "boolean", "description": "同上，对应 property_management"},
                    "environment_preference_is_soft": {"type": "boolean", "description": "同上，对应 environment_preference"},
                    "house_feature_is_soft": {"type": "boolean", "description": "同上，对应 house_feature"},
                    "landlord_contract_is_soft": {"type": "boolean", "description": "同上，对应 landlord_contract"},
                    "required_utilities_is_soft": {"type": "boolean", "description": "同上，对应 required_utilities"},
                    "required_nearby_is_soft": {"type": "boolean", "description": "同上，对应 required_nearby"},
                    "payment_method_is_soft": {"type": "boolean", "description": "同上，对应 payment_method"},
                    "deposit_type_is_soft": {"type": "boolean", "description": "同上，对应 deposit_type"},
                    "no_agent_fee_is_soft": {"type": "boolean", "description": "同上，对应 no_agent_fee"}
                },
                "required": []
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "search_by_preferences",
            "description": "按当前已合并的偏好搜索房源，返回匹配的 top 5 精简列表。必须在 update_preferences 之后调用。当用户说「帮我找找」「找一下」等明确找房意图时，若本轮有新增偏好须先 update_preferences 再调用本工具；若偏好已在之前轮次设置且本轮仅表达找房意图，可直接调用本工具。",
            "parameters": {
                "type": "object",
                "properties": {},
                "required": []
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "get_house_detail",
            "description": "获取单套房源完整详情：地址、户型、面积、租金、装修、朝向、楼层、设施、噪音评级、标签等。",
            "parameters": {
                "type": "object",
                "properties": {
                    "house_id": {"type": "string", "description": "房源 ID，格式如 HF_1、HF_25"}
                },
                "required": ["house_id"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "get_house_listings",
            "description": "获取指定房源在链家/安居客/58同城三个平台的全部挂牌记录，用于比较同一房源的跨平台价格差异。",
            "parameters": {
                "type": "object",
                "properties": {
                    "house_id": {"type": "string", "description": "房源 ID，如 HF_1"}
                },
                "required": ["house_id"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "execute_action",
            "description": "对指定房源执行租房、退租或下架操作，调用 API 完成状态变更（不能只回复文字，必须调用此工具）。",
            "parameters": {
                "type": "object",
                "properties": {
                    "action": {
                        "type": "string",
                        "enum": ["rent", "terminate", "offline"],
                        "description": "rent=租房，terminate=退租，offline=下架"
                    },
                    "house_id": {"type": "string", "description": "房源 ID，格式如 HF_1"},
                    "listing_platform": {
                        "type": "string",
                        "enum": ["链家", "安居客", "58同城"],
                        "description": "挂牌平台，必填"
                    }
                },
                "required": ["action", "house_id", "listing_platform"]
            }
        }
    }
]
