# WorkBuddy 技能库 · 总导航

张老师（潍坊新起航教育）整理的 AI 技能（Skill）公开归档。**一个技能一个独立仓库**，这里只放索引，不重复存代码。

每个技能都可以直接给 WorkBuddy / Claude Code 等 AI 智能体安装使用：克隆到 `~/.codebuddy/skills/` 即可。

## 技能清单

| 技能 | 能干什么 | 仓库 | 安装命令 |
|---|---|---|---|
| **国家中小学智慧教育平台资源下载** v2.5.9 | 一句话下载国家中小学智慧教育平台的电子教材 PDF、课件 PPT、教学设计、学习任务单、课后练习、微课视频、公开课回放 | [smartedu-download-skill](https://github.com/wfxqh/smartedu-download-skill) | `git clone https://github.com/wfxqh/smartedu-download-skill.git ~/.codebuddy/skills/smartedu-download` |

## 怎么安装

```bash
git clone https://github.com/wfxqh/smartedu-download-skill.git ~/.codebuddy/skills/smartedu-download
```

装好之后：

1. 重新打开 WorkBuddy（或刷新技能列表）
2. 在对话框里输入 `/smartedu-download`，或者直接说需求，例如「帮我下载人教版二年级上册数学电子课本」

## 常见问题

- **电子教材**：公开资源，免登录直接下载（PDF，自动加章节书签）
- **课件 / 教学设计 / 学习任务单 / 课后练习 / 微课视频**：需要先在技能里登录一次国家中小学智慧教育平台账号
- 每节课对应 5 类资源：微课视频、课件 pptx、教学设计 docx、学习任务单 docx、课后练习 docx

## 版权与免责

- 技能脚本以 MIT 许可开源，**原作者署名保留在各仓库 LICENSE 中**（本仓库仅为整理与分发，非官方）
- 从平台下载的教材、课件、视频等，版权归人民教育出版社等原出版单位，**仅限个人学习与教学备课使用，不得用于商业用途或二次分发**
- 政策、考纲类信息请以官方发布为准

## 更新记录

- 2026-09-30：建立总导航，收录第 1 个技能（国家中小学智慧教育平台资源下载）
