# Face Recognition Attendance System

A GUI-based attendance monitoring system using face recognition technology.

## Prerequisites

Make sure you have Python installed (Python 3.7 or higher recommended).

## Installation

1. Install required packages:
```bash
pip install -r requirements.txt
```

## Running the Application

```bash
python attendance_system.py
```

## How to Use

### For New Registrations (Right Panel):
1. Enter a unique ID for the person
2. Enter the person's name
3. Click "Take Images" - this will open your webcam and capture 100 images
4. Press 'q' to stop capturing early if needed
5. Click "Save Profile" to train the system with the captured images
6. You'll be prompted to set a password on first use

### For Taking Attendance (Left Panel):
1. Click "Take Attendance" button
2. The system will recognize registered faces and mark attendance
3. Press 'q' to stop the attendance session
4. Attendance records are saved in the Attendance folder with date stamps

## Folder Structure

- `TrainingImage/` - Stores captured face images
- `TrainingImageLabel/` - Stores trained model and password
- `StudentDetails/` - Stores registration details in CSV format
- `Attendance/` - Stores daily attendance records

## Features

- Real-time face detection and recognition
- Password-protected profile training
- Automatic attendance logging with timestamps
- CSV-based data storage
- User-friendly GUI interface

## Notes

- Make sure your webcam is connected and working
- Good lighting improves face recognition accuracy
- Each person needs at least 100 images for accurate recognition
