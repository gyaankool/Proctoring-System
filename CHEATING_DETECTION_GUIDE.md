# AI-Based Cheating Detection Guide

## Overview
The AI-based exam proctoring system uses multiple computer vision and machine learning techniques to detect potential cheating behaviors in real-time.

## 🚨 **Cheating Detection Mechanisms**

### 1. **Multiple Face Detection**
**What it detects:** More than one person in the camera view
**Trigger:** When `faceCount > 1`
**Action:** 
- Plays alert sound
- Logs "Multiple faces has been detected"
- Continues monitoring

**Code:**
```python
if faceCount > 1:
    time.sleep(5)
    remark = "Multiple faces has been detected."
    play_beep(frequency, duration)
```

### 2. **No Face Detection**
**What it detects:** Student leaves the camera view
**Trigger:** When `faceCount == 0`
**Action:**
- Plays alert sound
- Logs "No face has been detected"
- Continues monitoring

**Code:**
```python
elif faceCount == 0:
    remark = "No face has been detected."
    time.sleep(5)
    play_beep(frequency, duration)
```

### 3. **Blink Detection**
**What it detects:** Unusual blinking patterns (too frequent or too rare)
**Method:** Calculates eye aspect ratio (EAR)
**Threshold:** Ratio >= 3.6 indicates a blink
**Monitoring:** Tracks blink count and frequency

**Code:**
```python
if (lRatio >= 3.6 or rRatio >= 3.6):
    cv2.putText(frame, "blink", (50,140), font, 2, (64,64,64), thickness)
    ratio += (lRatio, rRatio, "Blink")
```

### 4. **Gaze Tracking (Eye Movement)**
**What it detects:** Student looking away from screen
**Positions detected:**
- `left` - Looking left (suspicious)
- `right` - Looking right (suspicious)
- `center` - Looking at screen (normal)

**Method:** Analyzes iris position in both eyes
**Threshold:** Trial ratio of 1.2

**Code:**
```python
if (rightSideOfRightEye >= TrialRation * leftSideOfRightEye):
    result += 'left'
elif (leftSideOfLeftEye >= TrialRation * rightSideOfLeftEye):
    result += 'right'
else:
    result += 'center'
```

### 5. **Mouth Movement Detection**
**What it detects:** Student talking or receiving verbal assistance
**Trigger:** Mouth opening distance > 23 pixels
**States:**
- "Mouth Open" - Potential talking
- "Mouth Close" - Normal

**Code:**
```python
if (dist > 23):
    cv2.putText(frame, "Mouth Open", (50,80), cv2.FONT_HERSHEY_PLAIN,2,(0,0,255),2)
    return "Mouth Open"
else:
    return "Mouth Close"
```

### 6. **Object Detection (YOLO)**
**What it detects:** Prohibited objects in camera view
**Objects detected:** Phones, books, papers, other devices
**Trigger:** When multiple objects detected (`len(objectName) > 1`)
**Action:**
- Plays alert sound
- Logs detected objects
- Continues monitoring

**Code:**
```python
if len(objectName) > 1:
    time.sleep(4)
    play_beep(frequency, duration)
    continue
```

### 7. **Head Pose Estimation**
**What it detects:** Student looking away from screen
**Positions detected:**
- "Head Up" - Looking up (suspicious)
- "Head Down" - Looking down (suspicious)
- "Head Left" - Looking left (suspicious)
- "Head Right" - Looking right (suspicious)
- "Head Center" - Looking at screen (normal)

**Threshold:** Angle >= 45 degrees in any direction

**Code:**
```python
if ang1 >= 45:
    return "Head Up"
elif ang1 <= -45:
    return "Head Down"
if ang2 >= 45:
    return "Head Right"
elif ang2 <= -45:
    return "Head Left"
```

## 📊 **Real-Time Monitoring**

### Data Recording
Every detection event is logged with:
- **Timestamp:** Exact time of detection
- **Detection Type:** What was detected
- **Severity Level:** How suspicious the behavior is
- **Action Taken:** What the system did

### Alert System
- **Visual Alerts:** Text overlays on video feed
- **Audio Alerts:** Beep sounds for suspicious behavior
- **Logging:** All events saved to `activity.txt`

## 🎯 **Cheating Scenarios Detected**

### 1. **Collaboration Cheating**
- Multiple faces detected
- Student talking (mouth open)
- Looking at another person

### 2. **Device Cheating**
- Phone/tablet detected
- Books/papers detected
- Other electronic devices

### 3. **Attention Cheating**
- Looking away from screen
- Head turned in suspicious directions
- Excessive blinking patterns

### 4. **Absence Cheating**
- Student leaves camera view
- No face detected for extended periods

## ⚠️ **Alert Levels**

### **High Alert (Immediate Action)**
- Multiple faces detected
- Prohibited objects detected
- Student completely out of view

### **Medium Alert (Monitor Closely)**
- Head turned away from screen
- Mouth open (talking)
- Looking left/right

### **Low Alert (Note for Review)**
- Unusual blinking patterns
- Brief glances away from screen

## 📈 **Monitoring Dashboard**

The system provides real-time feedback:
- **Live Video Feed:** Shows detection overlays
- **Activity Log:** Records all suspicious events
- **Alert Sounds:** Immediate audio feedback
- **Status Updates:** Current monitoring state

## 🔧 **Customization Options**

### Adjustable Thresholds
- **Blink Detection:** Modify ratio threshold (currently 3.6)
- **Mouth Detection:** Adjust distance threshold (currently 23)
- **Gaze Detection:** Change trial ratio (currently 1.2)
- **Head Pose:** Modify angle thresholds (currently 45°)

### Configurable Alerts
- **Sound Alerts:** Enable/disable audio warnings
- **Visual Overlays:** Show/hide detection text
- **Logging Level:** Detailed vs. summary logging

## 🚀 **Best Practices**

### For Students
1. **Stay in Frame:** Keep face visible at all times
2. **Look at Screen:** Maintain gaze on computer screen
3. **No Talking:** Keep mouth closed during exam
4. **Clear Area:** Remove prohibited objects from view
5. **Good Lighting:** Ensure face is well-lit

### For Administrators
1. **Test System:** Verify all detections work before exam
2. **Set Thresholds:** Adjust sensitivity based on exam type
3. **Monitor Logs:** Review activity.txt for patterns
4. **Provide Guidelines:** Inform students of monitoring

## 📋 **Detection Summary**

| Behavior | Detection Method | Alert Level | Action |
|----------|------------------|-------------|---------|
| Multiple People | Face Count | High | Audio Alert + Log |
| No Face | Face Count | High | Audio Alert + Log |
| Talking | Mouth Tracking | Medium | Log + Monitor |
| Looking Away | Gaze Tracking | Medium | Log + Monitor |
| Head Turned | Head Pose | Medium | Log + Monitor |
| Prohibited Objects | YOLO Detection | High | Audio Alert + Log |
| Unusual Blinking | Blink Detection | Low | Log |

The system provides comprehensive monitoring to ensure exam integrity while maintaining student privacy and comfort. 