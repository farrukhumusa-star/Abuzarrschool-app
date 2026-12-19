<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Abu Zarril Gifari Model Schools Minna</title>

<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#145c37">

<style>
:root {
--green:#145c37;
--dark:#092f20;
--brown:#75472b;
--carton:#d8b98b;
--ash:#e8e9e8;
--gold:#d5aa48;
--white:#fff;
--black:#171717;
}

* {
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body {
background:linear-gradient(135deg,#f5ead8,#e8eee9,#eee);
color:var(--black);
}

header {
background:linear-gradient(120deg,#092f20,#145c37,#75472b);
background-size:300% 300%;
animation:gradient 10s infinite;
color:white;
text-align:center;
padding:30px 15px;
border-bottom:6px solid var(--gold);
}

@keyframes gradient {
0% {background-position:0% 50%}
50% {background-position:100% 50%}
100% {background-position:0% 50%}
}

.logo {
width:90px;
height:90px;
border-radius:50%;
background:var(--carton);
border:4px solid var(--gold);
color:var(--green);
display:grid;
place-items:center;
font-size:30px;
font-weight:bold;
margin:0 auto 15px;
animation:pulse 3s infinite;
}

@keyframes pulse {
50% {transform:scale(1.08)}
}

header h1 {
font-size:22px;
line-height:1.5;
}

.arabic {
font-size:26px;
color:#ffe0a0;
margin:12px;
direction:rtl;
}

header p {
margin:8px;
font-size:14px;
}

.language {
padding:12px;
border-radius:20px;
margin-top:12px;
border:2px solid var(--gold);
}

.container {
max-width:1100px;
margin:auto;
padding:20px 15px;
}

.welcome {
background:linear-gradient(120deg,white,#f5ead8);
padding:25px;
border-radius:18px;
box-shadow:0 8px 25px #0002;
border-left:6px solid var(--green);
margin-bottom:25px;
}

.welcome h2 {
color:var(--green);
margin-bottom:10px;
}

.welcome p {
line-height:1.8;
}

.section-title {
background:linear-gradient(90deg,#dcefe1,#f5ead8);
color:var(--green);
padding:14px;
margin:25px 0 15px;
border-left:5px solid var(--gold);
border-radius:8px;
}

.grid {
display:grid;
grid-template-columns:repeat(2,1fr);
gap:14px;
}

.card {
background:white;
padding:22px 10px;
border-radius:16px;
text-align:center;
box-shadow:0 5px 18px #0002;
border-bottom:5px solid var(--green);
cursor:pointer;
transition:.3s;
animation:appear .7s;
}

.card:nth-child(even) {
border-bottom-color:var(--brown);
}

.card:hover {
transform:translateY(-7px);
box-shadow:0 12px 25px #0003;
}

.icon {
font-size:35px;
margin-bottom:12px;
}

.card h3 {
font-size:14px;
color:var(--green);
}

.card p {
font-size:12px;
color:#666;
margin-top:8px;
}

@keyframes appear {
from {opacity:0;transform:translateY(20px)}
to {opacity:1;transform:translateY(0)}
}

.panel {
display:none;
background:white;
padding:22px;
margin-top:22px;
border-radius:16px;
box-shadow:0 8px 25px #0002;
border-top:5px solid var(--green);
animation:appear .5s;
}

.panel h2 {
color:var(--green);
margin-bottom:15px;
}

.panel h3 {
color:var(--brown);
margin:18px 0 10px;
}

.panel p {
line-height:1.8;
}

input,select,textarea {
width:100%;
padding:14px;
margin:9px 0;
border:1px solid #ccc;
border-radius:9px;
font-size:14px;
background:white;
}

textarea {
min-height:90px;
}

.btn {
background:linear-gradient(120deg,#145c37,#092f20);
color:white;
padding:13px 20px;
border:0;
border-radius:25px;
margin:8px 4px;
cursor:pointer;
font-weight:bold;
transition:.3s;
}

.btn:hover {
background:linear-gradient(120deg,#75472b,#452718);
transform:translateY(-3px);
}

.back {
background:linear-gradient(120deg,#75472b,#452718);
}

.item {
background:#f5ead8;
padding:15px;
margin:12px 0;
border-radius:10px;
border-left:5px solid var(--brown);
}

.bank {
background:#e0f1e4;
padding:18px;
border:2px dashed var(--green);
border-radius:12px;
line-height:2;
overflow-wrap:anywhere;
}

footer {
background:linear-gradient(120deg,#171717,#092f20,#75472b);
color:white;
text-align:center;
padding:30px 12px;
margin-top:40px;
line-height:2;
border-top:5px solid var(--gold);
}

.footer-arabic {
font-size:23px;
color:#ffe0a0;
direction:rtl;
}

@media(min-width:600px) {
.grid {grid-template-columns:repeat(3,1fr)}
header h1 {font-size:28px}
}

@media(min-width:900px) {
.grid {grid-template-columns:repeat(4,1fr)}
}
</style>
</head>

<body>

<header>

<div class="logo">AZ</div>

<h1>ABU ZARRIL GIFARI MODEL SCHOOLS MINNA</h1>

<div class="arabic">
مدارس أبي ذر الغفاري النموذجية
</div>

<p>QUALITY ISLAMIC & WESTERN EDUCATION</p>
<p>KNOWLEDGE • DISCIPLINE • EXCELLENCE</p>

<select class="language" onchange="changeLanguage(this.value)">
<option value="en">English</option>
<option value="ha">Hausa</option>
<option value="ar">العربية</option>
</select>

</header>

<div class="container">

<div class="welcome">
<h2 id="welcomeTitle">Welcome to Our School Application</h2>
<p id="welcomeText">
Welcome to Abu Zarril Gifari Model Schools Minna.
Learn, communicate and access school information in one place.
</p>
</div>

<h2 class="section-title">👥 ACCOUNT PORTALS</h2>

<div class="grid">

<div class="card" onclick="openPanel('admin')">
<div class="icon">👨‍💼</div>
<h3>Administrator</h3>
<p>School Management</p>
</div>

<div class="card" onclick="openPanel('staff')">
<div class="icon">👩‍🏫</div>
<h3>Staff Portal</h3>
<p>Teachers and Departments</p>
</div>

<div class="card" onclick="openPanel('parents')">
<div class="icon">👨‍👩‍👧</div>
<h3>Parents Portal</h3>
<p>Parents and Guardians</p>
</div>

<div class="card" onclick="openPanel('students')">
<div class="icon">🎓</div>
<h3>Students Portal</h3>
<p>Students Learning Area</p>
</div>

</div>

<h2 class="section-title">🏫 SCHOOL SERVICES</h2>

<div class="grid">

<div class="card" onclick="openPanel('registration')">
<div class="icon">📝</div>
<h3>Admission & Registration</h3>
<p>New Student Registration</p>
</div>

<div class="card" onclick="openPanel('fees')">
<div class="icon">💳</div>
<h3>School Fees</h3>
<p>Payment Information</p>
</div>

<div class="card" onclick="openPanel('news')">
<div class="icon">📢</div>
<h3>News & Announcements</h3>
<p>School Information</p>
</div>

<div class="card" onclick="openPanel('books')">
<div class="icon">📚</div>
<h3>Textbooks</h3>
<p>Learning Materials</p>
</div>

<div class="card" onclick="openPanel('quiz')">
<div class="icon">🧠</div>
<h3>Quiz & Practice</h3>
<p>Test Your Knowledge</p>
</div>

<div class="card" onclick="openPanel('exam')">
<div class="icon">📝</div>
<h3>Examinations</h3>
<p>Exams and Results</p>
</div>

<div class="card" onclick="openPanel('islamic')">
<div class="icon">🕌</div>
<h3>Islamic Education</h3>
<p>Islamiyya and Tahfeez</p>
</div>

<div class="card" onclick="openPanel('games')">
<div class="icon">🎮</div>
<h3>Educational Games</h3>
<p>Learn and Play</p>
</div>

</div>

<!-- ADMIN -->

<div class="panel" id="admin">
<button class="btn back" onclick="goHome()">← Back</button>
<h2>Administrator Portal</h2>

<div class="item">Student Management</div>
<div class="item">Staff Management</div>
<div class="item">School Fees Records</div>
<div class="item">Examination Management</div>
<div class="item">Attendance Records</div>
<div class="item">Announcements Management</div>

<p>Administrator management requires a secure database and authorized login.</p>
</div>

<!-- STAFF -->

<div class="panel" id="staff">
<button class="btn back" onclick="goHome()">← Back</button>
<h2>Staff Portal</h2>

<select>
<option>Select Department</option>
<option>Administration</option>
<option>Nursery</option>
<option>Primary</option>
<option>Junior Secondary</option>
<option>Islamiyya</option>
<option>Tahfeez</option>
</select>

<input placeholder="Staff ID">
<input type="password" placeholder="Password">

<button class="btn" onclick="demoLogin()">Login</button>
</div>

<!-- PARENTS -->

<div class="panel" id="parents">
<button class="btn back" onclick="goHome()">← Back</button>
<h2>Parents Portal</h2>

<input placeholder="Parent Phone Number">
<input placeholder="Student Admission Number">
<input type="password" placeholder="Password">

<button class="
