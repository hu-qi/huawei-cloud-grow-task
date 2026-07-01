---
name: huawei-cloud-grow-task
description: Complete Huawei Cloud Developer Growth Center tasks at https://developer.huaweicloud.com/grow using a logged-in browser session. Use when the user asks Codex / CodeArts to autonomously complete, inspect, claim, verify, or report Huawei Cloud developer growth tasks, points tasks, learning tasks, CodeArts tasks, certification tasks, or activity tasks on the Huawei Cloud developer grow portal.
---

# Huawei Cloud Grow Task

## Overview

Use this skill to drive a real browser through Huawei Cloud Developer Growth Center tasks end to end: open the task center, identify available tasks, complete allowed actions, verify completion state, and report what changed.

Work only with the user's legitimate Huawei Cloud account and visible task UI. Do not fake task completion, bypass checks, abuse point systems, create spam content, or perform paid/risky account operations without explicit user approval.

## Required Tools

Prefer a real browser-control tool with the user's existing login state, such as Chrome, in-app Browser, qweb, opencli-browser, or computer-use. The page is a JavaScript app, so static HTTP fetches are insufficient for task completion.

If the user is not logged in, open the login page and ask the user to complete authentication manually. Never request, store, or type passwords, SMS codes, MFA codes, access keys, or enterprise secrets.

## Workflow

1. Open `https://developer.huaweicloud.com/grow` in a real browser and wait for the Growth Center app to finish rendering.
2. Confirm login state. If login is required, pause for the user to authenticate, then resume from the Growth Center page.
3. Inspect task categories, visible task cards, status labels, point values, deadlines, and action buttons.
4. Build a short task queue from tasks whose actions are safe and free. Prefer incomplete tasks with buttons like `去完成`, `立即完成`, `开始学习`, `去认证`, `去体验`, `领取`, or `签到`.
5. For each task, open it from the task card, follow the task's own instructions, and complete the real underlying activity.
6. Return to the Growth Center after each task and refresh or re-open the task list until the status changes to completed, claimed, or pending review.
7. Record task name, original state, action taken, final state, and any evidence such as visible completion text, point changes, or confirmation messages.

## Task Handling Rules

- Complete reading, learning, quiz, sign-in, profile, trial, forum, documentation, tutorial, and free console-experience tasks when the UI allows them.
- For quizzes or certifications, answer based on the shown learning material or public documentation. Do not guess blindly; research the relevant Huawei Cloud documentation when needed.
- For tasks that require creating cloud resources, choose free-tier or zero-cost options only when the UI clearly indicates no charge. Stop and ask before enabling billing, ordering paid products, binding payment methods, buying packages, changing IAM/security settings, or deleting user data.
- For community, comment, feedback, or post tasks, write truthful, non-spam content that reflects the user's request or the actual material. Ask for user input if a personal opinion, identity, phone number, company, or confidential project detail is required.
- For tasks requiring downloads or local installs, explain the local change and ask before installing software, browser extensions, CLIs, SDKs, or system components.
- For tasks marked `审核中`, `待审核`, `已完成`, `已领取`, or equivalent, do not repeat the underlying action unless the task card explicitly says it can be repeated.

## Navigation Tactics

- After clicking a task action, expect redirects to Huawei Cloud documentation, console, developer activity pages, CodeArts pages, or new tabs.
- Keep the original Growth Center tab available. If a task opens a new tab, complete the task there, then return to the Growth Center tab for verification.
- When a page has lazy-loaded task cards, scroll through the full task list before deciding there are no more tasks.
- When completion is delayed, refresh the Growth Center once, wait briefly, and check again. If still unchanged, mark the task as `pending verification` instead of repeating it aggressively.
- Prefer visible UI state over network internals. Use network inspection only to understand blocked rendering or failed completion checks.

## Completion Report

End with a concise report in Chinese unless the user requested another language:

- `已完成`: tasks completed or claimed successfully.
- `待审核/待同步`: tasks that appear submitted but not yet credited.
- `跳过`: tasks skipped, with the reason such as paid operation, needs user identity, needs install, blocked by login, already complete, or unclear requirement.
- `风险/需要你确认`: any action that requires explicit user approval before proceeding.

If no task can be completed, report the blocking condition and the next concrete user action.
