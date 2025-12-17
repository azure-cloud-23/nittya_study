# Nittya Study

## Overview
A mobile application to convert PDF content into interactive quizzes with multiple-choice questions (MCQs). On selecting an answer, users get immediate feedback along with explanations.

## Features
- Upload and parse PDF files.
- Automatically generate MCQs from the parsed content.
- Select an answer and view correct answers with explanations instantly.

## Tech Stack
- **Frontend**: React Native
- **Backend**: Flask (Python)
- **Database**: MSSQL

## Folder Structure
Suggestive structure for the project:
- **`/frontend`**: Contains the React Native mobile app.
- **`/backend`**: Flask API for handling PDF parsing, MCQ generation, and responses.
- **`/database`**: Contains MSSQL schema files.

## Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/azure-cloud-23/nittya_study.git
```

### 2. Frontend Setup
Navigate to the `frontend` folder and run:
```bash
npm install
npx react-native start
```

### 3. Backend Setup
Navigate to the `backend` folder and create a python virtual environment, then run:
```bash
pip install -r requirements.txt
python app.py
```

### 4. Database Setup
Setup your MSSQL instance and run the schema provided under the `/database` folder.

---

Let me know if further information needs to be included!