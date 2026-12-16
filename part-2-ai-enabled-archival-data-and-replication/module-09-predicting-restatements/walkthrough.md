# Module 9 — Walkthrough: Predicting Restatements — Replicate, Then Propose

This module has two parts, and they're graded separately.

- **Part A (§1–§8): replicate.** You implement the design of Bao, Ke, Li, Yu, and Zhang (2020) on the panel you built in Module 8: a machine-learning model fed raw financial statement data, compared with a model built on the ratios experts chose, evaluated strictly out of sample.
- **Part B (§9): propose.** You come up with your own idea for predicting restatements from EDGAR data, write it down before you test it, test it with Part A's machinery, and present what you found.

Part A gives you a working benchmark and an evaluation setup you can trust. Part B is where you do what the coding agent can't do for you: decide what's worth testing, check that the test is honest, and explain the result to someone who has to act on it.

## 1. The design on one page

Before any code, you need the design in your head precisely enough to build it. Here it is, from the paper and from the authors' public code (linked in Going Deeper). Where a detail comes from the code rather than the paper, the table says so. Read Sections 3–5 of the paper and check this table against them; if you find a discrepancy, the paper wins, and say so in your write-up.

| | Bao, Ke, Li, Yu, and Zhang (2020) |
|---|---|
| **Question** | Can a machine-learning model fed raw financial statement data detect accounting fraud out of sample better than models built on financial ratios that experts selected? |
| **Sample** | Compustat firm-years, fiscal 1991–2014 (the span of the authors' public dataset). |
| **Outcome** | Fraud firm-years identified from SEC Accounting and Auditing Enforcement Releases (AAERs). |
| **Inputs** | **28 raw financial data items**, used as reported, with no ratios: cash and short-term investments, receivables, inventories, short-term investments, current assets, gross PP&E, investments and advances, total assets, accounts payable, debt in current liabilities, income taxes payable, current liabilities, long-term debt, total liabilities, common equity, preferred stock, retained earnings, sales, cost of goods sold, depreciation and amortization, interest expense, income taxes, income before extraordinary items, net income, common shares outstanding, fiscal-year-end stock price, long-term debt issuance, and sale of common and preferred stock. |
| **Benchmarks** | Ratio-based models, including the Dechow et al. (2011) logistic regression on financial ratios. |
| **Model** | **RUSBoost**: boosted decision trees in which each tree is trained on every fraud observation plus an equal-sized random draw of non-fraud observations. In the authors' code: 300 trees, learning rate 0.1, minimum leaf size 5, in MATLAB. |
| **Estimation** | To score test year *t*, train on every year from the start of the sample through *t* − 2: a two-year gap between the last training year and the test year (from the code). |
| **Serial frauds** | Many frauds run for several years. If a test-year fraud belongs to the same fraud case as some training years, those training years are relabeled as non-fraud (from the code), so the model can't score well by recognizing a case it was trained on. |
| **Evaluation** | Out of sample, test years 2003–2008 (the public code runs through 2014). AUC, and **NDCG@k** with *k* the top 1% of a test year's firms, alongside sensitivity and precision in that top 1%. |
| **Headline** | RUSBoost on the 28 raw items outperforms the ratio-based benchmarks out of sample. |

Three ideas in that table do most of the work, and your build has to keep all three.

1. **Raw inputs, not expert ratios.** A ratio is a hypothesis someone had about where misreporting shows up. Feeding the model the raw items lets it find combinations nobody thought to compute. Whether that actually helps is the paper's question, and it's yours too.
2. **Rare events need their own methods and metrics.** Restatements are a few percent of CIK-years. A model trained on the raw data mostly learns what a normal company looks like; RUSBoost rebalances every round by undersampling. And an auditor or regulator can only look at a handful of companies, so NDCG@1% asks: *how good is the very top of your list?*
3. **Time.** Every number that matters comes from a year the model has never seen, trained only on what was known before it. The gap and the serial-fraud rule are the paper's ways of enforcing that with AAER labels. You'll enforce it with the `reveal_date` you built in Module 8, and you'll check that it does the same job (§6).

## 2. Branch

```bash
cd ~/Projects/accy575/ACCY575-edgar-misreporting
git checkout main && git pull && git checkout -b feature/m9-replication
uv add scikit-learn "imbalanced-learn==0.14.2" scipy joblib
mkdir -p data/features results/m9
```

`imbalanced-learn` provides `RUSBoostClassifier`. Pin it: its releases track scikit-learn closely, and an older pin fails to import against a current scikit-learn.

Everything in Part A reads `data/final/panel.parquet` from Module 8. Nothing is downloaded.

## 3. Your data versus theirs

| | Theirs | Yours | Why the difference |
|---|---|---|---|
| Period | fiscal 1991–2014 | fiscal 2011–2021 | XBRL makes financials free from 2011 onward. |
| Outcome | AAER fraud firm-years | Item 4.02 restatements (all), and the subset flagged as irregularities (Module 8 §8a) | 4.02s are public and dated. AAERs are fewer and later, and the curated AAER dataset is a research product. Irregularities are your closest public stand-in for fraud. |
| Inputs | 28 raw items from Compustat | The items EDGAR supports (§4): no stock price, and possibly substitutes for gross PP&E and shares outstanding | EDGAR has no prices. Some items are in the notes rather than on the face of the statements, which the SEC's data sets no longer carry (Module 8 §6c). |
| Sample | Compustat firm-years with the inputs | Non-financial CIK-years in your panel with every input, the **whole population**, not a sample | Part A needs no text, so it uses every CIK-year, and no sampling weights. |
| Label timing | Two-year gap; serial frauds relabeled | The same gap, plus training labels cut off by `reveal_date` | You know when each restatement became public. The paper's code works around not using that. |
| Software | MATLAB `fitensemble` | Python `imbalanced-learn` | Same algorithm family and settings where they translate; not identical (§5). |
| Test years | 2003–2008 | 2016–2021 | An expanding window that starts in 2011 needs a few training years first. |

One more difference isn't in any table, because it's a fact about the period, not a choice: the 2021 wave of SPAC restatements (Module 8 §7b). A large share of all 4.02 positives in fiscal 2020–2021 belong to blank-check shells, whose balance sheets are a trust account and little else; a model fed raw balance-sheet items would pick them out at once. Your prediction sample excludes them twice over: they are SIC 6770, inside the financial-firm exclusion (6000–6799), and they tag no revenue or PP&E, so they fail §4's complete-inputs rule. When you build the evaluation sample, confirm `blank_check` is zero, and report how many restated 2020–2021 CIK-years the exclusion removed. (Companies that have since merged out of a SPAC carry their new SIC code, because `sic` in the submissions data is the company's current code, so `blank_check` misses their shell years; the complete-inputs rule still drops those.) The same staff statement also reached companies that had *already* completed their SPAC merger. Nikola, Virgin Galactic, Vertiv, Clarivate, Hostess, AdaptHealth, and a couple of dozen others restated fiscal 2020, and some also 2019, to reclassify their warrants. They have operating SIC codes and full financials, and their 4.02s came after their fiscal-2020 10-Ks, so roughly 30 of them stay in your evaluation sample as fiscal-2020 positives. They are genuine 4.02s, but mechanical ones. Report how many of your restated rows have a `reveal_date` between 2021-04-12 and 2021-06-30.

**Before you run anything**, open `results.md` in your repo and write a short section headed *Predictions*. For each difference above, say whether you expect it to make the raw-data model's advantage over the ratio model *larger* or *smaller* than in the paper, and why. For example: Item 4.02s include plenty of honest errors, like a lease-accounting mistake or a misclassified cash flow. Is an honest error likely to leave the same footprint in the raw numbers as a fraud? And the ratio model loses its market variables (no prices), while the raw model loses only one input: which way does that tilt the comparison? Commit that section, on this branch, **before** you see results. It's the equivalent of pre-registration, and it's the difference between explaining a result and explaining it away.

## 4. Inputs and the evaluation sample

Two feature sets, from the same panel: the raw items for the paper's model, and the ratios for the benchmark.

> **Brief.** Write `src/features_raw.py` that reads `data/final/panel.parquet` and writes `data/features/raw.parquet` keyed by `(cik, fyear)`, with one column per raw item, current year only, exactly as reported (no scaling, no winsorizing: trees don't care about scale, and the paper uses the items as they are). Map the paper's 28 items to your panel's variables from Module 8 §6:
>
> `che, rect, invt, ivst, act, ppegt, ivao, at, ap, dlc, txp, lct, dltt, lt, ceq, pstk, re, sale, cogs, dp, xint, txt, ib, ni, csho, dltis, sstk`
>
> That's 27. The 28th, the fiscal-year-end stock price (`prcc_f`), isn't on EDGAR; leave it out. If Module 8's coverage report showed that gross PP&E (`ppegt`) or shares outstanding (`csho`) is missing for many filers, decide now whether to substitute (net PP&E for gross) or drop the item, and record the decision and the coverage numbers in the docstring. Print each item's share missing.

> **Brief.** Write `src/features_ratio.py` that reads `data/final/panel.parquet` and writes `data/features/ratio.parquet` keyed by `(cik, fyear)`. Drop rows with `at <= 0` or `at_lag <= 0` first (a few shells report zero assets, and every ratio below divides by assets), and report how many. With `avg_at = (at + at_lag) / 2`:
>
> - `log_at = log(at)`
> - `rsst_acc = (noac − noac_lag) / avg_at`, where `noac = at − che − lt − pstk` (and `noac_lag` from the lagged values). This is Richardson et al.'s (2005) accruals measure, ΔWC + ΔNCO + ΔFIN, written in the form that needs the fewest inputs. With WC = (current assets − cash − short-term investments) − (current liabilities − current debt), NCO = (total assets − current assets − long-term investments) − (total liabilities − current liabilities − long-term debt), and FIN = (short-term investments + long-term investments) − (long-term debt + current debt + preferred stock), every term except assets, cash, liabilities, and preferred stock cancels. Prove the identity in a unit test with made-up numbers.
> - `ch_rec = (rect − rect_lag) / avg_at`
> - `ch_inv = (invt − invt_lag) / avg_at`
> - `soft_assets = (at − ppent − che) / at`
> - `ch_cash_sales = cs / cs_lag − 1`, where `cs = sale − (rect − rect_lag)` and `cs_lag` is the prior-`fyear` row's `cs` for the same company (sort by `cik` and `fyear` first, then use `groupby("cik").shift()`, only where that row's `fyear` is exactly `fyear − 1`). Where it's missing (fiscal 2011, or a gap in filings), fall back to `cs_lag = sale_lag`, and report how often the fallback is used. Leave `ch_cash_sales` missing when `cs_lag <= 0`.
> - `ch_roa = (pi − pi_lag) / avg_at` (the change in pretax income, scaled by average assets)
> - `issue = 1 if sstk > 0 or dltis > 0 else 0`
> - `tot_financing = fincf / avg_at`
>
> Don't winsorize here; §6 does it inside each window. Report, for each variable, the share missing and which input caused it.

What you *can't* build from EDGAR alone: book-to-market and the lagged market-adjusted return need stock prices, and they are some of the Dechow model's stronger predictors. So your ratio benchmark is weaker than theirs *by construction*, which makes it easier for the raw model to look good against it. Write that in your *Predictions* section if you haven't.

Every model in §6 must be scored on exactly the same CIK-years, or the comparison is meaningless: a model that drops hard cases because a variable is missing will look better for the wrong reason. `RUSBoostClassifier` also refuses missing values outright. So fix the evaluation sample once, in a file, before any model sees it.

> **Brief.** Write `src/eval_sample.py`. From `data/final/panel.parquet`, `data/features/raw.parquet`, and `data/features/ratio.parquet`, keep CIK-years that:
>
> - have every raw item and every ratio non-missing (after Module 8's zero-fill policy);
> - are not `revealed_before_10k` (`~panel["revealed_before_10k"]`; Module 8 §9: those 10-Ks were written after the restatement was public);
> - are not financial firms (`pd.to_numeric(sic, errors="coerce")` outside 6000–6799, as in the Dechow benchmark; `sic` is a string and about 1% of rows have none, so keep those and report how many).
>
> Write `data/features/eval_sample.parquet` with columns `(cik, fyear, accession, filing_date, sic, blank_check, restated, reveal_date, irregularity, irregularity_reveal_date, event_ids, w, random20, text_path)`. (`w`, `random20`, and `text_path` are only filled for the text sample; Part A ignores them and Part B uses them.) Print rows dropped by cause and by `fyear`, and the number of restated and irregularity rows that survive in each year.

Look at the survivors per year before you go on. If a year has only a handful of irregularity rows left, its metrics will be noise, and you should say so in the write-up rather than let it vanish into an average.

## 5. RUSBoost, in one page

**Boosting** builds trees one after another. Each new tree is trained with more weight on the observations the previous trees got wrong, and the final score is a weighted vote of all of them. **RUS** is random undersampling: before each tree is trained, every positive is kept and the negatives are cut, at random, to the same number. So each tree sees a balanced problem, and because each tree sees a different draw of negatives, the ensemble still learns from all of them.

The paper's settings translate to:

```python
from imblearn.ensemble import RUSBoostClassifier
from sklearn.tree import DecisionTreeClassifier

model = RUSBoostClassifier(
    estimator=DecisionTreeClassifier(min_samples_leaf=5),
    n_estimators=300,
    learning_rate=0.1,
    sampling_strategy=1.0,   # as many negatives as positives, as in the code's 'RatioToSmallest', [1 1]
    random_state=seed,
)
```

Two things don't translate exactly, and you should know which:

- **The trees.** MATLAB's and scikit-learn's decision trees have different defaults beyond the leaf size, most importantly for how deep a tree may grow. The settings above leave depth unlimited. §8 asks you to test whether limiting it changes the answer.
- **The boosting variant.** The two libraries implement the AdaBoost update differently in detail. Same idea, not the same arithmetic.

And one thing that matters more than either: **randomness.** With a few dozen positives in a training window, which negatives each tree happens to draw moves the result. A single run can look better or worse than the model really is. So you'll run every RUSBoost model with five seeds and look at how much the answer moves.

## 6. Estimate and evaluate

An expanding window, the paper's two-year gap, and your reveal-date rule:

| Train fiscal years | Test fiscal year | Label and filing cutoff for training |
|---|---|---|
| 2011–2014 | 2016 | 2016-06-30 |
| 2011–2015 | 2017 | 2017-06-30 |
| 2011–2016 | 2018 | 2018-06-30 |
| 2011–2017 | 2019 | 2019-06-30 |
| 2011–2018 | 2020 | 2020-06-30 |
| 2011–2019 | 2021 | 2021-06-30 |

The cutoff is set by *when the test-year filings could first be scored*. Under the Compustat convention from Module 8, fiscal 2016 runs from year-ends in June 2016 through May 2017, so the earliest fiscal-2016 10-Ks arrive in the summer of 2016. A model that scores them can only have learned from what was public before then. That puts the cutoff at June 30 of the test year, and it applies to two things:

- **Labels.** A training row counts as restated only if its `reveal_date` is on or before the cutoff (for the irregularity outcome, its `irregularity_reveal_date`).
- **Filings.** A few training rows were *filed* after the cutoff, mostly late filers. Drop any training row whose `filing_date` is after the cutoff, and report how many.

Test-year labels are the eventual truth: every restatement known as of your Module 8 download.

**The serial-fraud check.** The paper's code relabels training years that belong to the same fraud case as a test-year fraud. You don't need that rule, and here's the argument. A training row is positive only if its restatement event was revealed by the cutoff, June 30 of the test year. A test row from the *same* event survives into the evaluation sample only if its 10-K was filed *before* that event was revealed (otherwise it's `revealed_before_10k`). Test-year 10-Ks are filed after their fiscal year-end, which is no earlier than June of the test year. So a single event can almost never be positive on both sides. *Almost never* is not *never*, so don't take the argument on trust: assert it. For each window, collect the event IDs of training positives and of test positives, and check that they don't overlap. If they do, apply the paper's rule (relabel those training rows as 0) and report how many rows it touched.

> **Brief.** Write `src/evaluate.py`. Restrict everything, training and testing, to rows in `data/features/eval_sample.parquet`, and `assert` that every model scores the identical set of `(cik, fyear)` in each test year. For each test year, each outcome, and each model below:
>
> 1. Take the window's training rows (per the table and the cutoff rules) and the test year's rows. Run the serial-fraud check.
> 2. Fit and score:
>
> | Model | Inputs | Fit |
> |---|---|---|
> | LOGIT-RATIO | ratios (§4) | Winsorize every continuous ratio at the 1st and 99th percentiles, with caps computed on the training rows and applied to both; standardize with the training rows' mean and SD; `LogisticRegression(C=1.0, max_iter=5000)`. |
> | RUS-RATIO | ratios (§4) | §5's `RUSBoostClassifier`, five seeds (575–579); the score is the mean of the five predicted probabilities. |
> | RUS-RAW | raw items (§4) | The same, on the raw items. |
>
> 3. For each test year, compute: **AUC** (`roc_auc_score`); and, with `k = ceil(0.01 × number of test rows)`, **NDCG@k**, **sensitivity@k** (positives in the top *k* ÷ all positives), and **precision@k** (positives in the top *k* ÷ *k*). Write NDCG yourself: rank the test rows by score, `DCG = Σ rel_i / log2(i + 1)` over ranks *i* = 1…*k*, where `rel_i` is 1 for a positive; divide by the DCG of a perfect ranking, which puts `min(k, number of positives)` positives at the top. Unit-test it: with *k* = 3 and positives at ranks 1 and 3 out of two positives, NDCG = (1 + 0.5) / (1 + 1/log2 3) ≈ 0.920.
> 4. For the RUSBoost models, also compute every metric for each **single** seed, and report the mean, minimum, and maximum across the five.
>
> Outcomes: `restated` (training label `restated == 1` and `reveal_date` on or before the cutoff) and `irregularity` (with `irregularity_reveal_date`). Pool AUC across the six test years; average NDCG@k, sensitivity@k, and precision@k across years. For three pairs (RUS-RAW vs LOGIT-RATIO, RUS-RAW vs RUS-RATIO, RUS-RATIO vs LOGIT-RATIO), compute the difference in pooled AUC and in mean NDCG@k with a **cluster bootstrap by CIK**: resample CIKs with replacement 1,000 times (seed 575), recompute both models' metrics on each resample, and report the 2.5th and 97.5th percentiles of the difference. Skip any resample, or any test year, that lacks both classes, report how many were used, and report such a year's metrics as undefined rather than letting a NaN into an average. If a training window has no positives for an outcome, skip that window for that outcome and say so. Write `results/m9/metrics.csv`, `results/m9/metrics_by_seed.csv`, and `results/m9/diffs.csv`, each with a column saying which outcome each row is.

Five choices in that brief are worth understanding rather than just accepting.

- **Why no sampling weights.** Module 8 sampled CIK-years for *text*. Part A uses no text, so it scores the whole population, and there's nothing to reweight. Part B will need the weights again.
- **Why NDCG@1% and not only AUC.** AUC compares every positive with every negative, including the thousands at the bottom of the list that no one will ever look at. An audit team or an SEC reviewer can look at the top few dozen. NDCG@1% rewards a model for putting restaters at the very top, and more for rank 1 than for rank 30.
- **Why bootstrap by CIK, not by row.** The same company appears in several test years, and its years are not independent draws. Resampling rows pretends you have more independent evidence than you do and gives confidence intervals that are too narrow. Resampling companies keeps each company's years together.
- **Why five seeds.** If the single-seed metrics for one model spread wider than the gap between two models, a one-seed comparison could have gone either way. Averaging the probabilities makes the score more stable; reporting the spread tells you how much to trust a single run.
- **Why keep the gap when you have `reveal_date`.** The paper's two-year gap is a blunt guard against using labels that weren't known yet. Your cutoff rule does that job precisely, so the gap mostly throws away a year of training data. Keep it for the replication; §8 asks you to drop it and see.

## 7. Read the results

Build the table the paper would have built:

| Model | AUC (all 4.02s) | NDCG@1% (all 4.02s) | AUC (irregularities) | NDCG@1% (irregularities) |
|---|---|---|---|---|
| LOGIT-RATIO | | | | |
| RUS-RATIO | | | | |
| RUS-RAW | | | | |

And the differences with their bootstrap intervals. Then answer, in `results.md`:

1. **Does the paper's result hold here?** Does RUS-RAW beat LOGIT-RATIO, on AUC and on NDCG@1%, with an interval that excludes zero? Say "yes," "partially," or "no," with numbers.
2. **Is it the model or the inputs?** RUS-RATIO separates the two: same model as RUS-RAW, same inputs as LOGIT-RATIO. What does it say about where any gain comes from?
3. **Which of your *Predictions* held?** Go through them one by one. Where you were wrong, what does that tell you?
4. **All restatements versus irregularities.** Is the raw model more useful for one outcome than the other? Is that what you'd expect if fraud leaves a different footprint in the numbers from honest error? What did the de-SPAC warrant restatements that stayed in your sample do to fiscal 2020?
5. **Who is at the top of the list?** For one test year, take the 20 CIK-years RUS-RAW scores highest. Look up who they are: size, industry, whether they restated. Is the model finding misreporting, or finding small, unprofitable, newly listed companies that restate more often for other reasons? Both can be useful to an auditor, but they're different findings, and the second one isn't what the paper claims.
6. **How much did the seeds matter?** Compare the single-seed spread with the differences between models.

What matters in Part A is not whether your numbers match the paper's. A careful build that finds a weaker effect on your data and explains why is a better result than a sloppy one that happens to match.

## 8. One robustness check, and the PR

Pick one check, run it, and report whether the answer to question 1 changes:

- **Drop the gap:** train through *t* − 1 (still with the cutoff rules). Does the extra year of training help, and do the reveal-date rules still hold?
- **Shallower trees:** `DecisionTreeClassifier(min_samples_leaf=5, max_leaf_nodes=11)` instead of unlimited depth.
- **More trees:** 1,000 instead of 300.
- **Keep financial firms** (SIC 6000–6799) for the RUSBoost models, on their own evaluation sample.
- **Drop the warrant wave:** remove positives whose `reveal_date` falls between 2021-04-12 and 2021-06-30.
- **Fewer raw items:** drop the items you substituted or had to zero-fill most often, and see whether the raw model cares.

Then open the PR:

```bash
git add src tests results/m9 results.md
git commit -m "M9 Part A: RUSBoost on raw XBRL items vs. ratio benchmark, Item 4.02 restatements"
git push -u origin feature/m9-replication
gh pr create --title "M9 Part A: Raw-data machine learning vs. ratios for predicting Item 4.02 restatements" --body "$(cat <<'EOF'
Replication of the design in Bao, Ke, Li, Yu & Zhang (2020, JAR) on EDGAR 2011–2021.

- Raw XBRL items and Dechow-style ratios, on one fixed evaluation sample
- LOGIT-RATIO, RUS-RATIO, RUS-RAW; expanding windows with a two-year gap; reveal-date-aware training labels; serial-fraud check
- AUC and NDCG@1% by test year; cluster-bootstrap (by CIK) intervals for differences; five seeds per RUSBoost model

See results.md for predictions (committed before results), the tables, and the discussion.
EOF
)"
```

Review your own diff on GitHub before you merge, the Module 3 way. The three places to look hardest: anything that computes a statistic across years (does any window see a later year's data?), anything that filters rows (are all three models scored on the same CIK-years?), and the serial-fraud check (did it run, and what did it find?).

## 9. Part B — Your own predictor

Part A gave you a benchmark and a way to test against it honestly. Now you decide what to test. The question is the same — *can you tell, from what a company files, that its financial statements will later be restated?* — and the answer has to be an idea you came up with, built from EDGAR data.

Part B has three steps, and they mirror the three jobs that stay with you when an agent writes the code: **thinking** (the proposal), **checking** (the build), and **communicating** (the memo).

### 9a. Propose, before you test

On a new branch (`feature/m9-own-idea`), write `proposal.md` and commit it **before** you build anything. One page:

1. **The signal.** What you'll measure, in one sentence.
2. **Why it should work.** The mechanism: does it capture an *incentive* to misreport, an *opportunity* to do it, or a *symptom* of reporting that's already going wrong? Cite anything that supports it.
3. **How you'll measure it from EDGAR.** Which filings, which fields or text, and which CIK-years it exists for.
4. **When it's known.** Every input must be public on or before the 10-K's `filing_date`. Say how you'll enforce that.
5. **What else it might be measuring.** Most signals are partly size, industry, youth, or financial distress in disguise. Say how you'll check (for example, does it still add anything on top of RUS-RAW, which already sees size and profitability?).
6. **What you expect.** Direction and rough size. A prediction you can be wrong about.

Some ideas others have used, to show what's possible. They're examples, not a menu, and the best proposals won't be on this list:

- **What changed in the 10-K.** Year-over-year similarity of the text, or of one section such as the risk factors (Cohen, Malloy, and Nguyen 2020, "Lazy Prices").
- **SEC comment letters.** The staff's review correspondence is public on EDGAR (`CORRESP` and `UPLOAD` filings). Mind the timing: the SEC releases it only after the review is finished, often months later.
- **Auditor changes and late filings.** 8-K Item 4.01, and `NT 10-K` notices, both already in your `filings.parquet`.
- **Internal control.** Whether management or the auditor reports a material weakness in internal control over financial reporting.
- **How the company uses XBRL.** The share of its own custom tags instead of standard ones, or how often its tags change from year to year.
- **A modern text representation.** Sentence embeddings or LLM-labeled themes of the MD&A (the optional Modules 20–21 show how).

### 9b. Build it, and check it

Add your signal to the Part A harness as new features, and compare a baseline with the baseline plus your signal, **on the same rows**, with the same windows, cutoff rules, bootstrap, and seeds. Use whichever Part A model did best as the baseline. A careful null result is a full-credit result.

Four rules keep it honest:

- **Timing is tested, not assumed.** Store the date each input became public, and `assert` it's on or before the row's `filing_date`.
- **If your signal uses the 10-K text,** you only have it for Module 8's case-control sample. Run both the baseline and your model on those rows only, and pass `w` to every AUC (`sample_weight=w`) and to the logistic regression. Don't report NDCG@1% there: the top 1% of a sample that keeps every restater is not the top 1% of the population. (RUSBoost balances the classes in every tree anyway, so training it on the sample is fine.)
- **Anything fit on the text without labels** (a vocabulary, a topic model, a dimension reduction of embeddings, clusters) is fit on each window's `random20` rows only, filed by the cutoff, so that future restatements can't shape it. That's the reason Module 8 drew `random20` without looking at labels.
- **If you use an LLM,** apply Module 8 §8a's habits (structured output, `<document>` tags, a cache keyed by a hash of the input), and **estimate the cost before you run it**: a full 10-K is tens of thousands of tokens, and the text sample is about 20,000 filings. Run it on one section, or on a subsample, if the estimate is too high.

Write the results into `results.md` under a *Part B* heading: the baseline and baseline-plus-signal metrics, the difference with its bootstrap interval, the answer to proposal question 5, and where your proposal's expectations held or didn't.

### 9c. Present it

Write a one-page memo to an audit partner who is deciding whether to use your signal when planning engagements, and be ready to present it in five minutes. Lead with the answer: does your signal help find companies whose statements will be restated, by how much, and how sure are you? Then the evidence, the limits (what your data can't tell you, what the signal might really be measuring), and a recommendation. The partner doesn't need to know what RUSBoost is. They need to know whether to trust the result and what to do with it.

Open a second PR for Part B. The proposal commit should come first in its history, before any results.

## 10. Where this goes next *(optional)*

The optional Part 4 picks up several threads from this module: [Module 19](../../part-4-agentic-ai-methods-and-pipelines/module-19-gradient-boosted-trees/README.md) on gradient-boosted trees (a close relative of RUSBoost), and [Module 20](../../part-4-agentic-ai-methods-and-pipelines/module-20-bert-for-financial-text/README.md) and [Module 21](../../part-4-agentic-ai-methods-and-pipelines/module-21-llm-zero-shot-extraction-and-classification/README.md) on modern text representations, if your Part B idea needs one.
