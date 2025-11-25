# Quickstart Guide ⚡

Follow this guide to set up AcadHack and start solving quizzes in minutes.

## 1. Download the Application 📥

1.  Go to the [Latest Release](https://github.com/acadhack/acadhack-gui/releases/latest) page of this repository.
2.  Download the latest `AcadHack.exe` file.
    *   *Note: You may get a warning from Windows Defender because this is an unsigned application. It is safe to proceed by clicking "More Info" > "Run Anyway".*

## 2. Get a Google Gemini API Key 🔑

AcadHack requires a free API key from Google to function.

1.  Visit **[Google AI Studio](https://aistudio.google.com/app/apikey)**.
2.  Sign in with your Google account.
3.  Click **"Create API key"**.
4.  Copy the generated key string (it starts with `AIza...`).

## 3. Configure AcadHack ⚙️

1.  Double-click `AcadHack.exe` to launch the application.
2.  On the main screen, look for the **Configuration** panel.
3.  Paste your **API Key** into the "Gemini API Key" field.
4.  (Optional) Adjust other settings if desired ([Configuration](Configuration)).
5.  Click **"Save Settings"**.

## 4. Run the Automation 🏃‍♂️

1.  Click the **"Launch Browser"** button in the app.
    *   This will open a new Chrome window controlled by AcadHack.
2.  In the opened Chrome window, log in to **Acadally** and navigate to your quiz.
3.  Once you are on the quiz page (where the question is visible), return to the AcadHack app.
4.  Click **"Start Solving"**.

🎉 **That's it!** AcadHack will now:
*   Read the question and options.
*   Send them to Gemini for analysis.
*   Click the correct answer.
*   Move to the next question automatically.
*   Now, just repeat the steps, solve more quizzes, profit!

## Stopping the App 🛑

*   Click **"Stop Solving"** to pause the automation but keep the browser open.
*   Click **"Close Browser"** or close the Chrome window to exit browser.
