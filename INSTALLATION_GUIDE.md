# Installation Guide - AI-Based Online Exam Proctoring System

## Prerequisites

### System Requirements
- **Operating System**: Windows 10/11, macOS 10.15+, or Ubuntu 18.04+
- **Python**: 3.8 or higher
- **RAM**: Minimum 4GB, Recommended 8GB+
- **Storage**: At least 2GB free space
- **Webcam**: Required for proctoring features
- **Microphone**: Required for audio monitoring

### Software Dependencies
- **Git**: For cloning the repository
- **pip**: Python package manager
- **MongoDB Atlas Account**: Free tier available

## Step-by-Step Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Artificial-Intelligence-based-Online-Exam-Proctoring-System-main
```

### 2. Set Up Python Environment

#### Option A: Using Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip
```

#### Option B: Using Conda
```bash
# Create conda environment
conda create -n exam_proctoring python=3.8
conda activate exam_proctoring
```

### 3. Install Dependencies

```bash
# Install all required packages
pip install -r requirements.txt
```

**Note**: Some packages may require additional system dependencies:

#### Windows
- Install Visual Studio Build Tools for dlib compilation
- Download from: https://visualstudio.microsoft.com/downloads/

#### macOS
```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Ubuntu/Debian
```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    libopenblas-dev \
    liblapack-dev \
    libx11-dev \
    libgtk-3-dev \
    libboost-python-dev \
    python3-dev \
    portaudio19-dev \
    python3-pyaudio
```

### 4. Set Up MongoDB Atlas

#### 4.1 Create MongoDB Atlas Account
1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Sign up for a free account
3. Create a new project

#### 4.2 Create Database Cluster
1. Click "Build a Database"
2. Choose "FREE" tier (M0)
3. Select your preferred cloud provider and region
4. Click "Create"

#### 4.3 Set Up Database Access
1. Go to "Database Access" in the left sidebar
2. Click "Add New Database User"
3. Create a username and password (save these!)
4. Select "Read and write to any database"
5. Click "Add User"

#### 4.4 Set Up Network Access
1. Go to "Network Access" in the left sidebar
2. Click "Add IP Address"
3. For development: Click "Allow Access from Anywhere" (0.0.0.0/0)
4. For production: Add your specific IP addresses
5. Click "Confirm"

#### 4.5 Get Connection String
1. Go to your cluster and click "Connect"
2. Choose "Connect your application"
3. Copy the connection string
4. Replace `<username>`, `<password>`, and `<dbname>` with your values

### 5. Configure Environment Variables

Create a `config.env` file in the root directory:

```env
# MongoDB Atlas Configuration
MONGO_URI=mongodb+srv://your_username:your_password@your_cluster.mongodb.net/
DATABASE_NAME=exam_proctoring
COLLECTION_NAME=users

# Flask Configuration
FLASK_ENV=development
FLASK_DEBUG=True
```

**Important**: Replace `your_username`, `your_password`, and `your_cluster` with your actual MongoDB Atlas credentials.

### 6. Initialize Database

Run the setup script to initialize the database with sample data:

```bash
python setup_mongodb.py
```

This script will:
- Test the MongoDB connection
- Create sample users if the database is empty
- Verify authentication functionality

### 7. Test the Installation

```bash
# Start the application
python server.py
```

Open your browser and navigate to: `http://localhost:5000`

You should see the login page. Try logging in with:
- Email: `admin@examportal.com`
- Password: `Admin@123`

## Migration from MySQL (Optional)

If you have existing data in MySQL, you can migrate it to MongoDB Atlas:

```bash
python migrate_to_mongodb.py
```

This script will:
- Connect to your existing MySQL database
- Migrate all user data to MongoDB Atlas
- Preserve data integrity
- Provide migration summary

## Troubleshooting

### Common Issues and Solutions

#### 1. MongoDB Connection Error
**Error**: `Connection failed: [Errno -2] Name or service not known`

**Solution**:
- Verify your connection string in `config.env`
- Check if your IP is whitelisted in MongoDB Atlas
- Ensure username and password are correct

#### 2. dlib Installation Failed
**Error**: `Microsoft Visual C++ 14.0 is required`

**Solution**:
- Install Visual Studio Build Tools
- Or use pre-compiled wheels: `pip install dlib-binary`

#### 3. Camera Not Working
**Error**: `Could not open camera`

**Solution**:
- Check if webcam is connected
- Ensure no other application is using the camera
- Try different camera index: `cv2.VideoCapture(1)`

#### 4. Audio Issues
**Error**: `PortAudio not found`

**Solution**:
- Install portaudio: `brew install portaudio` (macOS)
- Or: `sudo apt-get install portaudio19-dev` (Ubuntu)

#### 5. Model Files Missing
**Error**: `Model file not found`

**Solution**:
- Ensure all model files are in the correct directories
- Check file permissions
- Re-download models if necessary

### Performance Optimization

#### For Better Performance:
1. **GPU Acceleration**: Install CUDA for OpenCV
2. **Reduce Video Resolution**: Modify frame size in code
3. **Optimize Model Loading**: Use smaller models for faster inference
4. **Database Indexing**: Add indexes to MongoDB collections

#### For Production Deployment:
1. **Use HTTPS**: Configure SSL certificates
2. **Add Authentication**: Implement JWT tokens
3. **Rate Limiting**: Add request rate limiting
4. **Monitoring**: Set up application monitoring
5. **Backup**: Configure MongoDB Atlas backups

## Verification Checklist

- [ ] Python 3.8+ installed
- [ ] All dependencies installed successfully
- [ ] MongoDB Atlas cluster created
- [ ] Database user created
- [ ] Network access configured
- [ ] Environment variables set
- [ ] Database initialized with sample data
- [ ] Application starts without errors
- [ ] Login page loads correctly
- [ ] Camera access works
- [ ] AI models load successfully

## Support

If you encounter issues:

1. **Check the logs**: Look for error messages in the console
2. **Verify configuration**: Ensure all environment variables are set
3. **Test connections**: Use the setup script to test database connection
4. **Check dependencies**: Ensure all packages are installed correctly
5. **Create an issue**: Report bugs with detailed error messages

## Next Steps

After successful installation:

1. **Customize the application**: Modify UI, add new features
2. **Configure security**: Implement proper authentication
3. **Set up monitoring**: Add logging and monitoring
4. **Deploy to production**: Use proper hosting services
5. **Add more AI features**: Extend proctoring capabilities 