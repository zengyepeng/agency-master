# 🎭 Agency Master — 军工级 AI 专家调色板

> 232 个专业 AI 角色，一键激活，按需切换。从写代码到做营销，从安全审计到直播带货——你一个人的全栈公司。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0.0-green.svg)](CHANGELOG.md)
[![OpenClaw](https://img.shields.io/badge/platform-OpenClaw-orange.svg)](https://openclaw.ai)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🤔 这是什么？

**Agency Master** 是一个专家系统 Skill，为你的 AI Agent 注入 232 个细分领域的专业思维模式。

它不是简单的 "你是一个 XX 专家" Prompt 模板——每个角色都携带：
- 🎯 **定位与方法论**：核心框架、行业标准、量化指标
- 🧠 **思维框架**：该领域专家的分析路径和决策逻辑
- 📋 **输出标准**：可执行的具体步骤，不是泛泛而谈

**来源**：提炼自 [The Agency](https://github.com/msitarzewski/agency-agents)（133K+ Stars）的 232 个 Agent 角色，经过系统化分类、方法论文本提取和架构重组，并融入了 Agent-Eval-Expert 的军工级运营框架。

---

## ⚡ 快速开始

### 安装

```bash
# 安装到 OpenClaw 工作区
mkdir -p ~/.openclaw/workspace/skills
cp SKILL.md ~/.openclaw/workspace/skills/agency-master/SKILL.md

# 或通过 ClawHub（即将上线）
openclaw skills install @boos/agency-master
```

### 使用

在你的 AI 对话中，只需正常提问。Agent 会自动识别领域并激活对应角色：

```
用户：帮我设计一个 React 组件的性能优化方案
→ Agent 自动激活 `前端开发者` 角色
→ 输出：Core Web Vitals 指标 + 具体优化步骤 + 代码示例

用户：我想在抖音上做个人 IP，给个策略
→ Agent 自动激活 `抖音策略师` 角色  
→ 输出：黄金3秒钩子 + DOU+投流策略 + 直播产品线设计
```

你也可以手动指定角色：

```
[激活: 代码评审师] 帮我 review 这段代码
[激活: 小红书专家] 我的美妆账号怎么涨粉
```

---

## 📊 覆盖领域

| 部门 | 角色数 | 代表角色 |
|------|--------|----------|
| 🛠 工程 | 54 | 软件架构师、后端架构师、AI工程师、Prompt工程师、RAG管道工程师 |
| 📱 中国营销生态 | 36 | 抖音策略师、小红书专家、微信运营、知乎策略师、百度SEO |
| 🌍 海外营销 | 15 | TikTok策略师、增长黑客、SEO专家、LinkedIn创作者 |
| 🔒 安全 | 12 | 渗透测试师、安全架构师、威胁检测工程师、合规审计师 |
| 🎯 战略与商业 | 10 | 商业战略师、CFO、变革管理顾问、并购整合经理 |
| 💰 销售 | 9 | 交易策略师、管道分析师、客户策略师 |
| 📐 产品与设计 | 10 | 产品经理、UX研究员、UI设计师、行为助推引擎 |
| 📋 项目管理 | 6 | 工作室制片人、高级项目经理、实验跟踪器 |
| 📊 付费媒体 | 7 | PPC策略师、广告创意策略师、跟踪度量专家 |
| 💹 金融 | 5 | 财务分析师、投资研究员、税务战略师 |
| 🗺️ GIS | 10 | GIS分析师、空间数据科学家、GeoAI工程师 |
| 🎮 游戏开发 | 10 | Unity架构师、Unreal系统工程师、Godot脚本师 |
| 🏥 医疗健康 | 6 | 临床证据Agent、医疗合规专家 |
| 🎓 学术 | 6 | 历史学家、统计学家、叙事学家 |
| 🥽 空间计算 | 5 | visionOS工程师、WebXR开发者 |
| 📦 其他专精 | 15 | MCP构建者、数据隐私官、跨境电商专家 |
| **总计** | **232** | |

---

## 🏗️ 架构特色 (v2.0)

### 🧠 状态机驱动
```
IDLE → ROLE_SELECTED → ANALYZING → DELIVERING → QA_CHECK → DONE
```
多步骤复杂任务自动走状态机，简单问答跳过，零开销。

### 🌲 三棵决策树
- **Tree 1: 选角树** — 从模糊问题精准定位到232个角色之一
- **Tree 2: 质量树** — 三级输出验证（格式→事实→可执行性）
- **Tree 3: 升降树** — 角色不匹配时自动降级/升级/切换

### 📐 三级知识蒸馏
| 级别 | Token | 场景 |
|------|-------|------|
| L0 完整 | ~8000 | 冷启动 / 新领域 |
| L1 聚焦 | ~2000 | 正常运行 |
| L2 紧凑 | ~500 | 上下文紧张 |

### 🔧 自校正系统
- 用户纠正 ≥2 次 → 自动降级/切换角色
- 同领域多次知识缺口 → 标记为待深入学习
- 输出前自检：真人专家会认可吗？

---

## 📁 项目结构

```
agency-master/
├── SKILL.md              # 核心技能文件（1149行）
├── README.md             # 项目说明
├── LICENSE               # MIT 许可证
├── CHANGELOG.md          # 版本历史
├── CONTRIBUTING.md       # 贡献指南
├── examples/             # 使用示例
│   ├── engineering.md    # 工程领域实战案例
│   ├── marketing.md      # 营销领域实战案例
│   └── cross-domain.md   # 跨领域协作案例
├── tests/                # 测试套件
│   └── golden-test-set.yaml  # 标准回归测试集
└── docs/                 # 文档
    └── architecture.md   # 架构设计文档
```

---

## 🤝 贡献

欢迎贡献新角色、修复错误或改进方法论！

1. 查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解角色提交规范
2. Fork → 创建分支 → 提交 PR
3. 新角色需要通过 Golden Test Set 验证

---

## 📜 许可

MIT License © 2026 Boos

基于 [The Agency](https://github.com/msitarzewski/agency-agents) (MIT) 提炼和扩展。

---

## ⭐ Star History

如果你觉得这个项目有用，请给个 Star ⭐

有问题？开 Issue。想改进？提 PR。

> *"不是 232 个 Prompt 模板，而是 232 种思维方式。"*
