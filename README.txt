# 🦈 Shark Safety Checker

An interactive Python application built with `pandas` and `ipywidgets` to analyze historical shark attack data, evaluate location safety scores, display seasonal trends, and dynamically log new incidents.

---

## 📌 Features

* **Flexible Location Search**: Search by beach, city, state, or country with built-in text-cleaning and case-insensitive matching.
* **Advanced Danger & Safety Scoring**:
  * Calculates a **Danger Score** based on weighted incident severity (3 pts for non-fatal attacks, 12 pts for fatal attacks).
  * Assigns a **Safety Grade** using an extended color scale:
    * 🟦 **Grade S**: Safe / Minimal Risk
    * 🟩 **Grade A**: Very Low Risk
    * 🟨 **Grade B**: Low / Moderate Risk
    * 🟧 **Grade C**: Elevated Risk
    * 🟥 **Grade F**: High Risk
* **Seasonal ASCII Chart**: Visualizes monthly attack distributions (`█`) directly in the output cell, highlighting your selected month (`⬅️ your month`).
* **Interactive GUI (`ipywidgets`)**:
  * **Location, Month, and Time Shift Selectors**: Easy dropdowns and inputs for instant analysis.
  * **Report Attack Widget 🚨**: Allows users to record new shark attacks (location, date, time shift, fatality status) and automatically persists the new record into the `.pkl` dataset.
  * **Clear Output Button 🧹**: Clears the display area for clean, clutter-free navigation.

---

## 🛠️ Requirements & Installation

1. Clone or download this repository.
2. Ensure you have **Python 3.8+** installed.
3. Install the required Python packages:

```bash
pip install pandas ipywidgets