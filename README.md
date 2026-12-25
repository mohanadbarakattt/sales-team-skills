<h1 align="center">Sales team skills</h1>

<p align="center"><b>Your AI finds companies that fit, writes first messages worth answering, prepares calls and writes proposals.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Find 10 clinics that fit and draft a first message.&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/sales-team-skills
```

Then ask your AI:

> Find 10 clinics that fit and draft a first message.

Free, [MIT](LICENSE), no account.

## Before and after

Made-up clinic. The first line of the message.

| Before | After |
|---|---|
| I hope this email finds you well<br>We are a leading provider of solutions | Your booking line closes at 5<br>Do you lose the evening patients? |

## What is inside

No real reason to write means no message. One agent checks the company first, and another reads your draft as the buyer.

| Skill | Job |
|---|---|
| `ideal-customer` | Defines who to sell to and who to skip |
| `first-message` | Writes short first messages with a real reason |
| `prepare-call` | Prepares a sales call and writes it up after |
| `write-proposal` | Turns a call into a clear offer |
| `review-pipeline` | Finds stuck deals and the next move for each |

| Agent | Job |
|---|---|
| `account-researcher` | Checks one company before you write to it |
| `deal-critic` | Reads your message or proposal as the buyer |

**Needs:** Web search helps. A CRM or a spreadsheet is optional.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/sales-team-skills`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/sales-team-skills
/plugin install sales-team@sales-team-skills
```

`npx skills` adds the skills only. The plugin also adds the agents (account-researcher, deal-critic).

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- Drafts only. You read and send each one.
- It uses public business details, never private ones.
- Rules on contacting people differ by country. Check yours.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/sales-team-skills/issues) and say what you asked and what came back.
