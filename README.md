<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>T.I do Lucose</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#f4f4f4}
header{background:#1e90ff;color:#fff;padding:20px;text-align:center}
nav{background:#0f5fb3;padding:10px;text-align:center}
nav a{color:#fff;margin:0 10px;text-decoration:none;font-weight:bold}
.container{max-width:1100px;margin:20px auto;padding:20px;background:#fff;border-radius:10px}
h2{color:#1e90ff;margin-bottom:10px}
button{padding:10px 15px;border:none;border-radius:6px;background:#1e90ff;color:#fff;cursor:pointer}
button:hover{background:#0f5fb3}
input,select{padding:10px;width:100%;margin:5px 0}
.hidden{display:none}
footer{background:#222;color:#fff;text-align:center;padding:15px;margin-top:30px}
canvas{background:#fff;border:1px solid #ddd;border-radius:8px;margin:10px 0}
</style>
</head>
<body>

<header>
<h1>T.I do Lucose</h1>
<p>Plataforma educacional e tecnológica completa</p>
</header>

<nav>
<a href="#inicio">Início</a>
<a href="#login">Login</a>
<a href="#contato">Contato</a>
</nav>

<section class="container" id="inicio">
<h2>Bem-vindo</h2>
<p>Sistema completo com usuários, administradores, histórico, relatórios e gráficos.</p>
</section>

<section class="container" id="login">
<h2>🔐 Login</h2>
<input id="loginUser" placeholder="Usuário">
<input id="loginPass" type="password" placeholder="Senha">
<button onclick="login()">Entrar</button>
</section>

<section class="container hidden" id="areaUsuario">
<h2>👤 Área do Usuário</h2>
<p id="bemVindo"></p>
<button onclick="logout()">Sair</button>
</section>

<section class="container hidden" id="areaAdmin">
<h2>🛠️ Painel Administrativo</h2>

<h3>➕ Cadastrar Usuário</h3>
<input id="novoUser" placeholder="Usuário">
<input id="novoPass" type="password" placeholder="Senha">
<select id="novoTipo">
<option value="usuario">Usuário</option>
<option value="admin">Administrador</option>
</select>
<button onclick="cadastrarUsuario()">Cadastrar</button>

<h3>📜 Histórico de Acessos</h3>
<ul id="historico"></ul>
<button onclick="limparHistorico()">Limpar Histórico</button>

<h3>📊 Relatórios Gráficos</h3>
<button onclick="gerarGraficos()">Gerar Relatórios</button>
<canvas id="graficoTipos" width="400" height="200"></canvas>
</section>

<section class="container" id="contato">
<h2>📞 Contato</h2>
<p><strong>WhatsApp:</strong> +55 (66) 99249-3547</p>
<p><strong>Email:</strong> felipelramosdasilva@gmail.com</p>
</section>

<footer>
<p>© 2025 - T.I do Lucose | Plataforma Profissional</p>
</footer>

<script>
// BANCO LOCAL
let usuarios = JSON.parse(localStorage.getItem('usuarios')) || [
  {user:'admin', pass:'lucose123', tipo:'admin'}
];
let historico = JSON.parse(localStorage.getItem('historico')) || [];
let usuarioAtual = null;

function salvar(){
  localStorage.setItem('usuarios',JSON.stringify(usuarios));
  localStorage.setItem('historico',JSON.stringify(historico));
}

function registrarAcesso(msg){
  historico.push({msg, data:new Date()});
  salvar();
  mostrarHistorico();
}

function login(){
  const u = document.getElementById('loginUser').value;
  const p = document.getElementById('loginPass').value;
  const achou = usuarios.find(x => x.user === u && x.pass === p);
  if(!achou){
    alert('Usuário ou senha inválidos');
    return;
  }
  usuarioAtual = achou;
  registrarAcesso('Login ' + achou.tipo + ' (' + u + ')');
  atualizarTela(true);
}

function atualizarTela(logado){
  document.getElementById('login').classList.toggle('hidden', logado);
  document.getElementById('areaUsuario').classList.toggle('hidden', !logado);

  if(logado && usuarioAtual){
    document.getElementById('bemVindo').innerText = 'Bem-vindo, ' + usuarioAtual.user;
    document.getElementById('areaAdmin').classList.toggle('hidden', usuarioAtual.tipo !== 'admin');
  } else {
    document.getElementById('bemVindo').innerText = '';
    document.getElementById('areaAdmin').classList.add('hidden');
  }
}

function logout(){
  usuarioAtual = null;
  atualizarTela(false);
}

function cadastrarUsuario(){
  if(!usuarioAtual || usuarioAtual.tipo !== 'admin'){
    alert('Apenas administradores podem cadastrar usuários');
    return;
  }
  const u = document.getElementById('novoUser').value;
  const p = document.getElementById('novoPass').value;
  const t = document.getElementById('novoTipo').value;
  if(!u || !p){
    alert('Preencha todos os campos');
    return;
  }
  usuarios.push({user:u, pass:p, tipo:t});
  salvar();
  registrarAcesso('Cadastro ' + t + ' (' + u + ')');
  alert('Usuário cadastrado com sucesso');
}

function mostrarHistorico(){
  const ul = document.getElementById('historico');
  if(!ul) return;
  ul.innerHTML = '';
  historico.forEach(h => {
    const li = document.createElement('li');
    li.innerText = h.msg + ' - ' + new Date(h.data).toLocaleString();
    ul.appendChild(li);
  });
}

function limparHistorico(){
  historico = [];
  salvar();
  mostrarHistorico();
}

function gerarGraficos(){
  const tipos = {usuario:0, admin:0};
  historico.forEach(h => {
    if(h.msg.includes('usuario')) tipos.usuario++;
    if(h.msg.includes('admin')) tipos.admin++;
  });

  const canvas = document.getElementById('graficoTipos');
  if(!canvas) return;
  const c = canvas.get
