# Module 16 — Case: PwC

> **Hands-on:** [walkthrough.md](walkthrough.md) — the workflow for client data, worked end to end on a side question (how customer communications changed over five years), not on the case itself: setting up a team repo that keeps the client's real data apart from everything else, building a Python pipeline and Tableau template on fake data, running them on the real data, and, if your team uses a coding agent, locking the agent out of the real data and deciding which results it may see. Answering the case is your team's work.

## Motivation

Every case so far used public data. This one doesn't. The data comes from PwC, under terms that keep it inside this course, and it describes an insurance client's book of business. Treat it the way a firm treats client data, because that's what it is.

**Using AI on this case is optional.** You can complete it entirely on your own, and many teams will. But if you do use a coding agent, you have to use it the way a professional would on a client engagement, and this module shows you how.

That is the normal condition of professional work. Audit and advisory firms forbid putting client data into AI tools that aren't approved for it, and many forbid it outright. Firms that do use AI use it on code, on templates, on public information, and on the client's results once they've been reviewed and aggregated, never on the client's raw data. The walkthrough is built around that split. If you use an agent, it does what it's good at, writing and fixing code against a fake copy of the data, without ever seeing a row of the real data. You do what only you can do: run that code on the real data, look at what comes out, and decide what's safe to show anyone else, the agent included.

Most of the walkthrough is good practice whether or not you use AI: a private repo, real data that never enters Git, a pipeline built and tested on fake data, and no client data on Tableau Public. The AI-specific parts are marked, and teams that don't use an agent can skip them.

The case itself is a profitability engagement. The client's personal auto book has not been profitable recently, and its COO wants to know whether the whole book is underperforming or whether specific segments are bringing it down. You have about 39,000 insured risks, 30,000 policies, 1,354 claims and their expenses, and five years of customer communications, spread across a dozen related tables. Your team delivers a 10-minute presentation with concrete recommendations, a written report, and the Jupyter notebook that shows how you merged the tables. Requirements, deliverables, and due dates are on **Canvas**.

## Goals

- Set up a private team repository that keeps the client's real data, and everything computed from it, out of Git and apart from your code.
- Build a pipeline and a Tableau template on a **fake** copy of the data that run, unchanged, on the real data.
- Run the pipeline on the real data to build master files and results, and keep those results inside the restricted folder.
- Deliver a client-ready recommendation on the book's profitability, supported by loss, expense, and combined ratios by segment.

**If your team uses a coding agent**, also:

- Lock the agent out of the restricted folder, test the lock before any real data arrives, and know exactly how strong it is on your operating system.
- Improve the code and the template from what the real results show you, without showing the agent the real data.
- Decide, with a written rule and a second reviewer, which results can be shared with the agent to help write the report and slides, and keep a log of what you shared.

## Going Deeper *(optional)*

*The lecture covers what you need. These are here if you want to dig further.*

- [Claude Code: permissions](https://code.claude.com/docs/en/permissions) — Anthropic. How the `Read` deny rules in §4 work, and what they do and don't cover for shell commands.
- [Claude Code: sandboxing](https://code.claude.com/docs/en/sandboxing) — Anthropic. The operating-system lock in §4, and which platforms support it.
- [Claude Code: hooks](https://code.claude.com/docs/en/hooks) — Anthropic. The guard script in §4 is a `PreToolUse` hook.
- [papermill](https://papermill.readthedocs.io/) — runs a notebook with parameters and saves the executed copy somewhere else, which is how §6 keeps real outputs out of your committed notebook.
- [Replace data sources](https://help.tableau.com/current/pro/desktop/en-us/connect_basic_replace.htm) — Tableau. The alternative to the Edit Connection step in §6, if your template's data sources ever stop matching the real files.

## Materials

*Slides, in-class exercises, and recordings posted here as the module approaches.*
