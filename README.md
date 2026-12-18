# Geometrical

Geometrical gives Claude your work memory and the next best options for the decisions in your inbox. This plugin is
made of text files and one icon image: skills and three slash commands. It requires the Geometrical app for macOS
(https://thegeometrical.com). Geometrical for Mac is a separate product, available at the website above; it keeps your memory
on your Mac. Without the app the Geometrical tools are missing; the setup skill explains what Claude does then.

**Requires the Geometrical macOS app.**

## Exporting your data

The `export` tool and the settings page write a plain, readable file with no protection: it holds all of your content, as stored, not redacted, saved in the
exports folder of Geometrical on your Mac. Keep it somewhere safe.

## Where it works

- Cowork and Claude Code, on the same computer as Geometrical for Mac.
- Not on claude.ai in the browser, and not in a cloud session: there the Geometrical app for Mac is not available.
- The skills tell Claude when to call `context` and `remember`; the three commands call `next_options`, `why` and `status`.

## What Claude does

- Claude calls `context` when you ask about customers, deals, threads, deadlines or earlier decisions, as the skills
  describe.
- Nothing is saved automatically.
- Claude saves something with `remember` only when you state a decision, a criterion or a work fact, or when you ask
  it to.
- The switch is in the app, not in the plugin: while you have Pause on in the app's settings page, `remember` saves
  nothing and tells Claude it is paused.

## What data leaves your Mac

- The plugin itself sends nothing.
- The app reads your mail from your own provider over IMAP and downloads its name-detection model from Hugging Face
  (huggingface.co, which sees your IP address during the download). It is designed to make no other network connection.
- Claude receives what the Geometrical tools return for the request, after a generic PII filter that may miss some
  personal data. Names of people are replaced by placeholders. This happens when the name model is available; if it is not,
  names are not replaced.
- Geometrical stores its memory only on your Mac. This does not mean nothing you say leaves it: your Cowork or Claude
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
