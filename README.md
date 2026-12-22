<!--
维护备注（不会显示在 GitHub 页面上）：
1. 图标已全部收进本仓库 ./assets/icons/（128px 压缩 PNG，共 9 个约 120KB），不依赖外链，不会裂图。
   截图在 ./assets/screenshots/（Catfolio 深色概览 + Cataink 深色主页，均为无乱码真实界面）。
   本地离屏截图（Catagorize / Catwark 的 out/*.png）在缺字体的环境下有中文字框乱码，故未采用。
2. 截至 2026-12-22 核对的线上状态（README 正文已据此规避死链）：
   - CatKits 本仓库与 Catfolio 刚推送前都是 0 commit 空仓库；Catfolio 代码尚未上传。
   - Catchmark 线上仓库仍是旧版 WN-PBR Benchmark（Tkinter 版），线上安装包为 2.4.0，tag 名直接叫 "Release"。
     下载按钮指向 /releases 列表页。本地新版（Catopsys 基座，v2.4.4）推送并发布新版 Release 后，
     可把正文版本号改为新版本，并建议把 tag 规范为 v2.4.x。
   - Catlas / Catagorize / Catfolio 仓库无 LICENSE 文件，因此未写 "Open Source / MIT"，只写 Free to Use。
     第三枚徽章已改用工作室品牌徽章（避免与 Cathorize 授权模式冲突），若确定全部免费可改回 Free to Use。
   - 未建仓的项目（Cataink / Catwark / Caterrarium / Catweld / Catsole）正文不放链接，仓库建好后补上。

【建议同步设置的 GitHub 仓库外观】
- About Description: A curated set of practical, Fluent-designed Windows utilities — maps, Office batch tools, file organizers, font makers and more.
- Topics: windows, windows-utility, pyside6, fluent-design, desktop-app, tools, map-tools, productivity
-->

<div align="center">

<img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catkits.png" width="128" alt="CatKits Logo">

# CatKits

**A set of computer tools presented by Wing North Studio.**
**一套界面统一、开箱即用的 Windows 实用工具集。**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)](https://github.com/Wing-Smith/CatKits)
[![UI](https://img.shields.io/badge/UI-Fluent%20Design-0A84FF?style=flat-square)](https://github.com/Wing-Smith/CatKits)
[![Studio](https://img.shields.io/badge/By-Wing%20North%20Studio-C84B31?style=flat-square)](https://github.com/Wing-Smith/CatKits)

[Tools · 工具一览](#tools--工具一览) &nbsp;|&nbsp; [Preview · 界面预览](#preview--界面预览) &nbsp;|&nbsp; [Coming Soon · 即将推出](#coming-soon--即将推出) &nbsp;|&nbsp; [Feedback · 反馈](#feedback--反馈与建议)

</div>

---

## Tools · 工具一览

> 所有工具均本地运行、无需注册账号。点击 **Download** 获取 Windows 安装包，或进入子仓库查看源码与详细说明。
> Everything runs locally with no account required. Grab a Windows installer via **Download**, or visit each repo for details.

| Tool | What it does · 功能简介 | 版本 | Links |
| :--- | :--- | :--- | :--- |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catlas.png" width="32" align="middle">&nbsp; **Catlas** | **OSM map & geodata tool.** Fetch roads, water, greenery and buildings from OpenStreetMap, export GeoJSON / GeoPackage / Shapefile and render clean SVG / PNG maps.<br>**OSM 地图与地理数据工具。** 输入地名或坐标范围，自动抓取路网、水域、绿地与建筑数据，清洗后导出 GeoJSON / Shapefile，并渲染成 SVG / PNG 地图。 | **v1.3.6**<br>✅ 安装包可用 | [⬇️ Download](https://github.com/Wing-Smith/Catlas/releases/latest)<br>[📂 Source](https://github.com/Wing-Smith/Catlas) |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catchmark.png" width="32" align="middle">&nbsp; **Catchmark** | **Python performance benchmark suite (WN-PBR).** Three utilities in one package: Benchmark engine, Result Viewer and Decryptor.<br>**Python 性能基准测试套件（WN-PBR）。** 一套包含跑分引擎、结果查看器与结果解密器的三合一基准测试工具。 | **2.4.0**<br>✅ 安装包可用 | [⬇️ Download](https://github.com/Wing-Smith/Catchmark/releases)<br>[📂 Source](https://github.com/Wing-Smith/Catchmark) |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catagorize.png" width="32" align="middle">&nbsp; **Catagorize** | **Local-first folder organizer.** Health scan, duplicate & junk detection, treemap visualization and tree export. Preview first, fully undoable — never deletes files behind your back.<br>**本地优先的文件夹整理工具。** 体检扫描、重复与垃圾检测、Treemap 可视化与目录树导出。先预览后执行、一键撤销，绝不私自删你的文件。 | **v0.1.9**<br>🧪 源码预览 · 安装包待发布 | [📂 Source](https://github.com/Wing-Smith/Catagorize)<br>Installer coming soon |

## Preview · 界面预览

<div align="center">
  <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@cfa5a31b32c955405c64b17b8f113976e523958f4dabcc9f31c6c933c311f84f/assets/screenshots/catfolio_overview_dark.jpg" width="49%" alt="Catfolio 概览页">
  <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@cfa5a31b32c955405c64b17b8f113976e523958f4dabcc9f31c6c933c311f84f/assets/screenshots/cataink_home_dark.jpg" width="49%" alt="Cataink 主页">
  <br>
  <sub><b>Catfolio</b> · 深色主题概览 &nbsp;&nbsp;|&nbsp;&nbsp; <b>Cataink</b> · 深色主题主页（即将推出）</sub>
</div>

## Coming Soon · 即将推出

下面几款工具正在收尾或准备公开发布。仓库和安装包就绪后会第一时间把链接挂到这里。

| Tool | What it does · 功能简介 | Status |
| :--- | :--- | :--- |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catfolio.png" width="32" align="middle">&nbsp; **Catfolio** | **Office batch export & conversion.** Turn presentations and documents into MP4 videos, high-DPI PNG sequences, print PDFs, SVGs, EMFs and LaTeX formulas — plus Excel and Word batch processing.<br>**Office 批量导出与转换。** 把 Office 文档导出为 MP4 视频、高 DPI PNG 序列、PDF、SVG、EMF，公式提取为 LaTeX，并提供 Excel 汇总/清洗与 Word 批处理。 | 🚧 仓库筹备中（[Repo](https://github.com/Wing-Smith/Catfolio)，代码上传中） |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/cataink.png" width="32" align="middle">&nbsp; **Cataink** | **Handwriting font workshop.** Write characters on a grid or import from photos, calibrate letter spacing, and compile an installable TTF font — with support for large Chinese character sets and CJK–Latin merging.<br>**手写字体工坊。** 按格子书写或从照片导入字形，校准字距后直接编译出可安装的 TTF 字体；支持大字符集汉字亲手书写与英中字体合并。 | 🛠️ In development · 待开源 |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catwark.png" width="32" align="middle">&nbsp; **Catwark** | **Tray-resident Windows office assistant.** Find and unlock locked files, fast multi-hash calculation, clipboard tools, keep-awake, focus training and work logs — all light on interruption.<br>**常驻托盘的 Windows 办公助手。** 文件占用侦察与解锁、极速并行哈希计算、剪贴板增强、保持常亮、专注训练与工作日志，轻打扰不抢焦点。 | 🛠️ v0.1.0 · 待开源 |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/caterrarium.png" width="32" align="middle">&nbsp; **Caterrarium** | **Multi-version Python environment manager for Windows.** Discover Python installations, compare package lists, sync with mirror fallback, verify imports and cleanly uninstall old runtimes.<br>**Windows 多版本 Python 环境管家。** 环境探测、包清单对比、镜像回退同步、导入验证与官方 Python 运行集卸载清理。 | 🛠️ v0.1.0 · 待开源 |

## Why CatKits · 家族特色

- **统一的 Fluent 界面 · One shared Fluent design language**<br>
  多数工具基于同一套自研 **Catopsys GUI 基座**（PySide6 + WinUI 风格组件）打造：Mica 毛玻璃背景、深浅色主题切换、无边框窗口与原生系统通知，用起来像一家人。
- **本地优先 · Local-first by default**<br>
  核心处理都在你自己的电脑上完成，不需要云端账号；耗时任务放在后台线程执行，文件类操作先预览、可回滚。
- **Windows 原生体验 · Built for Windows**<br>
  Nuitka 原生编译 + Inno Setup 安装包分发，针对 Windows 高 DPI 缩放、托盘驻留和系统右键菜单做过专门适配。

## Developer Tools · 开发向工具

以下是我们自用的开发辅助工具，主要服务 Cat 系项目的构建与管理，和普通用户工具分开列出：

| Tool | Purpose · 用途 | Status |
| :--- | :--- | :--- |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catopsys.png" width="32" align="middle">&nbsp; **Catopsys** | **Build intuitive graphical interfaces for your projects.** Shared GUI foundation behind the CatKits family.<br>**自研 GUI 基座。** CatKits 家族统一的界面底层：Fluent 组件、Mica 背景、主题与多语言规范。 | 随各项目分发 |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catweld.png" width="32" align="middle">&nbsp; **Catweld** | GUI frontend for Nuitka compilation: pick a Python project, configure options visually and watch live build progress and logs.<br>Nuitka 图形编译台：选项目、图形化配参数、实时看编译进度与日志。 | 开发中 / 内部使用 |
| <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@625d4d8ea798c188396fa774b6a16ada1d3199ebf8c6064a5f50645a98e40736/assets/icons/catsole.png" width="32" align="middle">&nbsp; **Catsole** | Unified project manager for Cat-series repositories: launch, build and sync each project from its own page.<br>Cat 系项目统一管理器：左侧一项目一页，开发启动、编译与仓库管理集中处理。 | 开发中 / 内部使用 |

## Feedback · 反馈与建议

- **Bug 反馈与功能建议**：统一提交到本仓库的 [GitHub Issues](https://github.com/Wing-Smith/CatKits/issues)。<br>
  为了让问题更快定位，请在标题或正文注明 **软件名称、版本号、Windows 版本（如 Win11 23H2）以及复现步骤**；也可以直接附截图。
- If any tool saves you time, a **⭐ Star** helps more people discover CatKits — thank you!

---

<div align="center">
  <sub>Maintained by Wing North Studio · <a href="https://github.com/Wing-Smith">@Wing-Smith</a></sub>
</div>
