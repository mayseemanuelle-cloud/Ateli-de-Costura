<!DOCTYPE html>

<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ateliê - Cadastro</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="container">
<div class="login-card">
<header class="cabecalho">
<div class="manequim"></div>
<div class="logo">
<h2>Ateliê ♡</h2>
<p>Costura com carinho ♡</p>
<span class="sublinhado"></span>
</div>
</header>
<form class="formulario" id="formCadastro">
<h1>Cadastro</h1>
<label for="nome">Nome completo</label>
<input
type="text"
id="nome"
name="nome"
placeholder="Digite seu nome"
required
>
<label for="email">E-mail</label>
<input
type="email"
id="email"
name="email"
placeholder="Digite seu e-mail"
required
>
<label for="telefone">Telefone</label>
<input
type="tel"
id="telefone"
name="telefone"

placeholder="(00) 00000-0000"
required
>
<label for="senha">Senha</label>
<div class="campo-senha">
<input
type="password"
id="senha"
name="senha"
placeholder="Digite sua senha"
required
minlength="6"
>
<button type="button" onclick="mostrarSenha('senha', this)">◉</button>
</div>
<label for="confirmarSenha">Confirmar senha</label>
<div class="campo-senha">
<input
type="password"
id="confirmarSenha"
name="confirmarSenha"
placeholder="Confirme sua senha"
required
minlength="6"
>
<button type="button" onclick="mostrarSenha('confirmarSenha',

this)">◉</button>
</div>
<button type="submit" class="botao-entrar">
Cadastrar
</button>
<div class="divisoria"></div>
<p class="pergunta">Já tem uma conta?</p>
<a href="login.html" class="cadastrar">
Voltar ao login
</a>
<p id="mensagem" style="text-align: center; margin-top: 15px;"></p>
</form>
</div>
</main>

<script>
function mostrarSenha(id, botao) {
const campo = document.getElementById(id);
if (campo.type === "password") {
campo.type = "text";
} else {
campo.type = "password";
}
}
const formulario = document.getElementById("formCadastro");
formulario.addEventListener("submit", function(event) {
event.preventDefault();
const senha = document.getElementById("senha").value;
const confirmarSenha = document.getElementById("confirmarSenha").value;
const mensagem = document.getElementById("mensagem");
if (senha !== confirmarSenha) {
mensagem.style.color = "red";
mensagem.textContent = "As senhas não coincidem.";
return;
}
mensagem.style.color = "#70416f";
mensagem.textContent = "Cadastro demonstrativo realizado!";
});
</script>
</body>
</html>
