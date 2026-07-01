# 华为云成长中心任务 Skill

[English README](README.md)

这是一个用于华为云开发者成长中心的 Codex / CodeArts skill，目标页面是 <https://developer.huaweicloud.com/grow>。

它会通过真实浏览器和用户已有登录态，帮助智能体查看成长任务、完成安全合规的任务动作、验证任务状态，并汇总已完成、待同步、跳过和需要用户确认的事项。

## 能做什么

- 打开华为云开发者成长中心并确认登录状态。
- 读取任务卡片、积分、状态、截止时间和任务指南。
- 在页面允许时完成安全、免费、真实的任务动作。
- 遇到付费、危险、实名、隐私、安装或云资源操作时暂停确认。
- 默认用中文输出完成报告。

## 安全边界

这个 skill 默认保守执行。

它不会伪造任务完成、绕过平台校验、滥用积分系统、发布垃圾内容、编造个人信息、购买服务、修改支付/账单设置，也不会在未经确认的情况下创建或删除云资源。

如果任务需要登录、MFA、验证码、个人信息、单位/职位信息、软件安装、云资源创建或付费开通，智能体必须暂停并询问用户。

## 安装

通过 npx 安装：

```bash
npx skills add hu-qi/huawei-cloud-grow-task
```

或克隆到 Codex / CodeArts skills 目录：

```bash
git clone https://github.com/hu-qi/huawei-cloud-grow-task.git ~/.codex/skills/huawei-cloud-grow-task
```

也可以把本仓库目录复制到：

```text
~/.codex/skills/huawei-cloud-grow-task
```

## 使用

显式调用 skill：

```text
Use $huawei-cloud-grow-task to complete available Huawei Cloud Developer Grow tasks.
```

该 skill 需要能操作真实浏览器登录态的工具，例如 Chrome、内置 Browser、qweb、opencli-browser 或 computer-use。

## 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── README.md
├── README-zh.md
└── LICENSE
```

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
