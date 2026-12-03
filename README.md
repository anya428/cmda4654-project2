# CMDA 4654 — Project 2

Shared RStudio project for our **CMDA 4654: Data Visualization & Machine Learning** team.

**Repository:** https://github.com/anya428/cmda4654-project2  
**Group:** 01  
**Project topic:** WNBA player box score analytics (Sports)  
**Dashboard:** `Project_2_Group_01.qmd`  
**Shared branch:** `main` (our reviewed, combined project)

> **New teammate?** Start with [Section 2](#2-one-time-setup), clone in [Section 3](#3-clone-the-repository-in-rstudio), switch to **your assigned branch** in [Section 4](#4-switch-to-your-personal-branch), then follow the daily steps in [Section 5](#5-everyday-workflow).
>
> **Git commands go in the RStudio Terminal, not the R Console.** Run R functions such as `install.packages()` in the R Console.

## 1. Team members and assigned branches

| Team member | Personal branch |
| --- | --- |
| Anya Agrawal | `anya-agrawal` |
| Cheyenne Erickson | `cheyenne-erickson` |
| Nathaniel Mertz | `nathaniel-mertz` |

**Team rules:**

- Each person works on **their assigned branch**. Do not commit directly to `main`.
- Use **pull requests** to merge completed work into `main`; have another teammate review first.
- Everyone works in their **own local copy** of the RStudio project.
- Do not force-push or discard someone else's changes to resolve a conflict.

**Git vocabulary:** `commit` saves a tracked checkpoint locally; `push` uploads commits to GitHub; `pull` downloads and integrates changes; a `branch` is a separate line of development; a `pull request (PR)` proposes changes to `main`.

## 2. One-time setup

1. Create a GitHub account at https://github.com/ if needed.
2. **Accept the repository invitation** from Anya. This is required for collaborator access.
3. Install [R](https://cran.r-project.org/).
4. Install [RStudio Desktop](https://posit.co/download/rstudio-desktop/).
5. Install [Git](https://git-scm.com/downloads) if it isn't already installed, then restart RStudio.
6. Install [Quarto](https://quarto.org/docs/get-started/) if it is not already available.
7. In RStudio, open **Tools → Global Options → Git/SVN** and verify that Git is detected and version control is enabled.

In the **RStudio Terminal**, verify Git:

```bash
git --version
```

Set your name and email once (use your own information; a GitHub-provided no-reply email is fine):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 3. Clone the repository in RStudio

Do this **only once** per computer.

1. Open https://github.com/anya428/cmda4654-project2 and ensure you can access the repository.
2. In RStudio, go to **File → New Project → Version Control → Git**.
3. Enter the repository URL:

   ```text
   https://github.com/anya428/cmda4654-project2.git
   ```

4. Use `cmda4654-project2` as the **Project Directory Name**.
5. Select where to save it on your computer, then click **Create Project**.
6. RStudio will create or open a local `.Rproj` file. You should see the shared folders and a Git tab.

**Do not** create a second Git repository inside this project, or download separate `.R` files to edit elsewhere.

## 4. Switch to your personal branch

Once the team owner has created the three personal branches on GitHub, do **not** create them again with `git switch -c`. If your remote branch is missing, contact the team owner.

In RStudio's **Terminal**, run:

```bash
git fetch origin
```

Then run **only the command for your name**:

| Person | Command |
| --- | --- |
| Anya | `git switch --track origin/anya-agrawal` |
| Cheyenne | `git switch --track origin/cheyenne-erickson` |
| Nathaniel | `git switch --track origin/nathaniel-mertz` |

These commands are for the **first time** you switch to your branch after cloning. If the branch already exists locally, use `git switch your-branch-name` instead.

Verify that you're on the right branch:

```bash
git branch --show-current
```

## 5. Everyday workflow

### A. Start work on your branch

Replace `your-branch-name` with your branch from the table above:

```bash
git switch your-branch-name
git pull --ff-only origin your-branch-name
git fetch origin
git merge origin/main
git status
```

Make sure your working tree is clean before switching branches or bringing in teammates' work. If it isn't, commit your edits first or ask for help. **Do not delete uncommitted work.**

### B. Edit your files in RStudio

- Keep shared cleaning and EDA in `scripts/`; develop each research question in its assigned `.Rmd` under `research_questions/`.
- Try to work in separate files when possible to reduce merge conflicts.
- Use project-relative file paths, e.g. `read.csv("data/raw/dataset.csv")` or `here::here("data", "raw", "dataset.csv")` after installing the `here` package.
- Save your files before committing.

### C. Commit and push your work

Use the RStudio Git tab, or in the Terminal:

```bash
git status
git add research_questions/01_regression.Rmd     # Example: stage only the file you changed or the one that is ready to be published
git commit -m "Add first model implementation"
git push
```

Change the filename and message to match your actual work. Run `git status` to review what you're about to commit; avoid committing passwords, tokens, private data, or temporary files. Because the personal branches are configured to track GitHub, a normal `git push` is sufficient.

### D. Share completed work with the team

1. Open the [repository](https://github.com/anya428/cmda4654-project2) on GitHub.
2. Go to **Pull requests → New pull request**.
3. Set **base** to `main` and **compare** to **your personal branch**.
4. Describe your changes; ask another teammate to review them.
5. When ready, merge into `main`. For our **long-lived personal branches**, prefer GitHub's **Create a merge commit** option instead of **Squash and merge**, so branch history remains straightforward to synchronize.

### E. Bring new changes from `main` into your branch

After the team merges a PR into `main`, or before starting work that depends on teammates' changes, run **from your personal branch with a clean working tree**:

```bash
git switch your-branch-name
git fetch origin
git merge origin/main
git push
```

This keeps your personal branch up to date with the project's combined work. If Git reports a merge conflict, **stop and resolve it with the teammate involved** before continuing. Never use `git push --force` on the shared project branches.

## 6. Project folder structure

```text
cmda4654-project2/
├── README.md
├── .gitignore
├── data/
│   ├── raw/                       # 25 downloaded seasonal CSVs (2002–2026)
│   └── processed/                 # Cleaned CSVs; initially empty
├── scripts/
│   ├── 01_data_cleaning.R         # Shared import and cleaning
│   └── 02_eda.Rmd                 # EDA, plots and notes
├── research_questions/
│   ├── 01_regression.Rmd          # Regression tree + random forest
│   ├── 02_regression.Rmd          # Regression method of choice
│   ├── 03_regression.Rmd          # Different regression method
│   ├── 04_classification.Rmd      # Classification tree + random forest
│   ├── 05_classification.Rmd      # Classification method of choice
│   └── 06_classification.Rmd      # Different classification method
└── Project_2_Group_01.qmd          # Final combined Quarto dashboard
```

The 25 raw CSV files and starter files are tracked in Git. `data/processed/.gitkeep` keeps the empty processed folder tracked until cleaned datasets are added. RStudio may create a local `.Rproj` file when cloning. The final dashboard HTML will be generated later.

Keep the raw files unchanged. Document cleaning decisions in the cleaning script and EDA observations in `02_eda.Rmd`. Agree on a shared cleaned dataset before splitting up the six analyses. Combine the completed analyses into the main `.qmd` near the end, coordinating edits to avoid conflicts.

**Data/privacy:** Only upload datasets you have permission to share. Do not commit credentials, personally identifiable data, or very large files. The `.gitignore` helps exclude local RStudio session files.

## 7. Install R packages

Each teammate installs packages on **their own computer**. In the **R Console** (not the Terminal), run packages as needed:

```r
install.packages(c("tidyverse", "here", "rmarkdown", "knitr"))
```

In R scripts, load only the packages being used:

```r
library(tidyverse)
library(here)
```

We'll add model-specific and dashboard packages after choosing the final methods. Load every package used near the top of the final dashboard source.

## 8. Troubleshooting

| Problem | What to do |
| --- | --- |
| `git --version` says `object 'git' not found` | You typed it in the **R Console**; run Git commands in the **Terminal**. |
| Git tab missing in RStudio | Check **Tools → Global Options → Git/SVN** and reopen the `.Rproj` project. |
| Repository not found/access denied | Accept your invitation and check you're signed into the correct GitHub account. |
| Password prompt when pushing | GitHub HTTPS does not use your account password. Use a credential manager/browser sign-in or an appropriately scoped personal access token. Never share credentials. |
| `git switch --track` says branch already exists | Use `git switch your-branch-name`. |
| Push rejected (`fetch first`) | Stop, check `git status`, and obtain changes from the correct remote branch; don't force-push. Ask for help if Git reports conflicts. |
| Merge conflict | Work with the teammate who edited the same lines to reconcile the changes safely. |
| R package missing | In the R Console, run `install.packages("packageName")`. |

More help: [Happy Git and GitHub for the useR](https://happygitwithr.com/).

## 9. Quick reference

| Task | RStudio Terminal command |
| --- | --- |
| Check current branch | `git branch --show-current` |
| Check uncommitted changes | `git status` |
| Switch to your branch | `git switch your-branch-name` |
| Update your branch | `git pull --ff-only origin your-branch-name` |
| Stage a changed file | `git add research_questions/your-file.Rmd` |
| Commit changes | `git commit -m "Describe changes"` |
| Upload changes | `git push` |
| Include latest shared work in your branch | `git fetch origin` then `git merge origin/main` then `git push` |

## 10. Dataset

- **Topic:** WNBA player box scores (Sports, an allowed subject area for odd-numbered groups).
- **Original source:** ESPN; distributed as seasonal CSVs by SportsDataverse.
- **Download page:** https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/espn_wnba_player_boxscores
- **Downloaded files:** `data/raw/player_box_2002.csv` through `data/raw/player_box_2026.csv` (25 files).
- **Expected observation:** player-game box score record; verify identifiers, duplicates, participation and missing values during EDA.
- **Source approval:** pending confirmation from the instructor/GTA. The source is not a conventional ML practice dataset, but confirm eligibility and redistribution terms before proceeding with analysis.

The downloaded files are ESPN-derived exports, not untouched API responses. We will perform our own cleaning, feature engineering and analysis. Decide which seasons and games to retain after inspecting coverage, schema and data quality. Record all decisions; report the final sample size and build a data dictionary (name, description, type, units). Host the final CSV dataset(s) on Google Drive and link them in the dashboard, along with the original data source.

Do not reuse data from Group Exercise 1, Project 1 or previous teams. The assignment prohibits Kaggle, data.world, Hugging Face, UCI and similar ready-made ML datasets, including mirrors; prohibited sources carry a 50% project-grade deduction. COVID-19, video games, music and movie data are prohibited. Write original code and explanations.

## 11. Research questions and division of work

We need six genuinely distinct questions: three regression (quantitative response) and three classification (categorical response). Assign one regression and one classification question per teammate after EDA; specific owners and questions are TBD.

| File | Required method | Owner |
| --- | --- | --- |
| `01_regression.Rmd` | Regression tree AND random forest | TBD |
| `02_regression.Rmd` | One approved regression technique | TBD |
| `03_regression.Rmd` | A different approved regression technique | TBD |
| `04_classification.Rmd` | Classification tree AND random forest | TBD |
| `05_classification.Rmd` | One approved classification technique | TBD |
| `06_classification.Rmd` | A different approved classification technique | TBD |

Approved regression choices for questions 2 and 3: multiple linear regression, ridge regression, natural cubic spline, LOESS, k-nearest neighbors regression.

Approved classification choices for questions 5 and 6: logistic regression, k-nearest neighbors, naive Bayes, LDA, QDA.

Use different main techniques within each family for the two choice questions. Additional comparison models are allowed but do not count as separate questions.

### Standard structure for each R Markdown analysis

1. Research question and motivation in basketball terms.
2. Response, predictors, and data preparation.
3. Train/test split or cross-validation design.
4. Baseline model.
5. Model development, variable selection and tuning rationale.
6. Results, professional plots/tables and evaluation metrics.
7. Comparison to baseline and other required models.
8. Plain-language answer, practical significance and limitations.

For tree/forest questions, show the pruned tree and explain its size, report forest out-of-bag error and `mtry`, include variable importance, and compare tree, forest and baseline on the same evaluation data. Discuss predictive performance versus interpretability.

### Evaluation and reproducibility

| Regression | Classification |
| --- | --- |
| Training-mean null baseline | Training-majority-class baseline |
| Test RMSE and MAE or test R-squared | Confusion matrix, accuracy/error rate, sensitivity and specificity |
| Compare models on identical test data/folds | Also report balanced accuracy or AUC when classes are imbalanced |

- Never report training performance alone. Use held-out data or cross-validation and identical evaluation data for models answering the same question.
- Set `set.seed()` for random operations. Tune using training data or training folds, not the final test set.
- Fit learned preprocessing on training data only. For future-game predictions, construct features only from information available before that game; avoid same-game target leakage and choose time/group splits appropriate to the question.
- Explain whether improvements over the baseline matter in practice. Do not assume every model will outperform its baseline.
- Use unique model/object names when integrating analyses into the dashboard.

## 12. Dashboard requirements

Build a static Quarto dashboard using R, with at least **six main pages**. Use the following logical order (suggested layout; individual question pages can be grouped):

1. Abstract
2. Introduction and data dictionary
3. Exploratory data analysis
4. Regression questions (three)
5. Classification questions (three)
6. Conclusions
7. Team contributions and references

Each question should follow a consistent order: question, variables, method, results, baseline comparison and answer. Include summary statistics, polished plots/tables and discussion throughout. The introduction should explain the data source, preparation, sample size and relevance; conclusions should answer all six questions. Identify each teammate’s contributions and cite data, packages and other sources.

Suggested starting YAML for `Project_2_Group_01.qmd`:

```yaml
---
title: "WNBA Player Box Score Analytics"
author: "Anya Agrawal, Cheyenne Erickson, Nathaniel Mertz"
format:
  dashboard:
    embed-resources: true
execute:
  echo: false
---
```

- Single self-contained HTML; no Shiny, source code buttons or visible code/raw console output.
- Use formatted tables (`gt`, `DT`, `kableExtra`, etc.) and clearly titled plots with labeled axes, units and legends where relevant.
- Client-side interactive widgets are allowed.
- Use relative paths only; no `setwd()` or machine-specific absolute paths. From subfolder R Markdown files, use `here::here()` with the repository root or appropriate relative paths; check again when integrating into the root `.qmd`.
- Test rendering from the repository root in the Terminal: `quarto render Project_2_Group_01.qmd`.

## 13. Dates, presentation and grading

| Milestone | Requirement |
| --- | --- |
| Submission | December 10, 2026, 11:59 p.m. |
| Presentation | Scheduled final exam time for our section |
| Length | About 10 minutes |
| Dashboard | 50 points |
| Presentation | 50 points |

Present directly from the submitted dashboard, not slides. All three members speak for roughly equal time, attend the entire presentation session, and understand all six analyses. No notes or reading from the dashboard. Highlight the most interesting findings, rather than walking through every page. No changes to project files or dashboard after the deadline.

Dashboard rubric: data/problem formulation (8), EDA (6), regression (10), classification (10), results/impact (8), design/specifications (8). Presentation rubric: content/findings (15), methods (10), delivery (10), dashboard use (10), and participation (5).

## 14. Submission checklist

- [ ] Confirm dataset eligibility and cite original sources.
- [ ] Finish cleaning, data dictionary and EDA; link final CSV(s) on Google Drive.
- [ ] Complete all six distinct research questions and required model comparisons.
- [ ] Verify evaluation metrics, tuning, interpretations and reproducibility.
- [ ] Merge reviewed work into `main` and finalize dashboard.
- [ ] Render `Project_2_Group_01.html` and test it as a standalone file.
- [ ] Create `Project_2_Group_01.zip` with the `.qmd`, all data used as CSVs, and every supporting file needed to render.
- [ ] Unzip into a fresh folder (ideally on another teammate’s computer) and render without changes.
- [ ] Submit both HTML and ZIP together in one Canvas submission by the deadline; download and verify both submitted files.
- [ ] Practice the ten-minute presentation and questions without notes.

An HTML file that is unrendered or does not open correctly receives a zero under the assignment instructions. Improper submission can incur a 20-point deduction from the dashboard score. No presentation means no presentation points.

**Reminder: Work on your assigned branch → commit → push → open a pull request → merge into `main` → sync your branch with `main`.**

