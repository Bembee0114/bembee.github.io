<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Нууц</title>
<style>
body {
  background: #ffeef3;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
  font-family: Arial, sans-serif;
  text-align: center;
}

#heart {
  font-size: 100px;
  cursor: pointer;
  transition: transform 0.3s;
}

#heart:hover {
  transform: scale(1.2);
}

#message {
  display: none;
  font-size: 22px;
  color: #ff4d88;
  margin-top: 20px;
  animation: fadeIn 1.5s ease-in-out;
}

@keyframes fadeIn {
  from {opacity: 0;}
  to {opacity: 1;}
}
</style>
</head>

<body>

<div>
  <div id="heart" onclick="showMessage()">❤️</div>
  <div id="message">
    Чи нууц оллоо 💌 <br><br>
    Тэр нууц нь... <br><br>
    Би чамд маш их хайртай. <br><br>
    Валентины баярын мэнд 🌸
  </div>
</div>

<script>
function showMessage() {
  document.getElementById("message").style.display = "block";
}
</script>

</body>
</html>
