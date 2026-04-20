# nihaixia — 倪海厦辨证论治 Skill for Claude Code

基于倪海厦《人纪》系列的经方辨证操作系统。输入症状，按六经辨证框架推导病位、病性，最终落到经方选方。

## 触发方式

描述症状，或直接调用 `/nihaixia`：

- 「最近手脚冰冷，整天想睡」
- 「经前胸胀、有血块，这是什么证？」
- 「便秘，应该用什么方？」
- 「倪师怎么看少阴病？」

## 核心逻辑

```
症状描述
    ↓
阴阳总判（手脚温度 / 小便颜色 / 口渴与否）
    ↓
六经定位（太阳 → 阳明 → 少阳 → 太阴 → 少阴 → 厥阴）
    ↓
八纲定性（寒 / 热 / 虚 / 实）
    ↓
经方选方
```

**铁律**：先辨证，不先出方。倪师原话：「开口动手便错。」

## 文件结构

```
nihaixia/
├── SKILL.md                              # 主框架：六经辨证完整逻辑
└── references/
    ├── bianzheng-decision-tree.md        # 辨证决策树（快速定位）
    ├── jingfang-index.md                 # 经方索引（药量参考）
    └── unresolved-questions.md           # 待补充内容清单（P0/P1/P2）
```

## 知识库（NotebookLM）

Skill 配套三个 NotebookLM notebook，作为活体参考文献：

| Notebook | 内容 |
|---|---|
| 《黄帝内经》倪海厦注释版 | 脏腑理论、阴阳基础、倪师原文解说 |
| 视频倪海厦《黄帝内经》 | 倪师口述细节、临床举例 |
| Ni Haixia's Heavenly Discipline | 临床规范、具体病案 |

> ⚠️ **2026-04 状态**：`notebooklm ask` CLI 因 Google API 变更暂时失效（HTTP 400）。需查库时请在 [notebooklm.google.com](https://notebooklm.google.com) 网页操作。

## 覆盖范围

- ✅ 六经辨证（太阳 / 阳明 / 少阳 / 太阴 / 少阴 / 厥阴）
- ✅ 阴阳八纲总判
- ✅ 脉诊简化版（浮沉迟数四脉）
- ✅ 常用经方 20+ 首（含药量）
- ✅ 易混淆证型鉴别对照表
- ⚠️ 腹诊、金匮杂病、针灸配合——待补充（见 `unresolved-questions.md`）

## 安装

```bash
cd ~/.claude/skills
git clone https://github.com/Ref96/nihaixia.git
```

重启 Claude Code 后生效，使用 `/nihaixia` 触发。

## 免责声明

辨证分析仅供学习参考，不构成医疗建议。用药须经执业医师。
