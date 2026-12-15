# 🎰 Python Slot Machine Game

A simple, interactive **Slot Machine Game built using Python**. The game allows players to place bets, spin three random slots, and win coins when all three symbols match.

## 📌 Project Overview

This project is a beginner-friendly Python application that demonstrates fundamental programming concepts such as functions, loops, conditional statements, exception handling, lists, and the `random` module.

Players start with 100 coins and continue playing until they choose to quit or their balance reaches zero.

## ✨ Features

- 🎰 Random slot generation using Python's `random` module.
- 💰 Starting balance of 100 coins.
- 🎲 Place bets and spin three slots.
- 🏆 Win 5× the bet when all three symbols match.
- ❌ Lose the bet when the symbols do not match.
- 🔄 Play multiple rounds until quitting or running out of coins.
- 🛡️ Basic input validation for invalid numbers and insufficient balance.

## 🛠️ Technologies Used

- **Language:** Python
- **Module:** `random`
- **Interface:** Command-Line Interface (CLI)

## 📂 Project Structure

```text
Python-Slot-Machine/
│
├── slot_machine.py
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Install Python 3.x on your system.

Check your Python installation:

```bash
python --version
```

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project folder**

```bash
cd Python-Slot-Machine
```

**3. Run the game**

```bash
python slot_machine.py
```

No additional libraries are required because the project uses Python's built-in `random` module.

## 🎮 How to Play

1. Run the Python script.
2. Check your current coin balance.
3. Enter the amount you want to bet.
4. The game generates three random symbols.
5. If all three symbols match, you receive 5 times your bet.
6. Otherwise, you lose the amount you bet.
7. Enter `0` to quit the game.

### Available Symbols

```text
Cherry | Lemon | Orange | Plum | Bell | Bar
```

### Example Output

```text
Welcome to the Slot Machine!
Current balance: 100 coins
Enter your bet amount (or '0' to quit): 10

Cherry|Cherry|Cherry
Congratulations! You won 50 coins!

Current balance: 140 coins
Enter your bet amount (or '0' to quit): 20

Cherry|Lemon|Bell
Better luck next time.

Current balance: 120 coins
Enter your bet amount (or '0' to quit): 0

Thanks for playing! Your final balance is 120
```

*Note: The output above is illustrative; the symbols are randomly generated.*

## ⚙️ Game Rules

| Condition | Result |
|---|---|
| All three symbols match | Win 5× the bet |
| Symbols do not match | Lose the bet |
| Bet exceeds available balance | Bet is rejected |
| Invalid numeric input | Error message is displayed |
| Bet is `0` | Exit the game |

## 🧠 Python Concepts Used

- **Functions:** Organize the game into reusable components.
- **Lists:** Store the available symbols and generated slots.
- **`random.choice()`:** Select a random symbol.
- **`all()`:** Check whether all three slots contain the same symbol.
- **`while` loop:** Keep the game running while the balance is positive.
- **`if-else` statements:** Apply the game rules.
- **Exception handling:** Handle invalid integer input with `try-except`.
- **Formatted strings:** Display the player's balance and winnings.
- **`__name__ == "__main__"`:** Run the game when the file is executed directly.

## 🔮 Future Improvements

- Add validation to prevent negative bets.
- Add different payout multipliers for different combinations.
- Introduce bonus rounds and jackpot rewards.
- Track wins, losses, and total spins.
- Improve the user interface with colors and animations.
- Add unit tests for the game's functions.

## 📄 License

This project is open source and available for learning and personal use.

---

**Developed with Python 🐍**
