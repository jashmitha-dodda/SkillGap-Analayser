# SKILLGAP ANALYSER

**Discover Your Skills. Identify Your Gaps. Improve Yourself.**

A complete Java + JavaFX desktop application built for the B.Tech II CSE micro-project. It converts a simple multiple-choice test into a meaningful topic-wise skill gap report. The project uses **Java File I/O only** for permanent storage — no database, no web framework and no Node.js.

---

## Team Details

| Student | Roll Number |
|---|---|
| Eluri Joshnanjali | 2025DCSBT10296 |
| Dodda Bramhani Jashmitha | 2025DCSBT10274 |
| Edulamudi Dhanya Sri | 2025DCSBT10293 |
| Eedara Tanuja Sri | 2025DCSBT10294 |
| Shaik Gousya Begum | 2025DCSBT10325 |

**Under the guidance of:** Dr. M. Kishore Babu  
**Course:** Object Oriented Programming in Java  
**Year / Semester:** B.Tech II Year — I Semester  
**University:** Vasireddy Venkatadri International Technological University, PedaKakani, Guntur Dt. 522508  
**Academic Year:** 2026-27

---

## Problem Statement

Traditional examinations usually return only one total mark. That score does not show which topics a student actually understood and which topics need more practice. As a result, students waste time revising strong areas and ignore weak ones.

## Proposed Solution

`SkillGap Analyser` groups every question under a course and topic. After the assessment, it calculates topic-wise and overall percentages. Any topic scoring below 70% is marked **NEEDS IMPROVEMENT** and the student receives a learning resource for that topic only.

---

## Features

- Modern welcome screen with smooth scrolling
- Student registration with salted SHA-256 password hashing (no plain text passwords)
- Secure login with validation and clear error messages
- Student dashboard with profile, statistics, previous results, chart and weak topics
- Three courses: **Java Development**, **Python Development** and **Web Development**
- 6 multiple-choice questions per course, 2 questions per topic (18 original questions from the project report)
- Interactive assessment screen with answer range validation (1 to 4)
- Automatic topic-wise and overall score calculation
- Skill status: **GOOD** (>= 70%) or **NEEDS IMPROVEMENT** (< 70%)
- Recommendation screen with learning links that open in the default browser
- TXT and PDF report generation into the `reports/` folder
- Background thread shows a motivational notification after assessment submission
- Persistent data across restarts using plain text files

---

## Application Screens

1. Welcome Screen
2. Registration Screen
3. Login Screen
4. Student Dashboard
5. Courses Screen
6. Assessment Screen
7. Results / Skill Gap Screen
8. Recommendations Screen
9. Reports Screen

---

## Technology Used

- Java 17+ (compiled and tested with JDK 25)
- JavaFX 25 (`javafx.controls`)
- Java File I/O (`BufferedReader`, `BufferedWriter`, `Files`, `Path`)
- Java Collections (`ArrayList`, `HashMap`, `HashSet`, `LinkedHashMap`)
- No database, no Spring Boot, no React, no HTML/CSS web application

---

## Project Structure

```text
SkillGapAnalyser/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/skillgap/
│       │       ├── Main.java
│       │       ├── model/            (User, Student, Question, QuestionBank, Assessment, SkillResult)
│       │       ├── interfaces/       (Assessable, Searchable)
│       │       ├── exceptions/       (SkillNotFoundException)
│       │       ├── services/         (AssessmentService, PasswordUtil, ReportGenerator)
│       │       ├── storage/          (FileManager)
│       │       └── ui/               (MainApp, Sidebar and all JavaFX screens)
│       └── resources/
│           └── css/app.css
├── data/
│   ├── students.txt
│   ├── questions.txt
│   ├── assessments.txt
│   └── results.txt
├── reports/
├── build_and_run.ps1
├── RUN.bat
├── pom.xml
└── README.md
```

---

## How to Run

### Option 1 — Double-click launcher (easiest)

Open the project folder in File Explorer and double-click:

```text
RUN.bat
```

### Option 2 — PowerShell

Run these commands from the project folder:

```powershell
cd "C:\Users\pallavi\Desktop\SkillGapAnalyser"
$env:JAVAFX_LIB = "$env:LOCALAPPDATA\Temp\opencode\javafx25"
powershell -ExecutionPolicy Bypass -File .\build_and_run.ps1 -Run
```

On another computer, first download the JavaFX SDK from <https://openjfx.io/>, extract it, and set `JAVAFX_LIB` to its `lib` folder:

```powershell
$env:JAVAFX_LIB = "C:\javafx-sdk-25\lib"
powershell -ExecutionPolicy Bypass -File .\build_and_run.ps1 -Run
```

### Option 3 — Maven (if Maven is installed)

```powershell
mvn clean javafx:run
```

---

## Data Storage

All records are stored as plain text files. Missing files and folders are created automatically on first run.

| File | Purpose |
|---|---|
| `data/students.txt` | Registered students with salted password hashes |
| `data/questions.txt` | All 18 seeded questions, options and correct answers |
| `data/assessments.txt` | Completed assessment details |
| `data/results.txt` | Topic-wise and overall scores |
| `reports/` | Generated TXT and PDF reports |

---

## Scoring Logic

```text
Topic Score (%)    = (Correct Answers x 100) / Total Questions of that topic
Overall Score (%)  = (Total Correct Answers x 100) / Total Questions
```

- Score >= 70% → **GOOD**
- Score < 70% → **NEEDS IMPROVEMENT**
- Only weak topics receive a learning resource link.

---

## Object-Oriented Concepts Used

| Concept | Where it is used |
|---|---|
| Abstract class | `User` declares common user behaviour |
| Inheritance | `Student extends User` |
| Interface | `Assessable`, `Searchable` |
| Polymorphism | `Student` overrides dashboard and assessment behaviour |
| Encapsulation | Private fields with public getters/setters |
| Collections | ArrayList, HashMap, HashSet, LinkedHashMap |
| Exception handling | `SkillNotFoundException`, validation and I/O errors |
| File handling | Text files for users, questions, assessments and results |
| Multithreading | Background notification thread |
| Regex / utility | `PasswordUtil` for salted SHA-256 hashing |

---

## Deliverables

- `SkillGapAnalyser.zip` — complete source code, data files, CSS, scripts and README
- `SkillGapAnalyser_Presentation.pptx` — 17-slide project presentation
- `SkillGapAnalyser_Project_Report_HostelFormat.docx` — 30-page project report in the Hostel Management System format with prototype screenshots

---

## Future Enhancements

- Store users, questions and results in a database
- Add teacher and administrator roles
- Randomise questions and add difficulty levels
- Add timers and progress comparison across multiple attempts
- Package the application as a standalone installer
