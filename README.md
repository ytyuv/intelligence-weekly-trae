# Intelligence Weekly - AI Agent 赛道监测

基于 Trae 构建的行业情报周报项目，用于沉淀 AI Agent 赛道公开信息检索、交叉验证、截图取证、Markdown 报告、电脑端 HTML 展示页和移动端单文件 HTML 展示页。

![Report Preview](./outputs/preview.png)

## 项目简介

本项目旨在解决 AI 行业信息过载、人工搜集周报耗时费力的问题。通过定制“行业情报官”智能体，利用 Trae 的 MCP 工具链（Sequential Thinking, Tavily, Puppeteer），实现了对国内头部 AI 厂商动态的自动化追踪。

本期样例聚焦 2026.07.08-07.15 国内 AI Agent 赛道，监控对象包括字节跳动 (Coze)、腾讯 (元器)、阿里巴巴 (百炼)。

## 核心亮点

1. **反幻觉机制**：在 Prompt 中设置“监控缺口”规则。当未检索到特定厂商本周重大更新时，报告如实说明，不用旧消息冒充新动态。
2. **证据链完整**：核心事件保留公开来源链接，并将关键网页截图沉淀到 `imgs/`。
3. **多格式输出**：同时生成深度报告、高管简报、电脑端 HTML 展示页、移动端单文件 HTML 展示页和封面预览图。
4. **可复用结构**：`prompts/system_prompt.md` 可作为下一期周报的核心驱动 Prompt。

## 技术栈

- **Agent 平台**：Trae
- **检索与取证**：公开网页搜索、WebFetch、浏览器截图
- **前端展示**：HTML5、Tailwind CSS CDN、Base64 图片内嵌移动端单文件页
- **文档格式**：Markdown

## 文件结构

```text
intelligence-weekly-trae/
├── outputs/
│ ├── detail.md # 详细分析报告，包含事件、来源链接、截图引用和影响分析
│ ├── summary.md # 高管简报，500 字以内，适合快速阅读
│ ├── report.html # 电脑端可视化 HTML 报告，依赖 ../imgs/ 图片目录
│ ├── report_mobile_standalone.html # 移动端单文件 HTML 报告，截图已内嵌，适合单独分享
│ └── preview.png # 报告封面图
├── imgs/ # 网页截图证据
├── prompts/
│ └── system_prompt.md # 核心驱动 Prompt
└── README.md # 项目说明文档 (当前文件)
```

## 运行示例

本期关键发现：

- **字节**：收缩拟人化智能体，强化工作型 Agent 协作。
- **腾讯**：元宝打通京东生态，验证对话内购物闭环。
- **阿里**：百炼 GLM-5.2 Fast mode 降价 20%，开启成本竞争。

打开方式：

- 电脑端：双击 `outputs/report.html` 查看可视化报告。
- 移动端或单文件分享：打开 `outputs/report_mobile_standalone.html`，四张截图已内嵌，不依赖外部图片路径。
- 阅读 `outputs/detail.md` 查看完整证据链和分析。
- 阅读 `outputs/summary.md` 获取 500 字以内高管简报。

## 如何跑下一期周报

本项目已沉淀为可复用模板。生成新一期周报有三种方式：

### 方式一：直接对我说（最推荐）

下次需要新周报时，直接给我发类似这样的消息：

> "跑一下 7.15-7.22 的 AI Agent 周报"

我会自动：
1. 读取 `prompts/system_prompt.md` 模板
2. 把 `{{WEEK_START}}` / `{{WEEK_END}}` 替换为新日期
3. 执行搜索、取证、截图、报告生成的完整流程
4. 输出到 `outputs/` 和 `imgs/`
5. 同步生成电脑端 `report.html` 和移动端 `report_mobile_standalone.html`

### 方式二：修改 Prompt 后让我执行

如果你需要调整监控厂商或输出格式：

1. 打开 `prompts/system_prompt.md`
2. 修改 `{{WEEK_START}}` / `{{WEEK_END}}` 为实际日期
3. 按需增删监控厂商
4. 把修改后的 Prompt 发给我，说"按这个 Prompt 执行"

### 方式三：全自动定时（可选）

如果你希望每周一早上自动收到周报，我可以设置一个定时任务。需要的话告诉我：
- 每周几、几点执行
- 监控日期范围（如"每周一跑上周一到周日"）

> 注意：定时任务会在后台自动运行，不需要你手动触发。

---

## 应用场景

- 竞品动态追踪
- 投资情报分析
- 产品运营周报自动化
- 行业信息监测模板复用
