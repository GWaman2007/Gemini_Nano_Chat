# Setup and Installation Guide

Follow these steps to configure your environment and run the Gemini Nano UI prototypes.

## 1. Chrome Configuration (Required)

Gemini Nano requires specific experimental flags. Please follow these steps precisely:

1.  **Experimental Web Platform Features:**
    *   Navigate to `chrome://flags/#enable-experimental-web-platform-features`.
    *   Set it to **Enabled**.
    *   **Relaunch** Chrome.

2.  **Prompt API:**
    *   Navigate to `chrome://flags/#prompt-api-for-gemini-nano`.
    *   Set it to **Enabled**.

3.  **On-Device Model:**
    *   Navigate to `chrome://flags/#optimization-guide-on-device-model`.
    *   Set it to **Enabled BypassPrefRequirement**.
    *   **Relaunch** Chrome.

4.  **Download the Model:**
    *   Navigate to `chrome://components`.
    *   Find **Optimization Guide On Device Model**.
    *   Click **Check for update**.
    *   *Note:* Chrome will download the Gemini Nano model (~2.7GB to 4GB). Wait for "Component updated".

## 2. Local Development Setup

1.  **Install Node.js:** Ensure you have [Node.js](https://nodejs.org/) (v18+) installed.
2.  **Install Dependencies:**
    ```bash
    npm install
    ```
    *Note: This project uses **Vite 8** for enhanced security and performance.*
3.  **Start the Dev Server:**
    ```bash
    npm run dev
    ```
4.  **Access the App:** Open the URL (e.g., `http://localhost:5173`) in your configured Chrome browser.

## 3. Verification

To verify the API is active, open the browser console (`F12`) and run:
```javascript
await window.ai.languageModel.capability();
```
It should return an object with status `"readily"`.
