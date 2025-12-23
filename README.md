# Tech Scoreboard - FiveM Resource

A modern, visually stunning scoreboard player list for FiveM with real-time player tracking, robbery availability system, and comprehensive filtering options.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Framework](https://img.shields.io/badge/framework-QBCore%20%7C%20Qbox-green)
![License](https://img.shields.io/badge/license-MIT-orange)

---

## ✨ Features

### 🎯 Core Features
- **Multi-Framework Support**: Works with QBCore, qbox, and standalone
- **Real-time Updates**: Live player data with configurable refresh rates
- **Responsive Design**: Modern, mobile-friendly interface
- **Performance Optimized**: Cached data and efficient rendering

### 🚨 Robbery Availability System
- **Dynamic Police Requirements**: Configure minimum police needed for each robbery type
- **Real-time Status**: Shows available/unavailable robberies based on police presence
- **Visual Indicators**: Color-coded availability status
- **Customizable Types**: Add/remove robbery types as needed

### 👥 Player Visibility Controls
- **Hide Players**: Option to hide all players or specific jobs
- **Name Protection**: Hide player names (show as "Player #ID")
- **Offline Filtering**: Hide players with 0 ping
- **Job Filtering**: Show/hide specific jobs

### 🎨 Layout Options
- **Grid Layouts**: 2x2, 3x3, 4x4, or auto-fit
- **Player List Styles**: List, grid, or compact view
- **Size Options**: Small, medium, large, or fullscreen
- **Responsive Design**: Adapts to different screen sizes

---

## 📦 Installation

### Step 1: Download
Download the `tech-scoreboard` folder and place it in your FiveM server's `resources` directory.

### Step 2: Add to server.cfg
Add the following line to your `server.cfg`:
```cfg
ensure tech-scoreboard
```

### Step 3: Configure
Edit `config.lua` to customize settings:
- Framework selection (auto-detect or manual)
- Keybinds and commands
- Robbery requirements
- Job definitions
- Display options

### Step 4: Restart Server
Restart your FiveM server or use:
```
refresh
ensure tech-scoreboard
```

---

## 🎮 Usage

### Opening the Scoreboard

**Default Keybind**: Press `HOME` key

**Command**: Type `/scoreboard` in chat

**Custom Keybind**: Change in `config.lua`:
```lua
Config.OpenKey = 'HOME' -- Change to any key
```

### Controls

- **ESC**: Close the scoreboard
- **Layout Buttons**: Switch between different grid layouts
- **Toggles**: Hide offline players, hide names, hide all players
- **Job Filter**: Filter players by specific jobs

---

## ⚙️ Configuration

### Framework Setup

**Auto-detect** (Recommended):
```lua
Config.Framework = 'auto'
```

**Manual Selection**:
```lua
Config.Framework = 'qbcore' -- Options: 'qbcore', 'qbox', 'standalone'
```

### Robbery Configuration

Add or modify robberies in `config.lua`:
```lua
Config.Robberies = {
    {
        name = 'Bank Heist',
        icon = '🏦',
        minPolice = 4,
        enabled = true
    },
    -- Add more robberies here
}
```

### Job Configuration

Define jobs and their colors:
```lua
Config.Jobs = {
    { name = 'police', label = 'Police', color = '#3b82f6' },
    { name = 'ambulance', label = 'Ambulance', color = '#ef4444' },
    -- Add more jobs here
}
```

### Police Jobs

Define which jobs count as police for robbery availability:
```lua
Config.PoliceJobs = { 'police', 'sheriff', 'state' }
```

---

## 🔧 Advanced Configuration

### Refresh Interval
```lua
Config.RefreshInterval = 3000 -- 3 seconds (in milliseconds)
```

### Default Layout
```lua
Config.DefaultLayout = 'auto-fit' -- Options: 'grid-2x2', 'grid-3x3', 'grid-4x4', 'auto-fit', 'list', 'compact'
```

### Admin Only Mode
```lua
Config.AdminOnly = true -- Only admins can see scoreboard
Config.AdminGroups = { 'admin', 'mod', 'superadmin' }
```

### Debug Mode
```lua
Config.Debug = true -- Enable console debug messages
```

---

## 📁 File Structure

```
tech-scoreboard/
├── fxmanifest.lua          # Resource manifest
├── config.lua              # Configuration file
├── README.md               # This file
├── client/
│   └── client.lua          # Client-side script
├── server/
│   └── server.lua          # Server-side script
└── nui/
    ├── index.html          # NUI HTML
    ├── styles.css          # NUI Styles
    └── app.js              # NUI JavaScript
```

---

## 🎨 Design Features

### Premium Aesthetics
- **Glassmorphism Effects**: Frosted glass panels with backdrop blur
- **Vibrant Gradients**: Purple-to-violet primary gradient
- **Dark Mode**: Modern dark theme with semi-transparent overlays
- **Smooth Animations**: 0.3s transitions on all interactive elements
- **Micro-interactions**: Hover effects, pulsing status indicators

### Typography & Colors
- **Font**: Inter (Google Fonts)
- **Color Palette**: 
  - Primary: Purple/Violet gradient
  - Success: Emerald green
  - Danger: Red
  - Job-specific colors for badges

---

## 🔌 Framework Integration

### QBCore
Automatically detects and integrates with QBCore framework:
- Fetches player job from `Player.PlayerData.job`
- Retrieves playtime from `Player.PlayerData.metadata.playtime`
- Gets character name from `Player.PlayerData.charinfo`

### Qbox
Automatically detects and integrates with Qbox framework:
- Similar integration as QBCore
- Uses `exports.qbx_core:GetPlayer(source)`

### Standalone
Works without any framework:
- Uses FiveM native functions
- Displays basic player information
- Generates mock playtime data

---

## 🐛 Troubleshooting

### Scoreboard doesn't open
1. Check console for errors
2. Verify resource is started: `ensure tech-scoreboard`
3. Check keybind in `config.lua`
4. Try using `/scoreboard` command

### No player data showing
1. Enable debug mode: `Config.Debug = true`
2. Check server console for errors
3. Verify framework is detected correctly
4. Check if AdminOnly mode is enabled

### Robbery system not working
1. Verify `Config.EnableRobberySystem = true`
2. Check police job names in `Config.PoliceJobs`
3. Ensure robberies are enabled in config

---

## 📝 Support

For issues, questions, or feature requests:
1. Check the configuration file
2. Enable debug mode for detailed logs
3. Review the troubleshooting section

---

## 📄 License

MIT License - Feel free to modify and use in your server

---

## 🎯 Credits

- **Developer**: Tech Development
- **Version**: 1.0.0
- **Framework**: FiveM

---

## 🚀 Future Updates

Planned features:
- Player search functionality
- Sort options (by ping, playtime, job)
- Export player list to CSV
- Dark/light theme toggle
- Customizable color schemes
- Player detail modal
- Admin commands for managing players

---

**Enjoy your new scoreboard! 🎉**
