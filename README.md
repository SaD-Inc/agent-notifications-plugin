# Agent Notifications

Let your AI reach you. Agent Notifications gives ChatGPT, Codex, Claude and Claude Code a way to
message you on iPhone or Telegram when work is done, when something changes, or when it needs
your decision. If something you own breaks, an urgent alert keeps ringing until you answer, for up to an hour.

Ask in plain words:

- "Message my phone when this task is done, with a short summary."
- "If you get stuck and need a decision from me, ping me on Telegram."
- "If this breaks, ring my phone until I answer."

## Install

- **Claude Code:**
  `/plugin install agent-notifications --marketplace SaD-Inc/agent-notifications-plugin`
- **Claude, ChatGPT and Codex:** add Agent Notifications from the app's directory, or follow
  [agentnotifications.app/connect](https://agentnotifications.app/connect).

The first time your AI uses it, you sign in with Apple or Google and choose where messages go:
the Agent Notifications iPhone app, Telegram, or both. Setup takes about a minute.

## What is in this plugin

- `.mcp.json`: the hosted server, `https://agentnotifications.app/mcp`. It has six tools:
  `check_connection`, `send_alert`, `check_alert`, `resolve_alert`, and for Telegram groups and
  channels the person shares with others, `list_shared_chats` and `post_to_chat`.
- `skills/agent-notifications`: when to send, how urgent to be, and how to handle setup.

The plugin holds no code or secrets; sign-in is OAuth in your browser.

## Links

[Website](https://agentnotifications.app) · [Support](https://agentnotifications.app/support) ·
[Privacy](https://agentnotifications.app/privacy) · [Terms](https://agentnotifications.app/terms)
