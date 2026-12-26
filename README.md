# LifeOps Atlas

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

A personal operations system: one checked record of contacts, follow-ups and opportunities; AI drafts, code decides, the owner sends. **I use it daily**: one user, one computer.

| | |
|---|---|
| **Problem** | Schedule, contacts, follow-ups and opportunities were spread across a calendar, a spreadsheet and chat windows, so every day meant piecing together again what is due and who I am waiting on; and each import from the spreadsheet could overwrite something I had corrected by hand. |
| **What I built** | A single-user system: one database holds people, interactions, events, opportunities and to-dos, each fact with its source; scheduled syncs that call no AI model; a report every morning and evening, mailed to its owner, which replaced the evening research run on 25 December 2026; web and phone screens. The report runs on the open-source Dagu (GPL-3.0, used unchanged), the retired research ran on OpenClaw (stopped and removed on 26 December 2026), and the career-materials step reuses parts of Career Ops (both MIT-licensed); on top I added the checks that the model may rewrite only one paragraph of the resume, code decides what may be filled in, and nothing is ever submitted. |
| **Key choice** | AI is deliberately kept from changing records: chat is read-only, edits go through checked forms, and I send every message and application myself. Imported spreadsheet rows count only as evidence; my own corrections are stored apart and win. |
| **Results** | Running beside the original spreadsheet since 16 Sep 2026: 43 calendar days by the 29 Oct 2026 acceptance record (a date difference, not continuous uptime). In two recorded real-model runs on made-up data: 0 applications submitted, and four of the resume file's five parts identical byte for byte (compared file by file). On 26 December 2026 the daily report was tested on missed opportunities: of 64 programmes that really opened, it would have caught 10 in time, and an estimated 34 with the sources added since. |
| **My part, AI's part** | AI coding agents (Claude Code, Codex) wrote the code. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. Here, checks in code decide whether a model's draft is used, and anything sent to another person is sent by me. |
| **What went wrong, and limits** | One evening research run failed because the AI model it called had been withdrawn by its provider; I found out from the failure notice on my phone, and failed calls are now classified and reported, never silently switched to another provider. The daily report still misses opportunities: 30 of the 64 in that test, and the estimate needs months of real use to prove. Limits: it runs on one computer of mine, not in the cloud; it has had one user, me; signed-in testing on real application forms is not done. |
| **Tools** | TypeScript · PostgreSQL · Docker · Claude Code · Codex |

<table>
<tr>
<td align="center" width="50%"><a href="https://zeeekrom.github.io/lifeops-atlas-showcase/video/"><img src="media/film-preview.jpg" alt="Short film"></a><br><b>Short film</b> · 1:04</td>
<td align="center" width="50%"><a href="media/poster.jpg"><img src="media/poster.jpg" alt="One-page poster"></a><br><b>Poster</b></td>
</tr>
<tr>
<td align="center" width="50%"><a href="https://lifeops.evanh.dev/walkthrough/"><img src="media/walkthrough.jpg" alt="Code walkthrough"></a><br><b>Code walkthrough</b> · 1:28</td>
<td align="center" width="50%"><a href="https://lifeops.evanh.dev/"><img src="media/explorer-replay.jpg" alt="Replay of two recorded runs"></a><br><b>Replay</b> · open to all</td>
</tr>
</table>

**What you can check**

- **The model rewrites one paragraph; code decides the rest.** It may change only the resume's Summary. Checks in code decide whether the draft is used, and four of the file's five parts stay byte-identical. → [walkthrough](https://lifeops.evanh.dev/walkthrough/) · [replay, step 7](https://lifeops.evanh.dev/?run=run-1&step=7)
- **Sensitive answers stay with a person.** On an offline form, sensitive answers are left for the owner whatever the model says, and submitting is blocked: zero submissions in both runs. → [replay, step 12](https://lifeops.evanh.dev/?run=run-1&step=12)
- **Real model calls, restricted and receipted.** Each run makes two real model calls with tools, network and web search off, and keeps their token receipts. → [replay, step 4](https://lifeops.evanh.dev/?run=run-1&step=4)
- **The screens, with made-up records.** Today, Radar, Networking and Data quality run in the browser on sample data with preset responses: no backend, no account, no AI call. → [synthetic demo](https://zeeekrom.github.io/lifeops-atlas-showcase/)

Showcase only: synthetic data, source private. Source code and a code walk-through are available on request: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). → [Public versus private](#public-versus-private) · [Copyright and terms](#copyright-and-terms)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/p3/)

## The problem

A calendar, a spreadsheet and a chat window each hold part of the story. Running your own pipeline of contacts, events, opportunities and applications means answering the same questions every day:

- What is due today, and who am I waiting on?
- When did I last talk to this person, and what did I say I would do?
- Did the latest import just undo something I corrected by hand?
- Is this evening's research complete, or did some sources fail?
- Can an AI answer from my records without being able to change them?

LifeOps Atlas answers them from one database and keeps the source of each fact beside it.

## Who it is for

One person running their own pipeline: someone looking for work, building a network in a new city, or working independently. The working installation serves its owner; use by a small team is a possible direction, not something built or tested.

## One follow-up, start to finish

The example is illustrative and contains no private contact or message.

1. **Something real happens.** The owner records an email they sent and links it to a person and an Action.
2. **A checkpoint is set.** Each channel has its own follow-up rule.
3. **Sources refresh.** The permitted sources are re-read and reconciled on a schedule. No AI model is called.
4. **AI work runs as a saved job.** The job is saved before any model call. A research run records which sources it read; an answer uses only the records it was given.
5. **The result is checked and kept** with its evidence. A saved report and a delivered notification are separate states.
6. **The owner decides.** Chat returns an explanation or a draft; the owner edits the Action and sends any message or application themselves.

## How it is kept honest

- **AI reads and drafts; it never changes a record.** Chat is read-only, edits go through checked forms, and every message and application is sent by the owner.
- **A correction survives the next import.** Imported rows are evidence, not truth; the owner's corrections are stored apart and win.
- **A failure leaves a request, not lost work.** The job is saved before the model is called; a failed call is classified and reported, never silently switched to another provider.
- **A missing source stays missing.** A report cannot claim complete coverage when a required source failed.
- **Real data is kept local.** Real records are stored on the owner's own computer, not in a cloud database; a model call receives only the records its task needs, and everything public here is synthetic.
- **Automation runs on rules and leaves a record.** The daily report starts on its own schedule, and follow-up dates and reminders come from fixed rules, but nothing goes to another person unless the owner sends it. Each report says which sources could not be read.
- **It chooses part of what it searches for, within limits.** Since 26 December 2026 AI looks each day at what the owner is busy with and proposes a few search topics to add or drop. A program holds the number, the categories and the privacy rules and sends back what does not pass; whoever searches is given only the topic. A topic the owner ticks off is not searched again.

## The screens

| | |
|---|---|
| ![Synthetic Today screen](media/demo-today.png) | ![Synthetic Networking screen](media/demo-networking.png) |
| **Today.** The next two days and the Actions that are due | **Networking.** Where each relationship stands, and recent interactions |
| ![Synthetic Radar screen](media/demo-radar.png) | ![Synthetic data-quality screen](media/demo-quality.png) |
| **Radar.** Findings, dropped duplicates and which sources were checked | **Data quality.** Unclear identities wait for review. They are not guessed |

From the synthetic demo: selected patterns, not screenshots of personal records. All values are made up.

## What it can and can't do today

- **Working now** — one local installation used by its owner (shadow comparison since 16 Sep 2026): agenda and follow-ups, relationships, a report every morning and evening (new since 24 December 2026), read-only chat over the records, career drafting with ordinary form prefill, IT support cases and a phone app with notifications.
- **Not yet** — weeks of steady use of the new daily report, cloud deployment, a second device, signed-in acceptance on real application forms, and testing with other users.
- **Not a product** — a personal, single-user system; not a cloud service or a team CRM. Dated counts from the 29 Oct 2026 acceptance record are in [`docs/operating-snapshot.json`](docs/operating-snapshot.json).

## Want the details?

The source, a code walk-through on a call, the architecture, the decision records, the tests and the prompts aren't published here; they're available on request: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

## Public versus private

The application source, real records, prompts and configuration live in a private repository. This repository is a sanitised portfolio edition and does not share Git history with the private implementation: this README, a synthetic demo, the film, poster and screens, and a fixed-format file of dated counts. No personal data is published here. The [Run Explorer](https://lifeops.evanh.dev/) shows one pipeline on fictional data, with key excerpts of the code that ran. [Publication boundary](docs/publication-boundary.md)

## Copyright and terms

© 2026 LifeOps Atlas. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's code and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The code may not be reverse engineered except where the law allows, and the content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Uses the law already allows, such as fair dealing for review or news reporting, are not affected. Sharing links is welcome. Statutory exceptions, GitHub's platform permissions and third-party licences still apply; see [third-party notices](THIRD_PARTY_NOTICES.md). Terms, licences and privacy: [terms page](https://zeeekrom.github.io/lifeops-atlas-showcase/terms/).
