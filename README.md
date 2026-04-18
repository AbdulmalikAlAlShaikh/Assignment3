# Personal Portfolio Website – Assignment 3

A modern, responsive personal portfolio website with advanced features including API integrations, complex logic, state management, and performance optimization. Built with HTML, CSS, and JavaScript, expanding on Assignments 1 and 2.

![Portfolio Preview](assets/images/profile.png)

## 🌟 Features

### Core Features (Assignments 1 & 2)

- **Responsive Design**: Fully responsive across desktop, tablet, and mobile devices
- **Dark/Light Theme**: Toggle between themes with localStorage persistence
- **Form Validation**: Real-time contact form validation with error messages
- **Smooth Scrolling**: Navigation links smoothly scroll to sections
- **Mobile Menu**: Responsive hamburger navigation
- **Daily Inspiration Quotes**: Random quotes from a public API
- **Typing Animation**: Hero subtitle types out with a blinking cursor effect
- **Toast Notifications**: Animated slide-in notifications for important events

### New Advanced Features (Assignment 3)

#### 🔗 API Integration

- **GitHub Repositories**: Fetches and displays your latest public GitHub repos with language, stars, forks, and links — all live from the GitHub API
- **Quote API**: Random inspirational quotes with loading and error states

#### 🧠 Complex Logic

- **Project Filter + Sort Combo**: Filter by category (All, Design, Dev, UI/UX), sort by date or name (Newest, Oldest, A–Z, Z–A), and search by keyword — all combined together
- **Experience Level Selector**: Show Beginner, Intermediate, or Advanced projects based on user selection
- **Multi-Step Form Validation**: Name (letters-only + min length), email (regex pattern), and message (min length) — all checked before submission
- **Visit Timer**: Real-time counter in the footer showing how long the visitor has been on the site

#### 💾 State Management

- **Visitor Name Persistence**: Welcome modal on first visit stores the visitor's name in `localStorage` and personalizes the greeting
- **Login/Logout Simulation**: Toggle login state (stored in `sessionStorage`), which reveals member-only content
- **Collapsible Sections**: About and Contact sections can be collapsed/expanded with toggle buttons
- **Theme Persistence**: Dark/light mode saved in `localStorage` and restored on page load

#### ⚡ Performance

- **Lazy Loading**: All images use `loading="lazy"` for deferred loading
- **Debounced Search**: Search input uses a debounce function to prevent excessive re-filtering
- **Efficient Timer**: Visit timer uses `requestAnimationFrame` instead of `setInterval`
- **Preconnect Hints**: `<link rel="preconnect">` for Google Fonts, GitHub API, and quote API
- **Font Display Swap**: Prevents invisible text during font loading

## 🚀 Quick Start

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required!

### Running Locally

1. **Clone this repository**

   ```bash
   git clone https://github.com/yourusername/id-name-assignment3.git
   cd id-name-assignment3
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local development server:

     ```bash
     # Using Python 3
     python3 -m http.server 8000

     # Using Node.js
     npx http-server
     ```

   - Then navigate to `http://localhost:8000`

3. **Explore the features**
   - Try the **theme toggle** in the navigation bar (persists across visits)
   - Watch the **typing animation** in the hero section
   - First-time visitors see a **welcome modal** to enter their name
   - Click **Log In** to simulate login and reveal member-only content
   - Scroll to **Daily Inspiration** for random quotes from the API
   - Check the **GitHub Repositories** section for live data from GitHub
   - Use **filter buttons**, **experience level selector**, **sort dropdown**, and **search bar** to explore projects
   - **Collapse/expand** the About and Contact sections with the toggle buttons
   - Check the **visit timer** in the footer
   - Test **form validation** by submitting the contact form with various inputs

## 📁 Project Structure

```
assignment-3/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styles, themes, and animations
├── js/
│   └── script.js          # Interactive functionality & API calls
├── assets/
│   └── images/            # Profile and project images
├── docs/
│   ├── ai-usage-report.md         # AI tools documentation
│   └── technical-documentation.md # Technical details
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## 🎨 Technologies Used

- **HTML5**: Semantic markup and accessibility
- **CSS3**: Custom properties, Grid, Flexbox, animations, glassmorphism
- **JavaScript (ES6+)**: Async/await, Fetch API, DOM manipulation, localStorage, sessionStorage
- **Google Fonts**: Inter font family
- **GitHub REST API**: Live repository data
- **DummyJSON API**: Random inspirational quotes

## ✨ Feature Details

### 1. GitHub API Integration

Fetches your 6 most recently updated public repos from `api.github.com`. Displays repo name, description, language (with color dot), stars, forks, and a link. Includes loading spinner, error state with retry button, and refresh functionality.

### 2. Project Filter + Sort + Search (Complex Logic)

Three-way combined filtering:

- **Category Filter**: All, Design, Development, UI/UX
- **Experience Level**: All, Beginner, Intermediate, Advanced
- **Search**: Keyword search across titles, descriptions, and tags
- **Sort**: Newest First, Oldest First, A–Z, Z–A

All four work together — filtering by tag AND level AND search, then sorting the results.

### 3. Visit Timer

A live counter in the footer that shows elapsed time since page load. Uses `requestAnimationFrame` for efficient, smooth updates.

### 4. Visitor Name (State Management)

First-time visitors see a welcome modal. Their name is stored in `localStorage` and used to personalize the greeting (e.g., "Good morning, Ahmed! ☀️").

### 5. Login Simulation (State Management)

A login/logout toggle in the navigation bar. State is stored in `sessionStorage` (clears on tab close). When logged in, a member-only badge appears in the projects section.

### 6. Collapsible Sections

About and Contact sections have toggle buttons for expand/collapse with smooth CSS transitions.

### 7. Form Validation (Complex Logic)

Multi-step validation:

1. Check if fields are empty
2. Check minimum length (name ≥ 2, message ≥ 10)
3. Check format (name: letters only, email: regex pattern)
4. Only then allow submission
5. Real-time validation on field blur

## 🤖 AI Integration

This project was developed with assistance from AI tools. Key uses included:

- **Code Generation**: Gemini/Antigravity for advanced feature implementation
- **Architecture Design**: AI-assisted planning of complex logic and state management
- **Debugging**: AI helped identify and fix integration issues
- **Documentation**: AI assistance for comprehensive documentation

For detailed information, see [docs/ai-usage-report.md](docs/ai-usage-report.md).

## 🔧 Browser Compatibility

Tested and working on:

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📱 Responsive Breakpoints

| Breakpoint    | Target         |
| ------------- | -------------- |
| < 480px       | Mobile phones  |
| 481px – 768px | Tablets        |
| 769px – 968px | Small desktops |
| > 968px       | Large desktops |

## 📚 Documentation

- **[AI Usage Report](docs/ai-usage-report.md)**: Detailed documentation of AI tool usage
- **[Technical Documentation](docs/technical-documentation.md)**: Architecture and implementation details

## 🎯 Assignment 3 Requirements Checklist

- ✅ **API Integration**: GitHub repos API + Quote API with error handling
- ✅ **Complex Logic**: Filter + sort + search combo, experience level selector, visit timer, multi-step form validation
- ✅ **State Management**: Visitor name (localStorage), login simulation (sessionStorage), collapsible sections, theme persistence
- ✅ **Performance**: Lazy loading, debounced search, requestAnimationFrame timer, preconnect hints
- ✅ **AI Enhancement**: Documented in ai-usage-report.md
- ✅ **Code Quality**: Clean, commented, organized code
- ✅ **Documentation**: README, technical docs, AI report

## 👨‍💻 Author

**Abdulmalik Al AlShaikh**  
Software Engineering Student

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This is an educational project created for SWE363 – Web Engineering, demonstrating advanced web development with JavaScript.
