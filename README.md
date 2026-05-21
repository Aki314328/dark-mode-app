<!DOCTYPE html>
<html>
<head>
  <title>Dark Mode</title>
</head>

<body>

<h1 id="title">My Website</h1>

<button onclick="darkMode()"> Dark Mode </button>
<button onclick="lightMode()"> Light Mode </button>

<script>

function darkMode() {

document.body.style.backgroundColor =
"darkblue";

document.body.style.color =
"white";

}

function lightMode () {

document.body.style.backgroundColor = "red";

document.body.style.color = "black";
}

</script>

</body>
</html>
