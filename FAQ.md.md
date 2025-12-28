# ❓ Frequently Asked Questions (FAQ)

Common questions and answers about the Pomodoro Timer.

## 📥 Installation & Setup

### Q: What version of Python do I need? 

**A:** Python 3.7 or higher is required. Check your version with:
```bash
python --version
```

### Q: Do I need to install Flask globally?

**A:** No!  It's recommended to use a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install flask
```

### Q: The app won't start. What should I do?

**A:** Try these troubleshooting steps:

1. Verify Flask is installed:  `pip show flask`
2. Check if port 5000 is available
3. Look for error messages in the terminal
4. Make sure you're in the correct directory

### Q: Can I change the port from 5000?

**A:** Yes!  Modify `main.py`:
```python
if __name__=="__main__":
    app.run(debug=True, port=8080)  # Use port 8080
```

## 🎯 Usage Questions

### Q: Can I customize the timer durations?

**A:** Currently, work sessions are 25 minutes and breaks are 5 minutes. To customize:

**Option 1 - Edit HTML:** Change the button onclick values in `templates/index.html`:
```html
<button class="start" onclick="startTimer(30)">💪 Start Work</button>
<button class="break" onclick="startTimer(10)">💅 Start Break</button>
```

**Option 2 - Future Feature:** A settings panel is planned for the roadmap!

### Q: How do I add a long break (15-30 minutes)?

**A:** Add a new button in `templates/index.html`:
```html
<button class="reset" onclick="startTimer(20)">🌴 Long Break</button>
```

### Q: Can I mute the notification sound?

**A:** Currently, no.  Commenting out the `playNotification()` function call will disable it: 

```javascript
if (remaining <= 0) {
    clearInterval(countdown);
    // playNotification();  // Commented out
    // ...  rest of code
}
```

### Q: Does the timer keep running if I close the tab?

**A:** No.  The timer runs in the browser tab. If you close it, the timer stops.  Consider keeping it in a pinned tab! 

### Q: Can I run multiple timers at once?

**A:** Each browser tab runs independently, so you can open multiple tabs if needed.

## 🎨 Customization Questions

### Q: How do I change the color scheme?

**A:** Edit the CSS gradient and color variables in `templates/index.html`. For example: 

```css
/* Change from purple to blue theme */
background:  linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
```

See the [Customization Guide](Customization-Guide) for more details!

### Q: Can I change the motivational messages?

**A:** Yes! Edit the `workMessages` and `breakMessages` arrays in the `<script>` section: 

```javascript
const workMessages = [
    "Your custom message here! ",
    "Another motivational message! ",
    // Add more... 
];
```

### Q: How do I add a dark mode toggle?

**A:** This is a planned feature!  Check the [Roadmap](Roadmap) for updates.

## 🐛 Troubleshooting

### Q: The timer display looks broken on mobile. 

**A:** The app should be responsive. Try:
1. Clearing your browser cache
2. Using a different browser
3. Checking if JavaScript is enabled

### Q:  Animations are laggy on my device.

**A:** Disable some animations by commenting them out in the CSS: 

```css
/* Comment out heavy animations */
/* animation: spin 20s linear infinite; */
```

### Q: I hear no notification sound.

**A:** Check: 
1. Browser sound permissions
2. Device volume settings
3. Browser compatibility (Web Audio API support)

### Q: Error:  "Address already in use"

**A:** Port 5000 is taken. Either:
- Stop the process using port 5000
- Change the port (see setup question above)

On Mac/Linux:
```bash
lsof -ti: 5000 | xargs kill -9
```

## 💻 Development Questions

### Q: What framework is the frontend built with?

**A:** Pure vanilla JavaScript!  No React, Vue, or other frameworks. Just HTML, CSS, and JavaScript. 

### Q: Can I add a database to track sessions?

**A:** Absolutely! You could add SQLite or PostgreSQL.  Example: 

```python
# Add to main.py
from flask_sqlalchemy import SQLAlchemy

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///pomodoro.db'
db = SQLAlchemy(app)

class Session(db.Model):
    id = db.Column(db. Integer, primary_key=True)
    duration = db.Column(db.Integer)
    type = db.Column(db.String(10))
    completed_at = db.Column(db. DateTime)
```

### Q: How do I contribute a feature?

**A:** See the [Contributing Guide](Contributing)!  We welcome pull requests!

### Q: Is there an API I can use?

**A:** Not currently. The app is purely client-side.  API endpoints are planned for future versions.

### Q: Can I use this in a commercial project?

**A:** Yes! The project is MIT licensed.  See the [LICENSE](https://github.com/willow788/pomodoro-timer/blob/main/LICENSE) file.

## 🌐 Deployment Questions

### Q: Can I deploy this to a web server?

**A:** Yes! It's a Flask app, so you can deploy to: 
- Heroku
- PythonAnywhere
- AWS
- Google Cloud
- DigitalOcean
- Your own server

### Q: Is HTTPS required?

**A:** For local development, no. For production, HTTPS is strongly recommended.

### Q: How do I deploy to Heroku?

**A:** Create a `Procfile` and `requirements.txt`:

```
# Procfile
web: python main.py

# requirements.txt
Flask==3.0.0
```

Then:
```bash
heroku create
git push heroku main
```

### Q: Can I make this a Progressive Web App (PWA)?

**A:** Yes! It's on the roadmap. You'll need to add: 
- Service worker
- Web manifest file
- Offline support

## 🎓 Pomodoro Technique Questions

### Q: Why 25 minutes? 

**A:** Francesco Cirillo found 25 minutes to be optimal for focused work without burnout. However, you can adjust based on your needs! 

### Q: What should I do during breaks?

**A:** Best practices:
- ✅ Stand and stretch
- ✅ Drink water
- ✅ Look away from screen (20-20-20 rule)
- ✅ Walk around
- ❌ Don't check social media
- ❌ Don't start another task

### Q: How many pomodoros should I do per day?

**A:** It varies!  Most people do 8-12 per day. Listen to your body and find what works for you.

### Q: Can I pause a pomodoro?

**A:** Traditional technique says no - if interrupted, restart. However, in this app, you can reset and restart. 

## 📱 Browser & Device Questions

### Q: What browsers are supported?

**A:** Modern browsers with JavaScript and Web Audio API support: 
- ✅ Chrome/Edge 14+
- ✅ Firefox 25+
- ✅ Safari 6+
- ✅ Opera 15+

### Q: Does it work on mobile?

**A:** Yes! The app is fully responsive and works on iOS and Android browsers.

### Q: Can I use it offline?

**A:** Currently, no. Once loaded, the page works, but you need an internet connection initially.  PWA support is planned! 

### Q: Does it work on tablets?

**A:** Yes! The responsive design adapts to tablet screens.

## 🤝 Community Questions

### Q:  How can I get help?

**A:** Several options:
1. Check this FAQ
2. Read the [Troubleshooting](Troubleshooting) guide
3. [Open an issue](https://github.com/willow788/pomodoro-timer/issues)
4. Start a [discussion](https://github.com/willow788/pomodoro-timer/discussions)

### Q: Can I request a feature?

**A:** Absolutely! [Open a feature request](https://github.com/willow788/pomodoro-timer/issues/new) on GitHub.

### Q: How do I report a bug?

**A:** [Create an issue](https://github.com/willow788/pomodoro-timer/issues/new) with: 
- Description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Screenshots (if applicable)
- Browser/OS information

---

## 💡 Still have questions?

- 📧 [Open an issue](https://github.com/willow788/pomodoro-timer/issues/new)
- 💬 [Start a discussion](https://github.com/willow788/pomodoro-timer/discussions)
- ⭐ [Star the repo](https://github.com/willow788/pomodoro-timer) if this helped!

---

**Can't find your question? ** Feel free to add it by contributing to this wiki! 