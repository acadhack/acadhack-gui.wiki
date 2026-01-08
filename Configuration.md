# Configuration ⚙️

AcadHack is highly configurable to suit different quiz types and user preferences. You can modify these settings directly in the GUI or by editing the `config.json` file.

## General Settings

### Gemini API Key
*   **Key**: `API_KEY`
*   **Description**: Your personal authentication key for Google's AI services.
*   **Required**: Yes.

### Model Name
*   **Key**: `GEMINI_MODEL_NAME`
*   **Default**: `gemini-3-flash-preview`
*   **Description**: The specific Gemini model version to use. `flash` is recommended for speed and cost-efficiency, but `pro` can be used for higher accuracy on complex problems.
*   **Examples**: `gemini-3-pro` (current most powerful), `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.0-flash-lite`, etc.

### Rate Limit
*   **Key**: `API_RATE_LIMIT_INTERVAL`
*   **Default**: `2.0` (seconds)
*   **Description**: To ensure continuous operation and prevent your API key from being temporarily blocked, you must set the minimum wait interval according to your chosen model's capacity. See table below for recommended values.

> #### API Rate Limits for Gemini Models

> | Model Name | Requests Per Minute (RPM) | Minimum Wait Interval (Calculated) |
> | :--- | :---: | :---: |
> | gemini-3-pro-preview | N/A | N/A |
> | gemini-3-flash-preview | 5 | 12 seconds |
> | gemini-2.5-flash | 5 | 12 seconds |
> | gemini-2.5-flash-lite-preview-09-2025 | 10 | 6 seconds |

> Some previous models have been deprecated.

> *The above RPM values are from Google AI Studio, and are subject to change.*

> **Note:** The `API_RATE_LIMIT_INTERVAL` setting specifies the minimum delay *between* API requests. Since the total time for each cycle already includes the time taken for the AI model to process the prompt and return an answer (the **latency**), it is often safe to set the interval value slightly lower than the calculated minimum above to optimize solving speed.
> *For example, if the calculated minimum is 6.0s, and the AI takes 1.5s to answer, you might safely set the interval to 4.0s without exceeding the RPM limit.*

## Automation Modes

### Stealth Mode 🕵️
Makes the bot behave more like a human. Helps evade detection by taking random time to do each question.

*   **Enabled**: Toggles the mode on/off.
*   **Min Delay**: Minimum seconds to wait before clicking "Next".
*   **Max Delay**: Maximum seconds to wait before clicking "Next".

### Guess Mode 🎲
Allows the solver to bypass the AI model and provide answers based on a fixed selection or random choice. This is useful for testing, speed-running known content, or conserving API quota.

*   **Enabled**: Toggles Guess Mode on/off.
*   **Options**:
    *   **Fixed (A, B, C, D)**: Always selects the specified letter.
    *   **Random**: Selects a random option for every question.

### Booster Mode 🚀
Optimized for Acadally's special "Booster" quizzes.

*   **Enabled**: Toggles special handling for Booster DOM elements.
*   **Effect**:
    *   Targets different CSS classes for questions and buttons.
    *   Automatically handles "Concept Aced" popups.

> **⚠️ Warning:** While functional, this mode may exhibit slightly buggy behavior, specifically regarding the UI/UX after submitting a quiz. This is because the platform's Booster quiz interface dynamically shifts depending on performance (low/high accuracy) or submission speed, making consistent automation challenging.

## Theme 🎨
*   **Options**: `dark` (default), `light`.
*   **Description**: Controls the visual appearance of the desktop application.
