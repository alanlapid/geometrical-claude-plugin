# Geometrical

Geometrical gives Claude your work memory and the next best options for the decisions in your inbox. This plugin is
made of text files only: skills, three slash commands and one small hook. It requires the Geometrical app for macOS
(https://thegeometrical.com), which keeps your memory on your Mac and serves it to Claude through a local MCP server.
Without the app the Geometrical tools are missing; the setup skill explains what Claude does then.

**Requires the Geometrical macOS app; demo mode available, no mailbox needed.** To try it without a mailbox, click "Try with sample data" in the setup window or run `geometrical demo start`.

## First run: "Open Anyway"

Geometrical is not notarized by Apple yet. If macOS blocks the installer or the app the first time, open System Settings > Privacy & Security,
scroll down to Security, and click "Open Anyway" next to the blocked item; then confirm with your password or Touch ID.

## Exporting your data

The `export` tool and the settings page write a plain, readable file with no protection: it holds all of your content, as stored, not redacted, saved in the
exports folder of Geometrical on your Mac. Keep it somewhere safe.

## Tool permissions

If Claude Desktop asks you to approve Geometrical tool calls, we recommend setting the "Read-only tools" group (`context`, `search`, `why`,
`next_options`, `active_role`, `status`) to "Always allow" in the extension's tool permissions, and leaving the "Write/delete tools" group
(`remember`, `record_decision`, `record_outcome`, `set_criterion`, `export`, the tools that change your memory) on "Needs approval". Note that in
Claude Desktop's Auto mode, Claude may act without asking even for tools set to "Needs approval".

## Where it works

- Claude Cowork, in a session that runs on your computer: the Geometrical tools come from a local MCP server that the app
  registers in Claude Desktop (checked on a real run).
- Claude Code: the skills and commands load, but the app does not register its tools there; add the local connector yourself.
- Not on claude.ai in the browser, and not in a cloud session: there the local tools do not exist.
- Hooks are not run in plain chat. Without them, the skills and the three commands still tell Claude when to call
  `context` and `remember`.

## What the hook does

- Before answering, a hook adds one sentence asking Claude to call the Geometrical tool `context` with your message.
- The hook is the only one in the plugin. It saves nothing by itself.
- Claude saves something with `remember` only when you state a decision, a criterion or a work fact, or when you ask
  it to.
- The switch is in the app, not in the plugin: the Geometrical app on your Mac decides. While you have Pause on in the
  app's settings page, `remember` saves nothing and tells Claude it is paused. Hooks may run on a remote machine in
  Cowork, so a plugin setting could not control what is saved on your Mac.
- The hook reads no files or environment variables and makes no network connection.

## What data leaves your Mac

- The plugin itself sends nothing.
- The app reads your mail from your own provider over IMAP and downloads its name-detection model from Hugging Face
  (huggingface.co, which sees your IP address during the download). It is designed to make no other network connection.
- Claude receives what the Geometrical tools return for the request, after a generic PII filter that may miss some
  personal data. Names of people are replaced by placeholders. This happens when the name model is available; if it is not,
  names are not replaced.
- Geometrical keeps its memory only on your Mac. This does not mean nothing you say leaves it: your Cowork or Claude
  Code conversation is processed by Claude in the cloud with or without Geometrical, and what the Geometrical tools
  return becomes part of that conversation.
- Text you ask Claude to remember: Geometrical stores it on your Mac. The plugin itself does not write to Claude's
  native memory.

## What it adds

- Skill `geometrical-memory`: when to read memory (`context`) and when to save (`remember`).
- Skill `next-best-options`: how to present options, percentages and intervals without overstating them.
- Skill `setup`: what to do when the Geometrical tools are missing.
- Commands `/geometrical:next`, `/geometrical:why`, `/geometrical:status`.

Geometrical is limited to work matters by design: it does not infer emotions or personal roles, and it excludes
special-category data.

## Support

Support, including security issues: https://thegeometrical.com/support, or write to [hello@thegeometrical.com](mailto:hello@thegeometrical.com).

Usage examples on the demo dataset: [EXAMPLES.md](EXAMPLES.md)

## Privacy and contact

Website: https://thegeometrical.com. Privacy policy: https://thegeometrical.com/privacy. Support (including security concerns): https://thegeometrical.com/support, or write to [hello@thegeometrical.com](mailto:hello@thegeometrical.com).
