# 🎓 Student Performance Dashboard (Power BI)

An interactive Power BI dashboard that helps teachers and school administrators track **academic performance, attendance, and behavior** across classes, sections, subjects, and terms in one place.

![Dashboard Page 1](images/page1_overview.png)
![Dashboard Page 2](images/page2_behavior.png)

> 📌 *Add your screenshots to an `images/` folder and keep the file names above (or update the paths).*

---

## 📌 Project Overview

Schools often keep marks, attendance, and discipline records in separate sheets, which makes it hard to see the full picture of a student or class. This dashboard combines them into a single data model so users can quickly answer questions like:

- Which **subjects** or **classes** are performing best or worst?
- How does the **average score change from term to term**?
- Which students fall into which **performance category**?
- How does **attendance** look overall, and for a selected class or section?
- Which classes have the most **behavior incidents**, and what kinds are they?

---

## 🧰 Tools & Skills Used

| Area | Details |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (measures and calculated logic) |
| **Data Modeling** | Star-schema style model with relationships between tables |
| **Visualization** | Cards, clustered bar charts, line chart, donut chart, tables, slicers |
| **Design** | 1920 × 1080 canvas, custom colors, synced slicers across pages |

---

## 🗂️ Data Model

The model has three main tables:

| Table | Key Fields | Purpose |
|---|---|---|
| **Students** | Name, Class, Section | Student details |
| **Scores** | Subject, Term | Marks, attendance, and term-wise records |
| **Behavior** | BehaviorType | Discipline and behavior incidents |

### 📐 DAX Measures

| Measure | Description |
|---|---|
| `Total Students` | Number of students in the current selection |
| `% Score` | Average score percentage |
| `Attendance %` | Average attendance percentage |
| `Performance Category` | Groups each student into a performance band based on their score |
| `Behavior Count per Type` | Number of behavior incidents by type |

---

## 📊 Dashboard Pages

### Page 1: Academic Performance Overview
- **KPI cards:** Total Students, Average Score, Average Attendance
- **Clustered bar chart:** Average % score by **Subject**, split by **Class**
- **Line chart:** Average % score across **Terms** (trend)
- **Student table:** Name, Class, Section, % Score, Performance Category
- **Slicers:** Term, Subject, Section, Class

### Page 2: Attendance & Behavior Analysis
- **KPI cards:** Total Students, Average Attendance, Average Score, Behavior Count per Type
- **Donut chart:** Share of each **Behavior Type**
- **Clustered bar chart:** Behavior incidents by **Class**
- **Student table:** Name, Class, Section, % Score, Performance Category
- **Slicers:** Term, Subject, Section, Class (synced with Page 1)

---

## ✨ Key Features

- 🔄 **Synced slicers**: filters chosen on one page carry over to the other
- 🎯 **Drill-down by class, section, subject, and term**
- 📈 **Term-wise trend analysis** to spot improvement or decline
- 🧑‍🎓 **Student-level view** with performance categories
- 🚨 **Behavior insights** by type and by class

---

## 💡 Key Insights

*Replace these with your own findings from the data, for example:*

- Class ___ has the highest average score in ___.
- Attendance is lowest in term ___.
- Most behavior incidents are of type ___.
- ___% of students fall in the "___" performance category.

---

## 🚀 How to Use

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open **`Student_Performance_Dashboard.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the slicers (Term, Subject, Section, Class) to explore the data.
4. Switch between **Page 1** and **Page 2** using the tabs at the bottom.

---

## 📁 Repository Structure

```
├── Student_Performance_Dashboard.pbix   # Power BI report
├── images/
│   ├── page1_overview.png               # Screenshot, Page 1
│   └── page2_behavior.png               # Screenshot, Page 2
└── README.md
```

---

## 🔮 Future Improvements

- Add year-over-year comparison
- Add a student drill-through page with a full profile
- Add alerts for students with low attendance or low scores
- Publish to Power BI Service for online sharing

---

## 👤 Author

**Your Name**  THAKKAR DISHA
🔗 [LinkedIn](https://linkedin.com/in/your-profile) · 💻 [GitHub](https://github.com/your-username) · 📧 your.email@example.com

---

⭐ If you found this project useful, please give it a star!
