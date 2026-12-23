<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="知映 zhiying — 视频 → 可检索、可溯源的视频知识库：下载、三级转写、VLM 画面识别、多模态对齐、知识库入库，问答溯源到视频时间点。Apache-2.0 开源，Windows 安装器 / Docker / MCP / CLI 四种使用方式。">
</p>

# 知映 zhiying-platform

> 视频 → 可检索、可问答、可溯源到时间点的视频知识库

把「收藏夹里吃灰的视频」变成「可检索、可问答、可溯源」的知识资产。输入视频链接（B站 / YouTube / 本地文件），自动完成 **下载 → 语音转写 → 画面识别 → 多模态文案对齐 → 结构化摘要 → 知识库入库**，产出 **md 文档 / 知识库 / skill 包**三种形态，最终支撑「提问即答、答必溯源到视频时间点」的使用体验。

## 项目矩阵

<p align="center">
  <img src="./assets/readme/section-repos.svg" width="100%" alt="zhiying 后端（Python/FastAPI/pgvector，处理管道+知识库+MCP+Windows 安装器）与 zhiying-web 前端（Vue3/Vite/Naive UI，任务台/知识库/问答/文档库）">
</p>

| 仓库 | 内容 | 技术栈 |
|---|---|---|
| [zhiying](https://github.com/zhiying-platform/zhiying) | 后端主体：处理管道 + md 文档 / skill 蒸馏 + 知识库 + MCP Server + Windows 安装器 | Python / FastAPI / PostgreSQL + pgvector |
| [zhiying-web](https://github.com/zhiying-platform/zhiying-web) | Web 前端：任务台 / 知识库 / 问答 / 文档库 | Vue 3 / Vite / Naive UI / TypeScript |

## 核心特性

<p align="center">
  <img src="./assets/readme/section-features.svg" width="100%" alt="六大核心特性：多源接入（B站/YouTube/本地文件/批量导入）、三级转写降级（字幕→SenseVoice→Whisper）、VLM 画面识别（PPT/代码/图表）、时间戳溯源（引用角标跳转原视频）、混合检索知识库（pgvector+全文）、Agent 原生 MCP（一条配置接入）">
</p>

- 🎬 **多源接入**：B站 / YouTube / 本地文件 / 批量导入；断点续传，失败片段级重跑
- 🎙️ **三级转写降级**：平台字幕 → SenseVoice → 本地 Whisper，保底可用
- 👁️ **VLM 画面识别**：看懂 PPT / 代码 / 图表（LongCat-2.5 默认，可配置切换）
- 🕐 **时间戳溯源**：答案带引用角标，点击跳转原视频对应时间点
- 🤖 **Agent 原生**：MCP Server 一条配置接入 Claude Code / Codex / OpenClaw
- 🔒 **隐私优先**：数据全部本地；Key 只在本机 `.env`，不上传任何服务器

## 快速开始

普通用户：从 [Releases](https://github.com/zhiying-platform/zhiying/releases/latest) 下载 `zhiying-setup.exe`，双击安装即用（零环境、完全离线）。

开发者：Docker 一键部署，详见 [zhiying · README](https://github.com/zhiying-platform/zhiying#快速开始docker-一键开发者推荐)。

## 开源协议

[Apache-2.0](https://github.com/zhiying-platform/zhiying/blob/develop/LICENSE)。

二次开发 / 衍生作品须注明源头：保留版权与 NOTICE 声明，修改文件显著标注「已修改」及日期，并说明基于「知映 zhiying」二次开发。详见各仓 [NOTICE](https://github.com/zhiying-platform/zhiying/blob/develop/NOTICE)。
