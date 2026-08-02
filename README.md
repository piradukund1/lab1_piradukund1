# Lab 1: Grade Evaluator & File Organizer

This project includes a Python program that processes student grades and a Bash script that stores previous grade files before preparing a new one.

## Project Files

- `grade-evaluator.py` – Reads a CSV file, checks the data, calculates the final grade and GPA, and determines whether the student passes or fails.
- `organizer.sh` – Saves the current `grades.csv` in an archive folder, creates a new empty grade file, and records the operation in a log file.
- `grades.csv` – Example input file containing student assessment records.

## Requirements

- Python 3
- Bash shell (Linux, macOS, WSL, or Git Bash)

## Running the Python Program

```bash
python3 grade-evaluator.py
```

When the program starts, enter the name of the CSV file:

```text
Enter the CSV filename: grades.csv
```

The program will:

- Check that scores are valid (0–100).
- Verify that assessment weights are correct.
- Compute the overall weighted score and GPA.
- Display whether the student **PASSED** or **FAILED**.
- Recommend the highest-weight failed formative assessment(s) for resubmission if necessary.
- Skip invalid or incomplete records without stopping the program.

## CSV Layout

```csv
assignment,group,score,weight
Quiz,Formative,85,20
Midterm Project,Summative,70,20
```

## Running the Bash Script

Make the script executable the first time:

```bash
chmod +x organizer.sh
```

Run the script:

```bash
./organizer.sh
```

The script will:

- Create an `archive/` directory if it doesn't already exist.
- Move the current `grades.csv` into the archive using a timestamped filename.
- Generate a new empty `grades.csv`.
- Add a record of the operation to `organizer.log`.

Use the organizer script whenever you want to back up the current grade file before working with a new set of grades.
