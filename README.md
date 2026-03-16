<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Surpresa ❤️</title>

<style>

body{
margin:0;
font-family:Arial, sans-serif;
height:100vh;
display:flex;
align-items:center;
justify-content:center;
background:linear-gradient(135deg,#ff758c,#ff7eb3);
}

.card{
background:white;
padding:40px;
border-radius:20px;
text-align:center;
max-width:420px;
box-shadow:0 15px 30px rgba(0,0,0,0.2);
}

input{
padding:10px;
border-radius:8px;
border:1px solid #ccc;
margin-top:10px;
}

button{
margin-top:15px;
padding:10px 20px;
border:none;
border-radius:10px;
background:#ff4d6d;
color:white;
font-size:16px;
cursor:pointer;
}

#pagina2{
display:none;
height:100vh;
width:100%;
position:absolute;
top:0;
left:0;
background:linear-gradient(135deg,#ff9a9e,#fad0c4);
align-items:center;
justify-content:center;
flex-direction:column;
text-align:center;
}

#pagina2 h1{
color:white;
font-size:40px;
margin-bottom:20px;
}

.link{
background:white;
padding:12px 20px;
border-radius:10px;
text-decoration:none;
color:#ff4d6d;
font-weight:bold;
}

</style>

</head>

<body>

<!-- Página 1 -->
<div class="card" id="pagina1">

<h2>💌 Antes de ver seu presente…</h2>

<p><b>Qual a sua música de Anavitória?</b></p>

<input type="text" id="senha" placeholder="Digite a resposta">

<br>

<button onclick="verificar()">Desbloquear 💖</button>

</div>

<!-- Página 2 -->
<div id="pagina2">

<h1>🎁 Surpresa!</h1>

<a class="link" href="https://www.canva.com/design/DAHEI8pX2s4/IxtURZLphn61fFz4NeI11A/edit?utm_content=DAHEI8pX2s4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton" target="_blank">
Abrir seu presente ❤️
</a>

</div>

<script>

function verificar(){

let resposta = document.getElementById("senha").value.toLowerCase().trim();

if(resposta === "geleira do tempo"){
document.getElementById("pagina1").style.display="none";
document.getElementById("pagina2").style.display="flex";
}else{
alert("Hmm... não é essa 😅 tenta lembrar da música.");
}

}

</script>

</body>
</html>
