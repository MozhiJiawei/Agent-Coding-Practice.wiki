#!/usr/bin/env python3
"""
卓越运营规范 PPT 生成脚本

使用 python-pptx 生成符合卓越运营排版规范的 PPT。

Usage:
    python generate.py <content.json> <output.pptx>

content.json 格式示例:
{
  "title": "演示标题",
  "subtitle": "公有云卓越运营部",
  "date": "2025.04",
  "slides": [
    {
      "type": "cover",
      "title": "PPT标题",
      "subtitle": "部门名称",
      "date": "2025.04"
    },
    {
      "type": "toc",
      "items": ["第一章 概述", "第二章 方案", "第三章 计划"]
    },
    {
      "type": "section",
      "number": "01",
      "title": "章节标题"
    },
    {
      "type": "content",
      "title": "页面标题",
      "body": [
        {"subtitle": "要点一", "text": "具体内容描述"},
        {"subtitle": "要点二", "text": "具体内容描述"}
      ]
    },
    {
      "type": "two_column",
      "title": "双栏对比",
      "left": {"title": "左栏", "items": ["内容1", "内容2"]},
      "right": {"title": "右栏", "items": ["内容1", "内容2"]}
    },
    {
      "type": "three_column",
      "title": "三栏展示",
      "columns": [
        {"title": "栏1", "items": ["内容"]},
        {"title": "栏2", "items": ["内容"]},
        {"title": "栏3", "items": ["内容"]}
      ]
    }
  ]
}
"""

import argparse
import json
import sys
from pathlib import Path

from pptx import Presentation
from pptx.util import Inches, Pt, Cm, Emu
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN, MSO_ANCHOR


# ── 卓越运营规范常量 ──────────────────────────────────────────────

# 字体
CN_FONT = "微软雅黑"
EN_FONT = "Arial"

# 颜色
RED_PRIMARY = RGBColor(0xC0, 0x00, 0x00)
BLACK = RGBColor(0x00, 0x00, 0x00)
WHITE = RGBColor(0xFF, 0xFF, 0xFF)
GRAY_DARK = RGBColor(0x59, 0x59, 0x59)
GRAY_MED = RGBColor(0x8C, 0x8C, 0x8C)
GRAY_LIGHT = RGBColor(0xBF, 0xBF, 0xBF)
GRAY_BG = RGBColor(0xF2, 0xF2, 0xF2)
RED_LIGHT_BG = RGBColor(0xFF, 0xF1, 0xEF)

# 字号
TITLE_SIZE = Pt(14)         # 页面主标题
LEVEL1_SIZE = Pt(11)        # 一级标题（卡片标题）
LEVEL2_SIZE = Pt(10)        # 二级标题（卡片内标题）
BODY1_SIZE = Pt(10)         # 正文一级
BODY2_SIZE = Pt(9)          # 正文二级
LABEL_SIZE = Pt(8)          # 标签/注释
MIN_SIZE = Pt(6)            # 最小字号

# 段落
LINE_SPACING = 1.3          # 默认行距倍数
SPACE_AFTER = Pt(12)        # 段后间距
SPACE_BEFORE = Pt(0)        # 段前间距

# 幻灯片尺寸 (16:9)
SLIDE_WIDTH = Cm(33.867)
SLIDE_HEIGHT = Cm(19.05)

# 内容区域
CONTENT_LEFT = Cm(1.5)
CONTENT_TOP = Cm(3.0)
CONTENT_WIDTH = Cm(30.867)
CONTENT_HEIGHT = Cm(14.0)
TITLE_TOP = Cm(1.0)
TITLE_HEIGHT = Cm(1.5)


# ── 工具函数 ──────────────────────────────────────────────────────

def set_font(run, size=BODY1_SIZE, bold=False, color=BLACK, font_name=CN_FONT):
    """设置运行文本的字体属性"""
    run.font.name = font_name
    run.font.east_asian = CN_FONT
    run.font.size = size
    run.font.bold = bold
    run.font.color.rgb = color


def add_paragraph(text_frame, text, size=BODY1_SIZE, bold=False, color=BLACK,
                  alignment=PP_ALIGN.LEFT, space_after=SPACE_AFTER):
    """添加一个段落"""
    p = text_frame.add_paragraph()
    p.alignment = alignment
    p.space_after = space_after
    p.space_before = SPACE_BEFORE
    p.line_spacing = LINE_SPACING
    run = p.add_run()
    run.text = text
    set_font(run, size=size, bold=bold, color=color)
    return p


def create_red_card(slide, left, top, width, height, title_text):
    """创建红色标题卡片"""
    shape = slide.shapes.add_shape(1, left, top, width, Cm(1.2))  # 1 = 矩形
    shape.fill.solid()
    shape.fill.fore_color.rgb = RED_PRIMARY
    shape.line.fill.background()

    tf = shape.text_frame
    tf.word_wrap = True
    tf.margin_left = Cm(0.4)
    tf.margin_right = Cm(0.4)
    p = tf.paragraphs[0]
    p.alignment = PP_ALIGN.LEFT
    run = p.add_run()
    run.text = title_text
    set_font(run, size=LEVEL1_SIZE, bold=True, color=WHITE)

    return shape


def create_gray_card(slide, left, top, width, height):
    """创建灰色内容卡片"""
    shape = slide.shapes.add_shape(1, left, top, width, height)
    shape.fill.solid()
    shape.fill.fore_color.rgb = GRAY_BG
    shape.line.color.rgb = GRAY_LIGHT
    shape.line.width = Pt(0.5)

    tf = shape.text_frame
    tf.word_wrap = True
    tf.margin_left = Cm(0.4)
    tf.margin_right = Cm(0.4)
    tf.margin_top = Cm(0.3)
    return shape


def add_page_title(slide, title_text):
    """添加页面标题"""
    shape = slide.shapes.add_textbox(CONTENT_LEFT, TITLE_TOP, CONTENT_WIDTH, TITLE_HEIGHT)
    tf = shape.text_frame
    tf.word_wrap = True
    p = tf.paragraphs[0]
    p.alignment = PP_ALIGN.LEFT
    run = p.add_run()
    run.text = title_text
    set_font(run, size=TITLE_SIZE, bold=True, color=BLACK)
    return shape


# ── 页面生成器 ────────────────────────────────────────────────────

def make_cover(prs, data):
    """生成封面页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])  # 空白版式

    # 红色条
    bar = slide.shapes.add_shape(1, Cm(0), Cm(7), SLIDE_WIDTH, Cm(5))
    bar.fill.solid()
    bar.fill.fore_color.rgb = RED_PRIMARY
    bar.line.fill.background()

    # 标题
    title_box = slide.shapes.add_textbox(Cm(3), Cm(7.5), Cm(28), Cm(2.5))
    tf = title_box.text_frame
    tf.word_wrap = True
    p = tf.paragraphs[0]
    p.alignment = PP_ALIGN.LEFT
    run = p.add_run()
    run.text = data.get("title", "PPT标题")
    set_font(run, size=Pt(44), bold=True, color=WHITE)

    # 副标题
    subtitle_box = slide.shapes.add_textbox(Cm(3), Cm(10.5), Cm(28), Cm(1.5))
    tf = subtitle_box.text_frame
    p = tf.paragraphs[0]
    run = p.add_run()
    run.text = data.get("subtitle", "")
    set_font(run, size=Pt(20), bold=False, color=WHITE)

    # 日期
    date_box = slide.shapes.add_textbox(Cm(3), Cm(12.5), Cm(10), Cm(1))
    tf = date_box.text_frame
    p = tf.paragraphs[0]
    run = p.add_run()
    run.text = data.get("date", "")
    set_font(run, size=Pt(10), bold=False, color=RGBColor(0xFF, 0xB0, 0xB0))


def make_toc(prs, data):
    """生成目录页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])
    add_page_title(slide, "目录")

    items = data.get("items", [])
    for i, item in enumerate(items):
        y = CONTENT_TOP + Cm(i * 2.5)

        # 编号圆
        num_shape = slide.shapes.add_shape(
            9, CONTENT_LEFT, y, Cm(1.5), Cm(1.5))  # 9 = 椭圆
        num_shape.fill.solid()
        num_shape.fill.fore_color.rgb = RED_PRIMARY
        num_shape.line.fill.background()
        tf = num_shape.text_frame
        tf.vertical_anchor = MSO_ANCHOR.MIDDLE
        p = tf.paragraphs[0]
        p.alignment = PP_ALIGN.CENTER
        run = p.add_run()
        run.text = f"{i + 1:02d}"
        set_font(run, size=Pt(14), bold=True, color=WHITE, font_name=EN_FONT)

        # 文字
        text_box = slide.shapes.add_textbox(Cm(4), y + Cm(0.2), Cm(25), Cm(1.2))
        tf = text_box.text_frame
        p = tf.paragraphs[0]
        run = p.add_run()
        run.text = item
        set_font(run, size=LEVEL1_SIZE, bold=True, color=BLACK)


def make_section(prs, data):
    """生成章节分隔页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])

    # 背景条
    bar = slide.shapes.add_shape(1, Cm(0), Cm(6), SLIDE_WIDTH, Cm(7))
    bar.fill.solid()
    bar.fill.fore_color.rgb = GRAY_BG
    bar.line.fill.background()

    # 编号
    num_box = slide.shapes.add_textbox(Cm(3), Cm(6.5), Cm(8), Cm(3))
    tf = num_box.text_frame
    p = tf.paragraphs[0]
    run = p.add_run()
    run.text = data.get("number", "01")
    set_font(run, size=Pt(36), bold=True, color=RED_PRIMARY, font_name=EN_FONT)

    # 标题
    title_box = slide.shapes.add_textbox(Cm(3), Cm(9.5), Cm(28), Cm(2))
    tf = title_box.text_frame
    p = tf.paragraphs[0]
    run = p.add_run()
    run.text = data.get("title", "章节标题")
    set_font(run, size=Pt(28), bold=True, color=BLACK)


def make_content(prs, data):
    """生成内容页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])
    add_page_title(slide, data.get("title", "页面标题"))

    body = data.get("body", [])
    y_offset = CONTENT_TOP

    for item in body:
        subtitle = item.get("subtitle", "")
        text = item.get("text", "")

        if subtitle:
            # 红色标题卡片
            create_red_card(slide, CONTENT_LEFT, y_offset, CONTENT_WIDTH, Cm(1.2), subtitle)
            y_offset += Cm(1.4)

        if text:
            # 内容区域
            card = create_gray_card(slide, CONTENT_LEFT, y_offset, CONTENT_WIDTH, Cm(2.5))
            add_paragraph(card.text_frame, text, size=BODY2_SIZE)
            y_offset += Cm(2.8)


def make_two_column(prs, data):
    """生成双栏页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])
    add_page_title(slide, data.get("title", "双栏展示"))

    col_width = Cm(14.5)
    gap = Cm(1.0)

    for col_idx, side in enumerate(["left", "right"]):
        col_data = data.get(side, {})
        left = CONTENT_LEFT + (col_width + gap) * col_idx

        # 标题卡片
        create_red_card(slide, left, CONTENT_TOP, col_width, Cm(1.2),
                        col_data.get("title", f"标题{col_idx + 1}"))

        # 内容
        card = create_gray_card(slide, left, CONTENT_TOP + Cm(1.4), col_width, Cm(11))
        tf = card.text_frame
        for item_text in col_data.get("items", []):
            add_paragraph(tf, f"  {item_text}", size=BODY2_SIZE)


def make_three_column(prs, data):
    """生成三栏页"""
    slide = prs.slides.add_slide(prs.slide_layouts[6])
    add_page_title(slide, data.get("title", "三栏展示"))

    col_width = Cm(9.5)
    gap = Cm(0.7)
    columns = data.get("columns", [])

    for col_idx, col_data in enumerate(columns[:3]):
        left = CONTENT_LEFT + (col_width + gap) * col_idx

        create_red_card(slide, left, CONTENT_TOP, col_width, Cm(1.2),
                        col_data.get("title", f"标题{col_idx + 1}"))

        card = create_gray_card(slide, left, CONTENT_TOP + Cm(1.4), col_width, Cm(11))
        tf = card.text_frame
        for item_text in col_data.get("items", []):
            add_paragraph(tf, f"  {item_text}", size=BODY2_SIZE)


# ── 调度器 ────────────────────────────────────────────────────────

SLIDE_MAKERS = {
    "cover": make_cover,
    "toc": make_toc,
    "section": make_section,
    "content": make_content,
    "two_column": make_two_column,
    "three_column": make_three_column,
}


def generate_pptx(content: dict, output_path: str):
    """根据 JSON 内容定义生成合规 PPT"""
    prs = Presentation()
    prs.slide_width = SLIDE_WIDTH
    prs.slide_height = SLIDE_HEIGHT

    slides_data = content.get("slides", [])
    if not slides_data:
        print("警告: 没有定义幻灯片内容", file=sys.stderr)
        return

    for slide_data in slides_data:
        slide_type = slide_data.get("type", "content")
        maker = SLIDE_MAKERS.get(slide_type)
        if maker:
            maker(prs, slide_data)
        else:
            print(f"警告: 未知页面类型 '{slide_type}'，已跳过", file=sys.stderr)

    prs.save(output_path)
    print(f"PPT 已生成: {output_path} ({len(slides_data)} 页)")


# ── CLI 入口 ──────────────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(description="卓越运营规范 PPT 生成器")
    parser.add_argument("input", help="JSON 内容定义文件")
    parser.add_argument("output", help="输出 PPTX 文件路径")
    args = parser.parse_args()

    if not Path(args.input).exists():
        print(f"错误: 文件不存在 - {args.input}", file=sys.stderr)
        sys.exit(1)

    with open(args.input, "r", encoding="utf-8") as f:
        content = json.load(f)

    generate_pptx(content, args.output)


if __name__ == "__main__":
    main()
