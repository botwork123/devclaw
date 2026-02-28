# DevClaw Setup: Telegram + PR-First Workflow

## Yes/No upfront
- **Telegram still works**: yes.
- **PR-first enforcement**: yes (local hooks + workflow path).

## 1) Build + restart
From repo root (`~/git/devclaw`):

```bash
npm run build
openclaw gateway restart
```

Check logs:

```bash
openclaw logs
```

Expected registration line:

`DevClaw plugin registered (20 tools, 1 CLI command group, 1 service, 3 hooks)`

## 2) Register project
Use DevClaw `project_register` tool with:
- project name/slug
- repo path
- provider (`github` or `gitlab`)

## 3) Link Telegram chat
Use DevClaw `channel_link` tool:
- `channelId`: current Telegram chat id
- `project`: project slug/name from registration
- `channel`: `telegram`

## 4) PR-first behavior
- Developer flow should go through PR creation/detection + review approval.
- Keep review gate active in workflow (`toReview` path).
- Avoid direct-commit shortcuts in completion policy.

## 5) Local hard enforcement
If repo was created with updated `newproj`, it already has:
- `.githooks/pre-push`
- `core.hooksPath=.githooks`
- blocks direct push to `main|master|release`

Emergency override:

```bash
ALLOW_PROTECTED_PUSH=1 git push ...
```

## 6) Attachment hardening behavior
Attachment hook now requires explicit intent by default.
Message must include one of:
- `/attach #123`
- `/task_attach #123`
- `attach #123`

Passive `#123` + media will not auto-attach unless config disables this guard.

Config flag (plugin config):
- `attachmentSecurity.requireExplicitAttachCommand` (default: `true`)

## 7) Hardening changes that were applied
- GitLab attachment upload no longer exposes token via curl argv.
- GitLab temp upload filename sanitized.
- Attachment hook requires explicit attach intent by default.
- AGENTS.md refreshed to current structure/count.
