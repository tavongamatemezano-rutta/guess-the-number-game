
# Guess The Number Game

A Python-based number guessing game built using a graphical interface. The game includes multiple difficulty levels, statistics tracking, and an unlockable secret mode.


## Game Summary

The player must guess a randomly generated number within a limited number of attempts. Each difficulty level increases the range of numbers and reduces available attempts.


##  Features

### Core Gameplay
- Random number generation per difficulty
- Hint system (“higher” or “lower” feedback)
- Limited attempts per level
- Input validation (prevents crashes from invalid input)

### Progression System
- 3 base levels: Easy, Medium, Hard
- Extreme level unlocks only after completing all 3 base levels

### Statistics Tracking
The game tracks:
- Total games played
- Games won
- Games lost
- Win streak
- Highest score per level



### How the Game Works

1. Launch the game
2. Choose a difficulty level:
   - Easy
   - Medium
   - Hard
3. The game generates a random number based on the selected level
4. You enter guesses through the input box
5. The game then gives feedback:
   - “Guess Higher” -> your guess is too low
   - “Guess Lower” -> your guess is too high
6. You win by guessing correctly before you end up running out of attempts 
7. Stats update after every round
8. Completing easy, medium and hard levels unlocks **Ultra mode**

---

##  Statistics Explained

The game automatically tracks your performance:

- **Games Played** -> total number of rounds
- **Games Won** -> successful guesses
- **Games Lost** -> failed attempts
- **Win Streak** -> consecutive wins
- **High Score per Level** -> best performance per difficulty

---

##  UI Design

The interface uses a dynamic colour system:

- Background and buttons change based on selected level
- Text adapts to improve readability
- The theme changes automatically when a new game starts

This creates a visual progression system that reflects difficulty scaling.

---

### Libraries Used
- `tkinter` (built-in GUI library)
- `random` (built-in)

---

### To Access Code
https://github.com/tavongamatemezano-rutta/guess-the-number-game/tree/main

