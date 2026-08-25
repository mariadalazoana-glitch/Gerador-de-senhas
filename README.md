# Gerador-de-senhas
‹!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale= 1.0">
  <title>Gerador de Senhas</title> 
  <link rel="stylesheet" href="style.css">


</head>
 <body>

  <div class="container">
   <h1>Gerador de Senhas</h1>

   <div class="senha-box">
    <input type="text" id="senha" readonly placeholder="Sua senha aqui">
    <button id="copiar"> Copiar</button>
</div>

<div class="opcao">
  ‹label> Tamanho: <input type="number" id="tamanho" value="12" min="4" max="32"></label>
</div>

<div class="opcao">
<label>Letras Maiúsculas <input type="checkbox" id="maiusculas" checked></label>
</div>

<div class="opcao">
 <label>Letras Minúsculas <input type="checkbox" id="minusculas" checked></label>
</div>

<div class="opcao">
 <label>Números <input type="checkbox" id="numeros" checked></label>
</div>

<div class="opcao">
 <label>Símbolos !@#$ <input type="checkbox" id="simbolos" checked></label>
</div>

<button id="gerar"> Gerar Senha</button>
<p class="forca" id="forca"></p>
</div>

<script src="script.js"></script>
</body>
</html>

