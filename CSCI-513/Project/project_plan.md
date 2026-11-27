# CSCI 513 Project Plan: Defender Fatigue & Goal Probability in NHL Shot Data

## 1. Narrative & Hypothesis
- **Story:** When an attacking team hems defenders in their own zone for 90–120+ seconds without allowing a line change, the defenders become exhausted and defensive breakdowns lead to higher-danger chances and goals.
- **Hypothesis:** Longer defending-team shift length (`defendingTeamAverageTimeOnIce`, `defendingTeamMinTimeOnIce`, `timeSinceFaceoff`) and rest disadvantage (`averageRestDifference`) measurably increase goal probability (`goal = 1`) in 5v5 NHL hockey.
- **Framing:** Single-shot outcomes in hockey are inherently noisy and imbalanced (~93–94% non-goals). Rather than claiming deterministic prediction ("this shot will go in"), the classifier models **scoring risk** and evaluates how fatigue compares alongside shot-danger features.

---

## 2. Data Scope & Filtering
Source dataset: `shots_2007-2025.csv` (already pruned to 94 columns; reference: `MoneyPuck_Shot_Data_Dictionary.pdf`).

### Row Filters (Clean 5v5 Scope)
1. **Goalie in net:** `shotOnEmptyNet == 0` (removes high-conversion empty-netters that skew late-game scoring).
2. **Even strength (5v5):** `homeSkatersOnIce == 5` and `awaySkatersOnIce == 5` (removes power-play/shorthanded confounders where zone time behaves differently).
3. **Missing TOI sentinels:** Remove rows where `defendingTeamMinTimeOnIce == 999` or `defendingTeamMaxTimeOnIce == 0` (documented MoneyPuck missing-data codes, mostly in 2007–2008).

---

## 3. Final Column Selection (17 Columns)

### Target (1)
- `goal` — `1` if the shot resulted in a goal, `0` otherwise

### Fatigue & Zone-Time Features (6) — *Narrative Core*
- `defendingTeamAverageTimeOnIce` — average shift length (seconds) of defenders on the ice
- `defendingTeamMinTimeOnIce` — shortest shift length among defenders (measures how long *all* defenders have been trapped without a change)
- `defendingTeamMaxTimeOnIce` — longest-trapped defender on the ice
- `timeSinceFaceoff` — seconds elapsed since the last faceoff
- `averageRestDifference` — shooting team's average TOI since faceoff minus defending team's average TOI since faceoff
- `timeDifferenceSinceChange` — shooting team's minimum TOI minus defending team's minimum TOI

### Shot Danger & Mechanics (6) — *Baseline Controls*
- `arenaAdjustedShotDistance` — distance from the net (feet, arena-adjusted)
- `shotAngleAdjusted` — absolute angle of the shot in degrees
- `shotType` — shot type (`WRIST`, `SLAP`, `SNAP`, `TIP`, `BACK`, etc.)
- `shotRebound` — `1` if shot occurred within 3 seconds of a prior shot
- `shotRush` — `1` if shot occurred on a rush within 4 seconds of a prior-zone event
- `offWing` — `1` if shooter is on their off-wing

### Pre-Shot Flow (4)
- `lastEventCategory` — event immediately preceding the shot (e.g., `FAC`, `SHOT`, `HIT`, `GIVE`, `TAKE`)
- `timeSinceLastEvent` — seconds since the previous event
- `speedFromLastEvent` — distance from previous event divided by `timeSinceLastEvent`
- `playerPositionThatDidEvent` — shooter position (`C`, `L`, `R`, `D`)

---

## 4. Pipeline & Deliverables (`Project.pdf` Alignment)
1. **Data Acquisition & Cleaning (`Shots.ipynb`):**
   - Load only the needed columns (plus filter columns `shotOnEmptyNet`, `homeSkatersOnIce`, `awaySkatersOnIce`, then drop those three after filtering).
   - Handle missing values / sentinels (`999`/`0` TOI codes, any nulls in `shotType` or `lastEventCategory`), and encode categoricals (`shotType`, `lastEventCategory`, `playerPositionThatDidEvent`).
2. **Exploratory Data Analysis (EDA):**
   - Goal rate across defender shift-length buckets (`0–30s`, `30–60s`, `60–90s`, `90–120s+`).
   - Goal rate by shot distance, angle, rebound, and rush.
   - Visualizations highlighting the fatigue trend for the presentation.
3. **Modeling & Evaluation:**
   - Stratified train/test split (consider sampling if needed for `GridSearchCV` runtime).
   - Train classification models (e.g., Logistic Regression, Random Forest, Gradient Boosting / XGBoost) with class imbalance handling (undersampling or `class_weight='balanced'`).
   - Evaluate on the held-out test set using **accuracy, precision, recall, and F1-score**, plus **feature importance**.
4. **Presentation (10–15 min YouTube Video):**
   - **Introduction:** Hockey narrative (being hemmed in for 90–120s) and the classification goal.
   - **Data:** MoneyPuck NHL shot dataset, filtering to 5v5 goalie-in-net, and cleaning sentinels/leakage.
   - **Model:** 16 features, imbalance handling, and classifier comparison.
   - **Evaluation & Results:** Test metrics (accuracy, precision, recall, F1) and where fatigue ranks in feature importance.
   - **Conclusion:** Takeaways, limitations (single-shot noise, no non-shot penalties), and future directions.
