# Module 9 — Walkthrough: Predicting Restatements — Replicate, Then Propose

This module has two parts, and they're graded separately.

- **Part A (§1–§8): replicate.** You implement the design of Bao, Ke, Li, Yu, and Zhang (2020) on the panel you built in Module 8: a machine-learning model fed raw financial statement data, compared with a model built on the ratios experts chose, evaluated strictly out of sample.
- **Part B (§9): propose.** You come up with your own idea for predicting restatements from EDGAR data, write it down before you test it, test it with Part A's machinery, and present what you found.

Part A gives you a working benchmark and an evaluation setup you can trust. Part B is where you do what the coding agent can't do for you: decide what's worth testing, check that the test is honest, and explain the result to someone who has to act on it.

## 1. The design on one page

Before any code, you need the design in your head precisely enough to build it. Here it is, from the paper, with section and table numbers so you can check each line. Read Sections 3–6 of the paper and check this table against them. The authors' public code (linked in Going Deeper) agrees with the paper except on one setting, noted in the Model row; where the two disagree, follow the paper and say so in your write-up.

| | Bao, Ke, Li, Yu, and Zhang (2020) |
|---|---|
| **Question** | Can a machine-learning model fed raw financial statement data detect accounting fraud out of sample better than models built on financial ratios that experts selected? |
| **Sample** | All publicly listed U.S. firms in Compustat, fiscal 1991–2008 (§3.1). Robustness tests extend the test period to 2011 and 2014 (Table 5). |
| **Outcome** | Fraud firm-years identified from SEC Accounting and Auditing Enforcement Releases (AAERs), from the Berkeley CFRM database plus the authors' hand collection through 2018 (§3.2). Under 1% of firms a year. |
| **Inputs** | **28 raw financial data items**, used as reported, with no ratios (§3.4, Table 2): cash and short-term investments, receivables, inventories, short-term investments, current assets, PP&E, investments and advances, total assets, accounts payable, debt in current liabilities, income taxes payable, current liabilities, long-term debt, total liabilities, common equity, preferred stock, retained earnings, sales, cost of goods sold, depreciation and amortization, interest expense, income taxes, income before extraordinary items, net income, common shares outstanding, fiscal-year-end stock price, long-term debt issuance, and sale of common and preferred stock. They're the inputs of the two benchmark models combined: the 24 items of Cecchini et al. (2010) with under 25% missing, plus 4 that only Dechow et al. (2011) need. |
| **Benchmarks** | (1) The **Dechow et al. model**: logistic regression on **14 financial ratios** built from the same 28 items, 11 from Dechow et al. (2011) plus 3 from Beneish (1999) and Summers and Sweeney (1998) (§3.4). (2) The **Cecchini et al. model**: a support vector machine with a "financial kernel" that turns the 28 items into 2,268 ratios and changes in ratios (§5.2). |
| **Model** | **RUSBoost**: boosted decision trees in which each tree is trained on every fraud observation plus an equal-sized random draw of non-fraud observations (§2). Minimum leaf size 5, chosen by training on 1991–1999 and validating on 2000–2001; learning rate 0.1; one-to-one undersampling; random seed fixed at 0; MATLAB (§6.2). **Trees: 3,000 in the paper (§6.2), 300 in the public code.** |
| **Estimation** | Training periods of more than 10 years, and a 24-month gap between the last training year and the test year, because frauds take about two years on average to come to light (§3.1). To score 2003, train on 1991–2001. |
| **Serial frauds** | Many frauds run for several years (median two). If a fraud case spans both the training and test periods, its training years are relabeled as non-fraud, so the model can't score well by recognizing a company it was trained on (§3.3). Without this rule RUSBoost's AUC rises from 0.725 to 0.801, and its NDCG@k triples (Table 6). |
| **Evaluation** | Out of sample, test years 2003–2008, with each metric computed per test year and then averaged across the six years (§4, Table 3). AUC, and **NDCG@k** with *k* the top 1% of a test year's firms, alongside sensitivity and precision in that top 1%. |
| **Headline** | RUSBoost on the 28 raw items: average AUC 0.725 and NDCG@k 0.049, against 0.672 and 0.028 for the Dechow et al. model and 0.626 and 0.020 for the Cecchini et al. model (Table 3). In its top 1%, RUSBoost finds 16 frauds over the six test years; the Dechow et al. model finds 9. Neither ratios fed to RUSBoost nor raw items fed to a logistic regression do as well (Tables 3 and 4). |

Three ideas in that table do most of the work, and your build has to keep all three.

1. **Raw inputs, not expert ratios.** A ratio is a hypothesis someone had about where misreporting shows up. Feeding the model the raw items lets it find combinations nobody thought to compute. Whether that actually helps is the paper's question, and it's yours too.
2. **Rare events need their own methods and metrics.** Restatements are a few percent of CIK-years. A model trained on the raw data mostly learns what a normal company looks like; RUSBoost rebalances every round by undersampling. And an auditor or regulator can only look at a handful of companies, so NDCG@1% asks: *how good is the very top of your list?*
3. **Time.** Every number that matters comes from a year the model has never seen, trained only on what was known before it. The gap and the serial-fraud rule are the paper's ways of enforcing that with AAER labels. They don't enforce it fully, and the authors say so: some frauds in their training years weren't public yet when a real-time model would have been built (footnote 7). You'll enforce it with the `reveal_date` you built in Module 8, and you'll check that it does the same job (§6).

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
| Period | fiscal 1991–2008 | fiscal 2011–2021 | XBRL makes financials free from 2011 onward. |
| Outcome | AAER fraud firm-years, under 1% of firms a year | Item 4.02 restatements (all), and the subset flagged as irregularities (Module 8 §8a) | 4.02s are public and dated. AAERs are fewer and later, and the curated AAER dataset is a research product. Irregularities are your closest public stand-in for fraud. |
| Inputs | 28 raw items from Compustat | 27 of them (§4): no stock price, and net PP&E for PP&E | EDGAR has no prices. Gross PP&E is usually in the notes, which the SEC's data sets no longer carry (Module 8 §6c); the paper treats gross and net PP&E as equivalent (footnote 12). |
| Ratio benchmark | 14 ratios, logistic regression | 13 of them: no book-to-market | Book-to-market needs the stock price. |
| Second benchmark | Cecchini et al.'s SVM with a financial kernel | none | It did worse than the ratio model in the paper, and it's slow to train. |
| Sample | All Compustat firm-years with the inputs | Non-financial CIK-years in your panel with every input, the **whole population**, not a sample | Part A needs no text, so it uses every CIK-year, and no sampling weights. The paper doesn't say it drops financial firms; you do, as Dechow et al. (2011) did, because their ratios don't mean the same thing for a bank. |
| Training length | more than 10 years | 3 to 8 years | Your panel starts in 2011, and the change ratios need a prior year (§4), so training starts in 2012. |
| Label timing | Two-year gap; serial frauds relabeled | The same gap, plus training labels cut off by `reveal_date` | You know when each restatement became public; the paper didn't (its footnote 7). |
| Software | MATLAB, one seed | Python `imbalanced-learn`, five seeds | Same algorithm family and settings where they translate; not identical (§5). |
| Test years | 2003–2008 | 2016–2021 | An expanding window needs a few training years first. |

One more difference isn't in any table, because it's a fact about the period, not a choice: the 2021 wave of SPAC restatements (Module 8 §7b). A large share of all 4.02 positives in fiscal 2020–2021 belong to blank-check shells, whose balance sheets are a trust account and little else; a model fed raw balance-sheet items would pick them out at once. Your prediction sample excludes them twice over: they are SIC 6770, inside the financial-firm exclusion (6000–6799), and they tag no revenue or PP&E, so they fail §4's complete-inputs rule. When you build the evaluation sample, confirm `blank_check` is zero, and report how many restated 2020–2021 CIK-years the exclusion removed. (Companies that have since merged out of a SPAC carry their new SIC code, because `sic` in the submissions data is the company's current code, so `blank_check` misses their shell years; the complete-inputs rule still drops those.) The same staff statement also reached companies that had *already* completed their SPAC merger. Nikola, Virgin Galactic, Vertiv, Clarivate, Hostess, AdaptHealth, and a couple of dozen others restated fiscal 2020, and some also 2019, to reclassify their warrants. They have operating SIC codes and full financials, and their 4.02s came after their fiscal-2020 10-Ks, so roughly 30 of them stay in your evaluation sample as fiscal-2020 positives. They are genuine 4.02s, but mechanical ones. Report how many of your restated rows have a `reveal_date` between 2021-04-12 and 2021-06-30.

**Before you run anything**, open `results.md` in your repo and write a short section headed *Predictions*. For each difference above, say whether you expect it to make the raw-data model's advantage over the ratio model *larger* or *smaller* than in the paper, and why. For example: Item 4.02s include plenty of honest errors, like a lease-accounting mistake or a misclassified cash flow. Is an honest error likely to leave the same footprint in the raw numbers as a fraud? Both models lose their one price-based input, but they don't lose the same amount: in the paper's RUSBoost, the stock price ranks 7th of 28 in importance, and shares outstanding, which you do have, ranks 1st (Table 7). Which way does that tilt the comparison? And with 3 to 8 years of training data instead of 10-plus, which model do you expect to suffer more: the one with 13 inputs and a fixed functional form, or the one with 27 inputs and thousands of possible splits? Commit that section, on this branch, **before** you see results. It's the equivalent of pre-registration, and it's the difference between explaining a result and explaining it away.

## 4. Inputs and the evaluation sample

Two feature sets, from the same panel: the raw items for the paper's model, and the ratios for the benchmark.

> **Brief.** Write `src/features_raw.py` that reads `data/final/panel.parquet` and writes `data/features/raw.parquet` keyed by `(cik, fyear)`, with one column per raw item, current year only, exactly as reported (no scaling, no winsorizing: trees don't care about scale, and the paper uses the items as they are). Map the paper's 28 items to your panel's variables from Module 8 §6:
>
> `che, rect, invt, ivst, act, ppent, ivao, at, ap, dlc, txp, lct, dltt, lt, ceq, pstk, re, sale, cogs, dp, xint, txt, ib, ni, csho, dltis, sstk`
>
> That's 27. The 28th, the fiscal-year-end stock price (`prcc_f`), isn't on EDGAR; leave it out. For PP&E, use net PP&E (`ppent`): gross PP&E is usually only in the notes, and the paper itself treats the two as equivalent (its footnote 12). Shares outstanding (`csho`) is the paper's most important input (Table 7), so look hard at its coverage in Module 8's report; if it's missing for many filers, say so here rather than letting the complete-inputs rule quietly drop them. Record the coverage numbers in the docstring, and print each item's share missing.

The ratio benchmark is the paper's Dechow et al. model: 14 ratios, of which you can build 13. The authors' data file on GitHub carries all 14 under the names in brackets, so you can see exactly what they built. For the definitions, the source is Dechow et al. (2011), Table 3; check every formula below against it, and write down any place where you differ.

> **Brief.** Write `src/features_ratio.py` that reads `data/final/panel.parquet` and writes `data/features/ratio.parquet` keyed by `(cik, fyear)`. Drop rows with `at <= 0` or `at_lag <= 0` first (a few shells report zero assets, and every ratio below divides by assets), and report how many. Write `Δx` for `x − x_lag`, use `avg_at = (at + at_lag) / 2`, and use `ppent` wherever a ratio needs PP&E.
>
> Four of the ratios are *changes* in a ratio, so they need the ratio's value for the prior year. Take it from the same company's row for `fyear − 1` (sort by `cik` and `fyear`, `groupby("cik").shift()`, and use the shifted value only where that row's `fyear` is exactly `fyear − 1`); call it `prev`. With no such row (fiscal 2011, a company's first year, or a gap in filings), the change is missing. Report how often, by `fyear`.
>
> 1. `wc_acc` [dch_wc] `= ((Δact − Δche) − (Δlct − Δdlc − Δtxp)) / avg_at`, working-capital accruals.
> 2. `rsst_acc` [ch_rsst] `= Δnoac / avg_at`, where `noac = at − che − lt − pstk`. This is Richardson et al.'s (2005) accruals measure, ΔWC + ΔNCO + ΔFIN, written in the form that needs the fewest inputs. With WC = (current assets − cash − short-term investments) − (current liabilities − current debt), NCO = (total assets − current assets − long-term investments) − (total liabilities − current liabilities − long-term debt), and FIN = (short-term investments + long-term investments) − (long-term debt + current debt + preferred stock), every term except assets, cash, liabilities, and preferred stock cancels. Prove the identity in a unit test with made-up numbers.
> 3. `ch_rec` [dch_rec] `= Δrect / avg_at`
> 4. `ch_inv` [dch_inv] `= Δinvt / avg_at`
> 5. `soft_assets` [soft_assets] `= (at − ppent − che) / at`
> 6. `ch_cs` [ch_cs] `= cs / prev(cs) − 1`, the percentage change in cash sales, where `cs = sale − Δrect`. Missing when `prev(cs) <= 0`.
> 7. `ch_cm` [ch_cm] `= cm / prev(cm) − 1`, the percentage change in cash margin, where `cm = 1 − (cogs − Δinvt + Δap) / (sale − Δrect)`. Missing when `sale − Δrect <= 0` or `prev(cm) <= 0`.
> 8. `ch_roa` [ch_roa] `= roa − prev(roa)`, where `roa = ib / avg_at`.
> 9. `ch_fcf` [ch_fcf] `= fcf − prev(fcf)`, where `fcf = ib / avg_at − rsst_acc`: earnings minus accruals, the cash part of earnings.
> 10. `issue` [issue] `= 1 if sstk > 0 or dltis > 0 else 0`
> 11. `dpi` [dpi] `= (dp_lag / (dp_lag + ppent_lag)) / (dp / (dp + ppent))`, Beneish's depreciation index. Missing when either denominator, or `dp`, is 0.
> 12. `reoa` [reoa] `= re / at`
> 13. `ebit` [EBIT] `= (ib + xint + txt) / at`
>
> The 14th, book-to-market [bm], needs the stock price; leave it out. Don't winsorize here; §6 does it inside each window. Report, for each ratio, the share missing and which input or rule caused it.

So your ratio benchmark is missing one of its 14 inputs, and your raw model is missing one of its 28. Neither loss is neutral: book-to-market is one of the stronger predictors in Dechow et al. (2011), and the stock price ranks 7th in the paper's RUSBoost. Write in your *Predictions* section which model you think loses more.

Every model in §6 must be scored on exactly the same CIK-years, or the comparison is meaningless: a model that drops hard cases because a variable is missing will look better for the wrong reason. `RUSBoostClassifier` also refuses missing values outright. So fix the evaluation sample once, in a file, before any model sees it.

> **Brief.** Write `src/eval_sample.py`. From `data/final/panel.parquet`, `data/features/raw.parquet`, and `data/features/ratio.parquet`, keep CIK-years that:
>
> - have every raw item and every ratio non-missing (after Module 8's zero-fill policy);
> - are not `revealed_before_10k` (`~panel["revealed_before_10k"]`; Module 8 §9: those 10-Ks were written after the restatement was public);
> - are not financial firms (`pd.to_numeric(sic, errors="coerce")` outside 6000–6799, as in Dechow et al. (2011), whose ratios don't mean the same thing for a bank's balance sheet; `sic` is a string and about 1% of rows have none, so keep those and report how many).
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
    n_estimators=3000,       # the paper's number; a ceiling, not a count (see below)
    learning_rate=0.1,
    sampling_strategy=1.0,   # as many negatives as positives: the paper's 'RatioToSmallest' of 1:1
    random_state=seed,
)
```

Three things don't translate exactly, and you should know which:

- **How many trees you actually get.** The paper says 3,000 trees; the authors' public code uses 300. In `imbalanced-learn` the number hardly matters, because `n_estimators` is only a ceiling. After each tree, the library computes that tree's weighted error on the *whole* training set, and once a tree does no better than a coin flip (error of 0.5 or more), it discards that tree and stops adding more. On made-up data with a few percent positives, a fit asked for 300 trees stopped at 183, and asked for 3,000 it stopped at the same 183. So record `len(model.estimators_)` after every fit, and report it. A model that stopped at 10 trees is a different model from the paper's, whatever you asked for.
- **The trees themselves.** MATLAB's and scikit-learn's decision trees have different defaults beyond the leaf size, most importantly for how deep a tree may grow. The settings above leave depth unlimited. §8 lets you test whether limiting it changes the answer.
- **The boosting variant.** The two libraries implement the AdaBoost update differently in detail. Same idea, not the same arithmetic.

And one thing that matters more than any of them: **randomness.** With a few dozen positives in a training window, which negatives each tree happens to draw moves the result. A single run can look better or worse than the model really is. The paper fixes one seed (0) so its numbers can be reproduced exactly; that makes them reproducible, not stable. You'll run every RUSBoost model with five seeds and look at how much the answer moves.

## 6. Estimate and evaluate

An expanding window, the paper's two-year gap, and your reveal-date rule:

| Train fiscal years | Test fiscal year | Label and filing cutoff for training |
|---|---|---|
| 2012–2014 | 2016 | 2016-06-30 |
| 2012–2015 | 2017 | 2017-06-30 |
| 2012–2016 | 2018 | 2018-06-30 |
| 2012–2017 | 2019 | 2019-06-30 |
| 2012–2018 | 2020 | 2020-06-30 |
| 2012–2019 | 2021 | 2021-06-30 |

Training starts in 2012 because fiscal 2011 rows have no prior-year row for the change ratios (§4), so they aren't in the evaluation sample.

The cutoff is set by *when the test-year filings could first be scored*. Under the Compustat convention from Module 8, fiscal 2016 runs from year-ends in June 2016 through May 2017, so the earliest fiscal-2016 10-Ks arrive in the summer of 2016. A model that scores them can only have learned from what was public before then. That puts the cutoff at June 30 of the test year, and it applies to two things:

- **Labels.** A training row counts as restated only if its `reveal_date` is on or before the cutoff (for the irregularity outcome, its `irregularity_reveal_date`).
- **Filings.** A few training rows were *filed* after the cutoff, mostly late filers. Drop any training row whose `filing_date` is after the cutoff, and report how many.

Test-year labels are the eventual truth: every restatement known as of your Module 8 download.

**The serial-fraud check.** The paper relabels training years that belong to the same fraud case as a test-year fraud (§3.3), and shows why it matters: without the rule, RUSBoost's average NDCG@k rises from 0.049 to 0.158, while the logistic models barely move (Table 6). A flexible model is good at recognizing a *company* it has seen, which isn't the same as recognizing fraud. You don't need the paper's rule, and here's the argument. A training row is positive only if its restatement event was revealed by the cutoff, June 30 of the test year. A test row from the *same* event survives into the evaluation sample only if its 10-K was filed *before* that event was revealed (otherwise it's `revealed_before_10k`). Test-year 10-Ks are filed after their fiscal year-end, which is no earlier than June of the test year. So a single event can almost never be positive on both sides. *Almost never* is not *never*, so don't take the argument on trust: assert it. For each window, collect the event IDs of training positives and of test positives, and check that they don't overlap. If they do, apply the paper's rule (relabel those training rows as 0) and report how many rows it touched.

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
> 4. For the RUSBoost models, also compute every metric for each **single** seed, and report the mean, minimum, and maximum across the five. Record the number of trees each fit actually kept (`len(model.estimators_)`, §5) in `metrics_by_seed.csv`.
>
> Outcomes: `restated` (training label `restated == 1` and `reveal_date` on or before the cutoff) and `irregularity` (with `irregularity_reveal_date`). Average every metric across the six test years, as the paper does (Table 3). For three pairs (RUS-RAW vs LOGIT-RATIO, RUS-RAW vs RUS-RATIO, RUS-RATIO vs LOGIT-RATIO), compute the difference in mean AUC and in mean NDCG@k with a **cluster bootstrap by CIK**: resample CIKs with replacement 1,000 times (seed 575), recompute both models' metrics on each resample, and report the 2.5th and 97.5th percentiles of the difference. Skip any resample, or any test year, that lacks both classes, report how many were used, and report such a year's metrics as undefined rather than letting a NaN into an average. If a training window has no positives for an outcome, skip that window for that outcome and say so. Write `results/m9/metrics.csv`, `results/m9/metrics_by_seed.csv`, and `results/m9/diffs.csv`, each with a column saying which outcome each row is.

Five choices in that brief are worth understanding rather than just accepting.

- **Why no sampling weights.** Module 8 sampled CIK-years for *text*. Part A uses no text, so it scores the whole population, and there's nothing to reweight. Part B will need the weights again.
- **Why NDCG@1% and not only AUC.** AUC compares every positive with every negative, including the thousands at the bottom of the list that no one will ever look at. An audit team or an SEC reviewer can look at the top few dozen. NDCG@1% rewards a model for putting restaters at the very top, and more for rank 1 than for rank 30.
- **Why bootstrap by CIK, not by row.** The same company appears in several test years, and its years are not independent draws. Resampling rows pretends you have more independent evidence than you do and gives confidence intervals that are too narrow. Resampling companies keeps each company's years together. (The paper tests differences with a t-test across its six test-year averages, and notes that six observations give it little power.)
- **Why five seeds.** If the single-seed metrics for one model spread wider than the gap between two models, a one-seed comparison could have gone either way. Averaging the probabilities makes the score more stable; reporting the spread tells you how much to trust a single run.
- **Why keep the gap when you have `reveal_date`.** The paper's two-year gap is a blunt guard against using labels that weren't known yet, and the authors acknowledge it isn't a complete one (footnote 7). Your cutoff rule does that job precisely, so the gap mostly throws away a year of training data. Keep it for the replication; §8 lets you drop it and see.

## 7. Read the results

Build the table the paper would have built:

| Model | Paper: AUC | Paper: NDCG@1% | AUC (all 4.02s) | NDCG@1% (all 4.02s) | AUC (irregularities) | NDCG@1% (irregularities) |
|---|---|---|---|---|---|---|
| LOGIT-RATIO | 0.672 | 0.028 | | | | |
| RUS-RATIO | 0.659 | 0.017 | | | | |
| RUS-RAW | 0.725 | 0.049 | | | | |

The paper's columns are its averages over 2003–2008, from Table 3 (LOGIT-RATIO, RUS-RAW) and Table 4 (RUS-RATIO). Add the differences with their bootstrap intervals. Then answer, in `results.md`:

1. **Does the paper's result hold here?** Does RUS-RAW beat LOGIT-RATIO, on AUC and on NDCG@1%, with an interval that excludes zero? Say "yes," "partially," or "no," with numbers. Then hold the paper to the same standard: its own p-values for RUS-RAW against the Dechow et al. model are 0.167 for AUC and 0.479 for NDCG@k (Table 3), and the authors say they rely on the size of the differences rather than on the tests. Is a large difference that isn't statistically distinguishable from zero evidence for the claim? How should that change the way you word your own answer?
2. **Is it the model or the inputs?** RUS-RATIO separates the two: same model as RUS-RAW, same inputs as LOGIT-RATIO. The paper's answer is *neither alone*: RUSBoost on the ratios did no better than the logistic regression on them, and a logistic regression on the raw items had a higher AUC (0.690) but almost no ability to put frauds at the very top (NDCG@k 0.006). What does your RUS-RATIO say about where any gain comes from?
3. **Which of your *Predictions* held?** Go through them one by one. Where you were wrong, what does that tell you?
4. **All restatements versus irregularities.** Is the raw model more useful for one outcome than the other? Is that what you'd expect if fraud leaves a different footprint in the numbers from honest error? What did the de-SPAC warrant restatements that stayed in your sample do to fiscal 2020?
5. **Who is at the top of the list?** For one test year, take the 20 CIK-years RUS-RAW scores highest. Look up who they are: size, industry, whether they restated. Is the model finding misreporting, or finding small, unprofitable, newly listed companies that restate more often for other reasons? Both can be useful to an auditor, but they're different findings, and the second one isn't what the paper claims.
6. **How much did the seeds matter?** Compare the single-seed spread with the differences between models. And how many trees did your RUSBoost fits keep (§5)? If it's far below 3,000, say what that means for how close your model is to the paper's.

What matters in Part A is not whether your numbers match the paper's. A careful build that finds a weaker effect on your data and explains why is a better result than a sloppy one that happens to match.

## 8. One robustness check, and the PR

Pick one check, run it, and report whether the answer to question 1 changes:

- **Drop the gap:** train through *t* − 1 (still with the cutoff rules). Does the extra year of training help, and do the reveal-date rules still hold?
- **Shallower trees:** `DecisionTreeClassifier(min_samples_leaf=5, max_leaf_nodes=11)` instead of unlimited depth. Report how many trees each fit kept: a weaker tree reaches the coin-flip stopping point sooner (§5).
- **LOGIT-RAW:** the paper's third model (§6.1), a logistic regression on the raw items, with each row scaled to unit length (divide the row's 27 values by the square root of their sum of squares). In the paper it had the best AUC of the logistic models and the worst NDCG@k. Does it do the same here, and why might a model rank well on average but badly at the top?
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

- 27 raw XBRL items and 13 of the paper's 14 ratios, on one fixed evaluation sample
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
