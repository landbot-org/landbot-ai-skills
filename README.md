# Landbot for Claude, Codex and Cursor

Build website and WhatsApp chatbots for lead generation and customer support. Create a lead gen agent, book meetings, hand off to a shared inbox and plan WhatsApp broadcasts. Test your draft and publish when you’re ready.

[Try a website chatbot example](plugins/landbot/README.md#try-a-lead-generation-chatbot) or [explore booking, shared inbox handoff and WhatsApp broadcasting](plugins/landbot/README.md#what-else-can-you-build).

The `landbot` skill helps you finish a specific project: it tells you where the bot stands, offers the next step, and can offer to check back later if a step stays open. It follows current guidance from the Landbot MCP server. Examples include the following guides.

| Guide | What the agent learns from it |
|---|---|
| `build` | The order of a build, the bot to build when you just say "show me", where the blocks go on the canvas, and what the visitor's chat does that the block catalog does not say. |
| `look` | How to start from a Landbot template and adapt it to your business. |
| `style` | How to turn "make it look like our site / dark / like a form" into one Custom CSS block for the web chat, keep the visitor's Back button, and check the look where visitors get it. |
| `style-messaging`, `style-steps` | Two ready-made behaviours that go beyond CSS: a messaging-app chat (reply buttons inside the bubble, times, "typing…") and a step form (progress bar, "2 of 5", letter keys). They are Custom JS; the chat works without them. |
| `hand-back` | The yes to ask for before publishing, what to hand back (the builder link, the share URL and a plain description of the conversation), and how to try the bot on every branch. |

The guides live on the server and the agent reads them with the server's `get_guide` tool, so they change without a plugin update and reach every agent connected to the server, with or without this plugin.

You need a Landbot account and a supported app.

## Install

**Claude Chat and Cowork.** In Plugins, search for Landbot and add **AI Chatbot Builder by Landbot**. Open Connectors on its page and connect Landbot if prompted. Sign in to the intended workspace and start a new conversation. For repository installs, choose your app below.

**Claude desktop app, Code tab, no terminal.** Open **Plugins**, choose **Add marketplace**, paste `landbot-org/landbot-ai-skills`, then install **landbot**, and describe your bot in a new session in the Code tab. There the agent can open your chat in the app's built-in browser, beside the conversation, and talk to the published bot on every branch, at desktop and phone width. (Cowork runs the plugin too; it has no browser pane, and it is not tested end to end yet.)

**Claude Code (terminal).** Your agent can run these itself; you can also type them:

```bash
claude plugin marketplace add landbot-org/landbot-ai-skills
```

```bash
claude plugin install landbot@landbot-skills
```

Slash-command form, if you prefer typing inside Claude Code: `/plugin marketplace add landbot-org/landbot-ai-skills` then `/plugin install landbot@landbot-skills`.

**Codex (CLI or app).** Codex reads this repo as a plugin marketplace:

```bash
codex plugin marketplace add landbot-org/landbot-ai-skills
```

```bash
codex plugin add landbot@landbot-skills
```

Then connect the Landbot MCP server:

```bash
codex mcp add landbot --url https://mcp.landbot.io/mcp && codex mcp login landbot
```

Or copy the skill folder directly (works on every Codex version), and connect the server the same way:

```bash
git clone https://github.com/landbot-org/landbot-ai-skills && landbot-ai-skills/scripts/install.sh codex
```

**Cursor.** From your project root (`--global` puts it in `~/.cursor/skills/` for every project):

```bash
git clone https://github.com/landbot-org/landbot-ai-skills && landbot-ai-skills/scripts/install.sh cursor
```

Then add `https://mcp.landbot.io/mcp` as a remote MCP server in Cursor's MCP settings.

Ask the agent which version of the Landbot skill is running. This repository version answers `landbot 0.11.0`. The Claude directory may serve an earlier approved release while a newer one is under review. If you see two versions, check which installation you want to keep before removing a duplicate.

## Signing in

The first time the agent uses Landbot, your browser opens Landbot's sign-in and asks you to allow access. There is no token to copy: the agent acts as you, on your brand, with the access you allowed, and you can sign out from the agent (`/mcp` in Claude Code) at any time.

## First bot

> Build a website chatbot for my agency. Ask visitors about their project and company size. For companies with more than 50 people, ask for a work email and offer a call. Thank everyone else. Give me a test link and stop before publishing.

Try both paths. Ask for changes to the questions or the look of the chat. When you approve publication, the agent gives you the builder link and the share URL. For an existing bot, the agent asks before each change. Styling changes to a published web chat reach visitors the next time you publish.

## Embed

After publishing, open Share → Embed in the builder. Add the snippet to your chosen page, then check the chat there as a visitor. For WhatsApp broadcasting, prepare your reply bot here and send from [Landbot Campaigns](https://help.landbot.io/article/8fdv9gugrj-whats-app-campaigns).

## Updates

Claude Code and Codex fetch updates from this repo: `claude plugin update landbot@landbot-skills` or `codex plugin marketplace upgrade`. `install.sh` users run it again. The agent reads the server's guides and its live block catalog at run time, so a change to either on Landbot's side needs no update here. What changed in each version is on the [Releases](https://github.com/landbot-org/landbot-ai-skills/releases) page.

## Upgrading from 0.9

Since 0.10.0 the plugin has one skill, `landbot`, in place of `landbot-flows` and `landbot-style`: what those two taught now comes from the Landbot MCP server's guides. The plugin updates as usual. If you copied the skills with `install.sh`, run it again: it removes the two old folders.

## Upgrading from 0.4

Since 0.5.0 the plugin no longer uses the API token or the local state of earlier versions, and cannot remove them for you. The token cannot be rotated, so remove it:

```bash
security delete-generic-password -a "$USER" -s landbot-api-token   # macOS keychain
rm -rf ~/.landbot                                                  # drafts, backups and previews of 0.4
```

On Linux and WSL, also remove the `export LANDBOT_API_TOKEN=…` line from your shell profile.

## Where data goes

The agent talks to one Landbot host, `mcp.landbot.io`, which acts on your Landbot account with the access you allowed at sign-in.

## Privacy

What the plugin reads on your machine, stores and sends, and to whom, is set out in [PRIVACY.md](PRIVACY.md). What Landbot does with the data that reaches its services is covered by Landbot's [Privacy Policy](https://landbot.io/privacy-policy).

## Feedback

Open an issue here with the bot id and the step that failed.

## License

MIT, see `LICENSE`.
