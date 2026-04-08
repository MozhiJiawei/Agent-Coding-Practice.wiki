#!/usr/bin/env python3
"""
卓越运营 PPT 合规性评审脚本

Usage:
    python review.py <input.pptx> [--output report.json] [--summary]

检查项：
  - 字体: 中文→微软雅黑, 英文→Arial
  - 字号层级: 14pt标题/11pt一级/10pt二级/9-10pt正文/最小6pt
  - 颜色: 主红 #C00000, 正文黑色
  - 动画: 禁止
  - 每页字号种类 ≤ 3
  - 线条粗细: 0.5磅标准
"""

import argparse
import json
import re
import sys
from collections import defaultdict
from pathlib import Path

from pptx import Presentation
from pptx.util import Pt, Emu
from lxml import etree


# ── 规范常量 ──────────────────────────────────────────────────────

EXPECTED_CN_FONT = "微软雅黑"
EXPECTED_EN_FONT = "Arial"
EXPECTED_CN_FONTS = {"微软雅黑", "Microsoft YaHei", "Microsoft YaHei UI"}
EXPECTED_EN_FONTS = {"Arial"}

# 允许的字号 (单位 pt)
ALLOWED_SIZES_PT = {6, 7, 8, 9, 10, 11, 12, 14, 16, 18, 20, 22, 24, 28, 36, 44}
MIN_FONT_SIZE_PT = 6
MAX_FONT_SIZES_PER_SLIDE = 3

# 允许的颜色 (RGB hex, 不含 #)
PRIMARY_RED = "C00000"
ALLOWED_TEXT_COLORS = {
    "000000",  # 黑色
    "C00000",  # 红色强调
    "FFFFFF",  # 白色(反白)
    "808080",  # 灰色
    "A6A6A6",  # 浅灰
    "595959",  # 深灰
    "404040",  # 偏深灰
    "333333",  # 深灰
    "666666",  # 中灰
    "999999",  # 浅灰
    "BFBFBF",  # 更浅灰
    "D9D9D9",  # 极浅灰
}

# 线条标准宽度 (EMU)
STANDARD_LINE_WIDTH_EMU = Pt(0.5)


# ── 工具函数 ──────────────────────────────────────────────────────

def has_chinese(text: str) -> bool:
    """判断文本是否包含中文字符"""
    return bool(re.search(r'[\u4e00-\u9fff\u3400-\u4dbf]', text))


def has_english(text: str) -> bool:
    """判断文本是否包含英文字母"""
    return bool(re.search(r'[a-zA-Z]', text))


def emu_to_pt(emu) -> float:
    """EMU 转换为磅"""
    if emu is None:
        return 0
    return round(emu / 12700, 1)


def rgb_to_hex(rgb) -> str:
    """pptx RGBColor 转换为 hex 字符串"""
    if rgb is None:
        return None
    return str(rgb).upper()


# ── 检查函数 ──────────────────────────────────────────────────────

def check_fonts(slide, slide_idx: int) -> list:
    """检查字体是否符合规范"""
    issues = []
    for shape in slide.shapes:
        if not shape.has_text_frame:
            continue
        for para in shape.text_frame.paragraphs:
            for run in para.runs:
                text = run.text.strip()
                if not text:
                    continue
                font_name = run.font.name
                if font_name is None:
                    continue  # 继承主题字体，跳过

                # 检查主题字体标记
                if font_name.startswith("+"):
                    continue  # 使用主题字体，可接受

                if has_chinese(text):
                    if font_name not in EXPECTED_CN_FONTS:
                        issues.append({
                            "slide": slide_idx,
                            "shape": shape.name,
                            "type": "font_cn",
                            "severity": "error",
                            "message": f"中文字体应为{EXPECTED_CN_FONT}，当前为「{font_name}」",
                            "text_preview": text[:30],
                        })
                if has_english(text) and not has_chinese(text):
                    if font_name not in EXPECTED_EN_FONTS and font_name not in EXPECTED_CN_FONTS:
                        # Impact 字体用于大数字展示是允许的
                        if font_name == "Impact":
                            continue
                        issues.append({
                            "slide": slide_idx,
                            "shape": shape.name,
                            "type": "font_en",
                            "severity": "warning",
                            "message": f"英文字体应为{EXPECTED_EN_FONT}，当前为「{font_name}」",
                            "text_preview": text[:30],
                        })
    return issues


def check_font_sizes(slide, slide_idx: int) -> list:
    """检查字号是否符合规范"""
    issues = []
    sizes_on_slide = set()

    for shape in slide.shapes:
        if not shape.has_text_frame:
            continue
        for para in shape.text_frame.paragraphs:
            for run in para.runs:
                text = run.text.strip()
                if not text:
                    continue
                size = run.font.size
                if size is None:
                    continue
                size_pt = emu_to_pt(size)
                sizes_on_slide.add(size_pt)

                if size_pt < MIN_FONT_SIZE_PT:
                    issues.append({
                        "slide": slide_idx,
                        "shape": shape.name,
                        "type": "font_size_too_small",
                        "severity": "error",
                        "message": f"字号{size_pt}pt 小于最小允许值{MIN_FONT_SIZE_PT}pt",
                        "text_preview": text[:30],
                    })

    # 检查每页字号种类数
    if len(sizes_on_slide) > MAX_FONT_SIZES_PER_SLIDE:
        issues.append({
            "slide": slide_idx,
            "shape": "",
            "type": "too_many_font_sizes",
            "severity": "warning",
            "message": f"本页使用了{len(sizes_on_slide)}种字号({sorted(sizes_on_slide)})，建议不超过{MAX_FONT_SIZES_PER_SLIDE}种",
        })

    return issues


def check_colors(slide, slide_idx: int) -> list:
    """检查颜色是否符合规范"""
    issues = []
    for shape in slide.shapes:
        if not shape.has_text_frame:
            continue
        for para in shape.text_frame.paragraphs:
            for run in para.runs:
                text = run.text.strip()
                if not text:
                    continue
                try:
                    if run.font.color and run.font.color.type is not None:
                        color_hex = rgb_to_hex(run.font.color.rgb)
                        if color_hex and color_hex not in ALLOWED_TEXT_COLORS:
                            issues.append({
                                "slide": slide_idx,
                                "shape": shape.name,
                                "type": "color_nonstandard",
                                "severity": "info",
                                "message": f"使用了非标准文字颜色 #{color_hex}",
                                "text_preview": text[:30],
                            })
                except (AttributeError, TypeError):
                    pass
    return issues


def check_animations(slide, slide_idx: int) -> list:
    """检查是否存在动画"""
    issues = []
    # 通过 XML 检查动画
    slide_xml = slide._element
    ns = {'p': 'http://schemas.openxmlformats.org/presentationml/2006/main',
          'a': 'http://schemas.openxmlformats.org/drawingml/2006/main'}

    # 检查 timing 节点（动画定义在此）
    timing = slide_xml.findall('.//p:timing', ns)
    if timing:
        for t in timing:
            # 检查是否有实际的动画序列
            seq = t.findall('.//p:seq', ns)
            anim = t.findall('.//p:anim', ns)
            anim_effect = t.findall('.//p:animEffect', ns)
            set_elem = t.findall('.//p:set', ns)
            if seq or anim or anim_effect or set_elem:
                issues.append({
                    "slide": slide_idx,
                    "shape": "",
                    "type": "animation",
                    "severity": "error",
                    "message": "检测到动画效果，卓越运营规范禁止使用动画",
                })
                break

    # 检查幻灯片切换效果
    transition = slide_xml.findall('.//p:transition', ns)
    if transition:
        issues.append({
            "slide": slide_idx,
            "shape": "",
            "type": "transition",
            "severity": "warning",
            "message": "检测到幻灯片切换效果，建议去除",
        })

    return issues


def check_line_widths(slide, slide_idx: int) -> list:
    """检查线条粗细"""
    issues = []
    ns = {'a': 'http://schemas.openxmlformats.org/drawingml/2006/main'}

    for shape in slide.shapes:
        shape_xml = shape._element
        lines = shape_xml.findall('.//a:ln', ns)
        for ln in lines:
            w = ln.get('w')
            if w is not None:
                w_int = int(w)
                w_pt = round(w_int / 12700, 2)
                # 允许 0.5pt 附近的值 (约 6350 EMU)
                if w_int > 0 and abs(w_pt - 0.5) > 0.2 and w_pt > 0:
                    issues.append({
                        "slide": slide_idx,
                        "shape": shape.name,
                        "type": "line_width",
                        "severity": "info",
                        "message": f"线条宽度为{w_pt}pt，标准为0.5pt",
                    })
    return issues


# ── 主评审逻辑 ────────────────────────────────────────────────────

def review_pptx(pptx_path: str) -> dict:
    """对 PPTX 文件进行全面合规性评审"""
    prs = Presentation(pptx_path)
    all_issues = []
    slide_count = len(prs.slides)

    for idx, slide in enumerate(prs.slides, 1):
        all_issues.extend(check_fonts(slide, idx))
        all_issues.extend(check_font_sizes(slide, idx))
        all_issues.extend(check_colors(slide, idx))
        all_issues.extend(check_animations(slide, idx))
        all_issues.extend(check_line_widths(slide, idx))

    # 统计
    error_count = sum(1 for i in all_issues if i["severity"] == "error")
    warning_count = sum(1 for i in all_issues if i["severity"] == "warning")
    info_count = sum(1 for i in all_issues if i["severity"] == "info")

    # 按类型分组
    by_type = defaultdict(int)
    for issue in all_issues:
        by_type[issue["type"]] += 1

    report = {
        "file": str(pptx_path),
        "slide_count": slide_count,
        "summary": {
            "total_issues": len(all_issues),
            "errors": error_count,
            "warnings": warning_count,
            "info": info_count,
            "by_type": dict(by_type),
            "compliance_score": max(0, round(100 - error_count * 5 - warning_count * 2 - info_count * 0.5, 1)),
        },
        "issues": all_issues,
    }
    return report


def print_summary(report: dict):
    """打印人类可读的评审摘要"""
    s = report["summary"]
    print("=" * 60)
    print(f"  卓越运营 PPT 合规性评审报告")
    print("=" * 60)
    print(f"  文件: {report['file']}")
    print(f"  页数: {report['slide_count']}")
    print(f"  合规评分: {s['compliance_score']}/100")
    print("-" * 60)
    print(f"  错误 (Error):   {s['errors']}")
    print(f"  警告 (Warning): {s['warnings']}")
    print(f"  提示 (Info):    {s['info']}")
    print("-" * 60)
    print("  按类型统计:")
    type_labels = {
        "font_cn": "中文字体不符",
        "font_en": "英文字体不符",
        "font_size_too_small": "字号过小",
        "too_many_font_sizes": "字号种类过多",
        "color_nonstandard": "非标准颜色",
        "animation": "存在动画",
        "transition": "存在切换效果",
        "line_width": "线条宽度不标准",
    }
    for t, count in sorted(s["by_type"].items()):
        label = type_labels.get(t, t)
        print(f"    {label}: {count}")
    print("=" * 60)

    # 输出前20个问题的详细信息
    if report["issues"]:
        print("\n  主要问题详情 (前20条):")
        print("-" * 60)
        for issue in report["issues"][:20]:
            sev = {"error": "ERR", "warning": "WARN", "info": "INFO"}[issue["severity"]]
            preview = issue.get("text_preview", "")
            print(f"  [{sev}] 第{issue['slide']}页 | {issue['message']}")
            if preview:
                print(f"         文本: \"{preview}\"")
        if len(report["issues"]) > 20:
            print(f"\n  ... 还有 {len(report['issues']) - 20} 条问题，详见 JSON 报告")
    print()


# ── CLI 入口 ──────────────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(description="卓越运营 PPT 合规性评审")
    parser.add_argument("input", help="输入 PPTX 文件路径")
    parser.add_argument("--output", "-o", help="输出 JSON 报告路径")
    parser.add_argument("--summary", "-s", action="store_true", default=True,
                        help="打印摘要 (默认开启)")
    args = parser.parse_args()

    if not Path(args.input).exists():
        print(f"错误: 文件不存在 - {args.input}", file=sys.stderr)
        sys.exit(1)

    report = review_pptx(args.input)

    if args.summary:
        print_summary(report)

    if args.output:
        with open(args.output, "w", encoding="utf-8") as f:
            json.dump(report, f, ensure_ascii=False, indent=2)
        print(f"JSON 报告已保存到: {args.output}")
    elif not args.summary:
        print(json.dumps(report, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
