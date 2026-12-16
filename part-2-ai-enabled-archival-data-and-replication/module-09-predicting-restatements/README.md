# Module 9 — Predicting Restatements: Replicate, Then Propose

> **Hands-on:** [walkthrough.md](walkthrough.md) — Part A: a machine-learning model on raw XBRL financial data versus a ratio-based benchmark, predicting Item 4.02 restatements on the panel from Module 8, evaluated strictly out of sample, following the design in Bao, Ke, Li, Yu, and Zhang (2020). Part B: your own idea for predicting restatements from EDGAR data, proposed before it's tested, tested with Part A's machinery, and presented.

## Motivation

Catching a material misstatement has always run on numbers: accruals that don't look right, receivables growing faster than sales, margins that beat the industry for no visible reason. For decades, the standard models encoded those intuitions as ratios that experts chose, and fed them to a logistic regression. Bao, Ke, Li, Yu, and Zhang (2020) asked a different question: what if you hand a machine-learning model the raw financial statement items and let it find the patterns itself? With a method built for rare events, their model, fed nothing but 28 raw numbers from the financial statements, beat the ratio-based benchmarks out of sample.

In full: Bao, Ke, Li, Yu, and Zhang (2020), "Detecting Accounting Fraud in Publicly Traded U.S. Firms Using a Machine Learning Approach," *Journal of Accounting Research* 58(1). It's a good paper to learn from for three reasons. Its inputs are exactly what XBRL gives you for free, so the as-first-reported financials you built in Module 8 go straight in. Its method, boosted trees with undersampling, is the kind of model used in practice for rare-event detection. And its design takes time seriously: every prediction is made only from what was known before, which is the hardest thing to get right in this kind of study and the easiest to get quietly wrong.

You implement the design on the panel you built in Module 8, which is not their sample: a different period (2011–2021, where theirs is 1991–2008), a different label (Item 4.02 non-reliance restatements, where theirs is SEC enforcement actions), and slightly fewer inputs (no stock price, which EDGAR doesn't carry). Those differences are the normal condition of doing this work on data you assembled yourself. Part of the assignment is to reason about which of them could change the answer, and in which direction, *before* you see your results.

Then the question becomes yours. Part B asks you to come up with your own way of predicting restatements from EDGAR data, from anywhere in it: the 10-K text, the filing history, the XBRL itself. An agent can write the code for your idea. It can't tell you which idea is worth testing, whether your test is honest, or what an audit partner should do with the answer. Those three jobs are what Part B grades.

## Goals

**Part A — replicate**

- Explain the paper's design in your own words — the outcome, the inputs, the model, the timing rules, and the evaluation — precisely enough that someone could build it from your description.
- Build two feature sets from the Module 8 panel: the paper's raw financial items, as far as EDGAR supports them, and the paper's ratio benchmark, 13 of its 14 ratios from Dechow et al. (2011) and others.
- Train RUSBoost and a logistic benchmark in **expanding windows** with the paper's two-year gap, using **reveal-date-aware training labels**, and check that no restatement event is on both sides of a train/test split.
- Compare models out of sample by **AUC** and **NDCG@1%**, with bootstrap confidence intervals by company and a check of how much random seeds move the answer.
- Write a short report: what your models say about the paper's claim, who the model actually flags, and how your data and design choices shape the answer.

**Part B — propose**

- Write a one-page proposal for your own predictor of restatements, committed before you test it: what it measures, why it should work, how you'll measure it, when it's known, and what else it might be measuring.
- Test it against the Part A benchmark on the same rows with the same rules, so that a gain is a real gain.
- Present the result in a one-page memo and a five-minute talk to an audit partner deciding whether to use it.

## Going Deeper *(optional)*

*The lecture covers what you need. These are here if you want to dig further.*

- Bao, Ke, Li, Yu, and Zhang (2020), "Detecting Accounting Fraud in Publicly Traded U.S. Firms Using a Machine Learning Approach," *Journal of Accounting Research* 58(1). The paper itself. The library's Wiley access gets you the published version.
- [JarFraud/FraudDetection](https://github.com/JarFraud/FraudDetection) — the authors' code (MATLAB) and data, including their 28 raw items and 14 ratios under the names the walkthrough's ratio brief cites. The code matches the paper except for the number of trees (300 in `run_RUSBoost.m`, 3,000 in the paper).
- Dechow, Ge, Larson, and Sloan (2011), "Predicting Material Accounting Misstatements," *Contemporary Accounting Research* 28(1). The source of 11 of the benchmark's 14 ratios; its Table 3 defines them.
- Cecchini, Aytug, Koehler, and Pathak (2010), "Detecting Management Fraud in Public Companies," *Management Science* 56(7). The paper's second benchmark, and the source of most of its 28 raw items.
- Seiffert, Khoshgoftaar, Van Hulse, and Napolitano (2010), "RUSBoost: A Hybrid Approach to Alleviating Class Imbalance," *IEEE Transactions on Systems, Man, and Cybernetics — Part A* 40(1). The algorithm.
- Brown, Crowley, and Elliott (2020), "What Are You Saying? Using *topic* to Detect Financial Misreporting," *Journal of Accounting Research* 58(1). The companion paper in the same issue: it asks whether what a 10-K *talks about* predicts misreporting beyond the numbers. A good starting point if your Part B idea uses the 10-K text.
- Cohen, Malloy, and Nguyen (2020), "Lazy Prices," *Journal of Finance* 75(3). Changes in the 10-K's wording from one year to the next, and what they predict. Another text idea for Part B.

## Materials

*Slides, in-class exercises, and recordings posted here as the module approaches.*
