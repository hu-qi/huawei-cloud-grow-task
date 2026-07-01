# Huawei Cloud Grow Task Skill

[中文说明](README-zh.md)

A Codex / CodeArts skill for working through Huawei Cloud Developer Growth Center tasks at <https://developer.huaweicloud.com/grow> with a real logged-in browser session.

The skill helps an agent inspect available growth tasks, complete safe and legitimate actions, verify task status, and report completed, pending, skipped, and user-confirmation-required items.

## What It Does

- Opens Huawei Cloud Developer Growth Center in a browser with the user's account session.
- Reads visible task cards, point values, status labels, deadlines, and task guides.
- Completes safe free tasks when the task UI allows it.
- Stops before paid, destructive, identity-sensitive, install, or privacy-sensitive actions.
- Reports final task status in Chinese by default.

## Safety Boundaries

This skill is intentionally conservative.

It does not fake completion, bypass platform checks, abuse point systems, spam community content, submit invented personal information, purchase services, change billing/payment settings, or create/delete cloud resources without explicit approval.

If a task requires login, MFA, CAPTCHA, personal data, employer/job information, software installation, cloud resource creation, or paid service activation, the agent must pause and ask the user.

## Installation

Install via npx:

```bash
npx skills add hu-qi/huawei-cloud-grow-task
```

Or clone this repository into your Codex / CodeArts skills directory:

```bash
git clone https://github.com/hu-qi/huawei-cloud-grow-task.git ~/.codex/skills/huawei-cloud-grow-task
```

Or copy the repository folder into:

```text
~/.codex/skills/huawei-cloud-grow-task
```

## Usage

Invoke the skill explicitly:

```text
Use $huawei-cloud-grow-task to complete available Huawei Cloud Developer Grow tasks.
```

The agent should use a real browser-control tool with the user's existing login state, such as Chrome, in-app Browser, qweb, opencli-browser, or computer-use.

## Repository Layout

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── README.md
├── README-zh.md
└── LICENSE
```

## License

MIT License. See [LICENSE](LICENSE).
