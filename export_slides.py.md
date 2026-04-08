#!/usr/bin/env python3
"""
PPT 幻灯片导出为 PNG 图片

!!! 重要：本脚本必须使用 Python 3.9 运行 !!!

原因：本脚本依赖 pywin32 (win32com.client) 来调用 Windows PowerPoint COM 接口。
pywin32 目前没有为 Python 3.13+ 发布预编译安装包，因此系统默认的 Python 3.14
无法安装和使用 pywin32。本机 Python 3.9 已预装 pywin32，必须指定该路径运行。

Python 3.9 路径：
    C:\\Users\\w00611915\\AppData\\Local\\Programs\\Python\\Python39\\python.exe

Usage:
    "C:\\Users\\w00611915\\AppData\\Local\\Programs\\Python\\Python39\\python.exe" export_slides.py <input.pptx> [--output-dir slides_images] [--width 1920] [--height 1080]

依赖:
    - Microsoft PowerPoint (已安装)
    - pywin32 (仅 Python 3.9 可用，已预装)
"""

import argparse
import os
import sys


def export_slides(pptx_path: str, output_dir: str, width: int = 1920, height: int = 1080):
    """将 PPTX 文件的每一页导出为 PNG 图片"""
    try:
        import win32com.client
    except ImportError:
        print("错误: 需要 pywin32 库（win32com），当前 Python 版本不支持。", file=sys.stderr)
        print("请使用 Python 3.9 运行本脚本：", file=sys.stderr)
        print('  "C:\\Users\\w00611915\\AppData\\Local\\Programs\\Python\\Python39\\python.exe" scripts/export_slides.py <input.pptx>', file=sys.stderr)
        print("原因: pywin32 仅支持 Python 3.9~3.12，当前系统默认 Python 3.14 无预编译包。", file=sys.stderr)
        sys.exit(1)

    pptx_path = os.path.abspath(pptx_path)
    output_dir = os.path.abspath(output_dir)

    if not os.path.exists(pptx_path):
        print(f"错误: 文件不存在 - {pptx_path}", file=sys.stderr)
        sys.exit(1)

    os.makedirs(output_dir, exist_ok=True)

    print(f"正在打开 PowerPoint...")
    ppt_app = win32com.client.Dispatch('PowerPoint.Application')
    ppt_app.Visible = 1

    try:
        presentation = ppt_app.Presentations.Open(pptx_path, WithWindow=False)
        total_slides = presentation.Slides.Count
        print(f"共 {total_slides} 页，开始导出...")

        for i in range(1, total_slides + 1):
            slide = presentation.Slides(i)
            img_path = os.path.join(output_dir, f'slide_{i:02d}.png')
            slide.Export(img_path, 'PNG', width, height)
            if i % 10 == 0 or i == total_slides:
                print(f"  已导出 {i}/{total_slides} 页")

        presentation.Close()
        print(f"全部 {total_slides} 页导出完成 -> {output_dir}")
    finally:
        ppt_app.Quit()


def main():
    parser = argparse.ArgumentParser(description="PPT 幻灯片导出为 PNG 图片")
    parser.add_argument("input", help="输入 PPTX 文件路径")
    parser.add_argument("--output-dir", "-o", default="slides_images",
                        help="输出目录 (默认: slides_images)")
    parser.add_argument("--width", "-W", type=int, default=1920, help="图片宽度 (默认: 1920)")
    parser.add_argument("--height", "-H", type=int, default=1080, help="图片高度 (默认: 1080)")
    args = parser.parse_args()

    export_slides(args.input, args.output_dir, args.width, args.height)


if __name__ == "__main__":
    main()
