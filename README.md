<div align="center">

# 🎯 Number Guessing Game

**A simple Python command-line game where you set the range and the computer hides a number. Can you find it?**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Type-CLI%20Project-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
<img src="https://img.shields.io/badge/Level-Intermediate-orange" alt="Intermediate">

</div>

---

## 📖 Project Overview

This project was built as part of my Python practice to strengthen my understanding of basic programming concepts and interactive command-line programs.

You choose the starting and ending numbers, Python picks a hidden number inside that range, and you keep guessing until you get it right. There is no limit on attempts, so take your time. 😊

---

## ✨ Features

- 🔢 **User-Defined Range:** choose your own starting and ending numbers
- 🎲 **Random Number Generation:** the secret number is picked using Python's `random` module
- ♾️ **Unlimited Attempts:** keep guessing until you find the answer
- 💬 **Instant Feedback:** the game tells you right away if your guess is correct or wrong
- 🎨 **Clean Console Layout:** centered headings and banner-style output

---

## 🛠️ Requirements

- Python 3.x
- No external libraries needed. The project only uses Python's built-in `random` module.

---

## ▶️ How to Run

1. Clone or download this repository
2. Open the project folder in VS Code or any Python editor
3. Open the terminal and run:

```bash
python guessing_game.py
```

> 💡 On Windows, you can also use `py guessing_game.py`

---

## 🎮 How the Game Works

1. Enter a **starting** and an **ending** number
2. Python picks a random integer within that range (both endpoints included)
3. Type in your guess
4. If it's wrong, the game lets you know and you try again
5. When you guess correctly, the game ends with a congratulation message 🥳

---

## 🖥️ Sample Run

```text
Enter your Starting range : 1
Enter your Ending range   : 10

Now I'm thinking the num between 1 & 10
Enter your guess: 4
Wrong guess!!
Better luck next time☹️

Enter your guess: 7
Congrats!!🥳 Your guess is correct
```

---

## 🧠 Python Concepts Practiced

- Variables and user input
- Type conversion with `int()`
- Importing and using the `random` module (`random.randint()`)
- `while` loops with `break`
- Conditional statements (`if` / `else`)
- f-strings and string formatting
- `.center()` for console layout

---

## 📁 Project Structure

```text
guessing-game/
├── guessing_game.py   # Main Python program
└── README.md          # Project documentation
```

---

## 🚀 Future Improvements

- Add "too high / too low" hints after each guess
- Add input validation for non-numeric entries
- Handle a reversed range (e.g. start greater than end)
- Show the number of attempts at the end
- Add a "play again" option



⭐ Thanks for visiting this repository! Feel free to explore my other projects. ⭐

## 👤 Author

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)


<div align="center">
<p align="center">

  If you found this useful, consider giving it a star ⭐
  
  🌱 More projects and practical exercises coming soon
</p>

**✨ I truly value your feedback and welcome any suggestions for improvement 💬**

**💡 Always open to fresh perspectives, constructive feedback, and new ideas 🤝**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details



*Developed as part of my Python programming practice*


**Project Status:** Completed

</div>

</div>
