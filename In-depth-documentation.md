Temporary n depth documentation made by Gemini 2.5 pro :
Of course. Here is an in-depth, file-by-file documentation of the PylaAI codebase, designed for someone who wants to understand the inner workings of the project.

---

## PylaAI In-Depth Codebase Documentation

### Core Logic Files

These files constitute the primary operational loop of the bot.

---

### `PylaAI/main.py`

This is the central orchestrator of the application. It initializes all components, manages the main execution loop, and ties the GUI to the bot's core logic.

*   **Global Initialization:**
    *   `bettercam` is initialized for high-performance screen capture.
    *   A `threading.Queue` named `frame_queue` is created with a `maxsize=1`. This is a classic producer-consumer pattern. The capture thread is the producer, and the main bot loop is the consumer. A size of 1 ensures the bot always works with the most recent frame, dropping older ones.
    *   `capture_loop()`: This function runs in a separate daemon thread. It continuously grabs frames from the screen and puts them into the `frame_queue`, overwriting the previous frame if the main loop hasn't consumed it yet.

*   **`pyla_main(data)` function:**
    *   This function is the entry point for the bot's logic after the GUI has been closed. It receives the `data` containing the user's selected brawlers and their goals.
    *   It focuses the 'LDPlayer' window to ensure simulated inputs are correctly received.

*   **`Main` class:** This class encapsulates the entire bot's runtime state and logic.

    *   **`__init__(self, lobby_automator)`:**
        *   Initializes all major modules: `Play`, `TimeManagement`, `LobbyAutomation`, and `StageManager`.
        *   Loads all necessary `.onnx` models.
        *   If the user has selected "automatically pick", it immediately calls `LobbyAutomation.select_brawler()` to prepare the correct brawler.
        *   Initializes the `StageManager` with the user's trophy/mastery goals.

    *   **`load_models()` (static):** A helper method that constructs the full paths to the `.onnx` models in the `/models` directory.

    *   **`restart_brawl_stars()` (static):** A fail-safe mechanism. If the bot gets irreparably stuck, this function is called. It sends a Discord notification to the user via a webhook and then enters an infinite sleep, effectively pausing the bot until the user intervenes.

    *   **`manage_time_tasks(self, frame)`:**
        *   This method is called on every iteration of the main loop but uses `TimeManagement` to perform actions only at set intervals, optimizing performance.
        *   `TimeManagement.state_check()`: If true, it calls `get_state()` to determine the game's current screen and passes the result to `StageManager.do_state()`.
        *   `TimeManagement.no_detections_check()`: A watchdog timer. It checks how long it has been since the main `Play` module has detected a player or enemy. If the threshold is exceeded, it triggers `restart_brawl_stars()`.
        *   `TimeManagement.idle_check()`: If true, it calls `LobbyAutomation.check_for_idle()` to prevent the game from marking the player as AFK in the lobby.

    *   **`main(self)`:** The core execution loop.
        1.  It pulls the latest frame from the `frame_queue`.
        2.  It calls `manage_time_tasks()` to handle high-level state changes and checks.
        3.  It calls `self.Play.main(frame, brawler, self.state)` to execute the primary in-match logic. This is where movement, attacking, and other real-time actions happen.
        4.  It includes an optional IPS (Iterations Per Second) limiter to control CPU usage.

---

### `PylaAI/play.py`

This file contains the "low-level brain" responsible for all actions taken *during a match*. It inherits from `Movement` to separate core game logic from movement mechanics.

*   **`Movement` class:**

    *   **`__init__(self)`:**
        *   Initializes parameters for the "unstuck" feature, loaded from `bot_config.toml`.
        *   `keys_hold`: A list that tracks which movement keys (`w`, `a`, `s`, `d`) are currently held down.
    *   **`get_..._pos()` & `get_distance()` (static):** Simple geometric helper functions.
    *   **`get_..._move_key()` (static):** Translates a direction (e.g., positive x) into a movement key (e.g., 'D'). The `opposite` flag allows it to return the fleeing key.
    *   **`attack()`, `use_hypercharge()`, `use_gadget()` (static):** Wrapper functions that press the corresponding keyboard keys.
    *   **`unstuck_movement_if_needed(self, movement)`:** A critical feature to prevent the bot from getting stuck against a wall it failed to detect.
        *   It tracks `time_since_movement_change`. If the bot has been trying to move in the same direction for too long (defined by `unstuck_movement_delay`), it assumes it's stuck.
        *   It then triggers a "fix" by reversing the movement direction for a short duration (`unstuck_movement_hold_time`). For simple forward/backward stuck states, it chooses a random diagonal escape.

*   **`Play` class (inherits from `Movement`):**

    *   **`__init__(self, ...)`:**
        *   Initializes multiple `Detect` instances, one for each ONNX model (main game objects, tiles/walls, etc.).
        *   `wall_history`: A list that stores wall detections from the last few frames. This helps to smooth out detection flickering and build a more stable map of the environment.
        *   Loads brawler attack ranges from `ranges.toml`.
    *   **`walls_are_in_line_of_sight(line_of_sight, walls)` (static):**
        *   Uses the `shapely` library to perform geometric calculations. It checks if a given `LineString` (e.g., from player to enemy) intersects with any of the wall `Polygon` objects. This is fundamental for pathfinding.
    *   **`is_enemy_hittable(self, player_pos, enemy_pos, walls)`:** Determines if an enemy can be damaged. It returns `True` immediately for "thrower" brawlers. For others, it uses `walls_are_in_line_of_sight` to check for obstructions.
    *   **`find_closest_enemy(self, enemy_data, player_coords, walls)`:** Finds the best enemy to target. It prioritizes the closest *hittable* enemy over a potentially closer but obstructed one.
    *   **`is_path_blocked(self, player_pos, move_direction, walls)`:** Checks if a short movement in a given direction (e.g., "wd" for up-right) is blocked by a wall.
    *   **`get_movement(self, ...)`:** **This is the most important tactical function in the entire bot.**
        1.  If no enemy is detected, it calls `no_enemy_movement()` to proceed towards the objective.
        2.  It calculates the vector from the player to the closest enemy.
        3.  Based on the distance and the brawler's `safe_range` from `ranges.toml`, it decides whether to "move towards" or "escape from" the enemy.
        4.  It generates a list of preferred movement directions (e.g., diagonal towards enemy, then horizontal, then vertical).
        5.  It iterates through these options, using `is_path_blocked` to find the first valid, unblocked move.
        6.  If the enemy is within `attack_range` and is hittable, it calls `self.attack()`. It also decides whether to use a gadget or hypercharge here.
        7.  It returns the chosen movement command (e.g., "wa", "d", "s").
    *   **`process_tile_data(self, tile_data)`:**
        *   Takes the raw output from the tile detection model.
        *   Adds the detected walls to `self.wall_history`.
        *   By keeping a history, it can filter out walls that only appear in a single frame (likely a false positive).
    *   **`main(self, frame, brawler, state)`:** The main entry point for this class, called from `main.py`.
        1.  Gets primary object detections (player, enemy).
        2.  If the `wall_detection` timer is ready, it runs the tile detection model and updates the wall map.
        3.  It validates that the player was detected. If not, it assumes the bot is in a weird state (e.g., respawning) and presses 'q' to try and proceed/exit after a delay.
        4.  It checks if gadget/hypercharge are ready using color detection in specific screen regions.
        5.  It calls `self.loop()`, which in turn calls `get_movement()` to get the action.
        6.  It passes the final movement command to `self.do_movement()`, which physically presses/releases the WASD keys.

---

### `PylaAI/detect.py`

This file provides the interface to the ONNX neural network models. It is a self-contained module for object detection.

*   **`Detect` class:**
    *   **`__init__(self, model_path, ...)`:** Stores model info and calls `load_model()` to initialize the inference session.
    *   **`load_model(self)`:**
        *   Determines the best ONNX provider to use (`CUDAExecutionProvider` for NVIDIA, `DmlExecutionProvider` for AMD/DirectX 12, `CPUExecutionProvider` as a fallback). This is crucial for performance.
        *   Configures and creates an `onnxruntime.InferenceSession`.
    *   **`preprocess_image(self, img)`:** A standard computer vision preprocessing pipeline.
        1.  Resizes the image to the model's input size (e.g., 640x640) while maintaining the aspect ratio.
        2.  Pads the remaining space with a neutral color (letterboxing).
        3.  Normalizes pixel values from [0, 255] to [0.0, 1.0].
        4.  Transposes the image dimensions from (Height, Width, Channels) to (Channels, Height, Width) as required by PyTorch-style models.
        5.  Adds a batch dimension.
    *   **`postprocess(self, preds, ...)`:**
        1.  Applies **Non-Maximum Suppression (NMS)** using a utility from the `ultralytics` library. This is a vital step that filters out redundant, overlapping bounding boxes for the same object, keeping only the one with the highest confidence.
        2.  Scales the bounding box coordinates from the model's input size (e.g., 640x640) back to the original image's dimensions.
    *   **`detect_objects(self, img, conf_tresh)`:** The main public method of the class.
        1.  Takes a raw image (frame).
        2.  Calls `preprocess_image()`.
        3.  Runs inference: `self.model.run()`.
        4.  Calls `postprocess()` to clean up the results.
        5.  Formats the final detections into a clean dictionary, where keys are class names (`'enemy'`, `'wall'`) and values are lists of bounding boxes.

---

### Supporting Logic Modules

---

### `PylaAI/stage_manager.py`

This module acts as a high-level finite state machine. It directs the bot's overall behavior based on the current game screen.

*   **`StageManager` class:**
    *   **`__init__(self, ...)`:**
        *   `self.states`: A dictionary that maps a state name (string) to a handler function. This is the core of the state machine. Example: `'lobby': self.start_game`.
        *   Initializes `LobbyAutomation` and `TrophyObserver`.
    *   **`start_game(self, data)`:**
        *   Checks the current brawler's progress against the user-defined goals.
        *   If a goal is met, it removes that brawler from the queue, selects the next one, notifies the user via webhook, and potentially calls `LobbyAutomation.select_brawler()` to switch in-game.
        *   If the goal is not met, it presses 'q' (which is mapped to the "Play" button) to start a match.
    *   **`end_game(self)`:**
        *   This function is called when the state is 'end'.
        *   It enters a loop, repeatedly pressing 'q' to exit the end-of-match screens.
        *   Crucially, it calls `self.Trophy_observer.find_game_result()` on the first pass to read the screen, log the outcome (win/loss), and update the stats.
    *   **`quit_shop()`, `close_pop_up()`, etc.:** Simple methods that perform a specific action, like clicking on the "X" button coordinates to close a popup.
    *   **`do_state(self, state, data)`:** The main entry point. It looks up the `state` in the `self.states` dictionary and calls the corresponding function.

---

### `PylaAI/lobby_automation.py`

This module handles complex UI interactions that happen in the game lobby, specifically brawler selection.

*   **`LobbyAutomation` class:**
    *   **`check_for_idle(frame)` (static):** Checks a specific region of the screen for a gray color characteristic of the "AFK" warning popup and clicks to dismiss it.
    *   **`select_brawler(self, brawler)`:** A complex automation sequence.
        1.  Clicks the "Brawlers" button.
        2.  Enters a loop where it scrolls through the brawler list.
        3.  On each screen, it uses `utils.extract_text_and_positions` (which uses EasyOCR) to read all visible text.
        4.  It checks if the target `brawler`'s name is among the detected text.
        5.  If found, it clicks on the center of the brawler's name, then clicks the "Select" button, and breaks the loop.
        6.  If not found, it simulates a mouse drag to scroll the list and tries again.

---

### `PylaAI/trophy_observer.py`

This module is responsible for tracking game results and statistics.

*   **`TrophyObserver` class:**
    *   **`__init__(self, ...)`:**
        *   Loads the match history from `match_history.toml`.
        *   Initializes `easyocr.Reader` for text recognition.
        *   Defines the logic for trophy/mastery gains and losses based on rank.
    *   **`rework_game_result(res_string)` (static):** A helper to clean up OCR results. OCR might read "Vlctory"; this function uses `SequenceMatcher` to find the most likely correct word ("victory").
    *   **`add_trophies(self, game_result, ...)`:** Updates the `self.current_trophies` based on the game result and the brawler's current rank. It also updates the win streak and saves the new history to the TOML file.
    *   **`add_mastery(self, game_result)`:** Updates mastery points if the game was a victory.
    *   **`find_game_result(self, screenshot, ...)`:** The main public method.
        1.  Crops the screenshot to the region where "Victory" or "Defeat" appears.
        2.  Uses `easyocr` to read the text in that region.
        3.  Calls `rework_game_result` to correct any OCR errors.
        4.  Calls `add_trophies` and `add_mastery` to update the stats.
    *   **`send_results_to_api(self)`:** Periodically sends aggregated match data (wins/losses per brawler) to a central server for community statistics.

---

### `PylaAI/time_management.py`

A simple but effective scheduler to prevent tasks from running on every frame.

*   **`TimeManagement` class:**
    *   **`__init__(self)`:** Loads the delay thresholds from `time_tresholds.toml` and creates a `self.states` dictionary to store the last execution time for each task.
    *   **`check_time(self, check_type)`:** The core method. It checks if the time elapsed since `self.states[check_type]` is greater than the required `self.thresholds[check_type]`. If so, it updates the timestamp and returns `True`.
    *   **`state_check()`, `idle_check()`, etc.:** Convenience wrappers around `check_time()` for specific tasks.

---

### `PylaAI/utils.py`

A collection of miscellaneous helper functions used across the entire project.

*   **`extract_text_and_positions(image)`:** A wrapper for `easyocr` that returns a dictionary mapping detected text to its bounding box and center coordinates.
*   **`ScreenshotTaker` class:** A simple class that abstracts the screen capture process.
*   **`count_hsv_pixels(...)`:** Converts an image to the HSV color space and counts the number of pixels that fall within a given color range. Used for detecting the gadget (green) and hypercharge (purple) buttons.
*   **`find_template_center(...)`:** Uses `cv2.matchTemplate` to find a small template image within a larger image and returns its center coordinates. Used heavily by `state_finder`.
*   **TOML Handlers:** `load_toml_as_dict`, `save_dict_as_toml`, `update_toml_file`.
*   **API Functions:** A set of functions (`get_brawler_list`, `update_missing_brawler_ranges`, `check_version`, `async_notify_user`) for communicating with the PylaAI web server for updates, stats, and notifications.

---

### Non-Core Directories

---

### `state_finder/`

This module is dedicated to determining the game's current state from a single screenshot.

*   **`main.py`:**
    *   **`is_template_in_region(image, template_path, region)`:** The workhorse function. It crops the main image to a specific `region` (defined in `lobby_config.toml`) and then searches for a `template_path` image within that small crop. This is much faster and more reliable than searching the entire screen.
    *   **`get_in_game_state(image)`:** The main decision tree. It calls various checker functions (`is_in_shop`, `is_in_lobby`, etc.) in a specific order of priority. The first one to return `True` determines the state. If none match, it defaults to `'match'`.
    *   **`get_state(screenshot)`:** The public entry point. It converts the PIL image to a NumPy array for OpenCV and calls `get_in_game_state`.

---

### `gui/`

This directory contains all the code for the `customtkinter`-based graphical user interface.

*   **`main.py` - `App` class:** The GUI controller. It orchestrates the sequence of windows: `login` -> `hub` -> `select_brawler`. Once the user finishes, it calls `pyla_main` to start the bot.
*   **`hub.py` - `Hub` class:** A complex, tabbed interface for all bot settings. It reads default values from the `.toml` config files and writes any user changes back to them, ensuring persistence.
*   **`login.py` - `login()` function:** The initial login screen that validates the user's key against the API.
*   **`select_brawler.py` - `SelectBrawler` class:** A grid-based UI for choosing brawlers. It features a search/filter bar. Clicking a brawler opens a `Toplevel` window where the user inputs their goals (trophies, mastery, etc.). This data is compiled and passed back to `main.py`.

---

### `cfg/`

This directory is the "memory" of the bot, containing all user settings and persistent data in the human-readable TOML format. Each file serves a distinct purpose and is read by different modules as needed. For example:
*   `general_config.toml` is used by `main.py`.
*   `bot_config.toml` and `ranges.toml` are used by `play.py`.
*   `lobby_config.toml` is used by `state_finder.py` and `lobby_automation.py`.
*   `match_history.toml` is used by `trophy_observer.py`.