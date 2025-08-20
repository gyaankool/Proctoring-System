# COMPLETE CODE DOCUMENTATION
# AI-Based Online Exam Proctoring System

## Table of Contents
1. [System Overview](#system-overview)
2. [Application Architecture](#application-architecture)
3. [Core Components](#core-components)
4. [Database Layer](#database-layer)
5. [AI Proctoring Modules](#ai-proctoring-modules)
6. [Web Interface](#web-interface)
7. [Application Flow](#application-flow)
8. [Detailed Code Analysis](#detailed-code-analysis)
9. [Configuration & Setup](#configuration--setup)
10. [Troubleshooting](#troubleshooting)

---

## System Overview

### What is this Application?
This is an **AI-based Online Exam Proctoring System** that uses computer vision and machine learning to monitor students during online exams in real-time. It detects various cheating behaviors and maintains exam integrity.

### Key Features
- **Face Detection**: Monitors for single/multiple faces
- **Eye Tracking**: Detects gaze direction (left/right/center)
- **Blink Detection**: Counts and monitors blinking patterns
- **Mouth Tracking**: Detects if student is talking
- **Head Pose Estimation**: Tracks head position and orientation
- **Object Detection**: Uses YOLO to detect prohibited objects
- **Audio Monitoring**: Monitors audio levels
- **Real-time Logging**: Records all activities in activity.txt

### Technology Stack
- **Backend**: Python 3.8+, Flask web framework
- **Computer Vision**: OpenCV, dlib, face recognition
- **AI/ML**: YOLO object detection, facial landmark detection
- **Database**: MongoDB Atlas (cloud database)
- **Frontend**: HTML5, CSS3, JavaScript
- **Audio**: PyAudio, cross-platform sound utilities

---

## Application Architecture

### High-Level Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Browser   │    │   Flask Server  │    │   MongoDB Atlas │
│   (Frontend)    │◄──►│   (Backend)     │◄──►│   (Database)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │  AI Proctoring  │
         │              │   Modules       │
         │              └─────────────────┘
         │                       │
         ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   Video Stream  │    │  Activity Log   │
│   (Real-time)   │    │   (activity.txt)│
└─────────────────┘    └─────────────────┘
```

### File Structure
```
├── server.py                    # Main Flask server entry point
├── main.py                      # Core proctoring algorithm
├── app.py                       # Alternative main file (standalone)
├── config.env                   # Environment configuration
├── requirements.txt             # Python dependencies
├── activity.txt                 # Generated activity log
│
├── backend/
│   └── mongo_helper.py          # MongoDB database operations
│
├── templates/
│   ├── index.html              # Login/signup page
│   └── quiz.html               # Quiz interface
│
├── static/
│   ├── style.css               # Quiz page styles
│   ├── login_style.css         # Login page styles
│   ├── script.js               # Quiz functionality
│   ├── login_script.js         # Login functionality
│   ├── questions.js            # Quiz questions data
│   └── images/                 # Static images
│
├── shape_predictor_model/
│   └── shape_predictor_68_face_landmarks.dat  # dlib face model
│
├── object_detection_model/
│   ├── weights/yolov3-tiny.weights           # YOLO weights
│   ├── config/yolov3-tiny.cfg                # YOLO config
│   └── objectLabels/coco.names               # Object labels
│
└── AI Modules/
    ├── facial_detections.py     # Face detection
    ├── blink_detection.py       # Blink detection
    ├── eye_tracker.py           # Eye gaze tracking
    ├── mouth_tracking.py        # Mouth movement detection
    ├── head_pose_estimation.py  # Head pose estimation
    ├── object_detection.py      # YOLO object detection
    ├── audio_detection.py       # Audio monitoring
    └── sound_utils.py           # Cross-platform sound utilities
```

---

## Core Components

### 1. Flask Server (server.py)
**Purpose**: Main web server that handles HTTP requests and coordinates all components.

**Key Functions**:
- **Web Routes**: Handles login, signup, quiz, and video streaming
- **Database Integration**: Connects to MongoDB Atlas
- **Video Streaming**: Streams real-time proctoring video
- **Session Management**: Manages user sessions

**Main Routes**:
- `/` - Login page
- `/signup_data` - User registration
- `/login_data` - User authentication
- `/quiz_html` - Quiz interface
- `/video_feed` - Real-time video stream
- `/stop_camera` - Stop proctoring

### 2. Main Proctoring Algorithm (main.py)
**Purpose**: Core logic that orchestrates all AI proctoring features.

**Key Variables**:
- `data_record[]` - Global list to store all monitoring data
- `running` - Boolean flag to control the monitoring loop
- `cam` - OpenCV video capture object
- `blinkCount` - Counter for detected blinks

**Main Function**: `proctoringAlgo()`
This function runs an infinite loop that:
1. Captures video frames
2. Detects faces
3. Performs all AI analyses
4. Records data
5. Streams video to web interface

### 3. Database Layer (backend/mongo_helper.py)
**Purpose**: Handles all database operations using MongoDB Atlas.

**Key Functions**:
- `initialize_mongodb()` - Establishes database connection
- `insert_signup()` - Creates new user accounts
- `search_login_credentials()` - Authenticates users
- `get_all_details()` - Retrieves all users
- `update_user_password()` - Updates user passwords
- `delete_user()` - Removes user accounts

---

## AI Proctoring Modules

### 1. Face Detection (facial_detections.py)
**Purpose**: Detects and localizes faces in video frames using dlib.

**Key Components**:
- **dlib Face Detector**: Uses pre-trained model for face detection
- **68-Point Landmark Model**: Maps facial features for analysis
- **Face Counting**: Returns number of faces detected
- **Visual Indicators**: Draws corner markers around detected faces

**Algorithm Flow**:
1. Convert frame to grayscale
2. Apply dlib face detector
3. Count detected faces
4. For each face:
   - Extract facial landmarks
   - Draw visual indicators
   - Return face count and face objects

**Cheating Detection**:
- **Multiple Faces**: Triggers alert if >1 face detected
- **No Face**: Triggers alert if 0 faces detected
- **Single Face**: Normal operation

### 2. Blink Detection (blink_detection.py)
**Purpose**: Detects eye blinking patterns using facial landmarks.

**Key Concepts**:
- **Eye Aspect Ratio (EAR)**: Mathematical formula to measure eye openness
- **Facial Landmarks**: Uses points 36-47 (left and right eyes)
- **Threshold**: EAR >= 3.6 indicates a blink

**Algorithm**:
1. Extract eye region landmarks (points 36-41 for left eye, 42-47 for right eye)
2. Calculate horizontal and vertical distances
3. Compute EAR = horizontal_distance / vertical_distance
4. If EAR >= 3.6 → "Blink" detected
5. Count total blinks for analysis

**Cheating Indicators**:
- **Excessive Blinking**: May indicate stress or deception
- **No Blinking**: May indicate someone else in frame
- **Irregular Patterns**: Unusual blinking frequency

### 3. Eye Gaze Tracking (eye_tracker.py)
**Purpose**: Determines where the student is looking (left/right/center).

**Key Concepts**:
- **Iris Detection**: Uses thresholding to detect eye whites vs iris
- **Eye Segmentation**: Divides each eye into left and right halves
- **Gaze Direction**: Compares white pixel counts in each half

**Algorithm**:
1. Extract eye regions using facial landmarks
2. Create masks for left and right eyes
3. Apply adaptive thresholding
4. Count white pixels in left and right halves
5. Compare ratios to determine gaze direction

**Gaze Directions**:
- **Left**: Student looking left (suspicious)
- **Right**: Student looking right (suspicious)
- **Center**: Student looking at screen (normal)

**Threshold**: Trial ratio of 1.2 for determining gaze direction

### 4. Mouth Tracking (mouth_tracking.py)
**Purpose**: Detects if the student's mouth is open (talking).

**Key Concepts**:
- **Lip Distance**: Measures distance between upper and lower lip
- **Facial Landmarks**: Uses points 51 (upper lip) and 57 (lower lip)
- **Threshold**: Distance > 23 pixels indicates open mouth

**Algorithm**:
1. Extract lip landmarks (points 51 and 57)
2. Calculate Euclidean distance between lips
3. If distance > 23 → "Mouth Open"
4. Display warning text on video

**Cheating Detection**:
- **Mouth Open**: Student may be talking to someone
- **Consistent Opening**: May indicate communication

### 5. Head Pose Estimation (head_pose_estimation.py)
**Purpose**: Determines head orientation (up/down/left/right).

**Key Concepts**:
- **3D Model Points**: Standard 3D face model
- **PnP Algorithm**: Perspective-n-Point algorithm for pose estimation
- **Rotation Vectors**: 3D rotation and translation vectors
- **Angle Calculation**: Converts rotation to angles

**Algorithm**:
1. Map 6 key facial landmarks to 3D model
2. Use solvePnP to estimate head pose
3. Calculate rotation angles
4. Determine head direction based on angles

**Head Positions**:
- **Head Up**: Angle >= 45° (looking up)
- **Head Down**: Angle <= -45° (looking down)
- **Head Left**: Side angle <= -45° (looking left)
- **Head Right**: Side angle >= 45° (looking right)

**Cheating Indicators**:
- **Looking Away**: Student not focused on screen
- **Looking Down**: May be using phone or notes
- **Looking Up**: May be communicating with someone

### 6. Object Detection (object_detection.py)
**Purpose**: Detects prohibited objects using YOLO (You Only Look Once).

**Key Components**:
- **YOLO Model**: Pre-trained YOLOv3-tiny model
- **COCO Dataset**: 80+ object classes
- **Confidence Threshold**: 0.5 (50% confidence)
- **NMS**: Non-Maximum Suppression for duplicate detection

**Algorithm**:
1. Load YOLO model and class labels
2. Preprocess frame (blob creation)
3. Run YOLO inference
4. Filter detections by confidence
5. Apply NMS to remove duplicates
6. Return detected objects

**Prohibited Objects**:
- **Phones**: Mobile devices
- **Books**: Reference materials
- **Multiple People**: Additional persons in frame
- **Electronics**: Laptops, tablets, etc.

**Cheating Detection**:
- **Multiple Objects**: More than one object detected
- **Prohibited Items**: Specific objects on prohibited list
- **High Confidence**: Reliable object detection

### 7. Audio Detection (audio_detection.py)
**Purpose**: Monitors audio levels and patterns.

**Key Features**:
- **Audio Capture**: Uses PyAudio for microphone input
- **Level Monitoring**: Tracks audio amplitude
- **Pattern Analysis**: Detects unusual audio patterns
- **Frequency Analysis**: Analyzes audio frequency content

**Cheating Indicators**:
- **High Volume**: May indicate talking
- **Sudden Changes**: Unexpected audio activity
- **Background Noise**: Multiple voices detected

### 8. Sound Utilities (sound_utils.py)
**Purpose**: Provides cross-platform sound alerts.

**Key Features**:
- **Platform Detection**: Automatically detects OS
- **Cross-Platform**: Works on Windows, macOS, Linux
- **Fallback Methods**: Multiple sound generation methods
- **Error Handling**: Graceful degradation if sound fails

**Sound Types**:
- `play_beep()` - Standard alert sound
- `play_alert()` - High-priority alert
- `play_warning()` - Warning sound
- `play_error()` - Error sound

---

## Web Interface

### 1. Login Page (templates/index.html)
**Purpose**: User authentication and registration interface.

**Key Features**:
- **Dual Interface**: Sign-in and sign-up forms
- **Form Validation**: Client-side input validation
- **AJAX Requests**: Asynchronous form submission
- **Responsive Design**: Works on different screen sizes

**Form Fields**:
- **Email**: User email address
- **Username**: Unique username
- **Password**: User password
- **Confirm Password**: Password confirmation

### 2. Quiz Interface (templates/quiz.html)
**Purpose**: Main exam interface with proctoring integration.

**Key Components**:
- **Start Button**: Initiates the quiz
- **Info Box**: Displays quiz rules
- **Quiz Box**: Main question interface
- **Result Box**: Shows final results
- **Video Feed**: Real-time proctoring video

**Quiz Features**:
- **Timer**: 15 seconds per question
- **Progress Bar**: Visual time indicator
- **Question Counter**: Shows current question number
- **Score Display**: Final score calculation

### 3. JavaScript Functionality

#### Login Script (static/login_script.js)
**Key Functions**:
- `toggle()` - Switches between sign-in and sign-up
- Form validation and submission
- AJAX requests to server
- Error handling and user feedback

#### Quiz Script (static/script.js)
**Key Functions**:
- `showQuestions()` - Displays questions
- `startTimer()` - Manages question timer
- `showResult()` - Shows final results
- `nextQuestion()` - Advances to next question

---

## Application Flow

### 1. Startup Sequence
```
1. User runs: python server.py
2. Flask server starts on port 5000
3. MongoDB connection established
4. AI models loaded (dlib, YOLO)
5. Camera initialized
6. Web interface accessible at localhost:5000
```

### 2. User Authentication Flow
```
1. User visits localhost:5000
2. Login page loads (index.html)
3. User enters credentials
4. JavaScript sends AJAX request to /login_data
5. Server validates against MongoDB
6. If valid → redirect to /quiz_html
7. If invalid → show error message
```

### 3. Quiz and Proctoring Flow
```
1. User clicks "Start Quiz"
2. Quiz interface loads with video feed
3. Proctoring algorithm starts (main.py)
4. Real-time monitoring begins:
   - Face detection
   - Eye tracking
   - Blink detection
   - Mouth tracking
   - Head pose estimation
   - Object detection
5. All data recorded in activity.txt
6. Alerts triggered for suspicious behavior
7. Quiz completes → results displayed
8. User redirected back to login
```

### 4. Data Flow
```
Video Frame → Face Detection → AI Analysis → Data Recording → Alert Generation
     ↓              ↓              ↓              ↓              ↓
  OpenCV        dlib Model    Multiple AI    activity.txt   Sound/Visual
  Capture     68 Landmarks     Modules       Log File        Alerts
```

---

## Detailed Code Analysis

### Server.py - Line by Line Analysis

```python
# Line 1-5: Imports
from flask import Flask, render_template, Response, request, jsonify
from flask_cors import CORS
from backend.mongo_helper import *
from main import *
import os
import sys

# Line 7-9: Flask App Initialization
app = Flask(__name__)  # Create Flask application instance
CORS(app)              # Enable Cross-Origin Resource Sharing

# Line 11-24: User Registration Endpoint
@app.route('/signup_data', methods=['POST'])
def signup_data():
    data = request.get_json()  # Get JSON data from request
    # Call MongoDB helper to insert user data
    if((insert_signup(data['signupEmail'], data['username'], data['signupPassword'])) == 1):
        response_data = {'message': 'Data inserted successfully!'}
    else:
        response_data = {'message': 'Error in inserting the Data!'}
    return jsonify(response_data)  # Return JSON response

# Line 26-35: User Login Endpoint
@app.route('/login_data', methods=['POST'])
def login_data():
    data = request.get_json()  # Get login credentials
    print(data)  # Debug print
    response_data = search_login_credentials(data['email'], data['password'])
    if response_data:
        return jsonify(response_data)   
    return jsonify(response_data = {'message': 'Data not found!'})

# Line 37-40: Main Page Route
@app.route('/')
def index_page():
    return render_template('index.html')  # Serve login page

# Line 42-45: Quiz Page Route
@app.route('/quiz_html')
def quix_page():
    return render_template('quiz.html')  # Serve quiz page

# Line 47-50: Video Streaming Route
@app.route('/video_feed')
def video_feed():
    return Response(proctoringAlgo(), mimetype='multipart/x-mixed-replace; boundary=frame')

# Line 52-60: Stop Camera Route
@app.route('/stop_camera')
def stop_camera():
    global running
    running = False  # Stop the proctoring loop
    main_app()       # Save activity data
    print('Camera and Server stopping.....')
    os._exit(0)      # Force exit
    return 

# Line 62-70: Main Execution
if __name__ == "__main__":
    print("Starting the Python Flask Server.....")
    app.run(port=5000, debug=True)  # Start server on port 5000
```

### Main.py - Core Proctoring Algorithm

```python
# Line 1-9: Imports
import cv2
import time
from sound_utils import play_beep
from facial_detections import detectFace
from blink_detection import isBlinking
from mouth_tracking import mouthTrack
from object_detection import detectObject
from eye_tracker import gazeDetection
from head_pose_estimation import head_pose_detection
from datetime import datetime

# Line 11-13: Global Variables
global data_record
data_record = []  # List to store all monitoring data
running = True    # Flag to control the monitoring loop

# Line 15-17: Audio Alert Configuration
frequency = 2500  # Beep frequency in Hz
duration = 1000   # Beep duration in milliseconds

# Line 19-22: Camera Initialization
cam = cv2.VideoCapture(0)  # Initialize camera (index 0)
if (cam.isOpened() == False):
    cam.open()  # Ensure camera is opened

# Line 24-33: Face Count Detection Function
def faceCount_detection(faceCount):
    if faceCount > 1:
        time.sleep(5)  # Wait 5 seconds
        remark = "Multiple faces has been detected."
        play_beep(frequency, duration)  # Play alert sound
    elif faceCount == 0:
        remark = "No face has been detected."
        time.sleep(5)  # Wait 5 seconds
        play_beep(frequency, duration)  # Play alert sound
    else:
        remark = "Face detecting properly."
    return remark

# Line 35-95: Main Proctoring Algorithm
def proctoringAlgo():
    blinkCount = 0  # Initialize blink counter
    
    while running:  # Main monitoring loop
        ret, frame = cam.read()  # Capture video frame
        
        record = []  # Initialize record for this frame
        
        # Line 42-45: Timestamp Recording
        current_time = datetime.now().strftime("%H:%M:%S.%f")
        print("Current time is:", current_time)
        record.append(current_time)
        
        # Line 47-50: Face Detection
        faceCount, faces = detectFace(frame)
        print(faceCount_detection(faceCount))
        record.append(faceCount_detection(faceCount))
        
        if faceCount == 1:  # Only proceed if exactly one face detected
            
            # Line 54-62: Blink Detection
            blinkStatus = isBlinking(faces, frame)
            print(blinkStatus[2])
            
            if blinkStatus[2] == "Blink":
                blinkCount += 1
                record.append(blinkStatus[2] + " count: " + str(blinkCount))
            else:
                record.append(blinkStatus[2])
            
            # Line 64-67: Eye Gaze Detection
            eyeStatus = (gazeDetection(faces, frame))
            print(eyeStatus)
            record.append(eyeStatus)
            
            # Line 69-72: Mouth Tracking
            print(mouthTrack(faces, frame))
            record.append(mouthTrack(faces, frame))
            
            # Line 74-80: Object Detection
            objectName = detectObject(frame)
            print(objectName)
            record.append(objectName)
            
            if len(objectName) > 1:
                time.sleep(4)
                play_beep(frequency, duration)
                continue
            
            # Line 82-85: Head Pose Estimation
            print(head_pose_detection(faces, frame))
            record.append(head_pose_detection(faces, frame))
        
        else:
            data_record.append(record)
            continue
        
        data_record.append(record)  # Add record to global list
        
        # Line 95-100: Video Streaming
        _, buffer = cv2.imencode('.jpg', frame)
        frame = buffer.tobytes()
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')
    
    cam.release()
    cv2.destroyAllWindows()

# Line 102-110: Data Saving Function
def main_app():
    activityVal = "\n".join(map(str, data_record))
    with open('activity.txt', 'w') as file:
        file.write(str(activityVal))
```

---

## Configuration & Setup

### Environment Configuration (config.env)
```env
# MongoDB Atlas Configuration
MONGO_URI="mongodb+srv://username:password@cluster.mongodb.net/"
DATABASE_NAME=exam_proctoring
COLLECTION_NAME=users

# Flask Configuration
FLASK_ENV=development
FLASK_DEBUG=True
```

### Dependencies (requirements.txt)
Key packages and their purposes:
- **Flask**: Web framework
- **OpenCV**: Computer vision
- **dlib**: Face detection and landmarks
- **PyAudio**: Audio processing
- **pymongo**: MongoDB connection
- **numpy**: Numerical computing
- **torch**: YOLO object detection

### Model Files Required
1. **shape_predictor_68_face_landmarks.dat**: dlib facial landmark model
2. **yolov3-tiny.weights**: YOLO object detection weights
3. **yolov3-tiny.cfg**: YOLO configuration file
4. **coco.names**: Object class labels

---

## Troubleshooting

### Common Issues

1. **Camera Not Working**
   - Check camera permissions
   - Ensure no other app is using camera
   - Try different camera index (0, 1, 2)

2. **MongoDB Connection Failed**
   - Verify connection string in config.env
   - Check network connectivity
   - Ensure IP is whitelisted in MongoDB Atlas

3. **AI Models Not Loading**
   - Verify model files exist in correct directories
   - Check file permissions
   - Ensure sufficient disk space

4. **Audio Issues**
   - Check microphone permissions
   - Verify audio drivers
   - Test with different audio devices

### Performance Optimization

1. **Reduce Video Resolution**
   - Modify frame size in video capture
   - Use lower resolution for faster processing

2. **Optimize AI Models**
   - Use smaller models for faster inference
   - Reduce detection frequency
   - Implement frame skipping

3. **Database Optimization**
   - Add indexes to MongoDB collections
   - Implement connection pooling
   - Use batch operations

---

## Security Considerations

### Data Protection
- **Password Hashing**: Implement bcrypt for password storage
- **HTTPS**: Use SSL certificates in production
- **Input Validation**: Sanitize all user inputs
- **Session Management**: Implement proper session handling

### Privacy Compliance
- **Data Retention**: Implement data retention policies
- **User Consent**: Obtain explicit consent for monitoring
- **Data Encryption**: Encrypt sensitive data
- **Access Control**: Implement role-based access

### Ethical Considerations
- **Transparency**: Inform users about monitoring
- **Proportionality**: Only monitor necessary data
- **Accuracy**: Ensure AI detection is accurate
- **Appeal Process**: Provide mechanism for false positives

---

## Future Enhancements

### Potential Improvements
1. **Advanced AI Models**: Use more sophisticated detection models
2. **Machine Learning**: Implement learning from false positives
3. **Real-time Analytics**: Add dashboard for administrators
4. **Mobile Support**: Develop mobile app version
5. **Integration**: Connect with LMS platforms
6. **Multi-language**: Support multiple languages
7. **Accessibility**: Improve accessibility features

### Scalability
1. **Microservices**: Break into smaller services
2. **Load Balancing**: Implement load balancing
3. **Caching**: Add Redis for caching
4. **CDN**: Use CDN for static assets
5. **Containerization**: Docker deployment

---

## Conclusion

This AI-based Online Exam Proctoring System represents a comprehensive solution for maintaining exam integrity in remote learning environments. By combining multiple AI technologies with a robust web interface, it provides real-time monitoring and detailed activity logging.

The system's modular architecture allows for easy maintenance and future enhancements, while its cross-platform compatibility ensures broad deployment capabilities. The integration of MongoDB Atlas provides scalable data storage, and the comprehensive logging system enables detailed post-exam analysis.

For production deployment, consider implementing additional security measures, performance optimizations, and compliance features based on your specific requirements and regulatory environment. 