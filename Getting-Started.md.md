# 🚀 Getting Started

This guide will help you get the Pomodoro Timer up and running on your local machine.

## 📋 Prerequisites

Before you begin, make sure you have the following installed:

### Required
- **Python 3.7 or higher** ([Download Python](https://www.python.org/downloads/))
- **pip** (Python package installer - comes with Python)
- **A modern web browser** (Chrome, Firefox, Safari, Edge)

### Optional
- **Git** - For cloning the repository ([Download Git](https://git-scm.com/downloads))
- **Virtual environment** - Recommended for isolated Python environments

## 📥 Installation

### Method 1: Clone with Git (Recommended)

```bash
# 1️⃣ Clone the repository
git clone https://github.com/willow788/pomodoro-timer.git

# 2️⃣ Navigate to the project directory
cd pomodoro-timer

# 3️⃣ (Optional) Create a virtual environment
python -m venv venv

# Activate virtual environment: 
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 4️⃣ Install Flask
pip install flask

# 5️⃣ Run the application
python main.py
```

### Method 2: Download ZIP

1. Go to https://github.com/willow788/pomodoro-timer
2. Click the green **Code** button
3. Select **Download ZIP**
4. Extract the ZIP file to your desired location
5. Follow steps 2-5 from Method 1

## ▶️ Running the Application

Once installed, start the server:

```bash
python main.py
```

You should see output similar to: 

```
 * Serving Flask app 'main'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
```

## 🌐 Accessing the App

Open your web browser and navigate to:

```
http://localhost:5000
```

or

```
http://127.0.0.1:5000
```

You should see the Pomodoro Timer interface!  🎉

## ✅ Verification

To verify everything is working: 

1. ✨ The timer should display **25:00**
2. 🎨 You should see a purple/pink gradient design
3. 🔘 Three buttons should be visible: "Start Work", "Start Break", and "Reset"
4. 💬 A motivational message should appear at the bottom

## 🛑 Stopping the Server

To stop the Flask development server:

- Press `CTRL+C` in the terminal where the server is running

## 🔧 Troubleshooting

If you encounter issues, see the [Troubleshooting](Troubleshooting) page or check: 

- ✅ Python version:  `python --version`
- ✅ Flask installation: `pip show flask`
- ✅ Port 5000 is not in use by another application

## ⏭️ Next Steps

- Read the [User Guide](User-Guide) to learn how to use the timer
- Check out the [Customization Guide](Customization-Guide) to personalize your timer
- Explore the [Technical Documentation](Technical-Documentation) to understand the code

---

**Need help? ** [Open an issue](https://github.com/willow788/pomodoro-timer/issues) on GitHub! 