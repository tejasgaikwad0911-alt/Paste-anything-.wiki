Welcome to the Paste-anything- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Paste Anything</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
margin:0;
font-family:system-ui,Arial;
background:#0b1020;
color:white;
padding:15px;
}
h1{text-align:center;}
textarea{
width:100%;
height:220px;
padding:12px;
font-size:16px;
border-radius:10px;
border:none;
background:#111827;
color:white;
resize:none;
}
.btn{
width:100%;
margin-top:10px;
padding:12px;
font-size:16px;
border:none;
border-radius:10px;
font-weight:600;
cursor:pointer;
}
.save{background:#22c55e;color:black;}
.copy{background:#3b82f6;color:white;}
.clear{background:#ef4444;color:white;}
.download{background:#f59e0b;color:black;}
.info{
margin-top:8px;
font-size:13px;
opacity:0.8;
text-align:center;
}
nav{
display:flex;
gap:10px;
margin-bottom:10px;
}
nav a{
flex:1;
text-align:center;
padding:8px;
background:#1f2933;
border-radius:8px;
color:white;
text-decoration:none;
font-size:14px;
}
footer{
margin-top:15px;
text-align:center;
font-size:12px;
opacity:0.6;
}
</style>
</head>
<body>

<h1>Paste Anything</h1>

<nav>
<a href="about.html">About</a>
<a href="privacy.html">Privacy</a>
</nav>

<textarea id="text" placeholder="Paste anything here..."></textarea>

<button class="btn save" onclick="saveData()">Save</button>
<button class="btn copy" onclick="copyData()">Copy</button>
<button class="btn clear" onclick="clearData()">Clear</button>
<button class="btn download" onclick="downloadData()">Download</button>

<div class="info" id="count">Words: 0 | Characters: 0</div>

<footer>
Offline • No Login • No Data Collected
</footer>

<script>
const box = document.getElementById("text");
const count = document.getElementById("count");

box.value = localStorage.getItem("paste_data") || "";
updateCount();

box.addEventListener("input", updateCount);

function saveData(){
localStorage.setItem("paste_data", box.value);
alert("Saved Successfully");
}

function copyData(){
navigator.clipboard.writeText(box.value);
alert("Copied");
}

function clearData(){
box.value="";
localStorage.removeItem("paste_data");
updateCount();
}

function downloadData(){
const blob = new Blob([box.value], {type:"text/plain"});
const a = document.createElement("a");
a.href = URL.createObjectURL(blob);
a.download = "paste.txt";
a.click();
}

function updateCount(){
let text = box.value.trim();
let words = text ? text.split(/\s+/).length : 0;
count.innerText = `Words: ${words} | Characters: ${box.value.length}`;
}
</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>About</title>
<style>
body{
font-family:Arial;
background:#0b1020;
color:white;
padding:15px;
}
a{color:#3b82f6;}
</style>
</head>
<body>

<h2>About App</h2>
<p>
Paste Anything is a simple offline tool to save, copy and manage text.
No login, no tracking, no data collection.
</p>

<a href="index.html">⬅ Back</a>

</body>
</html><!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Privacy Policy</title>
<style>
body{
font-family:Arial;
background:#0b1020;
color:white;
padding:15px;
}
</style>
</head>
<body>

<h2>Privacy Policy</h2>

<p>
This app does not collect, store, or share any personal information.
All data is stored locally on the user's device only.
No login, no analytics, no ads tracking.
</p>

</body>
</html>