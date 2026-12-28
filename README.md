# 提示词档案 · Prompt Studio & 增强提示词库

本仓库收录了 **提示词增强工坊（Prompt Studio）** 独立 Web 应用，以及由该应用生成的多场景结构化增强提示词库。

## 仓库结构

```text
.
├── prompt-studio-app/
│   └── index.html                              # 提示词增强工坊（单文件零依赖，可直接本地或 GitHub Pages 打开）
└── prompts/
    ├── README.md                               # 增强提示词目录索引
    ├── 01-xiaohongshu-workplace-ai.md          # 小红书干货（CO-STAR 框架）
    ├── 02-weekly-report-executive.md           # 周报向上汇报（CRISPE 框架）
    ├── 03-code-refactor-payment-state.md       # 代码重构审查（XML 结构化框架）
    ├── 04-product-prd-subscription-tracker.md  # 产品需求 PRD（CRISPE 框架）
    ├── 05-feynman-explainer-api-context.md     # 通俗科普解释（RTF 精炼框架）
    └── 06-career-decision-bigtech-vs-startup.md # 深度决策分析（CoT + 示例框架）
```

## 提示词增强工坊（Prompt Studio）

输入你的**原始想法**与**预期目的**，应用会自动识别所属专业场景（写作与文案、编程与架构、产品与商业、学习与科普、调研与决策分析、创意与策划、图像与视觉设计、通用深度推理），并生成结构化、高执行力的增强型提示词。

### 核心特性
- **五大经典框架随时切换**：CRISPE 完整、XML 结构化、CO-STAR 深度、RTF 精炼、CoT + 示例。
- **精细化增强控制**：支持精简 / 标准 / 深度三档力度、多语气/输出形态/中英文语言切换，以及思维链（CoT）、缺失信息先反问、输出前自检、Few-Shot 示例槽开关。
- **五维质量诊断与对比**：实时对比增强前后的角色清晰、目标对齐、执行路径、约束护栏、格式可控评分，支持在线微调、一键复制与单条导出 `.md`。
- **完整提示词存储库**：支持为生成的增强提示词自定义标题、归档分类、标签与备注并持久存储到本地提示词库（与临时生成历史隔离），支持分类筛选、全文检索、修改自动同步、JSON 备份导入导出、全部提示词汇总导出 `.md`，以及可选的 **GitHub 仓库直存**（一键提交到本仓库 `prompts/` 目录）。
- **零依赖开箱即用**：内置浅色/深色主题自动适配与手动切换，双击打开 `prompt-studio-app/index.html` 即可离线运行。

### 快速使用
1. **本地使用**：克隆或下载仓库后，直接在浏览器打开 [`prompt-studio-app/index.html`](./prompt-studio-app/index.html)。
2. **部署为在线页（GitHub Pages）**：在仓库 `Settings → Pages` 中启用 `main` 分支根目录，访问 `.../prompt-studio-app/` 即可在线使用。
3. **浏览提示词库**：查看 [`prompts/README.md`](./prompts/README.md) 获取全部预设场景的增强型提示词模板。
