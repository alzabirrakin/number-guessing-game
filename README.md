🎯 Number Guessing Game (slides link: https://docs.google.com/presentation/d/13urbybDIqd3hOzu4pMLKoiNgiI1fJn3oQ6Zd-JD6M_8/edit?usp=sharing)

A little game of luck, logic, and Python! 🐍
Think you can guess the secret number?
This is a simple interactive Number Guessing Game built with Python. The computer randomly generates a number between 1 and 100, and your mission is to guess it before you run out of attempts.
Sounds easy? Let's see! 😉





🎮 How It Works

The computer randomly selects a secret number between 1 and 100.
You enter your guess.
The game tells you whether your guess is too high or too low.
You keep guessing until you find the correct number or run out of attempts.
Win the game to reveal your inner mind reader! 🧠
You have 5 attempts to crack the code.





✨ Features

🎲 Random number generation using Python's random module.
🔢 Number validation to ensure inputs are positive whole numbers between 1 and 100.
📈 Instant feedback to guide your next guess.
📋 Tracks previous guesses.
🔄 Keeps track of attempts used and attempts remaining.
🏆 Win and game-over conditions.





🛠️ Built With

Python 3
Python standard library (random)
Jupyter Notebook
No external libraries required!





🚀 Getting Started

1. Clone the repository
git clone https://github.com/alzabirrakin/number-guessing-game/tree/main
2. Navigate to the project folder
cd YOUR-REPOSITORY
3. Run the game
Open the Jupyter Notebook:
jupyter notebook
Open Mini_project_Rakin_Number_Guessing.ipynb and run the cells.
Alternatively, you can copy the Python code into a .py file and run it using Python 3.





🧠 Behind the Scenes

The game uses a dictionary called game_state to keep track of everything happening during the game.
game_state = {
    "secrect_nr": random.randint(1, 100),
    "attempts_used": 0,
    "attempts_remaining": 5,
    "guessed": [],
    "won": False,
    "game_over": False
}


The game logic is organised into three main functions:

player_guess() – Collects and validates the player's input.
check_guess() – Compares the guess with the secret number and updates the game state.
start_game() – Controls the main game loop.





🎯 Project Goal

The goal was to practise Python fundamentals by building something interactive rather than just writing isolated lines of code.
A small project, but a big step in understanding how different Python concepts work together!
Made with 🐍 Python, curiosity, and a little bit of luck.