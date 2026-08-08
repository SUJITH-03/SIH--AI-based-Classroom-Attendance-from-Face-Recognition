# SIH--AI-based-Classroom-Attendance-from-Face-Recognition

## Name : SUJITH A
## Reg no : 212224230278

# AI-Based Classroom Attendance from Face Recognition

## 📌 Project Overview

**AI-Based Classroom Attendance from Face Recognition** is an intelligent attendance management system that uses **Artificial Intelligence, Computer Vision, and Face Recognition** to automatically identify students and mark their attendance.

The system can process a **live camera feed or uploaded classroom image**, recognize registered students, and automatically generate a **Present/Absent attendance list**. Teachers can verify attendance, make corrections, view attendance history, and export reports as CSV files.

This project is developed as a solution for the **Smart India Hackathon (SIH)** to reduce manual attendance work and improve the accuracy and efficiency of classroom attendance management.

---

## 🎯 Problem Statement

Traditional classroom attendance methods depend on manual roll calls or paper-based records. These methods are time-consuming, especially in large classrooms, and can lead to human errors and proxy attendance.

Teachers also need to spend additional time maintaining attendance records and preparing reports.

Therefore, there is a need for an automated and intelligent attendance system that can:

* Automatically identify students.
* Reduce the time required for attendance.
* Minimize manual errors.
* Reduce proxy attendance.
* Maintain digital attendance records.
* Provide easy access to attendance reports.

---

## 💡 Proposed Solution

Our solution uses **AI-based face recognition** to automatically identify students from a classroom image or live camera feed.

The system works in the following stages:

```text
Student Registration
        ↓
Face Image Collection
        ↓
Face Encoding / Feature Extraction
        ↓
Live Camera / Classroom Image
        ↓
Face Detection
        ↓
Face Recognition
        ↓
Attendance Marking
        ↓
Database Storage
        ↓
Teacher Dashboard
        ↓
CSV Report
```

---

## 🚀 Key Features

### 👨‍🎓 Student Registration

* Register students with their name and student ID.
* Capture or upload student face images.
* Generate facial features/encodings for recognition.
* Store student information securely.

### 📷 Face Recognition

* Supports live camera input.
* Supports uploaded classroom photographs.
* Detects multiple faces in a single image.
* Matches detected faces with registered students.
* Uses confidence/threshold-based verification.

### 📝 Automatic Attendance

* Automatically marks recognized students as **Present**.
* Students who are not detected can be marked **Absent**.
* Prevents duplicate attendance entries.
* Stores date and time of attendance.

### 👨‍🏫 Teacher Dashboard

Teachers can:

* View today's attendance.
* View student attendance history.
* Verify recognized students.
* Correct attendance manually.
* Search students.
* Monitor attendance statistics.
* Export attendance reports.

### 📊 Attendance Reports

Attendance records can be exported as:

```text
Student ID
Student Name
Date
Time
Status
```

Reports can be downloaded in **CSV format**.

---

## 🏗️ System Architecture

```text
                 ┌──────────────────────┐
                 │      Teacher         │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Web Dashboard      │
                 └──────────┬───────────┘
                            │
                 ┌──────────▼───────────┐
                 │  Camera / Image      │
                 │       Input          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Face Detection     │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Face Recognition   │
                 │       Model          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Attendance Processing│
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      Database        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Attendance Dashboard │
                 │    & CSV Reports     │
                 └──────────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend

* React.js
* HTML5
* CSS3
* JavaScript

### Backend

* Python
* Flask / FastAPI

### AI & Computer Vision

* OpenCV
* Face Recognition
* Deep Learning
* Facial Feature Extraction

### Database

* MySQL / MongoDB

### Data & Reports

* Python Pandas
* CSV

---

## 📂 Project Structure

```text
AI-Classroom-Attendance/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── app.py
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── database/
│   └── requirements.txt
│
├── dataset/
│   └── README.md
│
├── attendance/
│   └── reports/
│
├── screenshots/
│
├── docs/
│   ├── architecture.png
│   └── project-report.pdf
│
├── .gitignore
├── README.md
└── LICENSE
```

---


## 📸 How the System Works

### Step 1 – Student Registration

The teacher registers students by entering their student ID, name, and face image.

### Step 2 – Face Dataset Creation

The system extracts facial features from the registered images and stores the required recognition data.

### Step 3 – Start Attendance

The teacher opens the attendance page and starts the camera or uploads a classroom image.

### Step 4 – Face Detection

The system detects all visible faces in the classroom image.

### Step 5 – Face Recognition

Each detected face is compared against the registered student database.

### Step 6 – Attendance Marking

Recognized students are automatically marked **Present**.

### Step 7 – Verification

The teacher can review and manually correct the attendance if required.

### Step 8 – Report Generation

The attendance record is stored in the database and can be exported as a CSV report.

---

## 📊 Expected Results

The system aims to provide:

* Fast attendance marking.
* Reliable face recognition.
* Reduced manual workload.
* Reduced proxy attendance.
* Digital attendance records.
* Easy report generation.
* Teacher-friendly attendance management.

The final project report will include the measured **face-recognition accuracy, precision, recall, and other evaluation metrics** based on the selected dataset and testing environment.

---

## 🔐 Privacy & Security

Since the system processes biometric information, privacy and security are important considerations.

The project should:

* Obtain appropriate consent before collecting face images.
* Restrict access to student data.
* Avoid exposing biometric data publicly.
* Use secure authentication for teachers/admins.
* Store only necessary information.
* Provide appropriate data deletion mechanisms.

**Important:** Do not upload real student face images or biometric data to a public GitHub repository. Use synthetic/sample data or keep sensitive datasets outside the repository.



## 👥 Use Cases

The system can be used in:

* Schools
* Colleges
* Universities
* Training institutes
* Coaching centers
* Corporate training programs
* Workshops and seminars

---






