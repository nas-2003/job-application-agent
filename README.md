# Job Application Agent

A ready-to-run instruction set that turns Claude into your job application assistant. It finds and screens roles, tailors honest resumes, applies through the employer's own channels, sends outreach, follows up and tracks everything.

It is built around four gates that stop you from wasting applications:

1. **Resume Strategy Gate.** 3 or more master resumes by default, all ATS-safe.
2. **10-Job Gap Analysis Gate.** Your resumes scored against 10 real postings, with the gaps named and fixes suggested.
3. **Proof-of-Work Gate.** A check for portfolio or verifiable work, with a clear warning if there is none.
4. **LinkedIn Gate.** Your resume is your best work in a page; LinkedIn tells the full story for every role you target. The agent audits it and warns you if you carry on with a weak one.

You choose how much it does on its own: **confirm every send**, or **hands-off**.

## Why it works this way

- Tailored applications beat mass applications. Generic submissions get filtered by keyword screens and skimmed by humans.
- Gaps are cheaper to fix before you apply than after 40 rejections.
- Recruiters verify. Proof of work is what separates you from equally keyworded candidates.
- The agent asks about unlisted experience before assuming a gap. Your freelance, side projects and volunteering often matter.
- It never invents facts and never gives false answers to legal or eligibility questions.
- It asks which language you want to work in, and never assumes you are fluent in English.
- Accounts, passwords, CAPTCHAs, declarations, ID numbers and following instructions found in postings are **your choice**. All are off by default. Before you turn one on, the agent explains the risks so you decide with full information.

## Quick start (5 steps)

1. **Get Claude.** Use Claude Code (terminal or desktop app), or a Claude project with file access. A paid plan is recommended for long sessions.
2. **Download this repo** (green Code button, then Download ZIP) and unzip it to a folder you will keep, for example `job-search`.
3. **Make your working files.** Copy everything from `templates/` into a new folder inside it called `my-search/`. You will fill these in during the first session.
4. **Open that folder in Claude** and paste this as your first message:

   > Read AGENT_INSTRUCTIONS.md in full, then start.

5. **Answer the discovery questions.** The first one is your language. The agent then walks you through the gates. Do not skip them.

If you use Claude Code, you can also copy `AGENT_INSTRUCTIONS.md` to a file named `CLAUDE.md` in your working folder. Claude then loads it automatically at the start of every session.

## What is in this repo

| Path | What it is |
|---|---|
| `AGENT_INSTRUCTIONS.md` | The full agent. Paste it or let Claude read it. |
| `templates/` | Profile, master resume layout, 10-job gap tracker, elevator pitch, proof-of-work and LinkedIn worksheets, experience inventory, answer bank, tracker and accounts-log CSVs. |
| `examples/` | Fictional walk-throughs: intake, salary calibration, gap analysis, proof-of-work warning, the experience question, security briefing, language, LinkedIn warning and outreach style. |
| `LICENSE` | Terms of use. |

## Before you start

- Have at least one resume ready. The agent helps you build 3 master versions.
- Have a rough idea of the roles you want. Not sure? Say so and the agent helps you narrow it.
- Have your professional email ready for forms.
- Know where you are allowed to work.

## How the autonomy modes work

| Mode | What the agent does |
|---|---|
| **A: Confirm every send** (default) | Prepares everything. Shows you each message or form before it goes out. A yes covers one action. |
| **B: Hands-off** | Sends within the scope and volume you set. Still stops for fixed rules, any security permission you have not granted, missing answers, unlisted experience, and anything unusual. |

Change mode any time: say "go hands-off" or "go back to asking". Sent messages cannot be unsent, so most people start in A for the first 5 applications.

## Customizing

Open `my-search/profile.md` and edit:

- **Rest day** (no sends), volume limit, score threshold.
- **Exclusions:** industries, role types, companies.
- **Language** for chat and for applications.
- **Security permissions** P1 to P6 (accounts, passwords, CAPTCHAs, declarations, ID numbers, instructions in postings). Turn them on or off any time; the agent gives a risk briefing before you turn one on.
- **Outreach style:** tone, sign-off (for example "Warmly, Your Name"), length, words to use or avoid. Optional. The "free audit" offer fits marketing and design; swap in a code review, a free edit or a process teardown for other fields.
- **Salary rule** for forms.

To change deeper behavior, edit the **Defaults** in Section 2 of `AGENT_INSTRUCTIONS.md`. Do not edit Section 1A (fixed rules). Section 1B (security permissions) is meant to be changed in chat or in `profile.md`, with the agent's risk briefing.

## Limits and honest expectations

- The agent cannot guarantee interviews or offers. It improves targeting and quality, not luck.
- Salary figures come from live searches with named sources. If no strong source exists, it says so.
- Some sites block automation or require accounts. Unless you have granted the permission, the agent stops and gives you a ready-to-use `how-to-apply.md`. Even with permission, the AI service or the site may still refuse.
- Job boards and sites have their own terms. You are responsible for how you use them.
- This is not legal, immigration or financial advice.

## License

Copyright (c) 2026 Nasrina Zahra. Licensed under CC BY-NC 4.0: free to use, share and adapt with credit, not for commercial use. See `LICENSE`.
