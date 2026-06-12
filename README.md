# DeepChat – Modern AI Chatbot with React

## Overview

DeepChat is a fully responsive chatbot application built with React and TypeScript. It features a clean, minimal design and supports real‑time streaming responses, dark/light mode, multiple conversations, message copying, Markdown rendering, and persistent chat history. It works offline (mock mode) and also connects to real AI APIs.

## Features

- Streaming AI responses (typewriter effect)
- Dark / Light mode (saved in browser)
- Fully responsive (mobile, tablet, desktop)
- Multiple conversations (create, delete, switch)
- One‑click copy message
- Full Markdown support (tables, lists, code)
- Chat history saved in localStorage
- Welcome screen for new chats
- Mock mode (no API key required)
- Real API support: **OpenAI** and **Metis**

## Getting Started

### Prerequisites
- Node.js 18 or higher
- npm (comes with Node.js)

### Installation

1. **Clone or download** the project  
   `git clone https://github.com/AminTheCodeReaper/DeepChat-Ai.git`  
   Then `cd deepchat`

2. **Install dependencies**  
   `npm install`

3. **Run the development server**  
   `npm run dev`

4. **Open your browser** and go to `http://localhost:5173`

That's it! The app will start in mock mode. To use a real AI, click the **🔧** button in the top bar, select your provider (OpenAI or Metis), enter your API key, and save. The key will be stored only in your browser's localStorage.

## Project Structure (Single File)

All code is inside `src/App.tsx`. Other files are standard Vite/React setup.

## Author
Bat Group
Made for the Hackathon with ❤️ 

## License

MIT
