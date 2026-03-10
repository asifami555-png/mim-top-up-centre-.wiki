Welcome to the mim-top-up-centre- wiki!<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<title>MiM Top Up</title>
<link rel="stylesheet" href="style.css">

</head>

<body>

<header>

<h2>MiM Top Up</h2>

<nav>

<a href="#">Home</a>
<a href="#">Top Up</a>
<a href="#">Tutorial</a>
<a href="#">Contact</a>

</nav>

</header>

<section class="banner">

<h1>Free Fire Diamond Top Up</h1>
<p>Fast & Secure Top Up</p>

</section>

<section class="packages">

<div class="box">

<h3>100 Diamond</h3>

<p>90 BDT</p>

<button onclick="selectPack('100 Diamond')">Buy</button>

</div>

<div class="box">

<h3>310 Diamond</h3>

<p>270 BDT</p>

<button onclick="selectPack('310 Diamond')">Buy</button>

</div>

<div class="box">

<h3>520 Diamond</h3>

<p>430 BDT</p>

<button onclick="selectPack('520 Diamond')">Buy</button>

</div>

</section>

<section class="form">

<h2>Top Up Form</h2>

<input id="player" type="text" placeholder="Player ID">

<select id="pack">

<option>100 Diamond</option>
<option>310 Diamond</option>
<option>520 Diamond</option>

</select>

<select id="pay">

<option>bKash</option>
<option>Nagad</option>

</select>

<input type="text" placeholder="Transaction ID">

<button onclick="submitTopup()">Submit</button>

</section>

<script src="script.js"></script>

</body>
</html>
