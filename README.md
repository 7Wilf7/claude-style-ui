# Claude Style UI

A reusable Codex skill for Claude-inspired web interfaces: warm neutral surfaces, readable typography, light/dark themes, and thoughtful interaction patterns.

一个可复用的 Claude 风格界面设计 skill。让 Codex 在现有项目里实现配色、排版、组件和交互，无需操作 Figma。当前版本 **2.3.3**。

![Claude-inspired local interface preview](docs/preview.png)

## 下载与安装

**[下载 v2.3.3 技能 ZIP](https://github.com/7Wilf7/claude-style-ui/releases/download/v2.3.3/claude-style-ui-v2.3.3.zip)** · [版本发布页](https://github.com/7Wilf7/claude-style-ui/releases/tag/v2.3.3)

最方便的方式是在 Codex 中发送：

```text
使用 $skill-installer，安装这个仓库中的 claude-style-ui：
https://github.com/7Wilf7/claude-style-ui/tree/main/skills/claude-style-ui
```

也可以手动解压 ZIP，把其中的 `claude-style-ui` 文件夹放进 `~/.agents/skills/`，或目标项目的 `.agents/skills/`。正确结构为：

```text
~/.agents/skills/claude-style-ui/SKILL.md
```

同名技能已经存在时，先备份并确认要替换的版本，避免重复安装。Codex 会发现新技能；若列表未更新，重启 Codex。安装位置与发现行为参见 [OpenAI 官方技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

## 使用

在目标项目里告诉 Codex：

```text
使用 $claude-style-ui，把这个项目做成 Claude 风格，保留现有功能，
并检查手机布局、深色模式和键盘操作。
```

可以限定某个页面、卡片或输入区。技能会保留项目已有的框架和业务流程，不要求接入 Claude API。基础配色和组件无需新增框架或网络依赖。

## 包含什么

- **设计规范**：两套明确区分的配色、系统字体回退、层级、间距、圆角、装饰细线和可读的控件边界。
- **组件示例**：导航、按钮、表单、卡片、表格、消息、输入区、附件，以及空白、加载、错误等状态。
- **进阶交互**：可选的滚动跟随和双栏调整工具，包含键盘操作、取消回退、窄屏堆叠与卸载清理。
- **工作台变体**：可选紧凑/舒适密度、模型推理档位和输入框失败重试区域；说明展示组件与真实存储、发送服务的接入边界。
- **CSS 采用指南**：核对上游纯 CSS 入口、全局选择器、主题和浏览器降级；解释根级密度缩放、语义色、骨架加载生命周期和附件转场的接线缺口，保留项目现有技术栈。
- **社区模式**：按需参考工具活动分组、Preview/Source 状态保留、跨会话草稿归属和长历史阅读锚点；区分 Claude 视觉参考与相邻产品的交互借鉴。
- **手机输入纠偏**：保留不依赖实体 Shift 键的换行路径，区分指针能力与键盘类型，并检查用量数字变长、单位进位和本地化后的工具栏布局。
- **实现指南**：按需查阅动效、中文输入法、命令/引用、异步草稿、弹窗焦点和实际 MCP App 适配。

## 离线预览

下载并解压技能后，直接在浏览器打开：

- `claude-style-ui/assets/preview.html`：基础组件和本地交互。
- `claude-style-ui/assets/interaction-preview.html`：模拟内容更新与双栏调整。

这些预览使用打包在一起的 CSS/JavaScript，不依赖 CDN、远程字体、API key 或 AI 服务。模拟消息、文件名和更新会明确标注，草稿不会发送到服务器。

## 来源与第三方许可

本项目为独立编写的 Claude-inspired 技能，参考：

- Anthropic 的 [MCP Apps for Claude Figma kit](https://www.figma.com/community/file/1597641111449594397/mcp-apps-for-claude) 与公开设计指南。
- [Claude Storybook 社区参考](https://claude-storybook.bystanderss.chatgpt.site/)。
- [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui/tree/c89e1b38cfe49412964b567f762ced95b82ab3a7)，对照 `be395eb` 和 `beb521e` 核对尺寸及渐变色标的实际行为。
- [imsai-sh/open-claude-design](https://github.com/imsai-sh/open-claude-design/tree/19b48b1096f97c96cc21f58b1af9c411da65b46f)：Claude Design 社区复刻的工作区与消息层级。
- [Damienchakma/Open-claude](https://github.com/Damienchakma/Open-claude/tree/9f37bbb8c8819e01481f5615f963d35da52d6cbf)：Claude-inspired 会话与 Artifact 视图。
- [siteboon/claudecodeui](https://github.com/siteboon/claudecodeui/tree/c17c2f6d5f7e1e1d47fe37144ce0b2030002e331)：CloudCLI 的草稿和长历史交互，仅作相邻产品的行为参考。
- [CloudCLI 手机输入修正](https://github.com/siteboon/claudecodeui/tree/13e9ef64977d909eaf881eb83fec250c679f3d5c)：输入换行和动态用量布局的行为参考，结合 [W3C 指针能力定义](https://www.w3.org/TR/mediaqueries-4/#mf-interaction)纠正键盘检测的证据边界；未复制代码。

详细范围、来源区别和归属见 [sources.md](skills/claude-style-ui/references/sources.md)。上游 Open Claude UI 的 [MIT 版权与许可](skills/claude-style-ui/references/licenses/open-claude-ui-MIT.txt) 随技能保留。未打包 Anthropic 专有字体、标志或原始 Figma 文件；社区重建的代码与宣传不作为官方规格。

## 验证范围

v2.3.3 补充[切换模型时的附件检查](skills/claude-style-ui/references/community-patterns.md#attachments-after-a-model-switch)。上传成功后仍需确认当前模型能读取每份附件，包括随请求重发的历史文件。独立 Node 模拟通过中英文共 10 组场景，另通过 5 项上下文断言。六份界面资产与 v2.3.2 一致。未渲染页面，未运行上游应用或测试，未验证 Safari、实机、辅助技术、宿主或真实服务。

v2.3.2 补充[异步加载历史消息的定位方法](skills/claude-style-ui/references/community-patterns.md#long-history-without-scroll-jumps)。Chrome 159 在 390 和 1366 像素、明暗主题及两种浏览器滚动锚定设置下验证。模拟等待时继续上滑、底部回复同时增高，8 组示例中可见消息偏移均为 0 像素。六份界面资产与 v2.3.1 一致。未运行上游应用，未验证 Safari、实机、辅助技术或已连接服务。

v2.3.1 修正 OCU 采用说明。当前源码重新加入 XS 和 Step 覆盖，XS 仍需要补齐部分尺寸变量。新的渐变色标应由实际绘制背景的组件使用，并保留实色底。Chrome 158 核对 12 组上游版本、主题和密度组合，以及 390/1366 像素的双语本地示例，共 64 项断言。六份界面资产与 v2.3.0 字节一致。未运行上游应用，未验证 Safari、实机、辅助技术或已连接服务。[尺寸与背景指南](skills/claude-style-ui/references/open-claude-ui.md#partial-size-token-overrides)

v2.3.0 增加官网和长文页面的可选排版指南，提炼正文宽度、字型分工、留白与细分隔线的用法。聊天默认使用 Storybook。核对来源、许可、页面类型选择、技能格式和打包清单。本次验证针对文档，未渲染新页面。[排版指南](skills/claude-style-ui/references/component-patterns.md#editorial-websites-and-long-form-pages) · [getdesign.md 的 Anthropic 官网分析](https://getdesign.md/anthropic/design-md)

v2.2.6 修正聊天界面的滚动指导。用户展开消息内的工具细节时，先暂停自动跟随，保留阅读位置和焦点，让用户自行回到最新回复。另修正 OCU 尺寸令牌的采用说明。当时 OCU 主分支指向没有 XS 与 Step 覆盖的源码版本。[展开细节](skills/claude-style-ui/references/advanced-interactions.md#keep-expanded-tool-details-in-view) · [OCU 版本比较](skills/claude-style-ui/references/open-claude-ui.md#partial-size-token-overrides)

双语 Chrome 样例在 320、390 和 1280 像素视口验证展开位置、焦点、键盘、模拟触屏及恢复跟随，覆盖明暗主题与减少动效。OCU 样式对照覆盖每个提交的四种主题和密度组合。六份 CSS/JS/HTML 资产与 v2.2.5 逐字节一致。上游应用、Safari、实机、辅助技术和连接服务未验证。

v2.2.5 补充[分栏聊天的宽度与对齐指导](skills/claude-style-ui/references/community-patterns.md#chat-pane-sizing-and-alignment)。桌面打开侧栏或预览后，消息列、输入框和状态条按聊天面板的可用宽度对齐。消息重新换行时，保留用户正在读的位置。Chrome 对照验证复现了上游宽度问题，独立双语样例验证桌面与 320、390 像素布局，覆盖滚动条占位、草稿和选区、焦点恢复、阅读位置及减少动效。六份 CSS/JS/HTML 资产与 v2.2.4 逐字节一致。Safari、实机、真实输入法、辅助技术、来源应用和连接服务未验证。

v2.2.4 补充聊天输入框的两项指导。批量选取、拖放或粘贴时，保留符合规则的文件，逐项说明其余文件被拒的原因。运行中的回答支持 Escape 停止时，按键优先交给打开的菜单、对话框、当前编辑或输入法处理。上游 OCU 的 XS 尺寸也有采用修正。Chrome 在明暗主题与紧凑、舒适密度四种组合中确认，部分 XS 间距和字号别名无法解析。发布内容仅改文档，六份 CSS/JS/HTML 与 v2.2.3 逐字节一致。

独立的双语输入框验证在 Chrome 的 390 和 1366 像素、明暗主题四种组合中各通过 20 项检查，覆盖文件选择、拖放、粘贴、同名附件、部分拒收、草稿保留、Escape 和焦点回归。技能格式、54 个相对引用（含锚点）、公开内容与许可检查及 18 文件的 ZIP 比对通过。文件和输入法事件使用模拟数据。来源应用、Safari、真实设备、真实输入法、辅助技术和服务未验证。

v2.2.3 补充实际 MCP App 的宿主契约：侧栏和全屏都可能报告 `fullscreen`，界面应按宿主实际容器尺寸及安全区重排；展开请求被拒绝时也可能正常返回，不能据此显示成功。复核官方设计指南与显示模式文档，并检查 OCU、既有视觉来源及新发现项目。此修正仅涉及文档，默认 Storybook 配色和六份 CSS/JS/HTML 资产保持不变。

当前技能格式、46个相对引用（含锚点）、公开内容/许可证、18文件清单及 ZIP 字节核对通过。独立双语审阅请求完成15项 Node 模拟宿主行为检查，主代理复核实现并重跑通过；覆盖尺寸缺失、320→960像素同模式重排、安全区、能力变化、请求拒绝/异常和卸载。未渲染新页面或安装真实 SDK，未验证实际 Claude 宿主、Safari、实机、辅助技术或服务；上游运行证据沿用其原提交与日期。

v2.2.2 修正 OCU 新版源码的采用说明：区分仍为20像素的本地 Storybook 输入框与上游按根字号缩放的密度令牌，避免把蓝色强调角色整体替换为陶土色；补充骨架占位与真实加载状态的边界，指出附件转场包装器缺少类型和选择器接线。固定检查 OCU `be395eb` 的实际 README、许可证及相关源码，复核官方资料并筛选新增社区实现；未复制第三方代码、字体、标志或二进制。

当前上游无依赖令牌检查通过（261个定义、110个引用、15个关键帧）。Chrome 源码样式探针核对明暗模式、密度计算、系统/应用减少动效覆盖和附件转场路由，复现文档所列的采用缺口。技能格式、49个相对引用、公开内容/许可及18文件清单检查通过。独立的双语文件审阅面板完成73项 Chrome 检查、30张截图，覆盖320/390/1366像素、明暗主题、加载/失败/重试、键盘、附件增删重排与转场降级，以及系统/应用减少动效；主代理检查证据与代表截图。六份 CSS/JS/HTML 资产逐字节保持 v2.2.1 原样。未运行当前上游应用、依赖安装、构建、类型检查或客户端取证；未验证 Safari、实机、辅助技术及真实服务。

v2.2.1 修正手机 composer 的换行与动态工具栏指导。复核 CloudCLI 的八次提交差异、相关代码、测试与实际许可证，重查官方 MCP 设计指南及 OCU 当前源码；新发现的缺少许可、限制再分发或仅属工具工作流的项目未作为视觉规范吸收。技能格式、48 个相对引用、公开内容、许可证和 18 文件清单检查通过。独立的本地聊天输入请求在 Chrome 完成 15 项交互检查、96 组宽度/主题/语言/计数组合，实际检查截图；覆盖触屏换行、显式输入偏好、桌面快捷键、合成 IME 保护和失败恢复。

此版本仅改文档，六份 CSS/JS/HTML 资产逐字节保持 v2.2.0 原样。未运行来源应用、来源测试、账户服务或模型调用；本地验证页与手机尺寸模拟不等于 Safari、真实手机、真实中文输入法或辅助技术验收。

v2.2.0 增加多来源的条件式采用指南和定期维护流程；复核来源代码与许可证，保留固定提交、适用范围和已识别缺陷。技能格式、相对引用、文件一致性及独立前向推演作为本次验证；未运行新增来源的应用或依赖，未复制它们的代码或资产。原有 CSS/JS/HTML 文件保持不变。

v2.1.1 更新上游 CSS 采用契约与动效来源说明：补充 `.scroll-fade-y/x` 的尺寸、溢出和降级要求，修正旧 data attribute 用法，记录颜色/时长令牌依赖，并区分客户端观测与社区自建弹簧参数。默认配色及 CSS/JS/HTML 资产保持原样。

v2.1.1 的历史格式、相对链接、许可证和文件一致性检查通过，并完成独立审查。上游固定提交的构建、类型检查和令牌引用检查通过；本地 Chromium 验证了渐隐起点/中点/终点、短内容、明暗气泡及按钮回弹的计算样式。基础预览已检查 1440 像素浅色与 390 像素深色，无整页横向溢出。其他交互不以该次预览检查替代完整验收。

v2.0.0 的历史验证：已在独立 Chrome 中检查 1440、390、320 像素的浅色和深色布局，基础预览、15 项进阶交互及清理行为通过。必要输入边界继续保留至少 3:1 的已测对比度。下载包经过文件完整性和离线运行检查。

Safari、真实手机、真实中文输入法、屏幕阅读器、iframe 跨界拖动和真实服务流式输出，需要在目标项目内另行验收。示例分栏的辅助技术数值文案为英文，正式中文产品采用时应本地化。

## 维护

维护流程见 [maintenance.md](docs/maintenance.md)：从官方资料、OCU 与其他相关开源实现筛选真实改进，核对代码、许可和证据后再更新。没有值得吸收的变化时不创建空版本；具体自动化安排由使用者自己的定时任务管理。

## 仓库结构

```text
skills/claude-style-ui/   # 可安装的完整技能
docs/preview.png         # 仓库说明截图
docs/maintenance.md      # 多来源研究、验证与发布流程
```

维护时以 `skills/claude-style-ui/` 为技能源文件目录。安装器只需下载该目录；README 和截图不属于技能运行依赖。
