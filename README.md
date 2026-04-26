<div align="center">
  <img src="animated-croc.svg" alt="Animated Crocodile Logo" width="150" />
  <h1>Crocodile Facts</h1>
  <p><strong>Live Demo: <a href="https://crocfact.vercel.app/">https://crocfact.vercel.app/</a></strong></p>
  
  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  </p>
</div>

## Overview
Crocodile Facts is an interactive, single-page web application designed to present randomized, educational facts about crocodiles. The application features a modern, premium user interface utilizing a glassmorphism design language, dynamic CSS gradients, and a responsive layout.

![Preview](preview.png)

## ⚡ Core Features
- **Asynchronous Content Delivery**: Dynamically cycles through a dataset of facts, utilizing vanilla JavaScript to ensure varied content delivery per user interaction without page reloads.
- **Glassmorphism Architectural Style**: Implements a translucent, frosted-glass UI layered over an animated, CSS-driven emerald background gradient for a premium aesthetic.
- **Micro-interactions & State Management**: Integrates CSS transition and keyframe animations synchronized with Document Object Model (DOM) state changes for polished component states and view transitions.
- **Web Share API Integration**: Utilizes native device sharing capabilities (`navigator.share`), enabling users to export content directly to social platforms, while implementing the Clipboard API (`navigator.clipboard`) as a robust fallback mechanism.
- **Zero-Dependency Architecture**: Built entirely with vanilla web technologies, requiring no build steps, external state management libraries, or package managers.

## 🛠️ Technical Stack
- **HTML5**: Semantic markup structuring and comprehensive Open Graph (`og:`) meta tags for optimized link previews and SEO.
- **CSS3**: Advanced styling including CSS Custom Properties (Variables), Grid/Flexbox layouts, backdrop filters, and hardware-accelerated animations.
- **JavaScript (ES6+)**: Vanilla Document Object Model (DOM) manipulation, asynchronous event handling, and conditional integration with the modern Web Share API.
- **Typography**: Integrates the [Outfit](https://fonts.google.com/specimen/Outfit) font family via Google Fonts for optimal readability and a modern aesthetic.

## 🚀 Local Installation

To run this project locally in a development environment:

1. Clone this repository:
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd crocfact
   ```
3. Open `index.html` in your preferred modern web browser. The application initializes immediately within the browser, with no local server environment or package installation required.

## 📄 License
This project is licensed under the [MIT License](LICENSE).