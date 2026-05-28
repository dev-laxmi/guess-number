# 🎮 Guess My Number

> A fun, interactive number guessing game built with vanilla JavaScript. Test your intuition and beat your high score!

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit-brightgreen?style=for-the-badge)](https://guess-number-client.netlify.app/)
[![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=for-the-badge&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://www.ecmascript.org/)

---

## 🎯 Overview

**Guess My Number** is a simple yet engaging web-based guessing game that challenges players to predict a random number between 1 and 20. With real-time feedback and score tracking, it provides an entertaining way to test your intuition and try to beat your personal best!

---

## ✨ Features

- 🎲 **Random Number Generation** - A new random number between 1-20 for each game
- 📊 **Dynamic Scoring System** - Start with 20 points, lose one point with each incorrect guess
- 🥇 **High Score Tracking** - Persistent high score tracking throughout your session
- 💬 **Real-Time Feedback** - Clear messages indicating if your guess is too high, too low, or correct
- 🎨 **Visual Feedback** - Dynamic background color changes and input field expansion on correct guess
- 🔄 **Reset Functionality** - "Again!" button to instantly start a new game
- 🎮 **Retro Aesthetic** - Charming retro gaming style with Press Start 2P font
- 📱 **Responsive Design** - Works seamlessly across different screen sizes

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Fonts** | Google Fonts (Press Start 2P) |
| **Styling** | Custom CSS with modern design patterns |
| **Deployment** | Netlify |

---

## 🚀 Getting Started

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd guess-number
   ```

2. **Open the application:**
   - Open `index.html` directly in your web browser, or
   - Use a local development server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js http-server
     npx http-server
     ```

3. **Access the game:**
   - Open your browser and navigate to `http://localhost:8000` (or your server's URL)

---

## 🎮 How to Play

1. **Start the Game:** The game begins automatically when you open the page
2. **Make a Guess:** Enter a number between 1 and 20 in the input field
3. **Get Feedback:** Click the "Check!" button to receive feedback:
   - ✅ "Correct Number!" - You've guessed correctly!
   - 📈 "Too High" - Your guess is higher than the secret number
   - 📉 "Too Low" - Your guess is lower than the secret number
   - ❌ "No Number" - Please enter a valid number
4. **Track Your Score:** Each incorrect guess reduces your score by 1 point
5. **Challenge Yourself:** Try to beat your high score before your score reaches 0
6. **Play Again:** Click the "Again!" button to start a new round

---

## 📁 Project Structure

```
guess-number/
├── index.html          # Main HTML structure and markup
├── style.css           # Styling and layout with retro theme
├── script.js           # Game logic and interactivity
└── README.md           # This file
```

### File Descriptions

| File | Purpose |
|------|---------|
| **index.html** | Defines the game interface with header, input section, and score display |
| **style.css** | Provides styling with retro gaming aesthetic and responsive layout |
| **script.js** | Implements game logic including number generation, validation, and score management |

---

## ⚙️ Game Mechanics

### Core Variables

- **`randomNumber`** - The secret number to guess (generated fresh each game)
- **`score`** - Current round score (starts at 20, decrements per wrong guess)
- **`highScore`** - Best score achieved in the session

### Key Functions

- **Event Listeners:**
  - Check Button - Validates guess and provides feedback
  - Again Button - Resets the game for a new round

- **Game Logic:**
  - Number validation (checks if input is a valid number)
  - Comparison logic (determines if guess is higher, lower, or correct)
  - Score management (decrements on wrong guesses)
  - High score updates (automatically saves best score)

### Visual Feedback

- **Correct Guess:** Background turns green (#60b347), input field expands
- **Game Over:** When score reaches 0 or correct number is guessed
- **Score Updates:** Real-time display updates for current score and high score

---

## 🎨 Design Features

- **Color Scheme:**
  - Dark background (#222) - Main game background
  - Light text (#eee) - High contrast readability
  - Green accent (#60b347) - Success state
  - Clean white (#fff) - Number display box

- **Typography:**
  - Press Start 2P font from Google Fonts for retro gaming aesthetic
  - Responsive font sizing based on viewport

- **Layout:**
  - Flexbox-based responsive design
  - Centered layout with clear visual hierarchy
  - Separate sections for input and score information

---

## 🌐 Live Demo

Experience the game live: **[Guess My Number on Netlify](https://guess-number-client.netlify.app/)**

---

## 📋 Browser Compatibility

This project uses standard HTML5, CSS3, and ES6+ JavaScript. It works on all modern browsers including:

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)

---

## 💡 Future Enhancements

- Difficulty levels with different number ranges
- Multiplayer mode
- Timed challenges
- Statistics and game history
- Difficulty-based scoring multipliers
- Responsive mobile design improvements
- Sound effects and animations

---

## 📝 License

This project is open source and available for educational purposes.

---

## 🤝 Contributing

Feel free to fork this project, create feature branches, and submit pull requests for any improvements!

---

## 📧 Contact & Support

If you have questions or suggestions about this project, feel free to reach out!

---

**Made with ❤️ by a Game Lover** | [Play Now](https://guess-number-client.netlify.app/)
