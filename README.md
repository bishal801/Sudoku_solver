🧩 Sudoku Solver

A web-based Sudoku Puzzle Generator & Solver built with HTML, CSS, and JavaScript.
It fetches puzzles from an API and solves them using a backtracking algorithm.

✨ Features

🎲 Puzzle Generator – Fetches Sudoku puzzles from the Sugoku API

🧠 Solver – Uses the backtracking algorithm to find the solution

⚡ Instant Results – Solves puzzles in milliseconds

🎨 Clean UI – Color-coded Sudoku grid with hover effects

📱 Responsive – Works on desktop and mobile

🖼️ Demo

👉 (Add screenshot or a GIF of the app here)

📂 Project Structure
├── index.html     # Main UI (grid, buttons)
├── style.css      # Styles for the grid, header, buttons
├── script.js      # Fetch API + Backtracking Solver logic
└── README.md      # Documentation

🚀 Getting Started
1. Clone the repository
git clone https://github.com/your-username/sudoku-solver.git
cd sudoku-solver

2. Open the project

Simply open index.html in your browser. No installation needed!

🕹️ Usage

Click Get Puzzle → loads a Sudoku puzzle from the API.

Click Solve Puzzle → instantly solves the puzzle using backtracking.

Difficulty can be changed in script.js by editing:

xhrRequest.open('get', 'https://sugoku.onrender.com/board?difficulty=easy');


Allowed values: easy, medium, hard, random.

⚙️ How It Works

Grid Setup → 9×9 Sudoku grid created with HTML <div> elements, mapped into a 2D array in JS.

Fetching Puzzle → API returns a board as a 2D array, which is displayed on the grid.

Solving Puzzle → The backtracking algorithm tries filling each empty cell with numbers 1–9, checking row, column, and subgrid validity. If a number doesn’t fit, it backtracks and tries the next.

Result → Once solved, the grid updates instantly with the solution.

🛠️ Tech Stack

HTML5 – Grid structure & buttons

CSS3 – Styling (color-coded boxes, hover effects, responsive layout)

JavaScript (ES6) – Puzzle fetching & backtracking algorithm
