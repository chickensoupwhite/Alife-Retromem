# Retromem 溯忆

> *Like old times passing by*

**Retromem 溯忆** 是为 Alife 角色打造的独立长期记忆与检索插件。它**只读**扫描角色的官方记忆（对话流水 `Memory/L1` 与总结笔记 `Memory/L100`），经过自动整理与去重后，按角色分别存放在独立的 SQLite 数据库（`Character/<角色>/Retromem/`）中，**绝不修改或污染官方记忆文件**。

### 核心能力
- **双轨沉淀**：区分「经历（发生了什么）」与「长期认知 / 主观印象（记住了什么）」，并追踪未完成约定与时效状态。
- **自动召回 + 主动翻阅**：对话发送前自动按语义与上下文召回相关记忆；同时为角色提供 **13 个记忆工具**（`memrecall`、`memmore`、`memdetail`、`memunfinished`、`memedit`、`memreview`、`memact`、`memrefresh`、`mempersonlist`、`memperson`、`memops`、`memundo`、`memorganize`），支持精确检索、核对依据原文、修改状态与操作撤回。
- **三阶混合检索与本地推理**：内置向量检索（`bge-small-zh-v1.5`）+ 交叉精排（`mmarco-mMiniLMv2`），纯 CPU ONNX Runtime 推理，空闲自动释放内存。
- **独立可视化记忆工作台**：支持查看总览、记忆时间线、人物档案与关系共现图谱、待审提案对比（附原文证据链）以及整理任务调度。
- **开箱即用**：内置独立 Python 运行时与本地模型（首次启动自动展开至 `Storage\Retromem\runtime`），支持复用 Alife「模型路由」分组或自定义 OpenAI 兼容接口进行后台整理。

### 快速上手
1. 在角色模块中启用 **Retromem 溯忆**（需同时启用宿主 `FunctionCaller` 以开放记忆工具，关闭时仍可使用自动召回）。
2. 在插件设置页点击 **「打开记忆工作台 ↗」**，按向导确认来源目录与整理模型后即可开始扫描与整理。

---

### 安装与兼容说明
- 适用平台：**Windows**（随包内置独立 Python 运行环境及 ONNX 模型，首次启动自动展开）。
- 从 [Releases](https://github.com/chickensoupwhite/Alife-Retromem/releases) 下载最新 `Retromem-5.2.1.zip`，将内容解压至 `Storage/Plugins/Mao.Retromem` 下即可。
- 市场条目 ID：`Mao.Retromem` ｜ 作者：`chickensoup`

### v5.2.1 更新内容
- **作者信息统一**：将模块默认分类由 `Mao` 统一调整为 `chickensoup`（保留内部模块 ID `Mao.Retromem.RetromemModule` 以兼容老用户角色配置）。
- **多角色并发稳定性修复**：为 `EnsureRuntime` 首次解压共享运行时目录增加进程内互斥锁，避免多角色同时唤醒时发生竞争冲突。
- **后端启停与生命周期加固**：为后端启停增加互斥锁并透传 `DestroyCancellationToken`，避免角色中途停用或销毁时残留孤儿进程；增强插件目录探测兼容性。
- **召回竞态与 UI 防护**：修复自动召回超时提前释放 `CancellationTokenSource` 的竞态问题并加锁保护对话队列；为设置页异步刷新增加卸载销毁状态检查；清理包内冗余备份文件。
