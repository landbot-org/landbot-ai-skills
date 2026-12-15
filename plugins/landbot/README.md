# AI Chatbot Builder by Landbot

Build website and WhatsApp chatbots for lead generation and customer support. Describe the conversation, try a draft in Landbot and publish when you’re ready. You can keep editing it in the Landbot builder.

## Try a lead generation chatbot

In Claude Chat or Cowork, open **Plugins**, search for Landbot and add **AI Chatbot Builder by Landbot**. Under **Connectors** on the plugin page, connect Landbot if prompted. Sign in to the workspace you want to use.

For a repository installation in Claude Code, run these two commands in order.

```text
/plugin marketplace add landbot-org/landbot-ai-skills
/plugin install landbot@landbot-skills
```

Start a new conversation and try this prompt. Sign in to your Landbot account when prompted.

> Build a website chatbot for my design agency. Ask visitors what they need and when they want to start. If they need a new website this month, ask for their email so our team can follow up. Otherwise, thank them and tell them we also take on smaller projects. Let me try it here if possible, or give me a test link. Stop before publishing.

Try “I need a new website this month.” The lead gen agent should ask for an email. Try “I need a logo next year.” It should thank you without asking for contact details. Use fictional answers.

## What else can you build?

These examples use fictional brands and sample data. The first two images are conversation mockups. The third is a preview captured from a Landbot demo.

### WhatsApp customer support at Wrenfold Outfitters

A shopper asks whether a jacket is ready to collect. The bot checks the sample order and offers directions or pickup instructions.

![Wrenfold Outfitters WhatsApp mockup showing a jacket ready at Maple Square, with directions and pickup details.](assets/wrenfold-whatsapp.png)

For live order updates, connect your store and verify the shopper before sharing order details. Test on your phone from the Landbot builder. Connect a WhatsApp number in Landbot before going live.

### Website lead qualification at Sumwick Ledger

A finance team spends days combining six companies’ figures in Excel. The chatbot asks how the team works today and offers a demo tailored to its reporting needs.

![Sumwick Ledger website mockup qualifying a finance team and offering a demo or another question.](assets/sumwick-website.png)

Connect Calendly in Landbot to offer available meeting times on your website.

### Home insurance quotes at Hearthmoor

A visitor chooses a flat or a house to start a quote. Try asking Claude to add a third property type and change the next question based on the answer.

![Hearthmoor home insurance demo with illustrated choices for a flat or a house and a sample monthly price.](assets/hearthmoor-home-insurance.png)

### More ideas to try

- **Shared inbox.** Route customer support questions to a teammate with [Human Takeover](https://help.landbot.io/article/8rr1lgyrnj-human-takeover-lite-experiment). Check what happens when nobody is available.
- **WhatsApp broadcasting.** Plan a message for opted-in subscribers and build a bot to handle replies. Choose the audience and approved template, then send from [Landbot Campaigns](https://help.landbot.io/article/8fdv9gugrj-whats-app-campaigns). The plugin cannot send broadcasts.
- **WhatsApp chatbot.** Ask customers which product they need help with, then route them to the right team. Test on your phone from the Landbot builder. Connect a WhatsApp number in Landbot before going live.
- **Forms and surveys.** Ask one question at a time, show progress and tailor follow-up questions to each answer.
- **Website styling.** Ask the plugin to match your site's colors or make the web chat look like a step-by-step form.

## Test and publish

For a website bot, ask for a test link or preview the conversation in chat if your app supports interactive MCP Apps. For WhatsApp, use your phone. The plugin asks for permission before deploying a test or publishing unless you already requested that action for that bot.

Once you publish a website bot, you can share its link or embed it on your site. In the Claude desktop app's Code tab, you can also ask Claude to try each branch of the published web chat at desktop and phone widths.

## The skill and the guides

The `landbot` skill uses the connected Landbot MCP server. It reads the current guides for building a flow, adapting a template, styling the web chat, testing and publishing. Changes to the server's guides reach the plugin without reinstalling it.

## Where it runs

The plugin is available in Claude Chat, Cowork and Claude Code. Available features depend on your plan, workspace settings and client. For Codex and Cursor, see the [installation instructions](https://github.com/landbot-org/landbot-ai-skills#install).

## What the agent will and will not do

- A new bot stays in draft until you authorize publishing. For a bot you already had, the plugin asks before every change.
- On a published bot, changes to the web chat's look go to the bot's draft, and reach visitors the next time the bot is published.
- It acts only with the access you allowed at sign-in, and you can sign out at any time.

## Where data goes

The agent talks to one Landbot host, **mcp.landbot.io**, which acts on your Landbot account with the access you allowed. See the repository’s [security policy](https://github.com/landbot-org/landbot-ai-skills/blob/main/SECURITY.md) for details.

Privacy: what the plugin reads on your machine, stores and sends is set out in the plugin's [Privacy policy](https://github.com/landbot-org/landbot-ai-skills/blob/main/PRIVACY.md). What Landbot does with the data that reaches its services is covered by Landbot's [Privacy Policy](https://landbot.io/privacy-policy).

## Docs and support

Install steps for Claude Code, the Claude desktop app, Codex and Cursor, updates and the changelog: https://github.com/landbot-org/landbot-ai-skills. For public issues, describe the failed step without private links, identifiers or customer data. Security reports go through the repository's private vulnerability reporting or to security@landbot.io.

License: MIT.
