# 医学教育分层带教 Skill（medical-tutor）

一个面向医学学习与带教的 Agent Skill：以疾病章节为主线，按学习者层次调整深度，支持学习产物生成、操作/判读技能训练和继续医学教育（CME/CPD）活动设计。

当前版本：**v8**（2026-12-18）

## 能力范围

- **疾病与知识点讲解**：按疾病章节（流行病学、病因、机制、表现、诊断、治疗等）组织，层次只调整深度；单个知识点走短路径。
- **交互与测评**：讲解、互动带教、出题测评三种默认节奏；作答后给依据、反馈和复测安排。
- **学习产物**：学习指南/报告、思维导图、术语表、闪卡、测验、病例练习、操作与判读技能训练、音频稿、视频分镜/信息图脚本、幻灯片提纲。
- **操作与判读技能**：如脑电图接线与判读，拆模块示范、清单、错误辨析、模拟练习；明确文字/模拟练习不能判定真实操作合格。
- **CME/CPD 活动设计**：从实践差距 → 教育需求 → 可观察目标 → 教学活动 → 评估，区分本地证据与指南目标。
- **学习适配与延续**：可选导航卡、会话内状态更新、固定模板学习状态卡；Skill 本身按证据迭代。
- **来源与边界**：就近标注来源与版本，四级引用标签；原文打不开时标 `[待核验]`，不编造链接、DOI 或页码；不使用可识别患者信息。

## 仓库结构

```text
.
├── SKILL.md                  # Skill 入口（frontmatter + 行为规则）
├── agents/openai.yaml        # 界面显示名与简介
├── references/
│   ├── cme-activity-design.md
│   ├── learning-artifacts-notebooklm.md
│   ├── medical-education-design.md
│   ├── qa-eval.md            # 14 条回归测试场景
│   └── skill-training-workflow.md
└── docs/
    └── 医学教育_分层带教设计_20261218_v8.md   # 设计依据、试用轨迹与 v8 改动
```

## 安装

把本仓库克隆为 skills 目录下的 `medical-tutor` 文件夹，使 `SKILL.md` 位于目录根部：

```bash
# Codex
git clone https://github.com/ChaoChingchien/medical-tutor-skill.git ~/.codex/skills/medical-tutor

# Claude Code
git clone https://github.com/ChaoChingchien/medical-tutor-skill.git ~/.claude/skills/medical-tutor
```

Windows 对应路径一般是：

- `C:\Users\<用户名>\.codex\skills\medical-tutor`
- `C:\Users\<用户名>\.claude\skills\medical-tutor`

其他 Agent 运行时：将 `SKILL.md` 作为系统/技能指令加载，`references/` 按需读取。

## 使用示例

加载 Skill 后直接发问：

- “我想学习缺铁性贫血”
- “带我一步一步学睡眠障碍”
- “考考我缺铁性贫血”
- “给我缺铁性贫血的闪卡”
- “教我脑电图接线和判读”
- “给内科医师设计一场 60 分钟的缺铁性贫血继续教育活动”

更多场景与通过标准见 `references/qa-eval.md`。

## 版本与校验

- 版本：v8（2026-12-18），SKILL.md 约 13.9 KB。
- 使用 skill-creator 的 `quick_validate.py` 校验：`Skill is valid!`
- 结构校验只证明 Skill 格式有效，不代表教学效果已验证；医学结论请在每次使用前核对当前适用指南与原文。

## 说明

- 本仓库未附开源许可证；如需公开分发或再发布，请先添加 LICENSE。
- 内容用于医学教育与学习，不替代临床诊疗。