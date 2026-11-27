# Fitness Activity Tracker

A simple **Python** program that records fitness activities, calculates the weekly total and average duration, and checks progress against a weekly goal.

> **Course:** Python Programming (25BCA3C03) | **Activity 2:** Python Package Development
> **Department:** CS and IT, JAIN (Deemed-to-be University) | **Semester:** 3rd
> **Submitted to:** Dr. Ramkumar Krishnamoorthy

---

## Student Details

| S. No. | USN | Name |
|:------:|-----|------|
| 1 | 25BCAR0411 | Sumit Singh |

---

## Problem Statement

Keep a log of fitness activities for a week, calculate the total and average duration, and show whether the weekly goal is achieved.

## Features

- Records each activity with its **day**, **name** and **duration in minutes**
- Calculates the **weekly total** and the **minutes per day**
- Calculates the **average duration** per session
- Shows **goal progress** as a percentage with a status message
- **Input validation:** wrong day name, empty activity name, zero/negative minutes, empty log and invalid goal are all handled

### Goal Rule

The sample weekly goal is **150 minutes**.

| Weekly total | Status |
|--------------|--------|
| Less than the goal | Goal not met (shows minutes still needed) |
| Equal to or more than the goal | Goal achieved |

**Calculation:**
```
progress % = total minutes x 100 / goal
average    = total minutes / number of sessions
```

**Example:** Total 165 min, goal 150 min -> Progress 110.0% -> Goal achieved

---

## Project Structure

```
FitnessTracker/
├── fitness_pkg/            # user-defined Python package
│   ├── __init__.py         # makes the folder a package, exposes the functions
│   └── ActualTask.py       # function definitions
├── fitness_tracker.py      # executable program (run this file)
├── Sample_Output.txt       # sample run of the program
└── README.md
```

### Functions in `fitness_pkg/ActualTask.py`

| Function | Purpose |
|----------|---------|
| `add_activity(log, day, activity, minutes)` | Validates the input, adds the activity to the log and returns the log |
| `weekly_total(log)` | Returns the total minutes and a dictionary of minutes per day |
| `average_duration(log)` | Returns the average minutes per session |
| `goal_status(log, goal)` | Returns the progress percentage and a status message |

---

## How to Run

**Requirements:** Python 3 installed. No extra libraries are needed.

```bash
# 1. Clone the repository
git clone <YOUR-GITHUB-REPO-URL>

# 2. Go into the project folder
cd <REPOSITORY-FOLDER>

# 3. Run the program
python fitness_tracker.py
```

(On some systems use `python3 fitness_tracker.py` instead.)

The program needs no typing. It runs five sample tests and prints the results.

---

## Sample Output

```
=== Test 1: Normal week (goal achieved) ===
Total minutes : 165
Per day       : {'Mon': 40, 'Wed': 50, 'Fri': 30, 'Sat': 45}
Average/session: 41.25 min
Goal progress : 110.0% -> Goal achieved!

=== Test 2: Partial week (goal not met) ===
Total: 70 min | 46.7% -> Goal not met, 80 more minutes needed

=== Test 3: Edge case - empty log ===
Error caught: No activities logged yet!

=== Test 4: Invalid inputs ===
Error caught: Invalid day! Use Mon, Tue, Wed, Thu, Fri, Sat or Sun.
Error caught: Activity name cannot be empty!
Error caught: Minutes must be greater than zero!

=== Test 5: Boundary - exactly at goal ===
(100.0, 'Goal achieved!')
```

The same run is saved in [`Sample_Output.txt`](Sample_Output.txt).

---

## Test Cases

| # | Test | Input | Expected result |
|---|------|-------|-----------------|
| 1 | Normal week | 40, 50, 30, 45 min | Total 165, average 41.25, **110.0%, Goal achieved!** |
| 2 | Partial week | 30, 40 min | Total 70, **46.7%**, 80 more minutes needed |
| 3 | Empty log | `average_duration([])` | "No activities logged yet!" |
| 4 | Invalid day | `Funday` | "Invalid day! Use Mon, Tue, Wed, Thu, Fri, Sat or Sun." |
| 5 | Blank activity name | spaces only | "Activity name cannot be empty!" |
| 6 | Negative minutes | `-5` | "Minutes must be greater than zero!" |
| 7 | Exactly at goal | 150 min | **100.0%, Goal achieved!** |

All the above test cases passed.

---

## Python Concepts Used

- **Unit 1:** `print`, `if` statements, `for` loops, strings, functions
- **Unit 2:** lists (the activity log), tuples (days and each log entry), dictionaries (minutes per day)
- **Unit 3:** exception handling (`raise`, `try/except ValueError`)
- **Package development:** a user-defined package (`fitness_pkg`) with `__init__.py` and a module, imported in `fitness_tracker.py`

## Learning Outcomes

This project helped me understand how to create a user-defined Python package, organize code into modules, develop reusable functions, validate input, and perform project testing.

---

Developed as part of Activity 2 - Python Package Development, JAIN (Deemed-to-be University)
