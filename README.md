# ♟️ Real-Time Multiplayer Chess Game

A real-time multiplayer chess game built using **Node.js, Express.js, Socket.IO, Chess.js, and EJS**.

## 🚀 About the Project

This project is a browser-based multiplayer chess game where two players can play chess in real time.

The application uses **Socket.IO** to communicate moves between connected players and **Chess.js** to handle chess rules and game logic.

## ✨ Features

* ♟️ Real-time multiplayer chess
* 👥 Two-player gameplay
* 🔄 Real-time move synchronization
* ✅ Legal chess move validation
* 🌐 Browser-based interface
* ⚡ Socket.IO real-time communication
* 🧠 Chess.js game logic
* 🚀 Node.js and Express.js backend
* 🎨 EJS-based frontend

## 🛠️ Technologies Used

* Node.js
* Express.js
* Socket.IO
* Chess.js
* EJS
* HTML
* CSS
* JavaScript

## 📂 Project Structure

```text
Real-Time-Chess-Game/
│
├── public/
│   ├── css/
│   └── js/
│
├── views/
│   └── index.ejs
│
├── app.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Princechatrola/Real-Time-Chess-Game.git
```

Move into the project:

```bash
cd Real-Time-Chess-Game
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
node app.js
```

If your project uses nodemon:

```bash
npm run dev
```

Then open:

```text
http://localhost:5000
```

## 🎮 How It Works

1. The Node.js server starts the application.
2. Express.js handles the web server.
3. Socket.IO establishes real-time communication between players.
4. Chess.js manages the chessboard and validates moves.
5. Players make moves through the browser.
6. Moves are sent through Socket.IO and synchronized with the other player.

## 🎯 Learning Objectives

This project helped me practice:

* Node.js backend development
* Express.js
* WebSocket communication
* Socket.IO
* Real-time applications
* JavaScript
* EJS
* Git and GitHub
* Game logic implementation

## 👨‍💻 Author

**Prince Chatrola**

GitHub: https://github.com/Princechatrola

## 📌 Future Improvements

* Player authentication
* Game rooms
* Chess timers
* Checkmate detection UI
* Draw and resignation functionality
* Game history
* Player statistics
* Online player matchmaking
* Deployment with a live server
