# Wordle Clone

A simple, single-player Wordle game built with Python.

## Features

- **Customizable Gameplay** – Choose word length and number of attempts
- **Keyboard & Mouse Input** – Play with both keyboard and on-screen buttons
- **Extensive Dictionary** – Supports multiple word lengths with thousands of words

## Requirements

- Python 3.7+
- Dependencies listed in `requirements.txt`

## Installation

1. Clone or download this project
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## How to Play

1. Run the game:
   ```bash
   python wordle.py
   ```
2. Select word length and number of tries
3. Guess the hidden word by typing letters or clicking the on-screen keyboard and press enter to submit your guess
4. Letter colors indicate:
   - **Green** – Correct letter in correct position
   - **Yellow** – Correct letter in wrong position
   - **Gray** – Letter not in word

## Credits

- **Word Dictionary** – Over 466k English words sourced from [dwyl/english-words](https://github.com/dwyl/english-words)
  - Original word list compiled from [infochimps.com](https://www.infochimps.com/) (archived)
  - Copyright belongs to the original infochimps dataset
- **Game Inspiration** – [Wordle](https://www.nytimes.com/games/wordle/index.html)
