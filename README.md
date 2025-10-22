<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simple Student Portal</title>
<style>
  body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f4f4; }
  header { background: #4CAF50; color: white; padding: 10px; text-align: center; }
  #dashboard, #chat, #assignments, #materials { display: none; padding: 10px; }
  nav button { margin: 5px; padding: 8px 12px; }
  input, select, button { display: block; margin: 8px 0; padding: 8px; }
  .chat-message { padding: 5px; border-bottom: 1px solid #ddd; }
</style>
</head>
<body>
<header>
  <h1>Student Portal</h1>
</header>
<main>
  <section id="login-section">
    <h2>Login</h2>
    <input type="text" id="username" placeholder="Username">
    <select id="role">
      <option value="student">Student</option>
      <option value="lecturer">Lecturer</option>
    </select>
    <button onclick="login()">Login</button>
  </section>

  <section id="dashboard">
    <h2 id="welcome"></h2>
    <nav>
      <button onclick="showSection('assignments')">Assignments</button>
      <button onclick="showSection('materials')">Materials</button>
      <button onclick="showSection('chat')">Chat</button>
      <button onclick="logout()">Logout</button>
    </nav>

```
<div id="assignments">
  <h3>Assignments</h3>
  <ul id="assignment-list"></ul>
</div>

<div id="materials">
  <h3>Materials</h3>
  <ul id="material-list"></ul>
</div>

<div id="chat">
  <h3>Chat</h3>
  <div id="chat-box" style="border:1px solid #ccc; padding:5px; height:150px; overflow-y:scroll;"></div>
  <input type="text" id="chat-input" placeholder="Type message...">
  <button onclick="sendMessage()">Send</button>
</div>
```

  </section>
</main>
<script>
let currentUser = '';
let currentRole = '';

function login() {
const username = document.getElementById('username').value;
const role = document.getElementById('role').value;
if (!username) { alert('Enter username'); return; }
currentUser = username;
currentRole = role;
document.getElementById('login-section').style.display = 'none';
document.getElementById('dashboard').style.display = 'block';
document.getElementById('welcome').innerText = `Welcome, ${currentUser} (${currentRole})`;
loadAssignments();
loadMaterials();
}

function logout() {
currentUser = '';
currentRole = '';
document.getElementById('dashboard').style.display = 'none';
document.getElementById('login-section').style.display = 'block';
}

function showSection(section) {
['assignments','materials','chat'].forEach(s => document.getElementById(s).style.display = 'none');
document.getElementById(section).style.display = 'block';
}

function loadAssignments() {
const list = document.getElementById('assignment-list');
list.innerHTML = '<li>Math Homework</li><li>Science Project</li><li>History Essay</li>';
}

function loadMaterials() {
const list = document.getElementById('material-list');
list.innerHTML = '<li>Math Notes</li><li>Science Slides</li><li>History PDF</li>';
}

function sendMessage() {
const msgInput = document.getElementById('chat-input');
const msg = msgInput.value;
if (!msg) return;
const chatBox = document.getElementById('chat-box');
const newMsg = document.createElement('div');
newMsg.className = 'chat-message';
newMsg.innerText = `${currentUser}: ${msg}`;
chatBox.appendChild(newMsg);
msgInput.value = '';
chatBox.scrollTop = chatBox.scrollHeight;
} </script>

</body>
</html>
