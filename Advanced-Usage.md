# Advanced Usage 🛠️

This section is for developers or users who want to run from source or troubleshoot issues.

## Running from Source

If you prefer not to use the `.exe`, you can run the Python code directly.

### Prerequisites
*   **Python 3.10+** installed.
*   **Google Chrome** installed.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/yourusername/acadhack-gui.git
    cd acadhack-gui
    ```

2.  Create a virtual environment (recommended):
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # Linux/Mac
    # or
    .venv\Scripts\activate     # Windows
    ```

3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

4.  Run the app:
    ```bash
    python app_webview.py
    ```

## Building the Executable

We use **PyInstaller** to package the app.

### Windows Build
Run the included batch script:
```cmd
build_windows.bat
```
Or run the command manually:
```bash
pyinstaller app_webview.spec
```
The output file `AcadHack.exe` will be in the `dist/` folder.

## Troubleshooting

### "Browser disconnected" Error
*   **Cause**: You closed the Chrome window manually, or it crashed.
*   **Fix**: Click "Close Browser" in the app, then "Launch Browser" again.

### "Element not clickable"
*   **Cause**: An overlay (like a "Correct!" popup) is blocking the button.
*   **Fix**: The app usually handles this via JavaScript clicks. If it persists, try enabling **Booster Mode** which has more aggressive popup handling.

### "API Key Invalid"
*   **Cause**: The key was copied incorrectly or has expired.
*   **Fix**: Generate a new key at Google AI Studio and update it in Settings.

### Logs
The application prints detailed logs to the GUI console.
*   `[INFO]`: Normal operation events.
*   `[WARN]`: Non-critical issues (e.g., stale elements).
*   `[ERROR]`: Critical failures that stopped the automation.
