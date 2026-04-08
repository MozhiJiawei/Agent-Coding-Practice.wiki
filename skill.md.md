---
name: hw-ppt-review
description: "华为卓越运营PPT评审与生成。用于：(1) 评审PPT是否符合卓越运营排版规范（字体、字号、颜色、动画、布局等），(2) 生成符合卓越运营规范的PPT（封面页、目录页、内容页、分栏页等）。当用户要求检查PPT排版、审查PPT规范性、制作符合华为风格的PPT时使用此技能。"
---

# 华为卓越运营 PPT 评审与生成

评审已有PPT是否符合卓越运营排版规范，或生成符合规范的PPT。

## 三个核心工作流

1. **评审模式** — 检查PPT合规性，输出评审报告
2. **生成模式（主力）** — 通过 html2pptx 工作流生成高质量PPT
3. **生成模式（备用）** — 通过 JSON + generate.py 快速生成简单PPT

## Python / Node 环境说明

| 运行时 | 路径 | 适用场景 |
|--------|------|----------|
| **Python 3.14** | `python`（系统默认） | `review.py`、`generate.py`（备用） |
| **Python 3.9** | `"C:\Users\w00611915\AppData\Local\Programs\Python\Python39\python.exe"` | `export_slides.py`（需要 pywin32） |
| **Node.js** | `node`（系统默认） | html2pptx 生成工作流（主力） |

> **Node 全局模块路径**：运行 html2pptx 构建脚本时，必须设置环境变量：
> `NODE_PATH="C:/Users/w00611915/AppData/Roaming/npm/node_modules"`
> 已全局安装：pptxgenjs、playwright、sharp

> **为什么 export_slides.py 必须用 Python 3.9？**
> `export_slides.py` 通过 `win32com.client` 调用 Windows 上的 Microsoft PowerPoint COM 接口来将幻灯片导出为 PNG 图片。`pywin32` 目前没有为 Python 3.13+ 发布预编译的安装包，本机 Python 3.9 已预装 `pywin32`。

---

## 工作流一：评审PPT

### 步骤

1. 读取 `references/PPT材料排版与样式参考.md` 了解完整规范
2. 运行评审脚本（使用默认 Python）：
   ```bash
   python scripts/review.py <input.pptx> --summary -o report.json
   ```
3. 分析报告中的违规项，给出修改建议
4. （可选，默认不执行）导出幻灯片为图片以便可视化检查（**必须使用 Python 3.9**）：
   > **⚠️ 警告：图片导出会通过 COM 接口调用 PowerPoint，会强制关闭所有已打开的 PPT 窗口。执行前必须提醒用户先保存所有未保存的 PPT 文件。**
   >
   > 仅在用户明确要求视觉审核时才执行此步骤。
   ```bash
   "C:\Users\w00611915\AppData\Local\Programs\Python\Python39\python.exe" scripts/export_slides.py <input.pptx> -o slides_output
   ```

### 检查项

| 检查项 | 规范 | 严重级别 |
|--------|------|----------|
| 中文字体 | 微软雅黑 | Error |
| 英文字体 | Arial（大数字允许 Impact） | Warning |
| 最小字号 | ≥ 6pt | Error |
| 每页字号种类 | ≤ 3种 | Warning |
| 动画效果 | 禁止 | Error |
| 切换效果 | 不建议 | Warning |
| 文字颜色 | 黑/红(#C00000)/白/灰 | Info |
| 线条宽度 | 标准 0.5pt | Info |

### 评审报告格式

```json
{
  "file": "input.pptx",
  "slide_count": 70,
  "summary": {
    "compliance_score": 85.0,
    "errors": 3,
    "warnings": 10,
    "info": 20,
    "by_type": {"font_cn": 2, "animation": 1}
  },
  "issues": [
    {"slide": 1, "type": "font_cn", "severity": "error", "message": "..."}
  ]
}
```

---

## 工作流二：生成PPT（主力方式 — html2pptx）

**这是推荐的PPT生成方式**。通过为每页编写HTML文件，再用html2pptx转换为PPTX，视觉效果远优于纯代码生成。

### 整体流程

1. **读取规范**：读取 `references/PPT材料排版与样式参考.md` 了解华为排版规范
2. **读取 pptx skill 的 html2pptx.md**：`C:\Users\w00611915\.claude\plugins\cache\anthropic-agent-skills\example-skills\69c0b1a06741\skills\pptx\html2pptx.md`，了解HTML编写规则和API
3. **规划内容结构**：分析用户素材，按照华为PPT逻辑（方案型/问题分析型/规划型等）组织页面，追求**高信息密度**，减少页数，合并相关内容
4. **创建工作目录**：在用户指定位置或 `workspace/slides_xxx/` 下创建目录
5. **编写HTML幻灯片**：每页一个HTML文件，严格遵循华为排版规范
6. **编写构建脚本**：build.js，引用html2pptx库生成PPTX
7. **运行构建**：生成PPTX文件
8. **（可选，默认跳过）导出图片验证**：仅在用户明确要求时，用export_slides.py导出PNG逐页检查。执行前必须提醒用户保存所有未保存的PPT

### HTML 幻灯片编写规范

#### 基础模板（每个HTML文件必须遵循）

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
* { box-sizing: border-box; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  font-family: Arial, sans-serif;
  display: flex; flex-direction: column;
  background: #ffffff;
}
</style>
</head>
<body>
<!-- 页面内容 -->
</body>
</html>
```

#### 关键约束

- **尺寸**：body 固定 `720pt x 405pt`（16:9），内容不能溢出
- **box-sizing**：必须加 `* { box-sizing: border-box; }` 防止padding导致溢出
- **文字标签**：所有文字必须放在 `<p>`, `<h1>`-`<h6>`, `<ul>`, `<ol>` 内，`<div>` 内的裸文字不会出现在PPT中
- **不能用CSS渐变**：`linear-gradient` 等不支持，需先用sharp转为PNG图片
- **背景和边框**：只能用在 `<div>` 上，不能用在 `<p>` 等文字标签上
- **字体**：只用 `Arial`（web-safe），微软雅黑在PPT里会自动映射

#### 华为风格CSS组件模板

```css
/* 页面标题区 - 14pt加粗，红色下划线 */
.page-title {
  padding: 12pt 36pt 7pt 36pt;
  border-bottom: 1.5pt solid #C00000;
}
/* 页面标题字体：14pt加粗黑色 */
/* 可在标题上方加 PART 0X 标签：9pt红色加粗 */

/* 内容主区域 */
.main {
  flex: 1; padding: 8pt 36pt 8pt 36pt;
  display: flex; flex-direction: column;
}

/* 红色标题卡片 - 一级小标题 */
.red-card {
  background: #C00000; padding: 5pt 10pt; margin: 0 0 3pt 0;
}
/* 内部文字：白色, 11pt加粗 */

/* 灰色内容卡片 */
.gray-card {
  background: #F2F2F2; border: 0.5pt solid #BFBFBF;
  padding: 6pt 10pt;
}

/* 浅红色强调卡片 */
.light-red-card {
  background: #FFF1EF; border: 0.5pt solid #C00000;
  padding: 6pt 10pt;
}
```

#### 常见页面类型示例

**封面页**：
- 上部留白 + 红色大横条（`width: 720pt; background: #C00000`）+ 底部日期
- 标题36pt白色加粗，副标题15-16pt白色，部门信息11pt灰白色

**目录页**：
- 页标题 "目录 CONTENTS" 18pt加粗 + 红色下划线
- 红色圆形编号（`border-radius: 50%; background: #C00000`）+ 章节标题14pt加粗
- 每项下方可加9pt灰色副说明

**内容页（高密度）**：
- 页面标题14pt加粗 + 红色下划线分隔
- 红色卡片小标题（11pt白色加粗）+ 灰色内容卡片（9-10pt正文）
- 多块内容紧凑排列，段间距控制在3-6pt
- 可混合使用偏分栏（左280pt右flex:1）、双栏（各flex:1）、三栏、四栏

**分栏页**：
- 用 `display: flex` 实现多栏
- 栏间距 6-8pt（`margin: 0 6pt 0 0`）
- 每栏内部：红色标题卡片 + 灰色内容卡片

#### 信息密度原则

- **合并相关内容到同一页**，减少页数，一页能放完的不要拆成两页
- **善用混合布局**：上半部分偏分栏 + 下半部分四栏，同一页展示多维信息
- **正文用9-10pt**，内容多时用9pt甚至8pt（标签/注释级别），但不低于6pt
- **段间距压缩**：margin用2-4pt而不是默认的12pt，为内容腾空间
- **红色标题卡片高度压缩**：padding用5pt而不是8pt，高度仅够一行标题

### 构建脚本模板（build.js）

```javascript
const pptxgen = require('pptxgenjs');
const path = require('path');
const html2pptx = require(path.resolve(
  'C:/Users/w00611915/.claude/plugins/cache/anthropic-agent-skills/example-skills/69c0b1a06741/skills/pptx/scripts/html2pptx.js'
));

async function main() {
  const pptx = new pptxgen();
  pptx.layout = 'LAYOUT_16x9';
  pptx.author = '作者';
  pptx.title = 'PPT标题';

  const slideDir = '工作目录路径';
  const slides = [
    'slide1_cover.html',
    'slide2_toc.html',
    // ... 其他页面
  ];

  for (const f of slides) {
    console.log(`Processing ${f}...`);
    await html2pptx(path.join(slideDir, f), pptx, { tmpDir: slideDir });
  }

  await pptx.writeFile({ fileName: '输出路径.pptx' });
  console.log('Done!');
}

main().catch(e => { console.error(e); process.exit(1); });
```

### 运行构建

```bash
cd <工作目录> && NODE_PATH="C:/Users/w00611915/AppData/Roaming/npm/node_modules" node build.js
```

### 视觉验证（默认跳过）

> **默认不执行图片导出+视觉审核。** 仅在用户明确要求时才执行。
>
> **⚠️ 执行前必须提醒用户：图片导出会通过 COM 接口调用 PowerPoint，将强制关闭所有已打开的 PPT 窗口。请先保存所有未保存的 PPT 文件。**

如用户要求视觉验证，使用以下命令导出图片（**必须使用 Python 3.9**）：

```bash
"C:\Users\w00611915\AppData\Local\Programs\Python\Python39\python.exe" scripts/export_slides.py <output.pptx> -o <output_slides_dir>
```

逐页检查：排版对齐、字号层级、颜色搭配、内容是否溢出、留白是否合理。

---

## 工作流三：生成PPT（备用方式 — JSON + generate.py）

> **注意**：此方式视觉效果较为简单，仅适用于快速原型或结构简单的PPT。优先使用工作流二（html2pptx）。

### 步骤

1. 读取 `references/PPT材料排版与样式参考.md` 了解规范
2. 根据用户需求构造 JSON 内容定义
3. 运行生成脚本（使用默认 Python）：
   ```bash
   python scripts/generate.py content.json output.pptx
   ```
4. 运行评审脚本检查合规性：
   ```bash
   python scripts/review.py output.pptx --summary
   ```
5. 导出图片验证（可选）

### JSON 内容定义格式

```json
{
  "slides": [
    { "type": "cover", "title": "标题", "subtitle": "副标题", "date": "2025.04" },
    { "type": "toc", "items": ["章节一", "章节二"] },
    { "type": "section", "number": "01", "title": "章节标题" },
    { "type": "content", "title": "页面标题", "body": [{"subtitle": "要点", "text": "内容"}] },
    { "type": "two_column", "title": "双栏", "left": {"title": "左", "items": ["内容"]}, "right": {"title": "右", "items": ["内容"]} },
    { "type": "three_column", "title": "三栏", "columns": [{"title": "栏1", "items": ["内容"]}] }
  ]
}
```

### 支持的页面类型

| 类型 | type 值 | 说明 |
|------|---------|------|
| 封面页 | `cover` | 红色横条 + 大标题 + 副标题 + 日期 |
| 目录页 | `toc` | 红色编号圆 + 章节列表 |
| 章节分隔页 | `section` | 编号 + 章节标题 |
| 内容页 | `content` | 标题 + 红色卡片小标题 + 灰色内容卡片 |
| 双栏页 | `two_column` | 左右两栏，各含红色标题卡片 + 灰色内容 |
| 三栏页 | `three_column` | 三栏并排，各含红色标题卡片 + 灰色内容 |

---

## 排版规范速查表

| 维度 | 规范值 |
|------|--------|
| 中文字体 | 微软雅黑 |
| 英文字体 | Arial |
| 大数字字体 | Impact |
| 主标题 | 14pt 加粗 |
| 一级标题 | 11pt 加粗 |
| 二级标题 | 10pt 加粗 |
| 正文 | 9-10pt |
| 最小字号 | 6pt |
| 行距 | 1.3倍 |
| 段后间距 | 12pt（常用3/6/12/18） |
| 对齐 | 两端对齐 |
| 主色 | #C00000（红色） |
| 正文色 | #000000（黑色） |
| 弱化色 | 灰色系（#595959, #8C8C8C, #BFBFBF） |
| 线条 | 0.5磅 |
| 卡片边距 | 0.4/0.6/0.8cm |
| 内容区高度 | 14cm |
| 每页字号种类 | ≤ 3 |
| 每页观点 | ≤ 3 |
| 动画 | **禁止** |

## 卡片样式

- **红色卡片**：填充 #C00000，白色文字标题，用于一级标题
- **浅红色卡片**：填充 #FFF1EF，红色文字标题，用于次级强调
- **灰色卡片**：填充 #F2F2F2，黑色文字，用于内容区域

## 布局模式

- **二分栏**：50%/50% 等分
- **偏分栏**：40%/60% 或 30%/70%
- **三分栏**：33%/33%/33%
- **四分栏**：25% x 4
- **四分栏竖排**：纵向四栏

## 参考资料

- `references/PPT材料排版与样式参考.md` — 完整排版规范文档（761行），包含字体、颜色、布局、卡片、页面类型等详尽说明，并内嵌幻灯片截图引用
- `references/卓越运营PPT材料排版与样式参考2025.04.pptx` — 原始PPT模板文件（70页），可作为排版样板参考
- `assets/slides_images/slide_01.png ~ slide_70.png` — 70张幻灯片截图，用于视觉参考对照

## 依赖

| 包 | 安装位置 | 用途 |
|----|----------|------|
| `python-pptx` | Python 3.14（默认） | PPT 读写（review.py、generate.py） |
| `lxml` | Python 3.14（默认） | XML 解析（python-pptx 自带） |
| `pywin32` | **Python 3.9 专用** | PowerPoint COM 自动化（export_slides.py）|
| `pptxgenjs` | Node.js 全局 | html2pptx 生成（主力方式） |
| `playwright` | Node.js 全局 | HTML渲染（html2pptx依赖） |
| `sharp` | Node.js 全局 | 图片/SVG处理（html2pptx依赖） |

> Python 3.9 路径：`C:\Users\w00611915\AppData\Local\Programs\Python\Python39\python.exe`
> Node 全局模块路径：`C:\Users\w00611915\AppData\Roaming\npm\node_modules`
