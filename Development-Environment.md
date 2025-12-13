# 🖥️ Development Environment Setup

## 💻 Hardware Setup

### Primary Machine
- **Computer**: MacBook (Darwin 24.6.0)
- **Platform**: macOS
- **Processor**: Apple Silicon / Intel
- **Development Location**: `/Users/footlover/Documents/Github`

### Workspace Organization
```
~/Documents/Github/
├── joevisualstoryteller/        # Main portfolio project
├── joevisualstoryteller_wiki/   # GitHub Wiki documentation
└── CS50AI/                  # Learning projects
```

---

## 🛠️ Software Stack

### Operating System
- **Primary OS**: macOS (Darwin 24.6.0)
- **Shell**: Terminal with Bash/Zsh
- **Package Manager**: npm (Node Package Manager)

### Code Editor & IDE
- **Primary Editor**: Visual Studio Code
  - TypeScript language support
  - ESLint extension for code quality
  - Prettier for code formatting
  - GitLens for Git integration
  - Tailwind CSS IntelliSense
  - Auto Import for module management

### Development Tools

#### Version Control
- **Git**: Version control system
- **GitHub**: Remote repository hosting
- **GitHub Pages**: Static site deployment
- **Configuration Best Practices**:
  ```gitconfig
  [user]
    name = Joe Dunn
    email = your-email@example.com
  [core]
    editor = code --wait
  [alias]
    co = checkout
    ci = commit
    st = status
    br = branch
    lg = log --graph --oneline --decorate
  ```

#### Package Management
- **npm**: Primary package manager
- **package.json**: Dependency management
- **package-lock.json**: Dependency lock file for consistency

---

## 📦 Project Dependencies

### Core Framework & Build
```json
"dependencies": {
  "react": "^19.2.0",
  "react-dom": "^19.2.0",
  "react-router": "^7.1.3",
  "typescript": "~5.9.3"
}

"devDependencies": {
  "vite": "^6.0.12",
  "tailwindcss": "^3.4.17",
  "eslint": "^9.36.0"
}
```

### Specialized Libraries
- **PDF Generation**: jsPDF, html2canvas, react-pdf/renderer
- **Icons**: react-icons
- **Styling**: Tailwind CSS, PostCSS, Autoprefixer
- **Deployment**: gh-pages

---

## 🚀 Project Setup Instructions

### Prerequisites
1. **Node.js** - JavaScript runtime (LTS version recommended)
2. **npm** - Comes with Node.js
3. **Git** - Version control
4. **Code Editor** - VS Code recommended

### Initial Setup

#### 1. Clone Repository
```bash
cd ~/Documents/Github
git clone https://github.com/joevisualstoryteller/joevisualstoryteller.git
cd joevisualstoryteller
```

#### 2. Install Dependencies
```bash
npm install
```

This installs all packages listed in `package.json`:
- React and React DOM
- TypeScript compiler
- Vite build tool
- Tailwind CSS
- All development dependencies

#### 3. Start Development Server
```bash
npm run dev
```

Expected output:
```
VITE v6.0.12  ready in XXX ms

➜  Local:   http://localhost:5173/joevisualstoryteller/
➜  Network: use --host to expose
```

#### 4. Verify Setup
Open browser to `http://localhost:5173/joevisualstoryteller/`
- Home page should load
- Navigation should work
- No console errors

---

## 🔧 Development Commands

### Essential Commands
```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Run ESLint checks
npm run lint

# Deploy to GitHub Pages
npm run deploy
```

### File Structure Navigation
```bash
# View project structure
ls -la

# Navigate to source code
cd src

# Navigate to components
cd src/components

# Return to project root
cd ~/Documents/Github/joevisualstoryteller
```

---

## ⚙️ Configuration Files

### Key Configuration Files

#### `vite.config.ts`
- Build tool configuration
- Base path for GitHub Pages
- Plugin settings

#### `tsconfig.json`
- TypeScript compiler options
- Module resolution
- Strict type checking

#### `tailwind.config.js`
- Tailwind CSS customization
- Theme colors and spacing
- Content paths for purging

#### `eslint.config.js`
- Linting rules
- TypeScript integration
- Code quality standards

#### `package.json`
- Project metadata
- Dependencies list
- Scripts for build/dev/deploy

---

## 🌐 Browser Setup

### Development Browsers
- **Chrome/Edge** - Primary testing browser
  - React DevTools extension
  - Redux DevTools (if using Redux)
- **Firefox** - Secondary testing
- **Safari** - macOS native testing

### Browser Extensions for Development
- React Developer Tools
- JSON Viewer
- Lighthouse for performance auditing
- Web Developer toolbar

---

## 📝 Environment Variables

### GitHub Pages Configuration
- **Base URL**: `/joevisualstoryteller/`
- **Repository**: `https://github.com/joevisualstoryteller/joevisualstoryteller`
- **Live Site**: `https://joevisualstoryteller.github.io/joevisualstoryteller/`

### Local Development
- Development server runs on `http://localhost:5173`
- Hot Module Replacement (HMR) enabled
- Source maps for debugging

---

## 🐛 Troubleshooting

### Common Issues & Solutions

#### `npm install` fails
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### Port 5173 already in use
```bash
# Kill process on port 5173
lsof -ti:5173 | xargs kill -9

# Or change port in vite.config.ts
```

#### TypeScript errors
```bash
# Rebuild TypeScript declarations
npm run build

# Check tsconfig.json for correct paths
```

#### Build fails
```bash
# Check for ESLint errors
npm run lint

# Ensure all imports are correct
# Verify all dependencies are installed
```

---

## 📚 Additional Resources

### Documentation Links
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vite.dev/guide/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [React Router Docs](https://reactrouter.com)

### Useful Commands Reference
```bash
# Check Node version
node --version

# Check npm version
npm --version

# Check Git version
git --version

# Update npm globally
npm install -g npm@latest

# List installed packages
npm list --depth=0
```

---

[[Home]] | [[Development-Workflow]] | [[Productivity-Tips]]