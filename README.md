# Valentine
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Will You Be My Valentine?</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: pink;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    text-align: center;
  }

  .card {
    background: white;
    padding: 30px;
    border-radius: 20px;
    box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    width: 300px;
  }

  h1 {
    color: #ff4d6d;
  }

  button {
    padding: 12px 20px;
    font-size: 16px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    position: absolute;
  }

  #yes {
    background: #4CAF50;
    color: white;
    position: static;
    margin-right: 10px;
  }

  #no {
    background: #ff4d6d;
    color: white;
  }
</style>
</head>
<body>

<div class="card">
  <h1>Will you be my Valentine? 💕</h1>
  <p>You have no choice 😳</p>
  <button id="yes" onclick="yesClicked()">Yes 💖</button>
  <button id="no" onmouseover="moveNo()">No 😢</button>
</div>

<script>
  function moveNo() {
    const noBtn = document.getElementById("no");
    const x = Math.random() * 250;
    const y = Math.random() * 250;
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }

  function yesClicked() {
    document.body.innerHTML = `
      <div style="text-align:center;">
        <h1 style="color:#ff4d6d;">YAY! 💕</h1>
        <p>You just made me the happiest 😍</p>
      </div>
    `;
  }
</script>

</body>
</html>
