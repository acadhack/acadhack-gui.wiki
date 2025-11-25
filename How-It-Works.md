# How It Works 🧠

AcadHack combines web scraping, computer vision, and Large Language Models (LLMs) to automate quiz solving. Here is a technical breakdown of the process.

## Architecture Overview

The application is split into two main parts:

1.  **Frontend (GUI)**: Built with `pywebview` (HTML/CSS/JS), providing a clean interface for control and logging.
2.  **Backend (Engine)**: Written in Python, handling the heavy lifting with Selenium and the Gemini API.

## The Automation Loop 🔄

When you click **"Start Solving"**, the `AutomationController` in `main.py` enters a continuous loop:

### 1. Scrape (`scraper.py`)
The app uses **Selenium** to "see" the web page.
*   **Text Extraction**: It reads the question text and option labels (A, B, C, D). It parses HTML to handle mathematical notation (e.g., converting `<sup>2</sup>` to `^2`).
*   **Image Extraction**: If the question or options contain images, the scraper captures them as raw bytes.

### 2. Solve (`gemini_solver.py`)
The scraped data (text + images) is packaged and sent to **Google Gemini**.
*   **Multimodal Analysis**: We use the Google Gemini model family (exact model choice is configurable), which can process both text and images simultaneously.
*   **Prompt Engineering**: The model is strictly instructed to analyze the content and return *only* the letter of the correct answer *(e.g., "B")*.

### 3. Act (`main.py`)
Once the answer is received:
*   **Click Option**: Selenium locates the HTML element corresponding to the chosen letter and clicks it.
*   **Handle Navigation**: The app detects the "Next" or "Submit" button and clicks it to proceed.

## Special Modes

### Stealth Mode 🥷
To avoid detection by teachers who check how much time a student takes in each question *(yes, they can see this)*:
*   The app introduces a **randomized delay** *(configurable, e.g., 5-10 seconds)* between questions.
*   This tries to mimic natural human thinking time.

### Booster Mode 🚀
"Booster" quizzes on Acadally work slightly differently *(on the technical level)*.
*   The app detects the specific DOM structure of Booster quizzes.
*   It handles the unique "Next" button logic and popup overlays that appear in this mode.
