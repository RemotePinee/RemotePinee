### 你好，我是 Pinees 🌲

> 路漫漫其修远兮，吾将上下而求索。  
> 偏爱把「约束」写进编译器和 CI，而不是写在没人看的口头约定里。

全栈与跨端独立开发者，日常主要写 **Go 后端**、**Android (Kotlin / Compose)**、**iOS (Swift 6 / SwiftUI)** 与 **React / TypeScript**。  
关注系统边界、跨端契约一致性，以及 **AI 协作时代的工程治理**（用 AST 规则、依赖图检查与自动化闸门守住代码底线）。

---

### 公开项目

| 仓库 | 方向 | 技术栈 | 说明 |
| :--- | :--- | :--- | :--- |
| [**Starveil**](https://github.com/RemotePinee/Starveil) | 全栈流媒体系统（主力） | Kotlin · Swift 6 · Go · React | Android（18 模块）+ iOS（15 SwiftPM target）+ Go 独立后端 + Web/运营后台同仓契约架构，内置四端机器闸门与跨语言契约测试 |
| [**Shi-Jian**](https://github.com/RemotePinee/Shi-Jian) | AI 餐饮灵感 App | Kotlin · Compose · Room | 轻量原生 Android 应用，适配多模型视觉与对话接口 |
| [**ChatGPT2API**](https://github.com/RemotePinee/ChatGPT2API) | API 网关二开 | Python · FastAPI · TypeScript | 基于 `chatgpt2api` 的增强版本，补齐并发槽位调度、多存储后端与多架构 Docker 构建 |
| [**WxLinkAI**](https://github.com/RemotePinee/WxLinkAI) | 机器人桥接服务 | Python · FastAPI · Android | 轻量 AI 对话与多模态工具路由服务，结合确定性规则快路径与模型调度 |

> 历史项目：[**AudioVisual**](https://github.com/RemotePinee/AudioVisual)（3k★）已停止维护并归档。

---

### 日常技术栈

- **服务端与基础设施**：`Go` · `Python (FastAPI)` · `MySQL` · `Redis` · `Nginx` · `Docker`
- **原生客户端**：`Kotlin` · `Jetpack Compose` · `Media3` · `Swift 6` · `SwiftUI` · `SwiftPM`
- **Web 前端**：`TypeScript` · `React` · `Vite` · `Tailwind CSS`
- **工程与质量**：`GitHub Actions` · 自定义 `Detekt` / `SwiftLint` / Go 静态闸门 · 跨端契约 Fixture

---

### 工程习惯

- **机器闸门优先**：依赖方向、单文件规模、视觉令牌、并发零警告与安全基线尽量交给脚本和 CI 强制拦截，而不是靠人肉记忆。
- **把边界写明白**：项目能做什么、不包含什么、有哪些已知阻塞项，直接摊在 README 里。
- **克制复杂度**：能用单仓契约与简单拓扑跑稳的系统，绝不为了架构图好看强行堆概念。

---

*深夜的代码里，藏着对技术极致边界的追求。欢迎通过 Issue 交流技术与工程实践。*
