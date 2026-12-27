# 智能截图工具 · Smart Screenshot Tool

[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A520-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Playwright](https://img.shields.io/badge/Playwright-Chromium-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

面向**产品说明书配图自动生成**、**多场景批量出图**、**像素级视觉回归比对**与 **Word (`.docx`) 自动回填**的自动化截图工作台。支持 Web 交互控制台与 CLI 双入口，内置自建的虚拟校园设备看板演示站点。

> **开源状态说明**：本项目正在进行软件著作权申报，为配合知识产权保护要求，完整业务源码暂存于私有仓库；本公开仓库展示系统架构、核心工作流与技术设计说明，待软著受理后开放完整脱敏源码。面试交流如需查看具体实现或现场演示，欢迎直接联系作者。

## 系统架构

```mermaid
flowchart LR
    UI["Web 控制台 (场景编辑 / 批量 / 比对)"] -->|HTTP API| SRV["Node.js 服务层"]
    CLI["命令行入口 (CLI)"] --> RUN["统一场景执行器"]
    SRV --> STORE["场景配置存储 (修订号管理)"]
    SRV --> QUEUE["顺序批量队列 (单错不阻塞)"]
    SRV --> HIST["运行历史 & 像素差异引擎"]
    QUEUE --> RUN
    RUN --> CORE["Playwright 截图与红框标注核心"]
    RUN -.->|"可选智能定位"| LLM["LLM 视觉 / DOM 定位模块"]
    CORE --> DEMO["内置演示站 (虚拟设备看板)"]
    CORE --> OUT["PNG 截图 + JSON 运行报告"]
    OUT --> DOCX["Word (.docx) 自动配图回填与校验"]
```

## 核心能力设计

1. **Web 控制台 + CLI 统一内核**：
   - 场景定义（视口尺寸、目标元素、红框标注样式、标签偏移、输出文件名）持久化并带修订号管理，Web 端与 CLI 共享同一套执行引擎。
2. **多策略元素定位与自动标注**：
   - 支持传统 CSS 选择器定位与可选的 **LLM 辅助定位**（兼容 OpenAI 接口），页面就绪核对后自动绘制高亮框与编号标签。
3. **批量出图队列与容错止损**：
   - 按勾选顺序逐项执行多场景截图；单场景失败自动记录详细原因并继续后续任务；支持中途优雅停止（完成当前项、其余标记跳过）。
4. **运行历史检索与像素级差异比对**：
   - 按状态/关键词筛选历史记录并导出 CSV；支持任意两次成功截图的**并排预览**、**滑动卷帘对比**与**可调阈值像素差异高亮**（按 RGB 通道最大绝对差判定）。
5. **Word 说明书自动回填与溯源校验**：
   - 自动将最新成功生成的场景 PNG 替换回填至 `.docx` 模板，并记录来源运行 ID，支持一键校验成稿完整性。

## 许可协议

本项目基于 [MIT License](LICENSE) 开源（待软著受理后同步开放源码）；底层浏览器自动化依赖 Playwright（Apache-2.0）。
