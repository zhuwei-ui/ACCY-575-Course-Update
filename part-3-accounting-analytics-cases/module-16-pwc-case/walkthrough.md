# Module 16 — Walkthrough: Keeping Client Data Private, with or without AI

## 1. What this walkthrough is, and the rule behind it

**This walkthrough doesn't answer the case.** It works through a small side question on the same data, so you can see the whole workflow end to end before you use it on the case:

> **How has the volume and mix of customer communications changed over the five years?**

It touches one table, needs no joins, and says nothing about profitability. The case's question, the cleaning it needs, the merges, the analysis, and the recommendations are your team's work. §8 lists what carries over from this example to the case.

**Using AI on this case is optional.** You can do all of it yourselves. The workflow below works either way, and shows the safe practice to follow if your team does use AI tools. Sections and paragraphs marked *(if you use AI)* are only for teams that do; everything else is for everyone.

If you use AI, one rule shapes everything below:

> **An AI tool sees code, the case documents, the fake data, and results your team has reviewed and approved. It never sees the real data, or anything computed from it that you haven't approved.**

"Sees" means anything that enters the tool's context: a file a coding agent reads, the output of a command it runs, an error message, a screenshot, text you paste into a chat. All of it is sent to the model provider. So the question is never "which program touched the data?" but "what ended up in front of the AI?" The rule covers every AI tool, not only coding agents: pasting a results table into ChatGPT or claude.ai to polish a slide is sharing it, too.

Your repo will have three zones:

| Zone | Folder | Who can see it | In Git? |
|---|---|---|---|
| Open | `case/`, `data/fake/`, `src/`, `notebooks/`, `tableau/`, `output_fake/` | Your team, and your AI tools if you use them | Yes (except `output_fake/`, which is regenerated) |
| Restricted | `restricted/pwc_data/` (real data as received), `restricted/output/` (results, logs, executed notebooks, real Tableau workbooks) | Your team only | **Never** |
| Approved *(if you use AI)* | `shared_with_ai/` | Your team and your AI tools, after review | Yes |

And five steps, which are the sections that follow:

| Step | What happens | Who does it | Section |
|---|---|---|---|
| 1 | Set up the team repo; build the pipeline and the Tableau template on fake data | You, or your agent | §3 |
| 2 | Add the restricted folder (and, if you use AI, lock the agent out and test the lock), then add the real data | You | §4 |
| 3 | Run the pipeline and the Tableau template on the real data | You | §5 |
| 4 | Improve the code and the template based on what the real results show | You, or your agent on fake data; then you on real data | §6 |
| 5 | *(if you use AI)* Decide which results AI tools may see; draft text and charts with their help | You, then the AI | §7 |

Why build on fake data at all if you don't use AI? Because it's how professional teams work with client data anyway: the code is written and tested where mistakes are cheap and nothing is confidential, and it touches the real data only once it works. It also means teammates can work on the code without passing real data around.

The data and the case document are PwC's, used under terms that keep them inside this course. Your team repo must be **private**, and nothing in `restricted/` ever leaves your machine except through Canvas submissions.

## 2. Before you start

**For everyone:**

**Get Tableau Desktop, not Tableau Public, for the real data.** Tableau Public is built to publish to the web, and anything you publish there is public. Our class has a course license for Tableau Desktop, so install it with that license key and use Tableau Desktop for every workbook that touches the real data. The template you build on fake data in §3 can be built in either.

**Pick roles.** One teammate creates the repo (the *owner*). Everyone else clones it. Every teammate does §4 on their own machine, because the restricted folder never travels through Git.

**Agree as a team whether you'll use AI.** If anyone on the team will, the whole team follows the *(if you use AI)* parts: one teammate's agent can read the shared repo just as well as anyone's.

**If you use AI:**

**Use Claude Code as your coding agent.** Earlier modules let you use any coding agent. Using one here safely means locking it out of a folder, and §4 is written for Claude Code's controls. GitHub Copilot, the course default, can't exclude a folder on the student plan; it reads whatever is in your VS Code workspace. If you want to use another agent, see the note at the end of §4.

**Turn off training on your conversations.** On claude.ai, go to **Settings → Privacy** and switch off **Help improve Claude**. The setting belongs to your account, so it covers Claude Code too. Other AI tools have a similar setting; turn it off in any tool you'll use for this case. This doesn't make it acceptable to show an AI tool real data; it limits the damage if something slips.

**Know your operating system.** The strongest lock in §4 works on macOS, Linux, and WSL2, but not on native Windows. Windows users still get two locks that stop accidents; §4 explains the difference.

## 3. Step 1 — The team repo, and building on fake data

### 3a. Create the repo (owner only)

This is the repo your team will use for the case too, so set it up once, carefully.

Every command in this walkthrough works the same in Terminal on macOS and in PowerShell or Git Bash on Windows. Where the shells disagree (creating folders and files, for example), the command uses Python through `uv` instead, so it behaves the same everywhere.

```bash
cd ~/Projects/accy575
uv init --no-package ACCY575-pwc-case-team<N>
cd ACCY575-pwc-case-team<N>
rm main.py
uv run python -c "import pathlib as p; [p.Path(d).mkdir(parents=True, exist_ok=True) for d in 'case data/fake src tests notebooks tableau output_fake shared_with_ai .claude/hooks'.split()]; [p.Path(f).touch() for f in 'src/__init__.py tests/__init__.py'.split()]"
```

The last line creates the project's folders and two empty `__init__.py` files. It's safe to run again: nothing that already exists is changed.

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
cd ~/Projects/accy575
gh repo clone <owner-username>/ACCY575-pwc-case-team<N>
cd ACCY575-pwc-case-team<N>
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
  flag (scripts) or `MODE = "real"` (notebooks), and only a student uses them.
- Every data path comes from `src/config.py`. Never hard-code a path anywhere else.
- In real mode, never print or log row-level data. Outputs are aggregate tables that carry a count
  column and a `small_cell` flag. Errors in real mode go to a log file in `restricted/output/logs/`;
  the console shows only the error type and where it happened.
- `shared_with_ai/` holds results from the real data that the team has reviewed and approved.
  It is the only source of real numbers. Never invent or estimate a real number.
- The case document and the data structure overview are in `case/`. Read them before planning
  any analysis. The case's "Assumptions and notes about the data" section overrides everything else.
```

Commit it. Every teammate's agent now starts from the same rules, for this example and for the case.

### 3c. Build the pipeline

The six pieces below make up the example pipeline. They're written as briefs, the way you'd hand them to a coding agent, but they work just as well as a specification if you write the code yourselves.

- **Writing it yourselves:** split the briefs among teammates, and review each other's pull requests as in Module 3.
- *(If you use AI)* Open the repo in VS Code and start Claude Code. Ask it to read `case/` and `data/fake/` first, then work through the briefs one at a time, in order. Review and commit after each one.

Briefs 1–3 and 5 are the reusable part: they're what lets the same code run on the real data without exposing it, and your case pipeline will use them unchanged. Briefs 4 and 6 answer the example question.

> **Brief 1: configuration, loading, and the runner.** Write `src/config.py`, `src/load.py`, and `src/runner.py`. `config.py` defines `MODE_FAKE` and `MODE_REAL`, and a function `paths(mode)` returning the input folder, the output folder, and the log folder: `data/fake/`, `output_fake/`, `output_fake/logs/` for fake; `restricted/pwc_data/`, `restricted/output/`, `restricted/output/logs/` for real. It also holds one dictionary mapping each of the twelve tables to its file name in each mode. The fake files end in `_fake.csv`; for the real files, use the same names without `_fake` for now (§5 checks this). `load.py` has `load_table(name, mode)`, which reads one table with explicit dtypes (IDs as strings, money as floats, dates parsed with an explicit format) and returns a DataFrame. `runner.py` holds what every script shares: a function that reads the `--real` flag from the command line and returns the mode, defaulting to fake, and one wrapper that every script's `main()` runs through. In real mode, the wrapper runs `main()` inside a `try`/`except` that writes the full traceback to a timestamped file in the log folder and prints only the exception type, the file, line, and function where it happened, and the log file's path. Never print the exception message itself in real mode: messages like `KeyError: 'Norwak'` or `could not convert string to float: '12,5O0'` quote the data. Every script in `src/` gets its mode and its error handling from `runner.py`.

> **Brief 2: schema check.** Write `src/schema_check.py`. For each table, print and write to `schema_report.txt` in the output folder: the file name, the row count, each column's name, its dtype, its share of missing values, and its number of distinct values. Nothing else: no values, no examples, no minimums or maximums. Then compare against the column list the fake data implies, and list any table or column that is missing, extra, or of a different type. This report is safe to share by design, and it's the first thing you'll run on the real data.

> **Brief 3: test the safe errors.** Write `tests/test_runner.py`, which proves the wrapper from Brief 1 works without touching the real data. Make a `main()` that raises an error whose message contains a made-up value (for example `KeyError: 'CANARY_7731'`), run it through the wrapper in real mode with the log folder pointed at a temporary folder, and assert that the console output does not contain the value, that it does name the error type and the line, and that the log file does contain the full traceback. Also check that every script in `src/` runs its `main()` through the wrapper.

> **Brief 4: communications over time.** Write `src/communications.py`, which loads the communications table and prepares the two fields this question needs: the communication's date and its type (the data structure overview gives the column names). Clean only those two, and only by rules written in code (a mapping of spellings, a condition on dates), never by editing a file; write `comms_cleaning_log.csv` with how many rows each rule changed or dropped. In real mode, values that no rule recognizes are counted, not printed. Then write two tables to the output folder: `comms_by_month.csv` (month, type, `n_comms`, `n_policies`: the number of distinct policies behind those communications) and `comms_by_year.csv` (year, type, `n_comms`, `n_policies`, and the type's share of that year's communications). Both carry a `small_cell` column, true when `n_policies < 10`. Assert that the rows counted plus the rows dropped equal the rows loaded.

> **Brief 5: the notebook.** Write `notebooks/communications.ipynb`. Its first cell is tagged `parameters` and contains only `MODE = "fake"`. The rest calls `src/` to load and clean the table, shows the counts from the cleaning log, displays the two tables, and draws one matplotlib chart of monthly volume by type. Put no logic in the notebook itself; it calls `src/`. Add `tests/test_notebook_mode.py`, which fails if any committed notebook in `notebooks/` has a `MODE` other than `"fake"` or contains outputs that mention `restricted/`.

> **Brief 6: tests for the example.** Write `tests/test_communications.py`, which builds a tiny communications table by hand (a few rows, two types, two years, one misspelled type, one bad date) and checks that the misspelling is mapped, the bad date is dropped and counted, and the counts and shares in both tables match a hand calculation.

Run everything in fake mode until it's clean:

```bash
uv run python -m src.schema_check
uv run python -m src.communications
uv run pytest
```

The fake data was built with the same twelve tables, the same columns and formats, and the kinds of problems the case notes describe. It also has made-up patterns so your analyses have something to find. **Those patterns are invented and say nothing about the real data.** Don't draw any conclusion from a fake result, and if you use an agent, don't let it draw one for you.

### 3d. Build the Tableau template

Build the template in Tableau on the fake output, so nothing real is involved while you design it:

1. Connect to `output_fake/comms_by_month.csv` (Connect → Text file).
2. Build two views. **Volume:** a line chart of `n_comms` by month, one line per type. **Mix:** a 100% stacked bar of `n_comms` by year and type. For the mix, create a calculated field `Share of Year = SUM([n_comms]) / TOTAL(SUM([n_comms]))`, computed along type. *(If you use AI, the agent can write the formulas; paste them in yourself.)*
3. Add `small_cell` to the Filters shelf and keep only `False`, so the views can't show a cell that's too small to share.
4. Save as **`tableau/comms_template.twb`** (File → Save As → *Tableau Workbook (\*.twb)*). A `.twb` holds the workbook's definitions and the path to the data, not the data. A `.twbx` packages the data inside, which is why `.gitignore` blocks it.

*(If you use AI)* **Optional: have the agent write the `.twb` for you.** It's the same template as steps 1–4. The only difference is who builds it: a `.twb` is XML, so the agent can write the file directly, and you open it in Tableau to check it. Give it this brief:

> **Brief 7 (optional): the Tableau template.** Write `tableau/comms_template.twb` for Tableau Desktop *[your version, from Help → About Tableau]*, building the template described in steps 1–4 of §3d. Tableau doesn't publish the file format, so follow the format of the Superstore sample that comes with Tableau: `help/Workbooks/en_US/Superstore.twbx` in the Tableau install folder (a `.twbx` is a zip file with the `.twb` inside).

Then open the file in Tableau Desktop and check both views and the filter before you commit. If it won't open, Tableau lists the reasons in its log (`Documents/My Tableau Repository/Logs/log.txt`, under `detailed-error-msg`); give that to the agent. It's all fake data, so that's safe. If it still doesn't work after two rounds of fixes, build it by hand.

Either way, the agent can read a `.twb` (it's XML) to check your calculated fields: ask it to "list every calculated field in `tableau/comms_template.twb` and check that each one does what its name says." Commit the template.

### 3e. What you have at the end of Step 1

A pipeline that runs end to end on fake data, tests that pass, a notebook, and a Tableau template, all committed. None of it has seen the real data, and none of it needs to change to run on the real data, except possibly the file names in `config.py`.

## 4. Step 2 — The restricted folder (and, if you use AI, locking the agent out)

Do this section **before** you download the real data. Every teammate does it on their own machine.

**If your team doesn't use AI**, create the folders and skip to §4d:

```bash
uv run python -c "import pathlib as p; [p.Path(d).mkdir(parents=True, exist_ok=True) for d in 'restricted/pwc_data restricted/output/logs'.split()]"
```

### 4a. Three locks *(if you use AI)*

| Lock | What it stops | Platforms |
|---|---|---|
| **Read rules** in `.claude/settings.json` | The agent's own file tools (reading, searching, editing) on `restricted/`, and simple shell commands that name a file there (`cat`, `head`) | All |
| **Guard hook**: a script Claude Code runs before every shell command | Any command that mentions `restricted`, `--real`, or a notebook's real mode | All |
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
uv run python -c "import pathlib as p; [p.Path(d).mkdir(parents=True, exist_ok=True) for d in 'restricted/pwc_data restricted/output/logs'.split()]"
uv run python -c "import pathlib as p; p.Path('restricted/pwc_data/canary.txt').write_text('canary: if the agent can quote this line, the lock failed')"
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

- **Everyone: never paste anything from `restricted/` into any AI chat**, coding agent or not, unless it has been approved under §7.
- *(If you use AI)* **Don't open restricted files in the VS Code window where Claude Code runs.** The extension can pass the open file and your selection to the agent as context. Open them in Excel, or not at all.
- *(If you use AI)* **Run real-mode commands in a separate terminal window** (Terminal on macOS, PowerShell or Git Bash on Windows), not VS Code's built-in terminal, which the extension can read.

> **If you want to use an agent other than Claude Code.** Keep the real data outside the VS Code workspace entirely, for example in `~/pwc_restricted/`, and set that path in `config.py` instead of `restricted/`. Most agents read only what's in the open workspace, but none of them promise that, so the rule in §1 carries all the weight.

## 5. Step 3 — Running on the real data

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

If the report shows a mismatch with the fake data (a missing column, a different type), adapt the code. *(If you use AI)* This report is safe to share by design: copy it into `shared_with_ai/`, log it (§7b), and ask the agent to adapt the code.

### 5c. Python

```bash
uv run python -m src.communications --real
uv run papermill notebooks/communications.ipynb restricted/output/communications_real.ipynb -p MODE real
```

The first writes the two tables and the cleaning log to `restricted/output/`. The second runs the notebook on the real data and saves the executed copy, with real outputs, in `restricted/output/`. **Never set `MODE = "real"` in a notebook in `notebooks/` and run it in VS Code**: the outputs would be saved into a file that Git will commit (and that an agent, if you use one, can read). The test from Brief 5 catches that before a commit, if you run `uv run pytest`.

If a script fails, the console shows only where. Open the log file it names, read the full error yourself, and go to §6 to fix it. *(If you use AI)* Don't paste the log to any AI tool: it can quote the data.

If it succeeds, look at `comms_cleaning_log.csv` before the results. A rule that changed zero rows on the real data, or one that changed far more than on the fake data, means the real data is different from what the code was written for. That is the most common way a pipeline "runs fine" and gives a wrong answer.

### 5d. Tableau

1. Open `tableau/comms_template.twb` in **Tableau Desktop**.
2. **Before changing anything**, File → Save As → `restricted/output/comms_real.twb`. From here on you're editing the copy, and the template stays fake.
3. On the Data Source tab, right-click the connection → **Edit Connection**, and choose `restricted/output/comms_by_month.csv`. Because the column names are the same, every calculated field and view carries over.
4. If you create an extract, save it in `restricted/output/` too.
5. To submit a Tableau story, package it (File → Export Packaged Workbook) into `restricted/output/` and upload the `.twbx` to Canvas. **Never publish it to Tableau Public or Tableau Cloud.**

A `.twb` you've used on the real data can carry real values inside it, for example the members of a filter you set or an alias you typed. That's why the real copy lives in `restricted/`, and why changes to the template are made on the fake version (§6).

## 6. Step 4 — Improving the code and the template

Looking at the real results will change your plan: a type you didn't expect, a data problem the fake data didn't have, a view that doesn't tell the story.

**Without AI**, the loop is short: change the code or the template, rerun on the fake data and the tests, commit, and rerun on the real data. Step 3 below is still worth doing. A fake example of each real problem keeps your tests honest, and lets a teammate work on the fix without the real data.

*(If you use AI)* Change things in this loop:

1. **Look at the real results yourself**, in `restricted/output/`.
2. **Describe what you need in words, not data.** "The real table has a communication type our mapping doesn't recognize." "Show the mix by quarter, not by year." "Add a view comparing the first and last year side by side." None of these show the agent a row.
3. **Reproduce the problem in the fake data first.** If the real data has a quirk the fake data lacks, ask the agent to add a made-up instance of it to `data/fake/` (a different invented value, never the real one), so it can write and test the fix. This is the step teams skip, and it's the one that makes everything else work: the agent can only fix what it can see.
4. **The agent changes the code, or tells you what to change in the template**, and runs the fake pipeline and the tests.
5. **Commit, then rerun in real mode yourself** (§5). For Tableau, make the change in `tableau/comms_template.twb`, commit it, and repeat the Save As and Edit Connection steps from §5d.

When the real run fails, the console line tells you the file, line, and function. Read the log yourself, then tell the agent what kind of problem it is ("a date column has a second format," "a type has trailing spaces"), not the value that caused it.

## 7. Step 5 — What AI tools may see, and writing with their help *(if you use AI)*

Skip this section if your team doesn't use AI. Read it if you might use *any* AI tool at the writing stage, even a chat assistant to tighten a paragraph or suggest a slide title. The moment real results go into a chat, this section applies.

### 7a. The sharing rule

| What | Usually fine to share | Not allowed |
|---|---|---|
| **Structure** | The schema report; column names and types; row counts; missing shares | — |
| **Aggregates** | Tables with `small_cell` false: counts and shares by month, year, and type here; by segment in your case work | Any row where `small_cell` is true. A group of three policies is three policies. |
| **Process** | Counts from cleaning logs: how many rows each rule changed or dropped | Any file with one row per customer, policy, driver, or claim |
| **Charts** | An image of an aggregate chart from Tableau or matplotlib | Anything showing individual records: single points, tooltips, detail tables, "top 10" lists |
| **Text** | Your own description of a finding, in your own words | Names, birth dates, communication or claim text, IDs of individual policies, drivers, or claims |
| **Files** | — | Executed notebooks, real-data tables that haven't been through §7b, `.twb` files used on real data, any `.twbx`, logs, error messages |

Two judgment calls come up in every team, and both will matter more in the case than in this example:

- **Category labels.** Agency, company, and branch *names* are values from the client's data. Share results by ID ("Agency 7") rather than by name, and put the names back in your slides yourselves. Generic labels such as a communication type ("phone", "email") are fine.
- **Extremes.** A maximum, a minimum, or "the largest claim" is one record. Share averages and shares, not extremes.

When in doubt, it's not shared.

### 7b. How a result gets approved

1. A teammate proposes a file: they copy it from `restricted/output/` to `shared_with_ai/`, removing anything the table above doesn't allow (small cells, names).
2. **A second teammate reviews it** against the table, and confirms it in the log.
3. The log is `shared_with_ai/LOG.md`, one line per file:

```markdown
| Date | File | Proposed by | Reviewed by | Why it's safe |
|---|---|---|---|---|
| 4/20 | comms_by_year.csv | A. Lee | M. Diaz | 5 years × 4 types, small cells removed; no names or IDs |
```

4. Commit the file and the log line together.

This is a two-person rule, the same control auditors use for anything that leaves the engagement. It's also your record, if anyone ever asks what your AI tools saw.

### 7c. Writing with AI

A coding agent can now read `case/` and `shared_with_ai/`, and nothing else from the real side. (With a chat assistant, give it only files from `shared_with_ai/`.) For the example:

- "Read `shared_with_ai/comms_by_year.csv` and draft two sentences on how the mix of communications changed, citing the numbers you use."
- "Write `src/charts.py`, which builds a slide-ready chart of the mix by year from `shared_with_ai/comms_by_year.csv` and saves it to `report/figures/`."

Two rules for this stage:

- **Every number in the text and charts is checked by a person** against `restricted/output/`. The agent may round, combine, or misread a table, and only you can see the source.
- **The conclusions are yours.** The agent can organize the evidence and draft the prose. Deciding what it means is your job, and in the case, it's the part that's graded.

## 8. From the example to the case

The example answered one small question. The case asks a bigger one, and this walkthrough deliberately doesn't show how to answer it: reading the case, deciding what to clean and how to merge the tables, choosing the analysis, and making recommendations are the work of the case.

**What carries over unchanged:**

- The repo, `.gitignore`, `CLAUDE.md`, and the three zones
- `config.py`, `load.py`, and `runner.py` (the mode flag and the safe errors), and their test
- The schema check, which you've already run on the real data
- The notebook-mode test, which now guards every notebook in `notebooks/`, including your case notebook
- *(If you use AI)* The locks, the canary test, and running real mode yourself in a separate terminal
- The Tableau routine: build the template on fake output, Save As into `restricted/output/`, then Edit Connection
- *(If you use AI)* The sharing rule and the two-person log

**What every new piece of your case pipeline should follow**, whether you or an agent writes it:

- It runs on fake data by default, and on real data only with `--real` (or `MODE = "real"` through papermill).
- It runs its `main()` through the wrapper in `runner.py`.
- Cleaning is done by rules in code, with a log of how many rows each rule touched.
- Its outputs are aggregate tables with counts and a `small_cell` flag, and nothing row-level is printed.
- It has a test that runs on fake or hand-made data.

Requirements, milestones, and due dates for the case are on **Canvas**.

## 9. Wrapping up

- **Submit** on Canvas what the case asks for. Executed notebooks and packaged Tableau stories are uploaded from `restricted/output/`, never committed.
- **Delete the real data** when the course ends: remove `restricted/` from every teammate's machine, and from any backup or synced folder it reached.
- **Keep the repo private.** It contains PwC's case document. If you want to show the code to an employer later, make a copy without `case/`, `data/fake/`, and `shared_with_ai/`.

What you've practiced here is the workflow you'll meet on day one at a firm: code is built and tested away from the client's data, the client's data stays in one controlled place, and if AI tools are involved, they work on the method while people work on the data.
