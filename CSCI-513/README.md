# CSCI 513.01W — Python Programming for AI

**East Texas A&M University** · Fall 2026 · Web-based
**Instructor:** Dr. Omar El Ariss

An introduction to Python as the working language of artificial intelligence. The first
half covers the language itself — data types, control flow, functions, lists and
dictionaries, file I/O, and object-oriented programming. The second half turns to the AI
toolchain: NumPy, Pandas, data cleaning and preprocessing, basic machine learning
algorithms, web scraping, and applied AI problems.

Full details, grading breakdown, and the week-by-week outline are in the
[syllabus](Syllabus.pdf).

## Assignments

| # | Topic | What it does |
| --- | --- | --- |
| [2](AssignmentTwo) | Strings, conditionals, loops, files | A menu-driven bookmark manager that saves links to per-category text files |
| [3](AssignmentThree) | Dictionaries, file I/O | Reads a season of NBA box scores and writes each team's win count to a CSV |
| [4](AssignmentFour) | NumPy | Random arrays, noise, boolean masks, `np.where`, and summary statistics |
| [5](AssignmentFive) | Pandas | Answers questions about the Titanic passenger list with filters, counts, and plots |
| [6](AssignmentSix) | scikit-learn | Logistic regression on the Iris dataset, with metrics and k-fold cross-validation |
| [7](AssignmentSeven) | Plotly, classification | Explores a car-purchase dataset and compares logistic regression, SVM, and random forest |
| [Project](Project) | End-to-end ML project | Tests whether tired defenders give up more goals, using NHL shot data *(in progress)* |

### Assignment 2 — Bookmark Manager

[`assignment2.py`](AssignmentTwo/assignment2.py) loops on a four-option menu: add a
bookmark, show statistics, view bookmarks, or exit. Each bookmark is a title and a URL
filed under one of four categories — Wishlist, Work, Playlist, Miscellaneous — and
appended to that category's `.txt` file, so entries survive across runs. The statistics
view counts only what was added during the current session.

The folder also carries [`test_main.py`](AssignmentTwo/test_main.py), a black-box pytest
suite that drives the program as a user would — piping keystrokes to a subprocess in a
throwaway directory — rather than importing anything from it. It covers the menu, each
category's file, append-versus-overwrite behavior, session-scoped statistics, and
recovery from invalid input.

### Assignment 3 — NBA Wins

[`assignment3.py`](AssignmentThree/assignment3.py) reads
[`nba.txt`](AssignmentThree/nba.txt), a tab-separated file of 439 games listing both
teams, their scores, and attendance. It compares the scores to find each game's winner,
tallies wins into a dictionary, and writes `wins.csv` with one `team,wins` line per team.

### Assignment 4 — NumPy

[`Assignment4.ipynb`](AssignmentFour/Assignment4.ipynb) works through six short
exercises: generating arrays of random prices and ages, adding uniform noise to an array,
choosing between two stores' prices element by element, first with a loop and then with
`np.where`, and using boolean masks and aggregates (`mean`, `min`, `max`) on 2,000
simulated arcade scores.

### Assignment 5 — Pandas and the Titanic

[`Assignment5.ipynb`](AssignmentFive/Assignment5.ipynb) loads
[`titanic.csv`](AssignmentFive/titanic.csv) (1,309 passengers) and answers the prompt's
questions: the table's shape, which columns are numeric, how many passengers were bound
for New York, the most common and the highest fare, and survivor counts by sex and by
class. It ends with a pie chart of survivor ages and a bar chart of passengers per
lifeboat. The notes point out a quirk of the data: missing values are stored as `?`, so
pandas reads `age` and `body` as text, not numbers.

[`Pandas.ipynb`](AssignmentFive/Pandas.ipynb) and
[`PandasII.ipynb`](AssignmentFive/PandasII.ipynb) are the course's Series and DataFrame
walkthroughs, with their in-class exercises.

### Assignment 6 — scikit-learn on Iris

[`sklearn.ipynb`](AssignmentSix/sklearn.ipynb) splits [`iris.csv`](AssignmentSix/iris.csv)
80/20, trains a logistic regression classifier, and reports accuracy, macro precision,
recall, F1, a classification report, and a Plotly confusion-matrix heatmap. It then
repeats the evaluation with 10-fold cross-validation using `cross_val_score` and
`cross_validate`.

### Assignment 7 — Car Purchases

[`Assignment7.ipynb`](AssignmentSeven/Assignment7.ipynb) works with
[`cars.csv`](AssignmentSeven/cars.csv), 1,728 cars described by price, maintenance cost,
doors, capacity, trunk size, and safety, each labeled with whether it was bought. The
first half uses Plotly stacked histograms to show how price, maintenance, and safety
relate to purchases. The clearest pattern is safety: no low-safety car was bought, about
31% of medium-safety cars were, and 47% of high-safety cars were.

The second half encodes the categorical features with `category_encoders`'
`OrdinalEncoder`, makes a 70/30 split, and trains three classifiers: logistic
regression, an RBF-kernel SVM, and a 100-tree random forest. For each it reports
accuracy, precision, recall, F1, and the confusion matrix.

### Project — Defender Fatigue and Goal Probability *(in progress)*

The final project asks whether NHL defenders who are hemmed in their own zone, stuck on
the ice for 90–120+ seconds without a line change, give up more goals. It uses
MoneyPuck's shot-level data for 2007–2025
([`shots_2007-2025.csv`](Project/shots_2007-2025.csv), about 180 MB, stored with Git LFS;
column definitions are in the
[data dictionary](Project/MoneyPuck_Shot_Data_Dictionary.pdf)).

[`project_plan.md`](Project/project_plan.md) lays out the approach:

- **Scope:** only 5-on-5 shots with a goalie in net, with MoneyPuck's missing
  time-on-ice codes removed.
- **Features:** six fatigue and zone-time measures, such as the defenders' average and
  minimum shift length, time since the faceoff, and the rest gap between teams. These sit
  next to standard shot-danger controls (distance, angle, shot type, rebound, rush) and
  pre-shot context.
- **Modeling:** goals are only about 6–7% of shots, so the model estimates scoring risk
  rather than predicting single shots. It compares classifiers with class-imbalance
  handling and asks where fatigue ranks in feature importance.

[`Shots.ipynb`](Project/Shots.ipynb) holds the work so far: loading, sanity checks, the
5-on-5 filter, and the start of exploratory analysis. Requirements, including the 10–15
minute recorded presentation, are in [`Project.pdf`](Project/Project.pdf).
