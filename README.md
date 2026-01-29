# 🚀 CircuitForge - AI Circuit Design Studio

A professional, AI-powered circuit design application with natural language processing, real-time simulation, and beautiful visualizations.

## ⚡ Quick Start

### Method 1: Instant Run (No Setup)
1. Download `circuit-designer-app.html`
2. Double-click to open in browser
3. Start designing circuits!

### Method 2: VS Code + Live Server
```bash
# 1. Install VS Code from https://code.visualstudio.com/

# 2. Install Live Server extension:
#    - Open VS Code
#    - Press Ctrl+Shift+X
#    - Search "Live Server"
#    - Click Install

# 3. Open the HTML file
#    - Right-click circuit-designer-app.html
#    - Select "Open with Live Server"

# Done! App opens at http://localhost:5500
```

### Method 3: React Development Setup
```bash
# Clone or create project folder
mkdir circuit-forge
cd circuit-forge

# Copy all files from circuit-forge-react folder

# Install dependencies
npm install

# Start development server
npm start

# App opens at http://localhost:3000
```

## 📁 Project Files

```
Your Download/
├── circuit-designer-app.html     ← All-in-one file (easiest!)
├── SETUP-GUIDE.md                ← This file
└── circuit-forge-react/          ← React version (for development)
    ├── package.json
    ├── public/
    │   └── index.html
    └── src/
        ├── App.js
        ├── App.css
        └── components/
```

## 🎯 Which Setup Should You Use?

### Use **Single HTML File** if:
- ✅ You want to test it immediately
- ✅ You're just exploring the app
- ✅ You don't need to modify the code much
- ✅ You want the simplest setup

### Use **VS Code + Live Server** if:
- ✅ You want to edit and see changes instantly
- ✅ You're comfortable with basic code editing
- ✅ You want a good balance of simplicity and power

### Use **React Setup** if:
- ✅ You're building a production application
- ✅ You want to add advanced features
- ✅ You need component reusability
- ✅ You want to deploy to the web

## 🔧 VS Code Setup (Detailed Steps)

### Step 1: Install VS Code
1. Go to https://code.visualstudio.com/
2. Download for your OS (Windows/Mac/Linux)
3. Install and open it

### Step 2: Install Live Server
1. Click the Extensions icon (or press `Ctrl+Shift+X`)
2. Type "Live Server" in search
3. Find "Live Server" by Ritwick Dey
4. Click "Install"

### Step 3: Open Your File
1. File → Open File
2. Select `circuit-designer-app.html`
3. Right-click anywhere in the code
4. Select "Open with Live Server"

### Step 4: Start Designing!
Your browser opens automatically at `http://localhost:5500`

## 💻 React Setup (Detailed Steps)

### Prerequisites
Install Node.js from https://nodejs.org/ (LTS version recommended)

### Setup Steps
```bash
# 1. Create project folder
mkdir circuit-forge
cd circuit-forge

# 2. Initialize React app
npx create-react-app .

# 3. Copy the source files
# (Copy files from circuit-forge-react/src to your src folder)

# 4. Install and run
npm install
npm start
```

The app will open at `http://localhost:3000`

## 🎨 Features

### Core Functionality
- ✨ AI-powered circuit generation from natural language
- 🎨 Professional circuit diagram rendering
- ⚡ Real-time simulation (power on/off, switches)
- 📊 Live circuit statistics (voltage, current, power)
- 💾 Export circuits as PNG images
- 🔧 Interactive component manipulation

### Components Supported
- 🔋 Battery (various voltages)
- ⚡ Resistor (ohms, kilo-ohms)
- 💡 LED (with illumination effects)
- 🔌 Switch (open/closed states)
- 📊 Capacitor (microfarads)
- ⏚ Ground

### Educational Features
- 📚 Detailed component explanations
- 🧮 Ohm's Law calculations
- 🔬 Circuit type identification
- 📖 Step-by-step analysis

## 🎓 How to Use

### 1. Describe Your Circuit
Type in natural language:
```
"Create a simple LED circuit with a 9V battery, 220Ω resistor, and switch in series"
```

### 2. Generate
Click "Generate Circuit" button

### 3. Interact
- Toggle power on/off
- Open/close switches
- View live statistics
- Read component explanations

### 4. Export
Download your circuit as a PNG image

## 🛠️ Customization

### Change Colors
Edit the CSS variables:
```css
:root {
    --primary: #00ff88;      /* Main accent color */
    --secondary: #ff0080;    /* Secondary accent */
    --bg-dark: #0a0e27;      /* Background */
}
```

### Add Components
Extend the ComponentLibrary:
```javascript
ComponentLibrary.myComponent = (ctx, x, y, value) => {
    // Your drawing code here
};
```

### Modify Layout
Adjust grid columns in CSS:
```css
.main-layout {
    grid-template-columns: 350px 1fr 300px;
}
```

## 🚀 Deployment

### Option 1: GitHub Pages (Free)
```bash
npm run build
npx gh-pages -d build
```

### Option 2: Vercel (Free, Instant)
```bash
npm i -g vercel
vercel
```

### Option 3: Netlify (Free, Drag & Drop)
1. Go to netlify.com
2. Drag your HTML file
3. Done!

### Option 4: Your Server
Upload the HTML file to your hosting provider

## 📚 Example Circuits to Try

1. **Simple LED**: "9V battery, 220Ω resistor, LED, switch in series"
2. **Parallel LEDs**: "12V battery with two parallel branches, each with LED and 470Ω resistor"
3. **Capacitor Circuit**: "5V battery, 100Ω resistor, 10µF capacitor, LED in series"
4. **Flashlight**: "3V battery, switch, LED with 150Ω current-limiting resistor"

## 🐛 Troubleshooting

### Circuit Not Generating
- Check browser console (F12) for errors
- Verify internet connection (for AI features)
- Try the example circuits first

### Styles Look Wrong
- Ensure Google Fonts CDN is accessible
- Clear browser cache (Ctrl+Shift+Delete)
- Try a different browser

### Live Server Not Working
- Restart VS Code
- Reinstall Live Server extension
- Check if port 5500 is available

### React App Won't Start
- Delete `node_modules` folder
- Run `npm install` again
- Check Node.js version (need 14+)

## 🔐 API Notes

The Claude API integration works directly in the browser without requiring an API key for this demo. For production use, you'll want to implement proper API key management.

## 📖 Learning Resources

- **Circuit Theory**: https://www.allaboutcircuits.com
- **React Docs**: https://react.dev
- **Canvas API**: https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
- **Claude API**: https://docs.anthropic.com

## 🤝 Contributing

Feel free to extend this project:
- Add more components (transistors, diodes, inductors)
- Implement drag-and-drop component placement
- Add advanced simulation features
- Create circuit templates library
- Implement save/load functionality

## 📝 License

Free to use and modify for personal and educational purposes.

## 🙋 Need Help?

1. Check this README
2. Look at the code comments
3. Try the example circuits
4. Check browser console for errors

---

**Happy Circuit Designing! ⚡🎨**

Built with ❤️ using React, Canvas API, and Claude AI
