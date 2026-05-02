<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nangwanda Football Club</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #0b1f3a;
    color: white;
}

header {
    text-align: center;
    padding: 20px;
    background: #06142b;
}

header img {
    width: 100px;
}

nav {
    background: #102c57;
    padding: 10px;
    text-align: center;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
}

section {
    padding: 30px;
    text-align: center;
}

.box {
    background: #102c57;
    margin: 10px auto;
    padding: 15px;
    border-radius: 10px;
    width: 300px;
}

button {
    padding: 10px;
    margin-top: 10px;
    background: #00ffcc;
    border: none;
    cursor: pointer;
}

input {
    padding: 8px;
    margin: 5px;
    width: 80%;
}

#adminPanel {
    display: none;
    background: #06142b;
    padding: 20px;
}

</style>
</head>

<body>

<header>
    <img src="https://via.placeholder.com/100" id="logo">
    <h1>Nangwanda Football Club</h1>
</header>

<nav>
    <a href="#live">Live Scores</a>
    <a href="#results">Results</a>
    <a href="#admin">Admin</a>
</nav>

<section id="live">
    <h2>Live Scores</h2>
    <div class="box" id="liveScore">No live match</div>
</section>

<section id="results">
    <h2>Match Results</h2>
    <div id="resultsList"></div>
</section>

<section id="admin">
    <h2>Admin Login</h2>
    <input type="password" id="password" placeholder="Enter password">
    <br>
    <button onclick="login()">Login</button>

    <div id="adminPanel">
        <h3>Update Live Score</h3>
        <input id="liveInput" placeholder="e.g Nangwanda 2 - 1 City">
        <button onclick="updateLive()">Update</button>

        <h3>Add Match Result</h3>
        <input id="resultInput" placeholder="e.g Nangwanda 3 - 0 United">
        <button onclick="addResult()">Add Result</button>

        <h3>Change Logo</h3>
        <input id="logoInput" placeholder="Paste image URL">
        <button onclick="changeLogo()">Update Logo</button>
    </div>
</section>

<script>
// Load saved data
document.getElementById("liveScore").innerText =
    localStorage.getItem("live") || "No live match";

let results = JSON.parse(localStorage.getItem("results")) || [];
displayResults();

function displayResults() {
    let container = document.getElementById("resultsList");
    container.innerHTML = "";
    results.forEach(r => {
        let div = document.createElement("div");
        div.className = "box";
        div.innerText = r;
        container.appendChild(div);
    });
}

// Admin login
function login() {
    let pass = document.getElementById("password").value;
    if (pass === "admin123") {
        document.getElementById("adminPanel").style.display = "block";
        alert("Logged in!");
    } else {
        alert("Wrong password");
    }
}

// Update live score
function updateLive() {
    let value = document.getElementById("liveInput").value;
    localStorage.setItem("live", value);
    document.getElementById("liveScore").innerText = value;
}

// Add result
function addResult() {
    let value = document.getElementById("resultInput").value;
    results.push(value);
    localStorage.setItem("results", JSON.stringify(results));
    displayResults();
}

// Change logo
function changeLogo() {
    let url = document.getElementById("logoInput").value;
    document.getElementById("logo").src = url;
    localStorage.setItem("logo", url);
}

// Load saved logo
let savedLogo = localStorage.getItem("logo");
if (savedLogo) {
    document.getElementById("logo").src = savedLogo;
}

</script>

</body>
</html>
