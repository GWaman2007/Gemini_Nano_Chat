# Gemini Nano UI Prototypes

> [!IMPORTANT]
> **Status:** This project is currently **under active development**. Features, architecture, and the user interface are subject to frequent changes.

An industry-standard UI framework for interacting with Google's **Gemini Nano** model directly in the browser via the experimental `window.ai` API.

## 🚀 Quick Start

1.  **Prerequisites:** Ensure you have [Node.js](https://nodejs.org/) installed.
2.  **Chrome Setup:** Follow the detailed [Chrome Configuration Guide](docs/setup.md) to enable Gemini Nano.
3.  **Installation:**
    ```bash
    npm install
    ```
4.  **Run Development Server:**
    ```bash
    npm run dev
    ```
5.  Open the provided URL (usually `http://localhost:5173`) in your configured Chrome browser.

## ✨ Features

- **On-Device Inference:** High-privacy, local AI processing.
- **Parallel Tool Batching (ReAct):** Detects multiple `[SEARCH]` queries and fetches Wikipedia data in parallel.
- **Clean Context Architecture:** Hidden internal reasoning ensures a beautiful UI while maintaining deep AI memory.
- **Streaming Responses:** Real-time text generation with automatic UI cleanup of intermediate steps.
- **Rich Text Support:** Full Markdown and LaTeX rendering powered by `marked.js` and `KaTeX`.

## 📂 Project Structure

- `index.html`: The main application (Parallel ReAct version).
- `archive/`: Previous prototype iterations.
- `docs/`: Technical documentation and setup guides.
- `package.json`: Dependency management via **Vite 8**.

## 📜 License

This project is licensed under the ISC License.
