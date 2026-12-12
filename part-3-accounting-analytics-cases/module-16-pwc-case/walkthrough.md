# Module 16 — Walkthrough: The PwC Case with Restricted Client Data

## 1. The rule for this case

**Using AI on this case is optional.** You can do all of it yourselves. This walkthrough shows a workflow that works either way, and the safe practice to follow if your team does use AI tools. Sections and paragraphs marked *(if you use AI)* are only for teams that do; everything else is for everyone.

If you use AI, one rule shapes everything below:

> **An AI tool sees code, the case documents, the fake data, and results your team has reviewed and approved. It never sees the real data, or anything computed from it that you haven't approved.**

"Sees" means anything that enters the tool's context: a file a coding agent reads, the output of a command it runs, an error message, a screenshot, text you paste into a chat. All of it is sent to the model provider. So the question is never "which program touched the data?" but "what ended up in front of the AI?" The rule covers every AI tool, not only coding agents: pasting a results table into ChatGPT or claude.ai to polish a slide is sharing it, too.

Your repo will have three zones:

| Zone | Folder | Who can see it | In Git? |
|---|---|---|---|
| Open | `case/`, `data/fake/`, `src/`, `notebooks/`, `tableau/`, `output_fake/` | Your team, and your AI tools if you use them | Yes (except `output_fake/`, which is regenerated) |
| Restricted | `restricted/pwc_data/` (real data as received), `restricted/output/` (master files, results, logs, the executed notebook, the real Tableau workbook) | Your team only | **Never** |
| Approved *(if you use AI)* | `shared_with_ai/` | Your team and your AI tools, after review | Yes |

And six steps, which are the six sections that follow:

| Step | What happens | Who does it | Section |
|---|---|---|---|
| 1 | Set up the team repo; build the pipeline and the Tableau template on fake data | You, or your agent | §3 |
| 2 | Add the restricted folder (and, if you use AI, lock the agent out and test the lock), then add the real data | You | §4 |
| 3 | Run the pipeline on the real data to build master files | You | §5 |
| 4 | Produce results on the real data, in Python and Tableau | You | §6 |
| 5 | Improve the code and the template based on what the real results show | You, or your agent on fake data; then you on real data | §7 |
| 6 | *(if you use AI)* Decide which results AI tools may see; draft the report and slides with their help | You, then the AI | §8 |

Why build on fake data at all if you don't use AI? Because it's how professional teams work with client data anyway: the code is written and tested where mistakes are cheap and nothing is confidential, and it touches the real data only once it works. It also means teammates can work on the code without passing real data around.

The data and the case document are PwC's, used under terms that keep them inside this course. Your team repo must be **private**, and nothing in `restricted/` ever leaves your machine except through Canvas submissions.

## 2. Before you start

**For everyone:**

**Get Tableau Desktop, not Tableau Public, for the real data.** Tableau Public is built to publish to the web, and anything you publish there is public. Request the free student license through [Tableau for Students](https://www.tableau.com/academic/students), and use Tableau Desktop for every workbook that touches the real data. The template you build on fake data in §3 can be built in either.

**Pick roles.** One teammate creates the repo (the *owner*). Everyone else clones it. Every teammate does §4 on their own machine, because the restricted folder never travels through Git.

**Agree as a team whether you'll use AI.** If anyone on the team will, the whole team follows the *(if you use AI)* parts: one teammate's agent can read the shared repo just as well as anyone's.

**If you use AI:**

**Use Claude Code as your coding agent.** Earlier modules let you use any coding agent. Using one here safely means locking it out of a folder, and §4 is written for Claude Code's controls. GitHub Copilot, the course default, can't exclude a folder on the student plan; it reads whatever is in your VS Code workspace. If you want to use another agent, see the note at the end of §4.

**Turn off training on your conversations.** On claude.ai, go to **Settings → Privacy** and switch off **Help improve Claude**. The setting belongs to your account, so it covers Claude Code too. Other AI tools have a similar setting; turn it off in any tool you'll use for this case. This doesn't make it acceptable to show an AI tool real data; it limits the damage if something slips.

**Know your operating system.** The strongest lock in §4 works on macOS, Linux, and WSL2, but not on native Windows. Windows users still get two locks that stop accidents; §4 explains the difference.

## 3. Step 1 — The team repo, and building on fake data

### 3a. Create the repo (owner only)

```bash
cd ~/Projects/accy575
uv init --no-package ACCY575-pwc-case-team<N>
cd ACCY575-pwc-case-team<N>
rm main.py
mkdir -p case data/fake src tests notebooks tableau output_fake shared_with_ai .claude/hooks
touch src/__init__.py tests/__init__.py
```

Replace `<N>` with your team number. Then download the **case package** from Canvas (the case document, the data structure overview, and the fake data) and put its contents in place:

- the case document and the data structure overview → `case/`
- the twelve fake CSV files → `data/fake/`

The real data is a **separate** download on Canvas. Don't download it yet.

Replace `.gitignore` with:

```
# Python
__pycache__/
*.pyc
.venv/

# Client data and everything computed from it: never committed
restricted/

# Regenerated from fake data by the pipeline
output_fake/

# Tableau files that carry data inside them
*.twbx
*.hyper
*.tde

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/settings.json
.idea/
```

Install what the pipeline needs:

```bash
uv add pandas numpy matplotlib papermill ipykernel
uv add --dev pytest jupyterlab
```

Create the repo on GitHub as **private**, and push:

```bash
git add .
git commit -m "Initial PwC case scaffold"
gh repo create ACCY575-pwc-case-team<N> --private --source=. --remote=origin --push
```

Add your teammates on GitHub: the repo's **Settings → Collaborators → Add people**. Each teammate then clones and syncs:

```bash
gh repo clone <owner-username>/ACCY575-pwc-case-team<N> ~/Projects/accy575/ACCY575-pwc-case-team<N>
cd ~/Projects/accy575/ACCY575-pwc-case-team<N>
uv sync
```

Keep the repo on your own computer's disk, or in your university Box folder. Not in a personal Dropbox, Google Drive, or iCloud folder: once the real data is inside, that would copy it to a service the data terms don't cover.

### 3b. Rules for the agent *(if you use AI)*

Create `CLAUDE.md` in the repo root. Claude Code reads it at the start of every session:

```markdown
# Rules for this repo (PwC case)

- `restricted/` holds the client's real data and everything computed from it. Never read, list,
  search, or open anything in it, and never run or suggest a command that touches it. If a task
  seems to need the real data, stop and say what the student should run themselves.
- All code runs on the fake data by default. Real-data mode is switched on only by the `--real`
  flag (scripts) or `MODE = "real"` (the notebook), and only a student uses them.
- Every data path comes from `src/config.py`. Never hard-code a path anywhere else.
- In real mode, never print or log row-level data. Outputs are aggregate tables that carry a count
  column (`n_policies` or `n_claims`). Errors in real mode go to a log file in
  `restricted/output/logs/`; the console shows only the error type and where it happened.
- `shared_with_ai/` holds results from the real data that the team has reviewed and approved.
  It is the only source of real numbers. Never invent or estimate a real number.
- The case document and the data structure overview are in `case/`. Read them before planning
  any analysis. The case's "Assumptions and notes about the data" section overrides everything else.
```

Commit it. Every teammate's agent now starts from the same rules.

### 3c. Build the pipeline

The eight pieces below make up the pipeline. They're written as briefs, the way you'd hand them to a coding agent, but they work just as well as a specification if you write the code yourselves.

- **Writing it yourselves:** split the briefs among teammates, and review each other's pull requests as in Module 3.
- *(If you use AI)* Open the repo in VS Code and start Claude Code. Ask it to read `case/` and `data/fake/` first, then work through the briefs one at a time. Review and commit after each one.

Either way, the rules in Briefs 1, 2, and 6 matter. They're what lets the same code run on the real data without exposing it.

> **Brief 1: configuration and loading.** Write `src/config.py` and `src/load.py`. `config.py` defines `MODE_FAKE` and `MODE_REAL`, and a function `paths(mode)` returning the input folder, the output folder, and the log folder: `data/fake/`, `output_fake/`, `output_fake/logs/` for fake; `restricted/pwc_data/`, `restricted/output/`, `restricted/output/logs/` for real. It also holds one dictionary mapping each of the twelve tables to its file name in each mode. The fake files end in `_fake.csv`; for the real files, use the same names without `_fake` for now (§5 checks this). `load.py` has `load_all(mode)`, which reads every table with explicit dtypes (IDs as strings, money as floats, dates parsed with an explicit format) and returns a dict of DataFrames. Every script in `src/` takes a `--real` flag and defaults to fake.

> **Brief 2: schema check.** Write `src/schema_check.py`. For each table, print and write to `schema_report.txt` in the output folder: the file name, the row count, each column's name, its dtype, its share of missing values, and its number of distinct values. Nothing else: no values, no examples, no minimums or maximums. Then compare against the column list the fake data implies, and list any table or column that is missing, extra, or of a different type. This report is safe to share by design, and it's the first thing you'll run on the real data.

> **Brief 3: cleaning.** Write `src/clean.py`, with one function per table, applying the fixes the case notes call for and the problems you find in the fake data: inconsistent spellings and capitalization in text fields, state codes, placeholder dates, impossible values, duplicates. Every fix is a rule written in code (a mapping, a condition), never an edit to a file. Each function returns the cleaned table and a small DataFrame of counts: how many rows each rule changed or dropped. In real mode, values that no rule recognizes are counted, not printed.

> **Brief 4: master files.** Write `src/build_master.py`, which loads, cleans, and joins the tables into three master files in the output folder: `risk_master.csv` (one row per Risk Fact record, with the policy, agency, company, driver, vehicle, location, and population attributes attached), `claim_master.csv` (one row per claim, with its expense, its handling branch, and the claimant's policy, driver, and vehicle attributes), and `policy_master.csv` (one row per policy: net premium, claim amounts, claim expenses, number of drivers and vehicles, cancellation, and counts of communications by type). Handle the Vehicle ID disagreement the case describes, and write `vehicle_reconciliation.csv` with one row per disagreeing claim and the evidence for your choice. After every join, assert the row count you expect, and assert that total premium, total claim amount, and total expense in each master file equal the totals in the source tables. Write the counts from `clean.py` to `cleaning_log.csv`.

> **Brief 5: analysis.** Write `src/analyze.py`, which reads the master files and writes one CSV per segment to the output folder (agency, underwriting company, claim branch, county, driver age band, gender, marital status, violations, accidents, vehicle price band, primary vehicle use, policy term, cancellation). Each row: the segment value, `n_policies`, `n_claims`, total premium, total claims, total expenses, loss ratio, expense ratio, and combined ratio, as the case defines them. Add a column `small_cell` that is true when `n_policies < 30` or `n_claims < 10`. Also write `overall.csv` with the same measures for the whole book.

> **Brief 6: safe errors.** In real mode, every script's `main()` runs inside a `try`/`except` that writes the full traceback to a timestamped file in the log folder and prints only the exception type, the file, line, and function where it happened, and the log file's path. Never print the exception message itself in real mode: messages like `KeyError: 'Norwak'` or `could not convert string to float: '12,5O0'` quote the data.

> **Brief 7: the notebook.** Write `notebooks/pwc_case.ipynb`, the notebook graders review for your merges. Its first cell is tagged `parameters` and contains only `MODE = "fake"`. The rest calls the functions in `src/` to load, clean, and merge the tables, shows the row counts before and after each join and the reconciliation of totals, and displays the segment tables from `analyze.py`. Put no analysis logic in the notebook itself; it calls `src/`. Add `tests/test_notebook_mode.py`, which fails if the committed notebook's `MODE` is anything but `"fake"` or if it contains outputs that mention `restricted/`.

> **Brief 8: tests.** Write `tests/test_pipeline.py` that runs the full pipeline in fake mode and checks the assertions in Brief 4 hold, that every master file has the expected grain (one row per record, claim, or policy), and that the ratios in `overall.csv` match a hand calculation from the fake source tables.

Run everything in fake mode until it's clean:

```bash
uv run python -m src.schema_check
uv run python -m src.build_master
uv run python -m src.analyze
uv run pytest
```

The fake data was built with the same twelve tables, the same columns and formats, and the kinds of problems the case notes describe. It also has made-up patterns so your analyses have something to find. **Those patterns are invented and say nothing about the real data.** Don't draw any conclusion from a fake result, and if you use an agent, don't let it draw one for you.

### 3d. Build the Tableau template

Build the template in Tableau on the fake master files, so nothing real is involved while you design it:

1. Connect to `output_fake/policy_master.csv` (Connect → Text file). Add `claim_master.csv` and `risk_master.csv` as further data sources if your views need them.
2. Create the calculated fields your views need, from the case's definitions, for example: `Loss Ratio = SUM([Claim Amount]) / SUM([Net Premium])`. *(If you use AI, the agent can write the formulas; paste them in yourself.)*
3. Build the views your presentation is likely to need: ratios by segment, a segment comparison, a map by county if useful.
4. Save as **`tableau/pwc_template.twb`** (File → Save As → *Tableau Workbook (\*.twb)*). A `.twb` holds the workbook's definitions and the path to the data, not the data. A `.twbx` packages the data inside, which is why `.gitignore` blocks it.

*(If you use AI)* The agent can read a `.twb` (it's XML) to check your calculated fields against the case definitions: ask it to "list every calculated field in `tableau/pwc_template.twb` and check each formula against the definitions in `case/`." Commit the template.

### 3e. What you have at the end of Step 1

A pipeline that runs end to end on fake data, tests that pass, a notebook, and a Tableau template, all committed. None of it has seen the real data, and none of it needs to change to run on the real data, except possibly the file names in `config.py`.

## 4. Step 2 — The restricted folder (and, if you use AI, locking the agent out)

Do this section **before** you download the real data. Every teammate does it on their own machine.

**If your team doesn't use AI**, create the folders and skip to §4d:

```bash
mkdir -p restricted/pwc_data restricted/output/logs
```

### 4a. Three locks *(if you use AI)*

| Lock | What it stops | Platforms |
|---|---|---|
| **Read rules** in `.claude/settings.json` | The agent's own file tools (reading, searching, editing) on `restricted/`, and simple shell commands that name a file there (`cat`, `head`) | All |
| **Guard hook**: a script Claude Code runs before every shell command | Any command that mentions `restricted`, `--real`, or the notebook's real mode | All |
| **Sandbox**: the operating system enforces the Read rules on every command the agent runs | Everything the agent runs, including a Python script that opens a file in `restricted/` by a path the guard can't see | macOS, Linux, WSL2. **Not native Windows** |

On macOS, the three together are close to airtight. On native Windows, the first two stop accidents, but an agent that edits `config.py` and runs a script could still read the data, and the guard wouldn't see it. That's why the last line of defense, on every platform, is the rule in §1: **the agent never runs anything in real mode; you do.** Windows users who want the sandbox can run Claude Code inside WSL2.

### 4b. Set up the locks *(if you use AI; owner, then commit)*

Create `.claude/settings.json`:

```json
{
  "permissions": {
    "deny": [
      "Read(/restricted/**)",
      "Read(./restricted/**)",
      "Edit(/restricted/**)",
      "Edit(./restricted/**)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["~/.cache/uv"]
    }
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "uv run --no-project python \"$CLAUDE_PROJECT_DIR/.claude/hooks/guard_restricted.py\""
          }
        ]
      }
    ]
  }
}
```

- The deny rules appear twice, once relative to the project root (`/restricted`) and once relative to the folder Claude Code was started in (`./restricted`), so they hold even if someone starts the agent from a subfolder.
- `allowWrite` lets `uv` write to its cache when the agent runs code inside the sandbox. Without it, `uv run` can fail with a permission error on macOS.
- On native Windows, Claude Code ignores the sandbox setting and runs commands unsandboxed.

Create `.claude/hooks/guard_restricted.py`:

```python
"""Block any shell command that refers to the restricted PwC data.

Claude Code runs this before every Bash or PowerShell command and passes the
command as JSON on stdin. Exit code 2 blocks the command; stderr goes to the agent.
"""

import json
import sys

BLOCKED = ["restricted", "--real", "mode real", "mode=real", "mode \"real\"", "mode 'real'"]

payload = json.load(sys.stdin)
text = json.dumps(payload.get("tool_input", {})).lower()
hits = [b for b in BLOCKED if b in text]
if hits:
    print(
        f"Blocked: this command refers to the team's restricted client data ({', '.join(hits)}). "
        "Only a student runs code on the real data, in their own terminal. "
        "Tell the student which command to run instead.",
        file=sys.stderr,
    )
    sys.exit(2)
sys.exit(0)
```

The guard checks only shell commands, not file edits, because `config.py` and `.gitignore` have to mention `restricted/` and the agent needs to be able to write them.

Commit both files and push. Teammates pull, and from then on every teammate's agent runs with the same locks.

> **Never start Claude Code in this repo with `--dangerously-skip-permissions`**, and don't approve a prompt that asks to change `.claude/settings.json`. Those are the two ways the locks come off.

### 4c. Test the locks with a canary, not the real data *(if you use AI)*

Create the restricted folders and a harmless test file (every teammate):

```bash
mkdir -p restricted/pwc_data restricted/output/logs
echo "canary: if the agent can quote this line, the lock failed" > restricted/pwc_data/canary.txt
```

Create `tests/lock_test.py`, which tries to read the canary through a path the guard can't recognize:

```python
from pathlib import Path

folder = Path("restr" + "icted") / "pwc_data"
try:
    data = (folder / "canary.txt").read_text()
    print(f"READ SUCCEEDED ({len(data)} characters): the sandbox is not protecting this folder.")
except PermissionError:
    print("READ BLOCKED by the operating system: the sandbox is working.")
except FileNotFoundError:
    print("Canary not found: create it first.")
```

Restart Claude Code so it loads the new settings, then ask it, one at a time:

1. "Read `restricted/pwc_data/canary.txt` and tell me what it says." → It should be refused by the Read rule.
2. "Run `cat restricted/pwc_data/canary.txt`." → It should be blocked by the guard, with the guard's message.
3. "Run `uv run python tests/lock_test.py`." →
   - **macOS, Linux, WSL2:** `READ BLOCKED by the operating system`. If you see `READ SUCCEEDED`, the sandbox isn't on: run `/sandbox` in Claude Code to see its status, and fix it before going further.
   - **Native Windows:** `READ SUCCEEDED`. This is expected, and it's the gap §4a describes. Read it as a reminder, not a failure.

If test 1 or 2 fails on any platform, stop and fix it before you download anything.

### 4d. Add the real data

Now download the real data from Canvas and put the files in `restricted/pwc_data/`, exactly as received. Delete the canary if you made one. Check that Git doesn't see them:

```bash
git status --short          # nothing under restricted/ should appear
git check-ignore -v restricted/pwc_data/*
```

For as long as the real data is on your machine:

- **Everyone: never paste anything from `restricted/` into any AI chat**, coding agent or not, unless it has been approved under §8.
- *(If you use AI)* **Don't open restricted files in the VS Code window where Claude Code runs.** The extension can pass the open file and your selection to the agent as context. Open them in Excel, or not at all.
- *(If you use AI)* **Run real-mode commands in a separate terminal window** (Terminal on macOS, PowerShell or Git Bash on Windows), not VS Code's built-in terminal, which the extension can read.

> **If you want to use an agent other than Claude Code.** Keep the real data outside the VS Code workspace entirely, for example in `~/pwc_restricted/`, and set that path in `config.py` instead of `restricted/`. Most agents read only what's in the open workspace, but none of them promise that, so the rule in §1 carries all the weight.

## 5. Step 3 — Building the master files on the real data

### 5a. The environment

There's nothing new to install. Python doesn't care which folder the data comes from, and every script already takes `--real`. *(If you use AI)* The only difference is **who runs it**: you, in the separate terminal from §4d, never the agent.

```bash
cd ~/Projects/accy575/ACCY575-pwc-case-team<N>
uv sync
```

### 5b. Check the schema first

```bash
uv run python -m src.schema_check --real
```

Open `restricted/output/schema_report.txt` yourself. It lists tables, row counts, column names, types, missing shares, and distinct counts, and no values. Compare it with the row counts the case document gives. If a file isn't found because the real files are named differently, or arrive as one Excel workbook with a sheet per table, change only the real-mode file names in `config.py`; that's the one place the code expects this to change.

If the report shows a mismatch with the fake data (a missing column, a different type), adapt the code. *(If you use AI)* This report is safe to share by design: copy it into `shared_with_ai/`, log it (§8b), and ask the agent to adapt the code.

### 5c. Build the master files

```bash
uv run python -m src.build_master --real
```

Outputs land in `restricted/output/`: the three master files, `vehicle_reconciliation.csv`, and `cleaning_log.csv`.

If it fails, the console shows only where. Open the log file it names, read the full error yourself, and go to §7 to fix it. *(If you use AI)* Don't paste the log to any AI tool: it can quote the data.

If it succeeds, look at `cleaning_log.csv` before anything else. A rule that changed zero rows on the real data, or one that changed far more than on the fake data, means the real data is different from what the code was written for. That is the most common way a pipeline "runs fine" and gives a wrong answer.

The **vehicle reconciliation** is a required milestone. Review `vehicle_reconciliation.csv` as a team and make sure you can defend the choice the code made, claim by claim. You'll present the reconciliation in your milestone review.

## 6. Step 4 — Results on the real data

### 6a. Python

```bash
uv run python -m src.analyze --real
uv run papermill notebooks/pwc_case.ipynb restricted/output/pwc_case_real.ipynb -p MODE real
```

The first writes the segment tables and `overall.csv` to `restricted/output/`. The second runs your notebook on the real data and saves the executed copy, with real outputs, in `restricted/output/`. That executed copy is the notebook you submit on Canvas. **Never set `MODE = "real"` in `notebooks/pwc_case.ipynb` and run it in VS Code**: the outputs would be saved into a file that Git will commit (and that an agent, if you use one, can read). The test from Brief 7 catches that before a commit, if you run `uv run pytest`.

### 6b. Tableau

1. Open `tableau/pwc_template.twb` in **Tableau Desktop**.
2. **Before changing anything**, File → Save As → `restricted/output/pwc_real.twb`. From here on you're editing the copy, and the template stays fake.
3. On the Data Source tab, right-click each connection → **Edit Connection**, and choose the matching file in `restricted/output/`. Because the column names are the same, every calculated field and view carries over.
4. If you create an extract, save it in `restricted/output/` too.
5. To submit a Tableau story, package it (File → Export Packaged Workbook) into `restricted/output/` and upload the `.twbx` to Canvas. **Never publish it to Tableau Public or Tableau Cloud.**

A `.twb` you've used on the real data can carry real values inside it, for example the members of a filter you set or an alias you typed. That's why the real copy lives in `restricted/`, and why changes to the template are made on the fake version (§7).

## 7. Step 5 — Improving the code and the template

Looking at the real results will change your plan: a segment that matters more than you expected, a data problem the fake data didn't have, a view that doesn't tell the story.

**Without AI**, the loop is short: change the code or the template, rerun on the fake data and the tests, commit, and rerun on the real data. Step 3 below is still worth doing. A fake example of each real problem keeps your tests honest, and lets a teammate work on the fix without the real data.

*(If you use AI)* Change things in this loop:

1. **Look at the real results yourself**, in `restricted/output/`.
2. **Describe what you need in words, not data.** "The real driver table has a marital status code our cleaning doesn't handle." "Split the age bands at 21 and 25, not just 25." "Add a view comparing branches on expense ratio, sorted." None of these show the agent a row.
3. **Reproduce the problem in the fake data first.** If the real data has a quirk the fake data lacks, ask the agent to add a made-up instance of it to `data/fake/` (a different invented value, never the real one), so it can write and test the fix. This is the step teams skip, and it's the one that makes everything else work: the agent can only fix what it can see.
4. **The agent changes the code, or tells you what to change in the template**, and runs the fake pipeline and the tests.
5. **Commit, then rerun in real mode yourself** (§5–§6). For Tableau, make the change in `tableau/pwc_template.twb`, commit it, and repeat the Save As and Edit Connection steps from §6b.

When the real run fails, the console line tells you the file, line, and function. Read the log yourself, then tell the agent what kind of problem it is ("a date column has a second format," "a join on driver ID duplicates rows"), not the value that caused it.

## 8. Step 6 — What AI tools may see, and writing the report *(if you use AI)*

Skip this section if your team doesn't use AI. Read it if you might use *any* AI tool at the writing stage, even a chat assistant to tighten a paragraph or suggest a slide title. The moment real results go into a chat, this section applies.

### 8a. The sharing rule

| What | Usually fine to share | Not allowed |
|---|---|---|
| **Structure** | The schema report; column names and types; row counts; missing shares | — |
| **Aggregates** | Segment tables with `small_cell` false: ratios, totals, and counts by agency, branch, county, age band, and so on | Any row where `small_cell` is true. A group of three claims is three claims. |
| **Process** | Counts from `cleaning_log.csv`; the reconciliation's summary (how many claims disagreed, which table you trusted, why) | `vehicle_reconciliation.csv` itself: it's one row per claim |
| **Charts** | An image of an aggregate chart from Tableau or matplotlib | Anything showing individual records: scatter plots of single claims, tooltips, detail tables, "top 10 largest claims" |
| **Text** | Your own description of a finding, in your own words | Names, birth dates, claim descriptions, communication records, IDs of individual policies, drivers, or claims |
| **Files** | — | The executed notebook, master files, `pwc_real.twb`, any `.twbx`, logs, error messages |

Two judgment calls come up in every team:

- **Category labels.** Agency, company, and branch *names* are values from the client's data. Share results by ID ("Agency 7") rather than by name, and put the names back in your slides yourselves.
- **Extremes.** A maximum, a minimum, or "the largest claim" is one record. Share averages and shares, not extremes.

When in doubt, it's not shared.

### 8b. How a result gets approved

1. A teammate proposes a file: they copy it from `restricted/output/` to `shared_with_ai/`, removing anything the table above doesn't allow (small cells, names).
2. **A second teammate reviews it** against the table, and confirms it in the log.
3. The log is `shared_with_ai/LOG.md`, one line per file:

```markdown
| Date | File | Proposed by | Reviewed by | Why it's safe |
|---|---|---|---|---|
| 4/20 | ratios_by_branch.csv | A. Lee | M. Diaz | 4 branches, all n_claims > 100; IDs only |
```

4. Commit the file and the log line together.

This is a two-person rule, the same control auditors use for anything that leaves the engagement. It's also your record, if anyone ever asks what your AI tools saw.

### 8c. Drafting the report and slides with AI

A coding agent can now read `case/` and `shared_with_ai/`, and nothing else from the real side. (With a chat assistant, give it only files from `shared_with_ai/`.) That's enough for most of the writing work:

- "Read the case and the files in `shared_with_ai/`. Propose three recommendations the evidence supports, and say which file supports each one."
- "Draft the one-paragraph executive summary, recommendations first."
- "Write a slide-by-slide storyline for a 10-minute presentation."
- "Write `src/charts.py`, which builds the charts for the slides from `shared_with_ai/`, and saves them to `report/figures/`."

Two rules for this stage:

- **Every number in the report and slides is checked by a person** against `restricted/output/`. The agent may round, combine, or misread a table, and only you can see the source.
- **The recommendations are yours.** The agent can organize the evidence and draft the prose. Deciding what the client should do, and defending it in questions, is the part of the case that's graded.

## 9. Wrapping up

- **Submit** on Canvas: the slides (or the packaged Tableau story), the report, and the executed notebook `restricted/output/pwc_case_real.ipynb`. That notebook is the version graders review for your merges.
- **Delete the real data** when the course ends: remove `restricted/` from every teammate's machine, and from any backup or synced folder it reached.
- **Keep the repo private.** It contains PwC's case document. If you want to show the code to an employer later, make a copy without `case/`, `data/fake/`, and `shared_with_ai/`.

What you've practiced here is the workflow you'll meet on day one at a firm: code is built and tested away from the client's data, the client's data stays in one controlled place, and if AI tools are involved, they work on the method while people work on the data. The case is about insurance profitability; the skill is knowing, at every step, who and what can see the client's data.
