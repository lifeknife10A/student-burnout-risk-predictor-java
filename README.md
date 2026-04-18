# Student Burnout Risk Predictor and Task Manager

## Overview
This project is a console-based Java application that predicts a student's burnout or mental health risk level using questionnaire data and academic task details. It also includes a simple task management system for recording, viewing, searching, and updating student tasks, while saving inputs and prediction history to files.

The project combines Object Oriented Programming concepts with basic machine learning support through the Weka library.

## Problem Statement
Students can experience academic burnout because of anxiety, study load, poor sleep, peer pressure, and pending work. This project tries to estimate a student's risk level using questionnaire values and task-related information, while also giving a simple way to manage student tasks in the same application.

## Core OOP Concepts Used
- **Classes and objects**: the project is divided into multiple classes such as `MainApp`, `StudentData`, `Task`, `FileManager`, `ModelTrainer`, and `ModelPredictor`
- **Constructors**: all main data and manager classes are initialized through constructors
- **Inheritance**: `StudentData` extends `BaseStudent`
- **Interface implementation**: `StudentTaskManager` implements the `TaskOperations` interface
- **Encapsulation**: data fields are kept private and accessed using getters, setters, and helper methods
- **Custom exception classes**: `ProjectFileException`, `ModelLoadException`, and `InvalidInputException` are present
- **File handling**: the program reads datasets and writes student inputs, prediction history, and task CSV files
- **Limited polymorphism**: `MainApp` uses a `TaskOperations` reference to call task-management behavior through the interface

## Class Design / Program Structure
- `MainApp`:
  the entry point of the program, shows the menu, collects user input, and connects training, prediction, and task features
- `BaseStudent`:
  stores basic student details such as name and roll number
- `StudentData`:
  extends `BaseStudent` and adds questionnaire values and task summary values used for prediction
- `Task`:
  stores one academic task for a student and handles CSV conversion and display formatting
- `TaskOperations`:
  interface that defines task-related operations
- `StudentTaskManager`:
  implements `TaskOperations` and manages adding, viewing, searching, completing, and summarizing tasks
- `FileManager`:
  handles file creation, searching, loading, and saving for students, predictions, and task CSV files
- `ModelTrainer`:
  prepares the training dataset, trains the Naive Bayes model, evaluates it, and saves the model and ARFF file
- `ModelPredictor`:
  loads the trained model and predicts a risk class for a student
- `PredictionResult`:
  stores predicted output and formats display/CSV output
- `ProjectFileException` and `ModelLoadException`:
  custom exceptions used in the model training flow

The project also includes a UML class diagram in [docs/uml-class-diagram.png](docs/uml-class-diagram.png).

## Key Features
- Train a Naive Bayes model from the provided dataset
- Collect student questionnaire data from the console
- Predict burnout / stress risk level
- Add, view, search, and mark student tasks as completed
- Recalculate risk for the currently selected student
- Save student input history to text files
- Save prediction history to CSV
- Save student-wise task records in separate CSV files

## Tech Stack
- Language: Java
- External library: Weka (`lib/weka.jar`)
- Data formats: CSV and ARFF
- Interface style: console-based application
- Verified environment: OpenJDK 25 in this workspace

## Project Structure
```text
student-burnout-risk-predictor-java/
├── data/
│   ├── StressLevelDataset.csv
│   ├── project_training_data.arff
│   └── project_training_dataset.csv
├── docs/
│   └── uml-class-diagram.png
├── examples/
│   ├── sample_console_prediction.txt
│   ├── sample_console_training.txt
│   ├── sample_prediction_history.csv
│   ├── sample_student_inputs.txt
│   └── student_tasks/
├── lib/
│   └── weka.jar
├── models/
│   └── naive_bayes.model
├── src/
│   ├── BaseStudent.java
│   ├── FileManager.java
│   ├── InvalidInputException.java
│   ├── MainApp.java
│   ├── ModelLoadException.java
│   ├── ModelPredictor.java
│   ├── ModelTrainer.java
│   ├── PredictionResult.java
│   ├── ProjectFileException.java
│   ├── StudentData.java
│   ├── StudentTaskManager.java
│   ├── Task.java
│   └── TaskOperations.java
├── .gitignore
└── README.md
```

## How to Compile and Run
Run all commands from the project root.

### Compile
```bash
javac -cp "lib/weka.jar" src/*.java
```

### Run
```bash
java -cp "src:lib/weka.jar" MainApp
```

### Compatibility note for newer Java versions
In this environment, Weka required an extra JVM flag on OpenJDK 25. If you see reflective-access errors, run:
```bash
java --add-opens java.base/java.lang=ALL-UNNAMED -cp "src:lib/weka.jar" MainApp
```

## Input / Output Flow
### Main menu options
1. Train NaiveBayes Model
2. Predict Student Risk
3. Task Management
4. Exit

### Training flow
- reads the original dataset from `data/StressLevelDataset.csv`
- prepares a project-specific CSV and ARFF file
- trains a Naive Bayes classifier
- saves the trained model to `models/naive_bayes.model`
- shows accuracy and selected features on the console

### Prediction flow
- asks for student name and roll number
- asks 8 questionnaire values from 1 to 10
- asks for academic task details
- predicts a risk label such as `LOW`, `MODERATE`, or `HIGH`
- saves student details and prediction results to files

### Task management flow
- select a current student
- add tasks
- view current student tasks
- search tasks
- show pending task summary
- mark a task as completed
- recalculate current student risk using saved questionnaire data and task summary

### Files created at runtime
When the program runs, it creates an `output/` folder and stores:
- `output/student_inputs.txt`
- `output/prediction_history.csv`
- `output/student_tasks/*.csv`

## Sample Run
Verified training sample excerpt:
```text
Student Burnout / Mental Health Risk Predictor
1. Train NaiveBayes Model
2. Predict Student Risk
3. Task Management
4. Exit
Enter your choice: Model trained successfully.
Features used in model:
1. anxiety_level
2. self_esteem
3. depression
...
Accuracy: 87.45%
Project dataset created in data/project_training_dataset.csv
```

Verified prediction sample excerpt:
```text
Prediction Result
-----------------
Student Name : Neha Shah
Roll Number  : 102
Predicted Risk Level : LOW
```

Full verified console transcripts are included in:
- [examples/sample_console_training.txt](examples/sample_console_training.txt)
- [examples/sample_console_prediction.txt](examples/sample_console_prediction.txt)

## What This Project Demonstrates
- How inheritance can be used to extend a base student class into a richer data object
- How an interface can organize task-related operations
- How multiple classes can separate responsibilities such as UI, model training, prediction, and file handling
- How custom exceptions can be used in a Java application
- How file handling can support simple persistence in a console project
- How OOP design can be combined with a machine learning library in a student project

## Current Limitations
- The application is console-only and has no GUI.
- The project uses no Java packages or build tool like Maven/Gradle.
- Task storage uses plain CSV files and array-based handling instead of collections or a database.
- `InvalidInputException` exists in source but is not actively used in the current flow.
- Some compiled classes from the original `bin/` folder (`InputValidator`, `StudentReference`) do not have matching source files in `src/`.
- The program depends on a local `weka.jar` file rather than a package manager setup.
- Validation is basic and the code is still classroom-style in some places.
- There are no automated tests.

## Future Improvements
- Move the project into packages for cleaner Java organization.
- Replace array-based task handling with collection classes such as `ArrayList`.
- Use the custom input exception more consistently across the input flow.
- Add unit tests for file handling and prediction-related helper methods.
- Add a simple GUI or menu improvements for easier interaction.
- Introduce a build tool such as Maven or Gradle for dependency management.

## AI Assistance Disclosure
This project was developed as part of academic coursework. AI tools (such as ChatGPT) were used for assistance in structuring, debugging, and documentation. The implementation, logic, and understanding were developed and verified independently.

## My Contribution / What I Learned
This project helped me practice organizing a Java application into multiple classes with clear responsibilities. I used inheritance, interfaces, file handling, and custom exceptions in a practical program, and I also learned how a basic machine learning model can be connected to an OOP-based console application.
