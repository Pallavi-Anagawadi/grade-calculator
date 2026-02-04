# 🎓 Grade Calculator

A simple **Grade Calculator** web application built using **HTML, CSS, and JavaScript**.  
This project calculates **total marks, percentage, and grade** based on marks entered for five subjects.


## 🚀 Features

- 📥 Accepts marks for 5 subjects  
- ➕ Automatically calculates total marks  
- 📊 Calculates percentage  
- 🏆 Assigns grade based on percentage  
- ⚡ Instant result display without page reload  
- 🧠 Easy-to-understand JavaScript logic  


## 🛠️ Technologies Used

- **HTML** – Input fields and result display  
- **CSS** – Styling the calculator  
- **JavaScript** – Calculation logic and DOM manipulation  


## 📂 Project Structure
grade-calculator/
│
├── index.html
├── style.css
└── script.js

## ⚙️ JavaScript Logic Explanation

### `calculate()`

- Fetches marks from five input fields.
- Converts input values from string to number using `parseInt()`.
- Calculates:
  - **Total Marks**
  - **Percentage**
- Determines grade using conditional statements:
  - `A` → 90% and above  
  - `B` → 75% – 89%  
  - `C` → 60% – 74%  
  - `D` → 40% – 59%  
  - `Fail` → Below 40%  
- Displays the final result dynamically on the webpage.

## 🧮 Grade Criteria

| Percentage | Grade |
|-----------|-------|
| ≥ 90%     | A     |
| ≥ 75%     | B     |
| ≥ 60%     | C     |
| ≥ 40%     | D     |
| < 40%     | Fail  |


## 🎯 How It Works

1. User enters marks for 5 subjects.
2. Clicks the **Calculate** button.
3. JavaScript processes the input.
4. Total, percentage, and grade are displayed instantly.


## 🌟 Use Case

- Useful for students to calculate grades easily  
- Beginner-friendly JavaScript mini project  
- Great for academic submissions and portfolios  



## 🚧 Future Enhancements

- Input validation for marks range (0–100)
- Dynamic number of subjects
- Grade chart visualization
- Mobile responsiveness





