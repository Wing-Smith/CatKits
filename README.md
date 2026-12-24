<!--
维护备注（不会显示在 GitHub 页面上）：
1. 图标全部在 ./assets/icons/（含官方 CatKits 红箱黑猫图标；Catchmark 使用 Catchmark/Image/Catchmark.png 官方源图）。
   README 中的图标地址指向包含这些图标的固定 commit 的 Gcore jsDelivr 链接（绕过国内网络对 raw.githubusercontent.com 的阻断）。
   以后更新图标文件时：先单独提交并推送 icons，再把 README 里 /gh/ 后的 commit 哈希改成新提交哈希。
2. 线上状态备注（截至 2026-12-24）：
   - Catfolio 代码与 v0.1.7 安装包已发布（Release v0.1.7 含 Catfolio-Setup-0.1.7.exe），已移入 Tools 表并挂 Download/Source。
   - Catchmark 线上 Release 的安装包仍是 2.4.0、tag 名为 "Release"，故其 Download 链指向 /releases 列表页。
   - Cataink / Catwark / Caterrarium 线上仍未建仓，继续留在 Coming Soon，不放链接。
   - 各子仓库目前未统一使用 MIT 等开源 LICENSE（部分有自定义 license 文件），故不写 Open Source 徽章。
   - About 描述与 Topics 已于 2026-12-22 通过 GitHub API 设置。
-->

<div align="center">

<img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catkits.png" width="128" alt="CatKits Logo">

# CatKits

**A set of computer tools presented by Wing North Studio.**<br>
**一套界面统一、开箱即用的 Windows 实用工具集。**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)](https://github.com/Wing-Smith/CatKits)
[![UI](https://img.shields.io/badge/UI-Fluent%20Design-0A84FF?style=flat-square)](https://github.com/Wing-Smith/CatKits)
[![Studio](https://img.shields.io/badge/By-Wing%20North%20Studio-C84B31?style=flat-square)](https://github.com/Wing-Smith/CatKits)

[Tools · 工具一览](#tools--工具一览) &nbsp;|&nbsp; [Preview · 界面预览](#preview--界面预览) &nbsp;|&nbsp; [Coming Soon · 即将推出](#coming-soon--即将推出) &nbsp;|&nbsp; [Feedback · 反馈](#feedback--反馈与建议)

</div>

---

## Tools · 工具一览

> 所有工具均本地运行、无需注册账号。下载安装包请点 **⬇️ Download**，查看源码与详细说明请点 **📂 Source**。
> Everything runs locally with no account required.

<table width="100%">
  <tr>
    <th width="24%" align="center">工具 · Tool</th>
    <th width="58%" align="left">功能简介 · What it does</th>
    <th width="18%" align="center">下载与源码 · Links</th>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catlas.png" width="48" align="middle" alt="catlas.png"><br><b>Catlas · 猫图集</b><br><sub>v1.3.6</sub></td>
    <td width="58%"><b>旗舰 · OSM 地图与地理数据工具 ⭐</b><br>输入地名或坐标范围，自动抓取路网、水域、绿地与建筑，导出 GeoJSON / Shapefile 并渲染成图。<br><sub>Flagship OSM mapping tool — fetch roads, water, greenery and buildings from OpenStreetMap, export to GeoJSON or Shapefile, and render SVG / PNG maps.</sub></td>
    <td align="center" width="18%">✅ 安装包可用<br><a href="https://github.com/Wing-Smith/Catlas/releases/latest">⬇️ Download</a><br><a href="https://github.com/Wing-Smith/Catlas">📂 Source</a></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catchmark.png" width="48" align="middle" alt="catchmark.png"><br><b>Catchmark</b><br><sub>v2.4.0</sub></td>
    <td width="58%"><b>Python 性能基准测试套件（WN-PBR）</b><br>跑分引擎、结果查看器与结果解密器三合一，一站式完成本地基准测试与结果管理。<br><sub>Professional Python performance benchmark suite — one package with the Benchmark engine, Result Viewer and encrypted Result Decryptor utilities.</sub></td>
    <td align="center" width="18%">✅ 安装包可用<br><a href="https://github.com/Wing-Smith/Catchmark/releases">⬇️ Download</a><br><a href="https://github.com/Wing-Smith/Catchmark">📂 Source</a></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catagorize.png" width="48" align="middle" alt="catagorize.png"><br><b>Catagorize</b><br><sub>v0.1.8</sub></td>
    <td width="58%"><b>本地优先的文件夹整理工具</b><br>体检扫描、重复/垃圾检测与 Treemap 可视化；先预览后执行、一键撤销、绝不私删文件。<br><sub>Local-first folder organizer — health scan, duplicates, treemap and tree export. Preview first, fully undoable, never deletes your files.</sub></td>
    <td align="center" width="18%">✅ 安装包可用<br><a href="https://github.com/Wing-Smith/Catagorize/releases/latest">⬇️ Download</a><br><a href="https://github.com/Wing-Smith/Catagorize">📂 Source</a></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catfolio.png" width="48" align="middle" alt="catfolio.png"><br><b>Catfolio</b><br><sub>v0.1.7</sub></td>
    <td width="58%"><b>Office 批量导出与本地批处理工具箱</b><br>导出 MP4、高 DPI PNG、印刷 PDF、SVG、EMF 与 LaTeX 公式，附动画时间线读取与 Excel / Word 批处理。<br><sub>Office batch export &amp; local batch tools — MP4 video, high-DPI PNG, print PDF, Visio SVG, native EMF, LaTeX formulas, animation timelines, plus Excel / Word batch jobs.</sub></td>
    <td align="center" width="18%">✅ 安装包可用<br><a href="https://github.com/Wing-Smith/Catfolio/releases/latest">⬇️ Download</a><br><a href="https://github.com/Wing-Smith/Catfolio">📂 Source</a></td>
  </tr>
</table>

---

## Preview · 界面预览

<div align="center">
  <img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@f9135d2ff5af4fb56e4be7d51616c51cce158b36dd164557387b13d97b87ad82/assets/screenshots/catfolio_overview.png" width="100%" alt="Catfolio Overview">
  <br>
  <sub><b><a href="https://github.com/Wing-Smith/Catfolio">Catfolio</a></b> v0.1.7 · 已发布 🎄（深浅色主题合成预览）</sub>
</div>

---

## Coming Soon · 即将推出

下面几款工具正在收尾或准备公开发布，仓库和安装包就绪后第一时间挂链接到这里。

<table width="100%">
  <tr>
    <th width="24%" align="center">工具 · Tool</th>
    <th width="58%" align="left">功能简介 · What it does</th>
    <th width="18%" align="center">状态 · Status</th>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/cataink.png" width="48" align="middle" alt="cataink.png"><br><b>Cataink</b><br><sub>手写字体工坊</sub></td>
    <td width="58%"><b>把亲手写的字编译成 TTF 字体</b><br>按格书写或拍照导入字形、校准字距后直接生成可安装字体，支持汉字大字符集与英中合并。<br><sub>Handwriting font workshop — write on a grid or import from photos, calibrate spacing and compile an installable TrueType font with Chinese support.</sub></td>
    <td align="center" width="18%">📅 2027 Q1 发布<br><sub>✅ 开发已完成</sub></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catwark.png" width="48" align="middle" alt="catwark.png"><br><b>Catwark</b><br><sub>常驻托盘办公助手</sub></td>
    <td width="58%"><b>文件解锁与效率工具箱</b><br>文件占用侦察解锁、极速并行哈希、剪贴板增强、保持常亮、专注训练与工作日志。<br><sub>Tray-resident Windows office assistant — find and unlock locked files, compute fast hashes, manage clipboard, keep awake and track work logs.</sub></td>
    <td align="center" width="18%">📅 2027 Q1 发布<br><sub>✅ 开发已完成</sub></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/caterrarium.png" width="48" align="middle" alt="caterrarium.png"><br><b>Caterrarium</b><br><sub>Python 环境管理器</sub></td>
    <td width="58%"><b>多版本 Python 环境管家</b><br>环境探测、包清单对比、镜像回退同步、导入验证与官方 Python 运行集卸载清理。<br><sub>Multi-version Python environment manager for Windows — discover runtimes, compare package lists, sync mirrors, verify imports and uninstall cleanly.</sub></td>
    <td align="center" width="18%">📅 2027 Q1 发布<br><sub>✅ 开发已完成</sub></td>
  </tr>
</table>

---

## Why CatKits · 家族特色

- **统一的 Fluent 界面 · One shared Fluent design language**<br>
  多数工具基于同一套自研 **Catopsys GUI 基座**（PySide6 + WinUI 风格组件）打造：Mica 毛玻璃背景、深浅色主题切换、无边框窗口与原生系统通知，用起来像一家人。
- **本地优先 · Local-first by default**<br>
  核心处理都在你自己的电脑上完成，不需要云端账号；耗时任务放在后台线程执行，文件类操作先预览、可回滚。
- **Windows 原生体验 · Built for Windows**<br>
  Nuitka 原生编译 + Inno Setup 安装包分发，针对 Windows 高 DPI 缩放、托盘驻留和系统右键菜单做过专门适配。

## Developer Tools · 开发向工具

以下是我们自用的开发辅助工具与基座，和普通用户工具分开列出。

<table width="100%">
  <tr>
    <th width="24%" align="center">工具 · Tool</th>
    <th width="58%" align="left">用途 · Purpose</th>
    <th width="18%" align="center">状态 · Status</th>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catopsys.png" width="40" align="middle" alt="catopsys.png"><br><b>Catopsys</b><br><sub>GUI 基座</sub></td>
    <td width="58%"><b>CatKits 家族共享的界面底层</b><br>Fluent 组件、Mica 背景、深浅色主题与多语言规范（Build intuitive GUIs）。<br><sub>Shared GUI foundation behind CatKits — Fluent widgets, Mica backdrop, dark/light palettes, single-instance safety and bilingual interface conventions.</sub></td>
    <td align="center" width="18%">📦 随项目分发<br><sub>GUI Base</sub></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catweld.png" width="40" align="middle" alt="catweld.png"><br><b>Catweld</b><br><sub>Nuitka 编译台</sub></td>
    <td width="58%"><b>Nuitka 图形化编译前端</b><br>选项目、图形化配参数、实时查看编译进度与日志，免去手敲命令行。<br><sub>Visual Nuitka compilation frontend — pick any Python project, configure build options graphically and monitor live compile progress and logs.</sub></td>
    <td align="center" width="18%">🧪 测试开发中<br><sub>Internal testing</sub></td>
  </tr>
  <tr>
    <td align="center" width="24%"><img src="https://gcore.jsdelivr.net/gh/Wing-Smith/CatKits@40e36f7afee55a7eb84587346a81b80e0a79d5d5b63739590818dd4763f44caf/assets/icons/catsole.png" width="40" align="middle" alt="catsole.png"><br><b>Catsole</b><br><sub>项目管理器</sub></td>
    <td width="58%"><b>Cat 系项目统一管理器</b><br>左侧一项目一页，开发启动、编译与仓库同步集中在一个窗口完成。<br><sub>Unified project manager for Cat-series tools — one page per project to launch source builds, run Nuitka scripts, and sync with GitHub repositories.</sub></td>
    <td align="center" width="18%">🔒 暂无开源计划<br><sub>仅内部使用</sub></td>
  </tr>
</table>

---

## Feedback · 反馈与建议

- **Bug 反馈与功能建议**：统一提交到本仓库的 [GitHub Issues](https://github.com/Wing-Smith/CatKits/issues)。<br>
  为了让问题更快定位，请在标题或正文注明 **软件名称、版本号、Windows 版本（如 Win11 23H2）以及复现步骤**；也可以直接附截图。
- If any tool saves you time, a **⭐ Star** helps more people discover CatKits — thank you!

---

<div align="center">
  <sub>Maintained by Wing North Studio · <a href="https://github.com/Wing-Smith">@Wing-Smith</a></sub>
</div>
