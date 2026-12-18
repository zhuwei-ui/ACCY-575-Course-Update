# Module 3 — Walkthrough: Pull Requests and Code Review

## Before you begin: a partner, if you can find one

Step 4 is a review by someone other than the author. There are two ways to do it, and both count:

- **With a partner.** If a classmate is working through this module at the same time, pair up. Each of you adds the other to your `ACCY575-walkthrough` repository (*Settings → Collaborators → Add people*, then they accept the email invitation), so you can review each other's pull requests without making either repo public. Pair review is the closest practical preview of what code review at a real job looks like.
- **On your own.** Groups don't form until later in the course, and you shouldn't wait for one. If you don't have a partner, or yours stops responding, do the **solo review** in Step 4 instead. It has the same deliverable: three comments and a review you submit.

> **The flow at a glance:** Steps 1–3 happen on **your own repo** (open a PR, self-review it). Step 4 is the second review: on **your partner's repo** (you review theirs while they review yours, in parallel), or, on your own, a cold second review of your own PR. Step 5 is back on **your own repo** to merge.

## 1. Open a pull request on your own repo

A **pull request (PR)** is a proposal to merge one branch into another (usually a feature branch into `main`), hosted on GitHub. It's the *review step* between "I made changes" and "they land in main."

In Module 2 you merged a branch directly with `git merge`. That's fine on a personal project. In any team — or any repo someone else cares about — you don't merge directly. You open a PR, someone reviews it, *then* it gets merged.

**Why PRs exist:**

- **Code review.** Another set of eyes catches bugs, suggests improvements, and asks questions before the change ships.
- **Discussion.** A thread for "why did you do it this way?" lives next to the diff and stays there as a record.
- **Automated checks.** Tests, linters, and CI run on the PR before merge — you see results before code lands in `main`.
- **A record.** A year later, the PR description and comments tell you why a change was made.

For accounting students: think of it as the "send a draft adjusting entry to your senior for review before posting" model — translated to code. Your manager will not trust code that hasn't been reviewed.

```bash
cd ~/Projects/accy575/ACCY575-walkthrough
git checkout -b feature/add-summary
```

Edit `main.py` to add a small new function — a `summary_stats(df)` that returns mean and median per numeric column, say.

```bash
git add main.py
git commit -m "add summary_stats helper"
git push -u origin feature/add-summary
```

The CLI output prints a link like `Create a pull request for 'feature/add-summary' on GitHub by visiting: ...`. Open it.

## 2. Write a PR description that does not waste your reviewer's time

A throwaway "added stuff" description teaches you nothing and signals nothing. A real description says:

> **What:** add `summary_stats(df)` returning per-column mean and median.
>
> **Why:** I'll need this for the upcoming validation step in Module 5; pulling it out now keeps the analysis function focused.
>
> **How to test:** `uv run main.py` and confirm the output includes the summary stats. (We'll formalize tests with `pytest` in Module 5.)

Write that. Save the PR.

## 3. Review your own PR

GitHub shows the diff. Click **Files changed** and try to leave at least three comments:

- **One question** on something that is unclear or could be clearer.
- **One suggestion** — use the "suggestion" syntax in the comment box (the `±` icon, or markdown ` ```suggestion ` blocks).
- **One praise** — what did you do *well*? Knowing the good is half the skill.

Yes, you are reviewing your own code. The goal is the muscle memory.

## 4. A second review

### With a partner: review their PR

> **Switch repos for this step.** Open your partner's repository (you're a collaborator on it now) — you'll be working in **their** GitHub repo, not yours.

Now do the same for your partner's PR:

1. Open their PR on GitHub (use the URL they shared).
2. Read the diff carefully — pretend you're the senior who has to vouch for it before it goes anywhere.
3. Leave at least three comments:
   - **One question** on something the description didn't make clear.
   - **One suggestion** — use GitHub's "suggestion" syntax to propose an exact replacement.
   - **One praise** — what did they do well?
4. At the bottom of the **Files changed** view, click *Review changes* → choose *Comment* (or *Approve* if you'd vouch for it as-is) → submit.

*Optional further reading: [Google's Code Review Developer Guide](https://google.github.io/eng-practices/review/) — the industry-standard playbook for both sides of a review; the Reviewer and Author sections are each short.*

Reviewing real human-written code (not your own) is the muscle that lets you evaluate AI-generated code in Part 2. Same skill, different author.

### On your own: a cold second review

Step 3 was a review by the author, minutes after writing the code. This one puts distance between you and the code, which is most of what a second reviewer brings.

1. **Wait.** Come back at least a day later, or after you've worked on something else. Don't reread your code or the description first.
2. **Read the PR as its reviewer, not its author.** Read the description first and write down, in one line, what you expect the diff to do. Then read **Files changed** and check it against that line. Run the "How to test" steps exactly as written, as if you'd never seen the code. A step that only works because you know something the description doesn't say is your first comment.
3. **Leave three new comments**, none repeating Step 3: one question, one suggestion (with GitHub's suggestion syntax), one praise.
4. **Optional: get a second opinion from an AI reviewer.** If you have GitHub Copilot through GitHub Education (Module 2), request a review from Copilot on the PR (the **Reviewers** box on the right), if your plan offers it. Read each comment it leaves and reply to it: agree and fix it, or say why it's wrong. Judging an AI's review is the skill Part 2 builds on.
5. Click *Review changes* → *Comment* → submit. GitHub doesn't let you approve your own PR; a comment review is the deliverable.

In the PR, say which way you did it: a line in the description such as "Reviewed solo (no partner)" tells a reader why there's no second reviewer.

*Optional further reading: ["Experimenting with AI code review"](https://graphite.com/blog/ai-code-review-experiments) (Graphite blog) — how the review feedback loop shifts once an AI is the author.*

## 5. Merge the PR

> **Back to your own repo.** The second review is done; now you're merging the PR you opened in Step 1.

Once your PR has its second review, from your partner or your own cold read (and you've responded to anything that needed a follow-up), click **Merge pull request → Confirm merge**. Then locally:

```bash
git checkout main
git pull
git branch -d feature/add-summary
```

Your branch is gone locally. On GitHub, click "Delete branch" after the merge to clean up there too. `main` is now up to date.

## 6. Let a robot run your checks (CI)

Step 1 listed "automated checks" as one reason PRs exist. Here's the concrete version. Reviewers shouldn't have to clone your branch and run the tests by hand to know they pass — **continuous integration (CI)** does it for them. With **GitHub Actions**, you commit one small file, `.github/workflows/ci.yml`, that says: *on every push and pull request, install the project with `uv sync` and run `uv run pytest`.* GitHub spins up a fresh machine, runs your checks, and stamps a green check or a red X on the PR before anyone merges — automated enforcement of everything Module 5 will teach, and it catches the "works on my laptop" failures a human reviewer's eyes slide right past.

You don't need to wire this up on the walkthrough repo today, but know it exists — it's standard on every professional repository, and it's the machinery behind the "checks passed" badges you'll see on real PRs.

*Optional further reading: [GitHub Actions — Building and testing Python](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python) — GitHub's own quickstart for a test-on-push workflow, with a minimal starter you can adapt to `uv`.*

## You're done if…

- [ ] You opened, reviewed, and merged at least one PR on your own repo.
- [ ] Your PR description includes What / Why / How-to-test.
- [ ] You did a second review (one question, one suggestion, one praise): on a partner's PR, or as a solo cold review of your own, at least a day after Step 3.
- [ ] You can explain GitHub Flow in one sentence.
