# How the System Indicates Cheating

## 🚨 **Real-Time Cheating Indicators**

The AI proctoring system uses **multiple alert mechanisms** to indicate when someone is cheating:

---

## 🔊 **1. AUDIO ALERTS (Immediate)**

### **High-Priority Audio Alerts**
When serious cheating is detected, the system plays a **loud beep sound**:

```python
# Audio alert settings
frequency = 2500  # High-pitched sound
duration = 1000   # 1 second duration
```

**Triggers for Audio Alerts:**
- **Multiple people detected** → `play_beep(frequency, duration)`
- **Student leaves camera** → `play_beep(frequency, duration)`
- **Prohibited objects detected** → `play_beep(frequency, duration)`

---

## 📺 **2. VISUAL ALERTS (On Video Feed)**

### **Text Overlays on Video**
The system displays **colored text** directly on the video feed:

```python
# Red text for serious violations
cv2.putText(frame, "Mouth Open", (50,80), cv2.FONT_HERSHEY_PLAIN, 2, (0,0,255), 2)

# Yellow text for warnings
cv2.putText(frame, "blink", (50,140), cv2.FONT_HERSHEY_PLAIN, 2, (64,64,64), 2)

# Purple text for gaze detection
cv2.putText(frame, result, (50,110), cv2.FONT_HERSHEY_PLAIN, 1, (255,0,255), 2)
```

**Visual Indicators:**
- **"Mouth Open"** (Red) → Student talking
- **"blink"** (Gray) → Unusual blinking
- **"left/right/center"** (Purple) → Eye gaze direction
- **"Head Up/Down/Left/Right"** (Yellow) → Head position

---

## 📝 **3. CONSOLE LOGGING (Real-Time)**

### **Terminal Output**
The system prints detailed logs to the console:

```python
print("Current time is:", current_time)
print(faceCount_detection(faceCount))
print(blinkStatus[2])
print(eyeStatus)
print(mouthTrack(faces, frame))
print(objectName)
print(head_pose_detection(faces, frame))
```

**Example Console Output:**
```
Current time is: 15:41:30.125434
Multiple faces has been detected.
No Blink
left
Mouth Open
[('person', 0.8097544312477112)]
Head Left
```

---

## 📊 **4. DATA RECORDING (Comprehensive Logging)**

### **Structured Data Collection**
Every detection event is recorded with timestamp:

```python
record = []
record.append(current_time)                    # Timestamp
record.append(faceCount_detection(faceCount)) # Face status
record.append(blinkStatus[2])                 # Blink status
record.append(eyeStatus)                      # Gaze direction
record.append(mouthTrack(faces, frame))       # Mouth status
record.append(objectName)                     # Objects detected
record.append(head_pose_detection(faces, frame)) # Head position
```

**Saved to:** `activity.txt` file

---

## 🎯 **5. SPECIFIC CHEATING INDICATORS**

### **🚨 CRITICAL ALERTS (Immediate Action Required)**

| Cheating Behavior | Audio Alert | Visual Alert | Console Log |
|-------------------|-------------|--------------|-------------|
| **Multiple People** | 🔊 BEEP | "Multiple faces detected" | `Multiple faces has been detected.` |
| **Student Absent** | 🔊 BEEP | "No face detected" | `No face has been detected.` |
| **Prohibited Objects** | 🔊 BEEP | Object names | `[('phone', 0.95), ('book', 0.87)]` |

### **⚠️ WARNING ALERTS (Monitor Closely)**

| Cheating Behavior | Visual Alert | Console Log | Severity |
|-------------------|--------------|-------------|----------|
| **Talking** | "Mouth Open" (Red) | `Mouth Open` | Medium |
| **Looking Left** | "left" (Purple) | `left` | Medium |
| **Looking Right** | "right" (Purple) | `right` | Medium |
| **Head Turned** | "Head Left/Right" (Yellow) | `Head Left` | Medium |

### **📊 MONITORING ALERTS (Note for Review)**

| Behavior | Visual Alert | Console Log | Action |
|----------|--------------|-------------|--------|
| **Blinking** | "blink" (Gray) | `Blink count: 5` | Log |
| **Normal** | "No Blink" | `No Blink` | Continue |

---

## 🔍 **6. REAL-TIME MONITORING DASHBOARD**

### **Live Status Display**
The system continuously shows:

```
🕐 Time: 15:41:30.125434
👥 Face Status: Multiple faces has been detected
👁️ Eye Status: left
👄 Mouth Status: Mouth Open
📱 Objects: [('phone', 0.95)]
🧭 Head Position: Head Left
```

---

## 📈 **7. PATTERN ANALYSIS**

### **Behavioral Patterns**
The system tracks patterns over time:

```python
# Blink counting
if blinkStatus[2] == "Blink":
    blinkCount += 1
    record.append(blinkStatus[2] + " count: " + str(blinkCount))
```

**Pattern Indicators:**
- **Excessive blinking** → Potential stress/lying
- **Frequent gaze changes** → Looking at materials
- **Prolonged mouth open** → Talking to someone
- **Repeated head turns** → Checking surroundings

---

## 🎮 **8. INTERACTIVE ALERTS**

### **Web Interface Alerts**
When accessed via browser:

1. **Video Feed:** Shows real-time detection overlays
2. **Status Updates:** Live monitoring information
3. **Alert History:** Previous detection events
4. **Activity Log:** Complete event timeline

---

## 📋 **9. ALERT SUMMARY TABLE**

| Alert Type | Trigger | Sound | Visual | Log | Action |
|------------|---------|-------|--------|-----|--------|
| **🚨 Critical** | Multiple faces | 🔊 BEEP | Red text | Yes | Immediate |
| **🚨 Critical** | No face | 🔊 BEEP | Red text | Yes | Immediate |
| **🚨 Critical** | Objects detected | 🔊 BEEP | Object names | Yes | Immediate |
| **⚠️ Warning** | Talking | None | Red "Mouth Open" | Yes | Monitor |
| **⚠️ Warning** | Looking away | None | Purple direction | Yes | Monitor |
| **⚠️ Warning** | Head turned | None | Yellow position | Yes | Monitor |
| **📊 Info** | Blinking | None | Gray "blink" | Yes | Log |

---

## 🎯 **10. IMMEDIATE RESPONSE SYSTEM**

### **Automatic Actions**
The system takes immediate action when cheating is detected:

```python
# For multiple people
if faceCount > 1:
    time.sleep(5)                    # Pause monitoring
    play_beep(frequency, duration)   # Sound alert
    # Continue monitoring

# For prohibited objects
if len(objectName) > 1:
    time.sleep(4)                    # Pause monitoring
    play_beep(frequency, duration)   # Sound alert
    continue                         # Skip frame
```

**Response Levels:**
- **🚨 Critical:** Audio + Visual + Log + Pause
- **⚠️ Warning:** Visual + Log + Monitor
- **📊 Info:** Log only

The system provides **comprehensive, real-time cheating detection** with multiple alert mechanisms to ensure exam integrity! 🎉 