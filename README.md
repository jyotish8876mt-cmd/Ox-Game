
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OX Pro Game</title>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg,#141e30,#243b55);
  color: white;
  text-align: center;
  min-height: 100vh;
  padding: 25px 10px;
}
h1 {
  color: #00e5ff;
  font-size: 32px;
}
.status {
  font-size: 22px;
  margin: 20px;
}
.board {
  display: grid;
  grid-template-columns: repeat(3,90px);
  gap: 10px;
  justify-content: center;
}
.cell {
  width: 90px;
  height: 90px;
  background: white;
  color: #172554;
  border: none;
  border-radius: 12px;
  font-size: 42px;
  font-weight: bold;
  cursor: pointer;
}
.cell:active {
  background: #00e5ff;
}
button.reset {
  margin-top: 25px;
  padding: 14px 30px;
  border: none;
  border-radius: 25px;
  background: #00e5ff;
  color: #111;
  font-size: 18px;
  font-weight: bold;
}
</style>
</head>

<body>

<h1>🎮 OX PRO GAME</h1>
<p class="status" id="status">Player X की बारी</p>

<div class="board" id="board">
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
</div>

<button class="reset" onclick="resetGame()">
  New Game
</button>

<script>
let cells = document.querySelectorAll(".cell");
let statusText = document.getElementById("status");
let player = "X";
let gameOver = false;

let wins = [
 [0,1,2],[3,4,5],[6,7,8],
 [0,3,6],[1,4,7],[2,5,8],
 [0,4,8],[2,4,6]
];

cells.forEach((cell) => {
  cell.addEventListener("click", () => {
    if (cell.textContent !== "" || gameOver) return;

    cell.textContent = player;

    let won = wins.some(combo =>
      combo.every(i => cells[i].textContent === player)
    );

    if (won) {
      statusText.textContent = "🎉 Player " + player + " Winner!";
      gameOver = true;
    } else if ([...cells].every(c => c.textContent !== "")) {
      statusText.textContent = "🤝 Match Draw!";
      gameOver = true;
    } else {
      player = player === "X" ? "O" : "X";
      statusText.textContent = "Player " + player + " की बारी";
    }
  });
});

function resetGame() {
  cells.forEach(cell => cell.textContent = "");
  player = "X";
  gameOver = false;
  statusText.textContent = "Player X की बारी";
}
</script>

</body>
</html>
