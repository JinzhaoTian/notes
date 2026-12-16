Playwright 是由 Microsoft 开发并维护的一个开源浏览器自动化框架，主要用于对现代 Web 应用进行**端到端测试**，同时也广泛用于**网页自动化脚本**和 **AI Agent 的浏览器控制**场景。

> [!tip] [Browser Use](../AI/03-Applications/Agents/Browser%20Use.md) 诞生于 Playwright 之上
> Browser Use 最初（2024 年）是作为一个 AI Agent 框架，**直接构建在 Playwright 之上**的。当时的分工很明确：
> 
> - **Playwright**：负责所有底层的浏览器驱动工作，提供稳定、跨浏览器的元素定位、点击、输入等自动化能力。
> - **Browser Use**：在 Playwright 之上叠加了 **“AI 理解层”**。用户用自然语言描述任务，AI 负责理解页面状态、规划步骤，再调用 Playwright 的 API 来执行具体操作。  
> 
> 因此，早期文档将这种关系描述为 **“叠加关系，不是替代关系”**。Browser Use 像是 Playwright 的一个“AI 大脑”，让原本需要编写代码的自动化流程，可以通过自然语言来驱动。在这种模式下，Browser Use 在功能上可以被视为 Playwright 的一个**严格超集**，因为它包含了 Playwright 的全部能力，并额外增加了 AI 层。

> [!caution] 因架构局限，Browser Use 移除 Playwright，迁移至原生 Chrome DevTools Protocol（CDP）
> 2025 年 8 月，Browser Use 团队做出了一个关键决定：移除 Playwright，将整个架构重建在原生 Chrome DevTools Protocol（CDP）之上。迁移到 CDP 后，Agent 可以直接订阅浏览器的事件流，实时观察页面变化（如下载触发、页面崩溃），而不再只是在每次操作后“拍一张快照”。
> 
> **主要原因**：**可见性**，Playwright 的设计目标是让测试脚本“稳定运行”，它会隐藏浏览器的许多底层复杂性（如跨域 iframe、Service Worker 的细节）。但 AI Agent 在动态、未知的网页上执行任务时，恰恰需要**看到这些底层状态**，以便在出错时进行推理和恢复。Playwright 的抽象层会过滤掉这些信息，导致 Agent 像是在“盲操作”。


## 核心功能

1. **跨浏览器与跨平台支持**：通过**一套统一的 API**，即可驱动 **Chromium**（Chrome、Edge）、**Firefox** 和 **WebKit**（Safari）三大主流浏览器引擎。它支持 Windows、Linux 和 macOS，并可在**无头模式**（快速、适合 CI）和**有头模式**（便于调试）间灵活切换。
2. **自动等待与弹性测试**：这是 Playwright 最受好评的特性之一。它会自动等待元素变为可操作状态（如可点击、可见）后再执行操作，并对断言进行自动重试，从根本上消除了因固定超时（Sleep）导致的测试不稳定问题。
3. **强大的测试隔离性**：每个测试都在全新的浏览器上下文（`BrowserContext`）中运行，相当于一个全新的浏览器配置文件，确保了 Cookie、本地存储等状态在测试间完全隔离，互不干扰。
4. **丰富的工具链**：
    - **Codegen**：通过录制用户在浏览器中的操作，自动生成测试代码，大幅降低编写门槛。
    - **Trace Viewer**：记录测试执行的完整时间线，包含 DOM 快照、网络请求、控制台日志和截图，便于事后精准排查失败原因。
    - **VS Code 扩展**：支持在编辑器内直接运行、调试测试，并实时检查定位器。
5. **面向现代 Web 的自动化能力**：支持处理多标签页、多 Frame、文件上传/下载、网络请求拦截与模拟，以及 Shadow DOM、地理位置、权限等现代 Web 特性。

## 主要用途

1. **端到端测试**，
2. **网页抓取与数据提取**
3. **自动化截图或生成 PDF**
4. 作为 **AI Agent**（如 Claude Code、GitHub Copilot）的“手和眼”，通过结构化的可访问性树（Accessibility Tree）实现精准的浏览器控制。
