# 🛠️ Technical Documentation

Comprehensive technical documentation for developers working with or contributing to the Pomodoro Timer. 

## 🏗️ Architecture Overview

The Pomodoro Timer follows a simple **client-server architecture**:

```
┌─────────────────────────────────────────┐
│           Client (Browser)               │
│  ┌─────────────────────────────────┐   │
│  │  HTML Structure (index.html)    │   │
│  │  ├─ CSS Styling (embedded)      │   │
│  │  └─ JavaScript Logic (embedded) │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │ HTTP Request
               │
┌──────────────▼──────────────────────────┐
│         Server (Flask/Python)           │
│  ┌─────────────────────────────────┐   │
│  │      main.py (Flask App)         │   │
│  │  └─ Route:  / → index. html       │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

## 📁 Project Structure

```
pomodoro-timer/
│
├── 📄 main.py                  # Flask backend server
│   └─ Routes & app configuration
│
├── 📂 templates/
│   └── 📄 index.html          # Frontend (HTML + CSS + JS)
│       ├─ HTML structure
│       ├─ Embedded CSS styles
│       └─ Embedded JavaScript logic
│
├── 📂 demonstration/
│   └── 🖼️ pomodoroDemo. png   # App screenshot
│
├── 📄 README.md               # Project documentation
├── 📄 LICENSE                 # MIT License
└── 📄 . gitignore             # (optional) Git ignore rules
```

## 🐍 Backend (Flask)

### main.py

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return render_template('index.html')

if __name__=="__main__":
    app. run(debug=True)
```

**Key Components:**

- **Flask App**: Minimal Flask application
- **Single Route** (`/`): Serves the main page
- **Debug Mode**: Enabled for development (auto-reload on changes)
- **Port**: Default 5000

**Future Backend Considerations:**
- Session storage for timer history
- User authentication (optional)
- API endpoints for saving preferences
- Database integration (SQLite/PostgreSQL)

## 🎨 Frontend Architecture

### HTML Structure

The `index.html` file contains:

1. **Head Section**
   - Title
   - Embedded CSS styles (328 lines)

2. **Body Section**
   - Container with decorative elements
   - Card component
   - Timer display with progress circle
   - Control buttons
   - Message area
   - Embedded JavaScript (90+ lines)

### CSS Architecture

**Design System:**

```css
Color Palette:
├─ Primary: #8a2be2 (Blue Violet)
├─ Secondary: #9370db (Medium Purple)
├─ Accent 1: #ba55d3 (Medium Orchid)
├─ Accent 2: #da70d6 (Orchid)
├─ Background: #0a0a0a → #16213e (Gradient)
└─ Text: #e0e0e0 (Light Gray)

Typography:
├─ Body: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
└─ Timer: 'Courier New', 'JetBrains Mono', monospace

Spacing:
├─ Card padding: 70px 80px (desktop)
├─ Button padding: 16px 32px
└─ Margins:  Varied for visual hierarchy

Border Radius:
├─ Card:  40px
├─ Buttons: 20px
└─ Progress Circle: 50% (perfect circle)
```

**Animations:**

| Animation | Element | Duration | Effect |
|-----------|---------|----------|--------|
| `float` | Background orbs | 6-8s | Vertical movement |
| `bounce` | Decorative elements | 3-3.5s | Bounce effect |
| `slideUp` | Card | 0.7s | Entrance animation |
| `titleGlow` | Title | 2s | Glow pulsing |
| `spin` | Progress circle | 20s | Continuous rotation |
| `timerPulse` | Timer display | 1.5s | Scale & glow |
| `fadeIn` | Messages | 0.6s | Fade in effect |

**Responsive Breakpoint:**

```css
@media (max-width: 600px) {
  /* Mobile optimizations */
}
```

### JavaScript Logic

**Global Variables:**

```javascript
let countdown;      // setInterval reference
let remaining = 0;  // Remaining seconds
let isRunning = false; // Timer state
```

**Functions:**

| Function | Purpose | Parameters |
|----------|---------|------------|
| `startTimer(minutes)` | Start countdown | `minutes`: 25 (work) or 5 (break) |
| `resetTimer()` | Reset to default | None |
| `updateDisplay()` | Update timer display | None |
| `updateMessage(list)` | Show random message | `list`: Array of messages |
| `playNotification()` | Play audio alert | None |

**Message Arrays:**

- `workMessages`: 7 motivational work messages
- `breakMessages`: 7 relaxing break messages

**Timer Flow:**

```javascript
// Simplified timer logic
startTimer(minutes) {
  remaining = minutes * 60;
  countdown = setInterval(() => {
    remaining--;
    if (remaining <= 0) {
      clearInterval(countdown);
      playNotification();
      showCompletionMessage();
    }
    updateDisplay();
  }, 1000);
}
```

**Audio Notification:**

Uses Web Audio API to generate a sine wave beep: 

```javascript
const oscillator = audioContext.createOscillator();
oscillator.frequency.value = 800; // Hz
oscillator.type = 'sine';
// Duration: 0.5 seconds
```

## 🔌 API Reference

Currently, the app has **no backend API endpoints** (static serving only).

### Potential Future API

```
GET  /api/sessions          # Get user's pomodoro history
POST /api/sessions          # Save completed session
GET  /api/settings          # Get user preferences
PUT  /api/settings          # Update preferences
GET  /api/stats             # Get productivity statistics
```

## 📊 Data Flow

### Current Flow (Client-Side Only)

```
User Action
    ↓
JavaScript Event Handler
    ↓
Update State (remaining, isRunning)
    ↓
setInterval Loop (1000ms)
    ↓
Update DOM (timer display)
    ↓
Timer Ends → Notification
```

### Future Flow (With Backend)

```
User Action
    ↓
JavaScript Event Handler
    ↓
API Request to Flask
    ↓
Flask Processes & Stores Data
    ↓
Response to Client
    ↓
Update UI
```

## 🔐 Security Considerations

**Current State:**
- ✅ No user data collected
- ✅ No external requests
- ✅ Client-side only logic

**Future Considerations:**
- 🔒 CSRF protection for forms
- 🔒 Input validation on backend
- 🔒 Secure session management
- 🔒 HTTPS in production
- 🔒 Rate limiting for API endpoints

## 🚀 Performance

**Metrics:**

- **Load Time**: < 1 second (no external dependencies)
- **Bundle Size**: ~15KB (single HTML file)
- **JavaScript**:  Vanilla JS (no frameworks)
- **CSS**: Embedded, no external stylesheets

**Optimizations:**

- No external HTTP requests
- Minimal JavaScript execution
- CSS animations use GPU acceleration
- Single page application (no navigation)

## 🧪 Testing Strategy

**Suggested Tests:**

```
Unit Tests:
├─ Timer countdown logic
├─ Message randomization
├─ Time formatting (MM:SS)
└─ Audio notification generation

Integration Tests:
├─ Button click handlers
├─ Timer start/stop/reset flow
└─ DOM updates

Browser Tests:
├─ Chrome, Firefox, Safari, Edge
├─ Mobile browsers
└─ Different screen sizes

Performance Tests:
└─ Long-running timer sessions
```

## 🔧 Development Tools

**Recommended:**

- **IDE**: VS Code, PyCharm
- **Browser DevTools**: Chrome DevTools
- **Python Linter**: pylint, flake8
- **Code Formatter**: Black (Python), Prettier (HTML/CSS/JS)
- **Version Control**: Git

## 📚 Dependencies

**Runtime:**
- Python 3.7+
- Flask (latest stable)

**Development:**
- Git
- Web browser with DevTools

**No JavaScript dependencies! ** Pure vanilla JS. 

## 🔄 Build & Deploy

**Development:**
```bash
python main.py  # Runs on http://localhost:5000
```

**Production:**

See the deployment guides: 
- [Deploy to Heroku](Deployment#heroku)
- [Deploy to PythonAnywhere](Deployment#pythonanywhere)
- [Deploy with Docker](Deployment#docker)

---

**Questions about the code?** Check out the [FAQ](FAQ) or [Contributing Guide](Contributing)!