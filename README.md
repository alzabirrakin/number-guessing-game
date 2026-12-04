# 🎯 Number Guessing Game

A little game of luck, logic, and Python! 🐍 Think you can guess the secret number before you run out of attempts?

📊 **[View Project Slides](https://docs.google.com/presentation/d/13urbybDIqd3hOzu4pMLKoiNgiI1fJn3oQ6Zd-JD6M_8/edit?usp=sharing)**

## 🎮 How It Works

1. The computer randomly picks a secret number between **1** and **100**.
2. You enter a positive whole number in that range.
3. You get playful clues pointing you toward the secret number.
4. Keep guessing until you crack the code—or run out of your **10 attempts**!

## ✨ Features

- **Random Number Generation:** Uses Python's built-in `random` module.
- **Input Validation:** Rejects non-numbers and out-of-range values with clear prompts.
- **Playful Clue Feedback:** Guides your next guess after each attempt.
- **Guess History & Counter:** Tracks `guessed` numbers, `attempts_used`, and `attempts_remaining`.
- **Win & Game-Over States:** Cleanly ends the round on a win or when attempts run out.

## 🛠️ Built With

- **Python 3** (standard library `random` module—no external packages needed)
- **Jupyter Notebook** (`Mini_project_Rakin_Number_Guessing.ipynb`)

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/alzabirrakin/number-guessing-game.git](https://github.com/alzabirrakin/number-guessing-game.git)
   ```
2. **Enter the project folder:**
   ```bash
   cd number-guessing-game
   ```
3. **Run the notebook:**
   Open `Mini_project_Rakin_Number_Guessing.ipynb` in Jupyter Notebook, JupyterLab, or VS Code, run the code cells, and call `start_game()`.

## 🧠 Behind the Scenes

State is stored in a `game_state` dictionary:

```python
game_state = {
    "secret_nr": random.randint(1, 100),
    "attempts_used": 0,
    "attempts_remaining": 10,
    "guessed": [],
    "won": False,
    "game_over": False,
}
```

Core functions:
- `player_guess()` – Prompts for and validates the player's input.
- `check_guess(guess, state)` – Compares the guess to the secret number, prints feedback, and updates `game_state`.
- `start_game()` – Runs the main game loop until `game_over` is `True`.

## 🎯 Project Goal

Built to practise Python fundamentals—functions, dictionaries, conditionals, loops, and input validation—by making a small, interactive game end-to-end.

Made with 🐍 Python, curiosity, and a little bit of luck.