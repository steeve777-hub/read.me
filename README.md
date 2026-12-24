# read.me
normal webpage with three working functionalities
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial;
            background: #f4f4f4;
            color: black;
            transition: 0.3s;
        }

        header {
            background: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            display: flex;
            justify-content: center;
            gap: 25px;
            background: #555;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
        }

        .container {
            display: grid;
            grid-template-columns: 200px 1fr;
            min-height: 400px;
        }

        aside {
            background: #ddd;
            padding: 20px;
        }

        aside a {
            display: block;
            margin: 15px 0;
        }

        main {
            padding: 25px;
        }

        input {
            padding: 10px;
            margin: 10px 0;
            width: 70%;
        }

        button {
            padding: 10px 15px;
            background: #007bff;
            color: white;
            border: none;
            cursor: pointer;
            margin: 5px;
        }

        .cards {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .card {
            background: lightblue;
            padding: 35px;
            flex: 1;
            text-align: center;
        }

        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        /* Dark Mode */
        .dark {
            background: #222;
            color: white;
        }

        .dark aside {
            background: #444;
        }

        .dark .card {
            background: #555;
            color: white;
        }

        .dark input {
            background: #444;
            color: white;
        }

        @media(max-width:600px) {
            .container {
                grid-template-columns: 1fr;
            }

            .cards {
                flex-direction: column;
            }

            nav {
                flex-wrap: wrap;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Services</a>
    <a href="#">Contact</a>
</nav>

<div class="container">

    <aside>
        <h2>Sidebar</h2>
        <a href="#">Dashboard</a>
        <a href="#">Profile</a>
        <a href="#">Settings</a>
    </aside>

    <main>

        <h2>Welcome to My Website</h2>
        <p>Responsive website with working functionalities.</p>

        <hr><br>

        <!-- Functionality 1: Dark Mode -->
        <h3>1. Dark / Light Mode</h3>
        <button onclick="darkMode()">Change Theme</button>

        <br><br>

        <!-- Functionality 2: Add Task -->
        <h3>2. Add Your Task</h3>

        <input type="text" id="task"
        placeholder="Enter your task">

        <button onclick="addTask()">Add Task</button>

        <ul id="taskList"></ul>

        <br>

        <!-- Functionality 3: Search -->
        <h3>3. Search Cards</h3>

        <input type="text" id="search"
        placeholder="Search cards..."
        onkeyup="searchCard()">

        <div class="cards" id="cards">

            <div class="card">HTML</div>
            <div class="card">CSS</div>
            <div class="card">JavaScript</div>

        </div>

    </main>

</div>

<footer>
    <p>Copyright 2026</p>
</footer>

<script>

    // 1. Dark Mode
    function darkMode() {
        document.body.classList.toggle("dark");
    }

    // 2. Add Task
    function addTask() {

        let task = document.getElementById("task").value;

        if (task.trim() === "") {
            alert("Please enter a task");
            return;
        }

        let li = document.createElement("li");

        li.textContent = task;

        document.getElementById("taskList")
        .appendChild(li);

        document.getElementById("task").value = "";
    }

    // 3. Search Cards
    function searchCard() {

        let search = document.getElementById("search")
        .value.toLowerCase();

        let cards = document.querySelectorAll(".card");

        cards.forEach(function(card) {

            if (card.textContent.toLowerCase()
            .includes(search)) {

                card.style.display = "block";

            } else {

                card.style.display = "none";

            }

        });
    }

</script>

</body>
</html>
