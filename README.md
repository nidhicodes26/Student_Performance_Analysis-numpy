# 📊 Student Performance Analysis using NumPy

A data analysis project built using **NumPy** to analyze marks of students across multiple subjects and extract meaningful insights.

 📌 Project Overview
This project analyzes marks of **5 students** across **3 subjects** — Maths, Science, and English — using NumPy arrays and statistical functions.

The goal is to understand student performance, identify toppers, find students who need improvement, and calculate overall class statistics.

 📂 Dataset
- **Students:** 5
- **Subjects:** Maths, Science, English
- **Data Structure:** 2D NumPy Array (5 rows × 3 columns)
- **Pass Marks:** 70

---

🔍 Analysis Performed

1. Basic Statistics
Average marks of class using np.mean()
Middle value (Median) using np.median()
Highest marks using np.max()
Lowest marks using np.min()
Consistency check using np.std()

3. Slicing
Extracted marks of specific students
Extracted subject-wise marks (Maths, Science, English separately)


5. Filtering
Filtered passed students using boolean masking
Filtered failed students who scored below 40
Identified students who need improvement


7. Performance Ranking
Identified topper based on total marks
Identified lowest scorer
Calculated total marks per student using np.sum() with axis=1

---

 💡 Key Insights
- Identified **top performer** and **lowest scorer** based on total marks
- Used **boolean masking** to filter pass/fail students
- Compared **mean vs median** to check for outliers in data
- Used **axis parameter** to calculate row-wise and column-wise statistics



 🛠️ Tools & Libraries Used
- Python 3
- NumPy
- Jupyter Notebook

---

## 🚀 How to Run

1. Clone this repository
```bash
git clone https://github.com/NidhiCodes26/student-performance-analysis-numpy
```

2. Open Jupyter Notebook
```bash
jupyter notebook
```

3. Open `student_performance_analysis.ipynb` and run all cells

---

## 📚 Concepts Covered

- 1D and 2D NumPy Arrays
- Array properties (shape, dtype)
- Indexing and Slicing
- Mathematical operations
- Statistical functions (mean, median, std, min, max)
- Boolean Masking and Filtering
- axis parameter (row-wise vs column-wise operations)

---

 👩‍💻Author

    Nidhi
📌 GitHub: [NidhiCodes26](https://github.com/NidhiCodes26)


*This project was built as part of my Data Analyst learning journey.*