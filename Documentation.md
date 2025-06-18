Quick Gemini-2.5-Pro generated documentation about the structure of the codebase, what file does what, the core loop etc...

Of course. Here is a quick documentation for the PylaAI project, focusing on the codebase structure, file purposes, and execution flow.

---

## PylaAI Codebase Documentation

### 1. Project Overview

PylaAI is an external bot for the game Brawl Stars. Being "external," it does not inject code or modify the game's memory. Instead, it operates by:

1.  **Screen Capture:** Continuously taking screenshots of the game window.
2.  **State Detection:** Analyzing the screenshot to determine the current game state (e.g., in the lobby, in a match, on the end screen).
3.  **Object Detection:** Using ONNX neural network models to identify entities on the screen like players, enemies, walls, and UI elements.
4.  **Decision Making:** Applying logic based on the current state and detected objects to decide on the next action.
5.  **Simulated Input:** Sending keyboard and mouse commands (e.g., WASD for movement, key presses for attacks) to the game window to perform actions.

The project is heavily reliant on computer vision, with a clear separation between high-level strategic decisions (what to do) and low-level tactical actions (how to move and fight).

### 2. Execution Flow (Main Loop)

The program's execution follows a clear sequence from user interaction to autonomous botting.

1.  **Initialization (`main.py`):**
    *   The program starts. It checks system settings like DPI scaling.
    *   It initializes the GUI `App` class from `gui/main.py`.

2.  **GUI Sequence (`gui/`):**
    *   **Login (`gui/login.py`):** A login window appears to validate the user's API key (if not running in `localhost` mode).
    *   **Configuration Hub (`gui/hub.py`):** After login, a comprehensive settings hub is displayed. The user can configure bot parameters like gamemode, performance settings, and timers. These settings are saved to the `.toml` files in the `cfg/` directory.
    *   **Brawler Selection (`gui/select_brawler.py`):** The user selects which brawler(s) to play, setting goals for trophies, mastery, and other parameters. This data is crucial for the bot's objectives.

3.  **Bot Main Loop (`pyla_main` in `main.py`):**
    *   Once the GUI part is complete, the main bot function `pyla_main` is called.
    *   The screen capture thread (`capture_loop`) starts, continuously feeding frames into a `Queue`.
    *   An infinite `while True:` loop begins, which is the heart of the bot. On each iteration:
        a. **Get Frame:** A new screenshot (frame) is pulled from the queue.
        b. **Time-Managed Tasks:** The `TimeManagement` class is checked to see if enough time has passed to perform certain actions. This prevents expensive operations from running on every single frame.
        c. **State Check:** If the `state_check` timer is ready, `state_finder/main.py` analyzes the frame to determine the current game state (e.g., `lobby`, `match`, `end`).
        d. **High-Level Action (`StageManager`):** The determined state is passed to the `StageManager`. This class acts as a conductor, deciding the high-level action.
            *   If state is `lobby`, `stage_manager` will check if brawler goals are met and then press the "play" button.
            *   If state is `end`, it will read the results with `TrophyObserver` and click the "continue" button.
            *   If state is `popup`, it will try to close it.
        e. **In-Game Action (`Play`):** If the state is `match`, the `Play.main()` method is called. This is the core in-game logic. It uses the `Detect` class to find enemies, players, and walls, and then uses its internal `Movement` logic to decide where to move, when to attack, and when to use gadgets/hypercharge.

---

### 3. Directory and File Structure

#### `/` (Root Directory)
*   `main.py`: The main entry point of the application. It orchestrates the GUI startup, initializes core components, and contains the main bot loop.
*   `detect.py`: Houses the `Detect` class. This is the core of the object detection system. It loads ONNX models, preprocesses images for the models, runs inference, and post-processes the results (e.g., non-max suppression).
*   `play.py`: Contains the `Play` and `Movement` classes. This file is responsible for all **in-match** logic, including movement strategy (approaching/fleeing enemies), pathfinding around walls, attacking, and using abilities.
*   `stage_manager.py`: The "high-level brain" of the bot. It takes the current game state (from `state_finder`) and executes the appropriate action (e.g., starting a game from the lobby, handling the end-of-match screen).
*   `lobby_automation.py`: Handles all automation tasks that occur in the game's lobby, primarily selecting a specific brawler, which involves scrolling and OCR.
*   `time_management.py`: A scheduler class that ensures different tasks (like state checking or idle checking) run at specified intervals, rather than on every frame, improving performance.
*   `trophy_observer.py`: Manages game statistics. It uses OCR to read the end-of-match screen, determines if it was a victory or defeat, and updates the brawler's trophy/mastery count accordingly.
*   `utils.py`: A collection of utility functions used throughout the project, such as `ScreenshotTaker`, TOML file handlers, API request functions, and image manipulation helpers (template matching, pixel counting).
*   `start.bat`: A batch script to easily run the bot.
*   `requirements.txt`: Lists all Python package dependencies.

#### `/api`
*   `api.py`: A utility script for fetching brawler data (like icons) from an external API. It's not a live API server for the bot itself.
*   `/assets`: Stores downloaded assets, such as brawler icons.

#### `/cfg`
This directory holds all configuration and data persistence files in TOML format.
*   `general_config.toml`: General settings like performance (CPU/GPU, max IPS), debug flags, and webhook information.
*   `bot_config.toml`: Gameplay-related settings like which gamemode to play, whether to use gadgets, and parameters for the "unstuck" logic.
*   `lobby_config.toml`: Coordinates for UI elements and regions for template matching.
*   `ranges.toml`: Stores the attack and safe ranges for each brawler.
*   `time_tresholds.toml`: Defines the intervals for the `TimeManagement` module.
*   `login.toml`, `match_history.toml`: Used for data persistence (user key and match statistics).

#### `/gui`
Contains all the code for the user interface, built with `customtkinter`.
*   `main.py`: The `App` class that controls the flow of the GUI windows.
*   `hub.py`: The main settings hub where the user configures the bot.
*   `login.py`: The initial API key login screen.
*   `select_brawler.py`: The grid-based UI for selecting brawlers and setting their farming goals.

#### `/models`
*   `*.onnx`: Pre-trained neural network models used by `detect.py` for object detection.
    *   `mainInGameModel.onnx`: Likely detects players, enemies, and teammates.
    *   `tileDetector.onnx`: Detects environmental features like walls and bushes.
    *   Others detect things like the starting screen or specific brawlers.

#### `/state_finder`
This module's sole responsibility is to identify the current game state.
*   `main.py`: Contains the `get_state()` function, which uses a combination of template matching (`is_template_in_region`) and color analysis on specific screen regions to classify the current screen.
*   `/images_to_detect`: A collection of small template images (e.g., a "close" button icon, a lobby menu icon) that `state_finder` uses to match against the screen.