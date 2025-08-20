# AI-Based Online Exam Proctoring System - MongoDB Atlas Version

## Overview
This is an AI-based online exam proctoring system that monitors students during online exams using computer vision and machine learning techniques. The system has been migrated from MySQL to MongoDB Atlas for better scalability and flexibility.

## Features

### AI Proctoring Features
- **Face Detection**: Detects and tracks faces in real-time
- **Blink Detection**: Monitors eye blinking patterns
- **Gaze Tracking**: Tracks eye movement and gaze direction
- **Mouth Tracking**: Monitors mouth movements and talking
- **Object Detection**: Uses YOLO to detect prohibited objects
- **Head Pose Estimation**: Tracks head position and orientation
- **Audio Detection**: Monitors audio levels and patterns

### Authentication System
- User registration and login
- Secure password storage
- Session management

## Database Migration: MySQL to MongoDB Atlas

### Changes Made
1. **Replaced MySQL with MongoDB Atlas**
   - `backend/db_helper.py` → `backend/mongo_helper.py`
   - Updated connection string to use MongoDB Atlas
   - Changed from SQL queries to MongoDB operations

2. **Updated Server Configuration**
   - Modified `server.py` to use MongoDB helper
   - Added environment variable support
   - Maintained same API endpoints for compatibility

### MongoDB Atlas Setup

#### 1. Create MongoDB Atlas Cluster
1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a free account or sign in
3. Create a new cluster (M0 Free tier recommended)
4. Set up database access (create user/password)
5. Set up network access (allow your IP or 0.0.0.0/0 for all)

#### 2. Get Connection String
1. In your cluster, click "Connect"
2. Choose "Connect your application"
3. Copy the connection string
4. Replace `<username>`, `<password>`, and `<dbname>` with your values

#### 3. Configure Environment Variables
Create a `.env` file in the root directory:
```env
MONGO_URI=mongodb+srv://your_username:your_password@your_cluster.mongodb.net/
DATABASE_NAME=exam_proctoring
COLLECTION_NAME=users
FLASK_ENV=development
FLASK_DEBUG=True
```

### Database Schema

#### Users Collection
```json
{
  "_id": "ObjectId",
  "email": "user@example.com",
  "username": "username",
  "password": "hashed_password",
  "created_at": "ISODate"
}
```

## Installation and Setup

### Prerequisites
- Python 3.8+
- Webcam
- Microphone
- MongoDB Atlas account

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Artificial-Intelligence-based-Online-Exam-Proctoring-System
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure MongoDB Atlas**
   - Update the `config.env` file with your MongoDB Atlas connection string
   - Ensure your IP is whitelisted in MongoDB Atlas

4. **Download AI Models**
   - The system uses pre-trained models for face detection and object detection
   - Models are included in the `shape_predictor_model/` and `object_detection_model/` directories

5. **Run the application**
   ```bash
   python server.py
   ```

6. **Access the application**
   - Open your browser and go to `http://localhost:5000`
   - Register a new account or login with existing credentials

## API Endpoints

### Authentication
- `POST /signup_data` - User registration
- `POST /login_data` - User login

### Proctoring
- `GET /video_feed` - Live video stream with AI monitoring
- `GET /quiz_html` - Quiz interface
- `POST /stop_camera` - Stop monitoring

## Configuration

### Environment Variables
- `MONGO_URI`: MongoDB Atlas connection string
- `DATABASE_NAME`: Database name (default: exam_proctoring)
- `COLLECTION_NAME`: Collection name (default: users)
- `FLASK_ENV`: Flask environment (development/production)
- `FLASK_DEBUG`: Enable/disable debug mode

### AI Model Configuration
- Face detection: Uses dlib's 68-point facial landmark model
- Object detection: Uses YOLOv3-tiny for real-time performance
- Blink detection: Calculates eye aspect ratio
- Gaze detection: Tracks iris position

## Security Considerations

### Password Security
- Passwords are stored in plain text (should be hashed in production)
- Consider implementing bcrypt or similar hashing

### Database Security
- Use MongoDB Atlas's built-in security features
- Enable network access controls
- Use strong passwords for database users

### Application Security
- Implement HTTPS in production
- Add rate limiting for login attempts
- Consider adding JWT tokens for session management

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Verify your connection string in `config.env`
   - Check if your IP is whitelisted in MongoDB Atlas
   - Ensure username/password are correct

2. **Camera Not Working**
   - Check if webcam is connected and not in use by other applications
   - Verify camera permissions

3. **AI Models Not Loading**
   - Ensure all model files are in the correct directories
   - Check file permissions

4. **Dependencies Installation Issues**
   - On Windows, you may need to install Visual Studio Build Tools for dlib
   - On macOS, you might need Xcode Command Line Tools

### Performance Optimization
- Use GPU acceleration for object detection if available
- Optimize video resolution for better performance
- Consider using MongoDB indexes for faster queries

## Development

### Adding New Features
1. Create new Python modules in the root directory
2. Update `main.py` to include new detection methods
3. Add corresponding API endpoints in `server.py`
4. Update frontend to display new monitoring data

### Testing
```bash
# Run tests
pytest

# Run with coverage
pytest --cov=.
```

## License
This project is licensed under the MIT License.

## Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## Support
For issues and questions, please create an issue in the repository or contact the development team. 