# Watta: AI Coding Agent & Chats

Build features, fix bugs, and refactor across files in your editor. Choose your AI model and work through one Watta account — no separate provider API keys.

**Latest release:** [0.19.56](https://github.com/srknlabs/watta_ai_ide_extension/releases/tag/v0.19.56) · [Changelog](CHANGELOG.md)

[Install from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=watta-ai.watta-ai-vscode) · [Install from Open VSX](https://open-vsx.org/extension/watta-ai/watta-ai-vscode)

**[Create your Watta account](https://watta.io/register?utm_source=extension_readme&utm_medium=referral&utm_campaign=ide_onboarding)** · [Setup guide](https://watta.io/docs/ide/watta-extension) · [Pricing](https://watta.io/pricing)

**Agent mode is available on Free, Starter, Pro, and Max.** Workspace tools require a compatible model with tool calling. Free accounts can use eligible free models with their included Energy. Check the model picker for current access, pricing, and available tools.

[![Selecting Claude Fable 5.2 in Watta and following the agent as it fixes duplicate orders and runs tests](assets/agent.gif)](https://watta.io/apps/vscode/screenshots/20261206-agent/agent.gif)

*Illustrative demo using a sample project.*

## Get started

1. Install the extension and open a project.
2. Open **Watta** in the Activity Bar, select **Connect Watta.io**, and sign in through your browser.
3. Choose a model and mode, then describe your task. Attach a file or folder to focus the context.

Try in Agent mode: **“Find why this test fails and fix the cause.”**

## What you can do

- **Ask** — chat with your chosen model, explain code, and understand errors.
- **Plan** — investigate the project with read-only tools and work out an approach before editing.
- **Agent** — generate code, edit multiple files, debug, refactor, review code, and run tests.
- **MCP & browser tools** — connect external tools and inspect web pages through **Watta: MCP & Browser Tools**. Choose **Add MCP server by URL** or **Try Microsoft Learn** to test a public server with an example prompt.

## Long-running tasks

During a local agent run, press Enter to clarify the task. The agent finishes the current operation and considers the update before starting another. Use the send menu to queue a separate task. Reopen the chat after a restart to review saved requests and run them when ready.

Temporary model errors can trigger two retries per step, up to three retries per run. Truncated text can continue twice. Extra model calls may use credits. Stop cancels recovery. If the configured step limit is reached, use Continue.

Use **Watta.io: Edit Project Memory** in the Command Palette for project preferences shared across local agent chats. Clear the field to forget the note. Do not include secrets.

## Inline code completion

Inline suggestions are **off by default**. Sign in, select an eligible chat model, and click **Watta** in the status bar to enable them. Press **Tab** to accept a suggestion.

Completion uses **Watta Fim**, independently of the eligible chat model you select. Successful suggestions consume **Energy or wallet credits**. Inline completion is unavailable while a free chat model is selected.

## Your control & privacy

In a trusted workspace, choose **Always allow** for local agent network requests. Disable Full access or reset approvals to clear this choice.

Review file edits and accept or revert them. Restore the latest local checkpoint when needed. Watta Work file proposals wait for approval and remain available after reloading VS Code.

When the agent asks to open a page, choose **Allow once**, **Always allow**, or **Skip**. **Always allow** remembers navigation for the same origin (scheme, host, and port) in the current workspace, including after restarting VS Code. Navigation to a different origin, clicks, form input, and MCP actions still require separate approval. Browser navigation requested from Watta Work asks for approval each time.

Terminal commands have their own workspace approval. To clear remembered approvals, open the Command Palette and run **Watta.io: Reset Workspace Approvals**.

Requests may send your prompt and relevant project context, including code and file paths, to Watta.io. Usage measurements respect VS Code telemetry settings and can be disabled with `wattaAi.telemetry.enabled`.

**Requirements:** VS Code 1.90+ or a compatible editor, a Watta account, and an internet connection. Workspace tools need a trusted project. Browser tools require Chrome on the machine running the extension.

[Documentation](https://watta.io/docs/ide/watta-extension) · [Support](https://watta.io/contact) · [Privacy](https://watta.io/privacy) · [Terms](https://watta.io/terms)

## GitHub downloads

Download tested VSIX builds from [GitHub Releases](https://github.com/srknlabs/watta_ai_ide_extension/releases). This repository is the public product page and release channel. The extension source code is proprietary and is not published here. All rights reserved © 2026 Watta.io.
