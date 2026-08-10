# 🏋️ Gym Members Exercise & Fitness Analytics

An exploratory analysis of a deliberately "dirty" gym-member exercise dataset — practicing real-world data cleaning before drawing any conclusions from it.

---

## 🚀 Project Overview

The source file (`gym_members_exercise_tracking_dirty.csv`) had missing values, wrong data types, and out-of-range entries baked in on purpose. Before any pattern in the data could be trusted, it needed a proper cleaning pass — the actual point of the project.

**Dirty CSV → Validation & Cleaning → Feature Engineering → Visual Analysis**

---

## 🛠 Tools & Technologies

* **Python** – Pandas, NumPy
* **Visualization** – Matplotlib, Seaborn

---

## 🔄 Data Cleaning

* Dropped the `Experience_Level` column (too inconsistent to be usable)
* Cast `Water_Intake (liters)` and `Session_Duration (hours)` to integer types
* Validated `Age` against a realistic range (15–80) and `Session_Duration` against (0.5–6 hrs), flagging rows outside those bounds
* Flagged BMI values above 60 as outliers for review
* Filled missing `Weight`, `Height`, and `Calories_Burned` with the column median; filled missing `Workout_Type` with the column mode

---

## 🧩 Feature Engineering

* **BMI_Category** – binned BMI into Underweight / Normal / Overweight / Obese
* **Calories_Category** – binned `Calories_Burned` into Below Average / Average / Good / Excellent

---

## 📈 Analysis Performed

* Workout type distribution (count plot)
* Weight comparison between male and female members (boxplot)
* Weight vs. calories burned, colored by session duration (scatter plot)
* BMI category distribution across members (pie chart)
* Correlation heatmap across all numeric features (weight, height, BMI, session duration, calories burned, water intake)

---

## 🔮 Future Improvements

* Build a regression model predicting `Calories_Burned` from session duration, weight, and age
* Segment members by workout type to see if calorie/duration relationships differ by activity

---

## 👤 Author

**Saad Jamil**
Aspiring Data Analyst | Python | Pandas | EDA
