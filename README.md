# N
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Love Surprise</title>
<style>
  body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #ffe6f0;
    font-family: 'Segoe Script', 'Comic Sans MS', cursive, sans-serif;
    overflow: hidden;
  }

  .center {
    text-align: center;
  }

  .button {
    padding: 20px 40px;
    font-size: 22px;
    font-weight: bold;
    color: #ff3385;
    background: #fff;
    border: 3px solid #ff66b2;
    border-radius: 12px;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
    transition: transform 0.2s ease;
  }

  .button:hover {
    transform: scale(1.05);
  }

  .hidden {
    display: none;
  }

  .message {
    font-size: 28px;
    color: #ff3399;
    margin-bottom: 20px;
    animation: fadeIn 1s forwards;
  }

  @keyframes fadeIn {
    from {opacity:0;}
    to {opacity:1;}
  }

  .teddy img {
    width: 250px;
    margin-top: 20px;
    animation: bounce 1s infinite alternate;
  }

  @keyframes bounce {
    from { transform: translateY(0); }
    to { transform: translateY(-15px); }
  }

  .teddy-text {
    font-size: 28px;
    color: #ff0066;
    margin-top: 10px;
  }
</style>
</head>
<body>

<div class="center">
  <div class="button" id="pressBtn">Press</div>

  <div class="message hidden" id="message">Do you know?</div>

  <div class="teddy hidden" id="teddy">
    <img src="https://i.postimg.cc/wjvRjD2v/white-teddy.png" alt="Cute Teddy">
    <div class="teddy-text">Nando loves uh so much Avijeet ♥️</div>
  </div>
</div>

<script>
  const pressBtn = document.getElementById('pressBtn');
  const message = document.getElementById('message');
  const teddy = document.getElementById('teddy');
  let clickCount = 0;

  pressBtn.addEventListener('click', () => {
    clickCount++;
    if(clickCount === 1){
      pressBtn.classList.add('hidden');
      message.classList.remove('hidden');
    } else if(clickCount === 2){
      message.classList.add('hidden');
      teddy.classList.remove('hidden');
    }
  });
</script>

</body>
</html>
