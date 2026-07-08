<p align="center">
  <img src="public/pwa-icon-512.png" alt="ArenaIQ Logo" width="120" />
</p>

<h1 align="center">⚽ WorldCup ArenaIQ — Mobile PWA</h1>

<p align="center">
  <strong>AI-Powered Stadium Operations & Fan Experience Dashboard</strong><br/>
  A Progressive Web App built for the FIFA World Cup 2026 at MetLife Stadium
</p>

<p align="center">
  <a href="https://utkarshpatil3657-cyber.github.io/worldcup-arena-iq-mobile/">
    <img src="https://img.shields.io/badge/🚀_Live_App-GitHub_Pages-0d9488?style=for-the-badge" alt="Live App"/>
  </a>
  <img src="https://img.shields.io/badge/React-18-61dafb?style=for-the-badge&logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-8-646cff?style=for-the-badge&logo=vite" alt="Vite"/>
  <img src="https://img.shields.io/badge/PWA-Installable-f59e0b?style=for-the-badge&logo=pwa" alt="PWA"/>
  <img src="https://img.shields.io/badge/Gemini_AI-Integrated-4285f4?style=for-the-badge&logo=google" alt="Gemini AI"/>
</p>

---

## 📲 Install on Your Phone

> Open the live link below on your mobile browser and install it as a native app!

### 🔗 Live Application: [https://utkarshpatil3657-cyber.github.io/worldcup-arena-iq-mobile/](https://utkarshpatil3657-cyber.github.io/worldcup-arena-iq-mobile/)

| Platform | How to Install |
|----------|---------------|
| **Android** | Open in Chrome → Tap ⋮ menu → **"Install app"** or **"Add to Home Screen"** |
| **iOS** | Open in Safari → Tap Share ↗ → **"Add to Home Screen"** |
| **Desktop** | Open in Chrome → Click the install icon in the address bar |

Once installed, the app runs **fullscreen like a native app** — no browser chrome!

---

## 🌟 Key Features

### 🏟️ Stadium Operations Command Center
- **Real-time Crowd Heatmap** — Interactive SVG stadium map showing live sector density
- **Incident Dispatcher** — Log, assign, and track stadium incidents with severity levels
- **Sector Drawer** — Click any sector for detailed crowd stats and quick-action deployment (Bypass Gates, Reroute Traffic, Increase Patrol)

### 🤖 AI-Powered Chatbot (Google Gemini)
- Integrated **Google Gemini 2.5 Flash** chatbot with contextual stadium queries
- **Agentic Command Parsing** — AI can execute real-time operations:
  - `[COMMAND: CLEAR_BIN b3]` — Empty a waste bin
  - `[COMMAND: SET_THEME classic]` — Switch dashboard theme
  - `[COMMAND: SET_SIMULATION rush]` — Trigger crowd simulation
  - `[COMMAND: REPORT_INCIDENT ...]` — Dispatch a new incident
- Floating chatbot widget accessible from any tab

### 🌍 Multilingual & RTL Support
- **5 Languages**: English, Spanish, French, German, Arabic
- **Full RTL layout mirroring** for Arabic — sidebar, drawers, chat bubbles, and toasts all flip automatically

### 🎨 Dynamic Theming
- **Modern Theme** — Deep teal & pitch green gradients
- **Classic Theme** — Royal blue & athletic gold
- Smooth CSS transitions between themes

### ♻️ Sustainability Analytics
- Waste bin monitoring grid with fill-level indicators
- Energy consumption and water usage dashboards
- Carbon footprint tracking with eco-score metrics

### 📱 Mobile-First Design
- **Bottom navigation bar** on mobile devices
- **Responsive grids** that collapse cleanly on small screens
- **Full-width sector drawers** on mobile
- **Touch-friendly** chatbot interface
- **PWA with offline support** via service worker caching

---

## 📊 System Architecture

```mermaid
graph TD
  User((Venue Operator / Fan)) -->|Configures settings| Sidebar[Sidebar Settings]
  User -->|Clicks sectors| StadiumSVG[Stadium crowd SVG Map]
  User -->|Chats| Chatbot[Floating Chatbot / AI Concierge]

  Sidebar -->|Toggle Theme| ThemeState[Theme State: Modern/Classic]
  Sidebar -->|Toggle Language| LangState[Language State: EN/ES/FR/DE/AR]
  Sidebar -->|Provide Key| APIKeyState[Gemini API Key: localStorage]

  ThemeState -->|DOM data-theme| CSS[CSS Styling Variables]
  LangState -->|DOM dir RTL| RTLMirror[Arabic Layout Mirroring]
  LangState -->|Translate UI| TransUtils[translations.js Module]

  StadiumSVG -->|Triggers Click| SectorDrawer[Sector details drawer]
  SectorDrawer -->|Deploy actions| StateUpdate[Update Crowd density & active incidents]

  Chatbot -->|Query text| APIKeyCheck{API Key set?}
  APIKeyCheck -->|Yes| GeminiAPI[Google Gemini API v1beta]
  APIKeyCheck -->|No| SimulatedAnswers[Local mock answers]

  GeminiAPI -->|Response text + Commands| CommandParser[Central Command Parser in App.jsx]
  SimulatedAnswers -->|Response text| CommandParser

  CommandParser -->|Parse & execute commands| ActionExecutor[State changes: Clear Bins / Reports / Theme]
  CommandParser -->|Clean response text| ChatUI[Display chat speech bubble]
```

---

## 🗂️ Project Structure

```
worldcup-arena-iq-mobile/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI: lint + build on push/PR
│       └── deploy.yml          # Auto-deploy to GitHub Pages
├── public/
│   ├── favicon.svg             # Browser tab icon
│   └── pwa-icon-512.png        # PWA app icon (512x512)
├── src/
│   ├── components/
│   │   ├── AIAssistant.jsx     # Full-page AI Concierge chat tab
│   │   ├── AnalyticsSustainability.jsx  # Eco & sustainability dashboard
│   │   ├── FloatingChatbot.jsx # Floating chatbot widget
│   │   ├── IncidentDispatcher.jsx       # Incident management panel
│   │   ├── OpsDashboard.jsx    # Main operations dashboard
│   │   └── Sidebar.jsx         # Settings sidebar (language, theme)
│   ├── utils/
│   │   └── translations.js     # i18n translation strings
│   ├── App.jsx                 # Root component + command parser
│   ├── App.css                 # App-level styles
│   ├── index.css               # Global design system + responsive styles
│   └── main.jsx                # React entry point
├── capacitor.config.json       # Capacitor native config
├── vite.config.js              # Vite + PWA plugin config
├── index.html                  # HTML entry with PWA meta tags
├── package.json                # Dependencies & scripts
└── README.md                   # This file
```

---

## 🛠️ Local Development

### Prerequisites
- **Node.js** v18 or later
- **npm** v9 or later

### Quick Start

```bash
# Clone the repository
git clone https://github.com/utkarshpatil3657-cyber/worldcup-arena-iq-mobile.git
cd worldcup-arena-iq-mobile

# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/) in your browser.

### Build for Production

```bash
npm run build    # Outputs to ./dist with PWA service worker
npm run preview  # Preview the production build locally
```

---

## 🔑 AI Chatbot Setup (Google Gemini)

To activate real AI responses:

1. Get an API Key from [Google AI Studio](https://aistudio.google.com/)
2. In the app, open the **AI Concierge** tab or **Floating Chatbot**
3. Paste your key in the API Key field in the header
4. Start chatting — the AI can answer questions AND execute stadium operations!

> **Note:** The chatbot works in simulation mode without an API key, providing pre-configured responses.

---

## 🚀 CI/CD & Deployment

### Continuous Integration (`.github/workflows/ci.yml`)
On every push and pull request to `main`:
- ✅ Installs dependencies via `npm ci`
- ✅ Runs **Oxlint** static code analysis
- ✅ Compiles production build

### Auto-Deployment (`.github/workflows/deploy.yml`)
On every push to `main`:
- ✅ Builds the PWA production bundle
- ✅ Deploys to **GitHub Pages** automatically
- ✅ Live at: [https://utkarshpatil3657-cyber.github.io/worldcup-arena-iq-mobile/](https://utkarshpatil3657-cyber.github.io/worldcup-arena-iq-mobile/)

---

## 🧰 Tech Stack

| Technology | Purpose |
|-----------|---------|
| **React 18** | Component-based UI framework |
| **Vite 8** | Lightning-fast build tool & dev server |
| **Vanilla CSS** | Custom design system with CSS variables |
| **Vite PWA Plugin** | Service worker & manifest generation |
| **Capacitor** | Native mobile app wrapper (Android) |
| **Google Gemini API** | AI chatbot intelligence |
| **GitHub Actions** | CI/CD pipeline |
| **GitHub Pages** | Static hosting |

---

## 📜 License

This project is open source and available for educational and demonstration purposes.

---

<p align="center">
  Built with ❤️ for the FIFA World Cup 2026<br/>
  <strong>WorldCup ArenaIQ</strong> — Making stadiums smarter, safer, and greener.
</p>
