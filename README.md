# Celie Product Booklet

Celie 的个人产品设计宝典（Agent Skill），沉淀自高频产品实战、Demo 迭代与设计评审的完整方法论与微观工艺标准。按模块组织，支持渐进式披露按需加载，适用于从 0 到 1 构思产品方向、撰写 PRD、设计信息架构与核心交互、打磨 UI 视觉与 IP 融合、撰写 C 端微文案与双语内容、设计 AI 原生功能与轻量 UGC 流程，以及交付前体验扫雷评审。

## 目录结构

- [SKILL.md](./SKILL.md) — 主入口：十条宏观铁律、模块索引、交付前 10 秒快速自检与持续更新约定
- [references/01-product-strategy-and-loops.md](./references/01-product-strategy-and-loops.md) — 模块一：产品定位、核心闭环与商业化设计
- [references/02-information-architecture-and-subtraction.md](./references/02-information-architecture-and-subtraction.md) — 模块二：信息架构、导航秩序与「减法/收拢」法则
- [references/03-interaction-and-state-machines.md](./references/03-interaction-and-state-machines.md) — 模块三：核心交互、状态机、微反馈与零摩擦体验
- [references/04-visual-aesthetics-and-ip-craft.md](./references/04-visual-aesthetics-and-ip-craft.md) — 模块四：视觉审美、排版克制、媒体适配与 IP 融合工艺
- [references/05-copywriting-tone-and-i18n.md](./references/05-copywriting-tone-and-i18n.md) — 模块五：文案、微文案、情绪语气与双语规范
- [references/06-ai-native-features-and-ugc.md](./references/06-ai-native-features-and-ugc.md) — 模块六：AI 原生能力、多技能 Agent、记忆与轻量 UGC 设计
- [references/07-anti-patterns-and-correction-ledger.md](./references/07-anti-patterns-and-correction-ledger.md) — 模块七：高频踩坑与纠正反模式全录（Review 红线清单）
- [references/08-collectible-card-and-editorial-craft.md](./references/08-collectible-card-and-editorial-craft.md) — 模块八：内容拆卡、高收藏感数字藏卡与开放式排版变奏工艺

## 安装为全局 Skill

先克隆仓库到本机：

```bash
git clone https://github.com/rose-and-code/Celie-Product-Booklet.git ~/Documents/GitHub/Celie-Product-Booklet
```

再按使用的客户端软链到对应全局 Skill 目录：

**Antigravity（`~/.gemini/config/skills/`）：**

```bash
mkdir -p ~/.gemini/config/skills
ln -s ~/Documents/GitHub/Celie-Product-Booklet ~/.gemini/config/skills/celie-product-booklet
```

**Gemini CLI（`~/.gemini/skills/`）：**

```bash
mkdir -p ~/.gemini/skills
ln -s ~/Documents/GitHub/Celie-Product-Booklet ~/.gemini/skills/celie-product-booklet
```
