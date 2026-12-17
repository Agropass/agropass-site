<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AgroPass – Passaporte digital de máquinas agrícolas</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{--verde:#1f6b3a;--verde2:#2e8b4f;--claro:#eef5ea;--terra:#8a5a2b;--texto:#1d2a20;--cinza:#6b776e;--borda:#d5ded3;--bg:#f7f9f5;--ouro:#c9962b;--prata:#8b96a0;--bronze:#a8683a}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:var(--bg);color:var(--texto);line-height:1.5}
header{background:var(--verde);color:#fff;padding:14px 20px;display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between}
.logo{font-weight:800;font-size:1.3rem;letter-spacing:.3px}
.logo span{color:#bfe3a8}
.user{display:flex;gap:10px;align-items:center;font-size:.95rem}
.user button{background:transparent;border:1.5px solid #ffffff88;color:#fff;padding:6px 14px;border-radius:999px;font-size:.9rem;cursor:pointer}
main{max-width:980px;margin:0 auto;padding:20px 16px 60px}
.hero{background:var(--claro);border:1px solid var(--borda);border-radius:14px;padding:18px 20px;margin-bottom:20px}
.hero h1{margin:0 0 6px;font-size:1.4rem}
.hero p{margin:0;color:var(--cinza)}
.card{background:#fff;border:1px solid var(--borda);border-radius:14px;padding:18px;margin-bottom:16px}
.card h2{margin:0 0 12px;font-size:1.1rem}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
label{display:block;font-size:.85rem;color:var(--cinza);margin-bottom:4px}
input,select,textarea{width:100%;padding:10px;border:1.5px solid var(--borda);border-radius:9px;font-size:1rem;font-family:inherit;background:#fff}
input:focus,select:focus,textarea:focus{outline:2px solid var(--verde2);border-color:var(--verde2)}
button.btn{background:var(--verde);color:#fff;border:0;padding:11px 18px;border-radius:9px;font-size:1rem;cursor:pointer;font-weight:600}
button.btn:hover{background:var(--verde2)}
button.btn:disabled{opacity:.6;cursor:wait}
button.sec{background:#fff;color:var(--verde);border:1.5px solid var(--verde)}
button.mini{background:none;border:0;color:#b3382c;cursor:pointer;font-size:.85rem}
button.link{background:none;border:0;color:var(--verde);cursor:pointer;font-size:.9rem;text-decoration:underline;padding:0}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.maq{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:12px;border:1px solid var(--borda);border-radius:10px;margin-bottom:8px;cursor:pointer;background:#fff}
.maq:hover{border-color:var(--verde2);background:var(--claro)}
.maq b{display:block}
.maq small{color:var(--cinza)}
.selo{display:inline-block;padding:4px 12px;border-radius:999px;color:#fff;font-weight:700;font-size:.85rem}
.selo.Ouro{background:var(--ouro)}.selo.Prata{background:var(--prata)}.selo.Bronze{background:var(--bronze)}.selo.Sem{background:#aab3ac}
.check{display:flex;gap:10px;align-items:flex-start;padding:8px 0;border-bottom:1px dashed var(--borda)}
.check input{width:20px;height:20px;margin-top:2px;flex:none}
.bar{height:12px;background:#e3eadf;border-radius:99px;overflow:hidden;margin:6px 0}
.bar div{height:100%;background:var(--verde2)}
.hist{border-left:3px solid var(--verde2);padding:4px 0 4px 12px;margin:0 0 12px}
.hist small{color:var(--cinza)}
.preco{font-size:1.6rem;font-weight:800;color:var(--terra)}
.aviso{font-size:.82rem;color:var(--cinza)}
.vazio{color:var(--cinza);text-align:center;padding:14px}
.hide{display:none!important}
#qr svg{max-width:180px;height:auto}
.auth{max-width:420px;margin:10px auto}
.tabs{display:flex;border-bottom:2px solid var(--borda);margin-bottom:16px}
.tabs button{flex:1;background:none;border:0;padding:10px;font-size:1rem;cursor:pointer;color:var(--cinza);border-bottom:3px solid transparent;margin-bottom:-2px}
.tabs button.on{color:var(--verde);font-weight:700;border-bottom-color:var(--verde)}
.campo{margin-bottom:12px}
.escolha{display:flex;gap:10px}
.escolha label{flex:1;border:1.5px solid var(--borda);border-radius:10px;padding:12px;text-align:center;cursor:pointer;color:var(--texto);font-size:1rem;margin:0}
.escolha input{display:none}
.escolha input:checked+span{color:var(--verde);font-weight:700}
.escolha label:has(input:checked){border-color:var(--verde);background:var(--claro)}
.msg{padding:10px 12px;border-radius:9px;margin-bottom:12px;font-size:.92rem}
.msg.erro{background:#fbe9e7;color:#9b2c1f}
.msg.ok{background:var(--claro);color:var(--verde)}
footer{text-align:center;color:var(--cinza);font-size:.8rem;padding:20px}
.fotos{display:flex;gap:8px;flex-wrap:wrap;margin-top:6px}
.fotos img,.slot img{width:84px;height:84px;object-fit:cover;border-radius:8px;border:1px solid var(--borda);display:block}
.slot img{width:100%;height:150px}
.doc{display:inline-block;padding:8px 10px;border:1px solid var(--borda);border-radius:8px;font-size:.85rem;color:var(--verde);text-decoration:none}
.semfoto{height:150px;border:1.5px dashed var(--borda);border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--cinza);font-size:.9rem}
label.arq{display:inline-block;padding:8px 14px;border-radius:9px;border:1.5px solid var(--verde);color:var(--verde);font-weight:600;cursor:pointer;font-size:.9rem;margin:8px 0 0;background:#fff}
label.arq input{display:none}
.tag{display:inline-block;background:#e6f0fb;color:#1f4e7a;border-radius:6px;padding:2px 8px;font-size:.8rem;font-weight:600;margin-top:4px}
.hist.of{border-left-color:#2f6fae}
.pm{display:flex;gap:10px;align-items:flex-start;padding:10px 0;border-bottom:1px dashed var(--borda)}
.pm .bola{flex:none;width:14px;height:14px;border-radius:50%;margin-top:5px}
.pm .VERMELHO{background:#c0392b}.pm .AMARELO{background:#e0a800}.pm .VERDE{background:var(--verde2)}.pm .SEM{background:#aab3ac}
.pm b{display:block;font-size:.98rem}
.pm small{color:var(--cinza);display:block}
.pmres{display:flex;gap:14px;flex-wrap:wrap;font-size:.9rem;margin:4px 0 8px}
.tag.conf{background:#fff3d6;color:#7a5410}
.pmitens{border:1px solid var(--borda);border-radius:10px;padding:10px 12px;margin-bottom:12px;background:var(--claro)}
.pmitens label{display:flex;gap:8px;align-items:flex-start;color:var(--texto);font-size:.92rem;margin:4px 0}
.pmitens input{width:18px;height:18px;flex:none;margin-top:2px}
.cot{border:1px solid var(--borda);border-radius:10px;padding:10px 12px;margin-bottom:8px}
.cot b{display:block}
.cot small{color:var(--cinza);display:block}
.tag.st-novo{background:#eef0f2;color:#44505a}.tag.st-enviado{background:#e6f0fb;color:#1f4e7a}.tag.st-cotado{background:#fff3d6;color:#7a5410}.tag.st-fechado{background:var(--claro);color:var(--verde)}.tag.st-cancelado{background:#fbe9e7;color:#9b2c1f}
.cobs label{display:flex;gap:8px;align-items:flex-start;color:var(--texto);font-size:.95rem;margin:4px 0}
.cobs input{width:18px;height:18px;flex:none;margin-top:2px}
.tag.seg-ok{background:var(--claro);color:var(--verde)}.tag.seg-aviso{background:#fff3d6;color:#7a5410}.tag.seg-venc,.tag.seg-sem{background:#fbe9e7;color:#9b2c1f}
.frota{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin-bottom:14px}
.frota div{background:var(--claro);border:1px solid var(--borda);border-radius:10px;padding:10px 12px}
.frota b{display:block;font-size:1.5rem;line-height:1.1}
.frota small{color:var(--cinza)}
.frota .alerta{background:#fff8e6;border-color:#f0d9a0}
</style>
</head>
<body>
<header>
  <div class="logo">Agro<span>Pass</span></div>
  <div id="userBox" class="user hide"><span id="userNome"></span><button onclick="sair()">Sair</button></div>
</header>

<main>
<div id="carregando" class="vazio">Carregando…</div>

<!-- ============ ENTRAR / CADASTRO ============ -->
<section id="auth" class="hide">
  <div class="hero">
    <h1>Bem-vindo ao AgroPass</h1>
    <p>O passaporte digital da máquina agrícola. Entre ou crie sua conta grátis.</p>
  </div>
  <div class="card auth">
    <div class="tabs">
      <button id="tEntrar" class="on" onclick="telaAuth('entrar')">Entrar</button>
      <button id="tCadastro" onclick="telaAuth('cadastro')">Criar conta</button>
    </div>
    <div id="authMsg"></div>

    <form id="fEntrar" onsubmit="entrar(event)">
      <div class="campo"><label>E-mail</label><input id="eEmail" type="email" required autocomplete="email"></div>
      <div class="campo"><label>Senha</label><input id="eSenha" type="password" required autocomplete="current-password"></div>
      <button class="btn" style="width:100%" type="submit">Entrar</button>
      <p style="text-align:center;margin:12px 0 0"><button type="button" class="link" onclick="telaAuth('esqueci')">Esqueci minha senha</button></p>
    </form>

    <form id="fCadastro" class="hide" onsubmit="cadastrar(event)">
      <div class="campo"><label>Eu sou</label>
        <div class="escolha">
          <label><input type="radio" name="cTipo" value="agricultor" checked><span>🚜 Agricultor</span></label>
          <label><input type="radio" name="cTipo" value="comprador"><span>🔍 Comprador</span></label>
          <label><input type="radio" name="cTipo" value="oficina"><span>🔧 Oficina</span></label>
        </div>
      </div>
      <div class="campo"><label>Nome</label><input id="cNome" required autocomplete="name"></div>
      <div class="campo"><label>E-mail</label><input id="cEmail" type="email" required autocomplete="email"></div>
      <div class="campo"><label>Senha (mínimo 6 caracteres)</label><input id="cSenha" type="password" minlength="6" required autocomplete="new-password"></div>
      <button class="btn" style="width:100%" type="submit">Criar conta</button>
    </form>

    <form id="fEsqueci" class="hide" onsubmit="esqueci(event)">
      <p class="aviso" style="margin-top:0">Digite seu e-mail. Vamos mandar um link para você criar uma senha nova.</p>
      <div class="campo"><label>E-mail</label><input id="rEmail" type="email" required></div>
      <button class="btn" style="width:100%" type="submit">Enviar link</button>
      <p style="text-align:center;margin:12px 0 0"><button type="button" class="link" onclick="telaAuth('entrar')">Voltar</button></p>
    </form>

    <form id="fNovaSenha" class="hide" onsubmit="salvarNovaSenha(event)">
      <div class="campo"><label>Nova senha (mínimo 6 caracteres)</label><input id="nSenha" type="password" minlength="6" required autocomplete="new-password"></div>
      <button class="btn" style="width:100%" type="submit">Salvar nova senha</button>
    </form>
  </div>
</section>

<!-- ============ COMPLETAR PERFIL (contas criadas pelo painel) ============ -->
<section id="perfil" class="hide">
  <div class="card auth">
    <h2>Complete seu cadastro</h2>
    <form onsubmit="salvarPerfil(event)">
      <div class="campo"><label>Eu sou</label>
        <div class="escolha">
          <label><input type="radio" name="pTipo" value="agricultor" checked><span>🚜 Agricultor</span></label>
          <label><input type="radio" name="pTipo" value="comprador"><span>🔍 Comprador</span></label>
          <label><input type="radio" name="pTipo" value="oficina"><span>🔧 Oficina</span></label>
        </div>
      </div>
      <div class="campo"><label>Nome</label><input id="pNome" required></div>
      <button class="btn" style="width:100%" type="submit">Continuar</button>
    </form>
  </div>
</section>

<!-- ============ AGRICULTOR ============ -->
<section id="agricultor" class="hide">
  <div class="hero">
    <h1>Passaporte digital da sua máquina</h1>
    <p>Registre revisões e trocas de peças, faça a checagem do trator e ganhe um selo de qualidade que valoriza a máquina na hora da venda.</p>
  </div>

  <div id="lista">
    <div class="card">
      <h2>Minhas máquinas</h2>
      <div id="frota"></div>
      <div id="maquinas"></div>
      <button class="btn" onclick="mostrarForm()">+ Cadastrar máquina</button>
    </div>
  </div>

  <div id="formMaq" class="card hide">
    <h2>Nova máquina</h2>
    <form onsubmit="salvarMaquina(event)">
      <div class="grid">
        <div><label>Tipo</label>
          <select id="tipo"><option>Trator</option><option>Pulverizador</option><option>Colheitadeira</option></select></div>
        <div><label>Marca</label><input id="marca" required placeholder="Ex.: John Deere"></div>
        <div><label>Modelo</label><input id="modelo" required placeholder="Ex.: 6110J"></div>
        <div><label>Ano (2020 em diante)</label><input id="ano" type="number" min="2020" max="2030" required></div>
        <div><label>Nº do chassi</label><input id="serie" required placeholder="Ex.: 1RW6110JXMD123456" style="text-transform:uppercase"></div>
        <div><label>Horas de uso</label><input id="horas" type="number" min="0" required></div>
        <div><label>Preço aproximado (R$)</label><input id="preco" type="number" min="0" placeholder="Opcional"></div>
      </div>
      <p class="aviso">O número do chassi vira o código do passaporte: o comprador digita o chassi para ver o histórico da máquina. Confira com cuidado, ele não pode ser trocado depois.</p>
      <p class="aviso">O preço é apenas uma referência para o comprador. Não é preço fixo e pode ser negociado.</p>
      <div class="row"><button class="btn" type="submit">Salvar</button>
      <button class="btn sec" type="button" onclick="voltar()">Cancelar</button></div>
    </form>
  </div>

  <div id="detalhe" class="hide"></div>
</section>

<!-- ============ COMPRADOR ============ -->
<section id="comprador" class="hide">
  <div class="hero">
    <h1>Verifique a máquina antes de comprar</h1>
    <p>Digite o número do chassi da máquina (ou leia o QR Code) para ver o histórico de manutenção e o selo de qualidade.</p>
  </div>
  <div class="card">
    <div class="row">
      <input id="codigo" placeholder="Nº do chassi" style="flex:1;min-width:200px;text-transform:uppercase">
      <button class="btn" onclick="buscar()">Verificar</button>
    </div>
  </div>
  <div id="resultado"></div>
</section>

<!-- ============ OFICINA PARCEIRA ============ -->
<section id="oficina" class="hide">
  <div class="hero">
    <h1>Área da oficina parceira</h1>
    <p>Digite o chassi da máquina que você atendeu e lance o serviço no passaporte. O registro aparece para o comprador como "lançado pela oficina".</p>
  </div>
  <div id="ofAviso"></div>
  <div class="card">
    <div class="row">
      <input id="ofCodigo" placeholder="Nº do chassi" style="flex:1;min-width:200px;text-transform:uppercase">
      <button class="btn" onclick="buscarOf()">Buscar</button>
    </div>
  </div>
  <div id="ofResultado"></div>
</section>
</main>

<footer>AgroPass · Passaporte digital para máquinas agrícolas</footer>

<script>
// ===== Ligação com o Supabase =====
// Cole aqui a URL e a chave publishable do projeto "Agropass piloto" (Supabase > Project Settings > API)
var SUPABASE_URL = "https://uhyeilbxbnplcmnhbhcd.supabase.co";
var SUPABASE_KEY = "sb_publishable_UEckHmWd1moSuz-jMzNcUQ_69s-poQ_";
var sb = supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

var CHECK=[
 "Óleo do motor e filtros em dia",
 "Sistema hidráulico sem vazamentos",
 "Pneus ou esteiras em bom estado",
 "Freios funcionando bem",
 "Embreagem e transmissão sem ruídos ou folgas",
 "Tomada de potência (TDP) funcionando",
 "Sistema elétrico, bateria e luzes",
 "Direção sem folga",
 "Arrefecimento (radiador, mangueiras)",
 "Estrutura sem trincas ou soldas suspeitas",
 "Proteções de segurança (cabine, cinto, proteções da TDP)"
];
var usuario=null, perfil=null, atual=null, maqAtual=null;
var codigoLink=new URLSearchParams(location.search).get("m");

function esc(s){return String(s==null?"":s).replace(/[&<>"']/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]})}
function brl(n){return Number(n).toLocaleString("pt-BR",{style:"currency",currency:"BRL",maximumFractionDigits:0})}
function dt(s){var p=String(s||"").split("-");return p.length==3?p[2]+"/"+p[1]+"/"+p[0]:s}
function $(i){return document.getElementById(i)}
function chassi(s){return String(s==null?"":s).toUpperCase().replace(/\s+/g,"")}
function so(id){["carregando","auth","perfil","agricultor","comprador","oficina"].forEach(function(s){$(s).classList.toggle("hide",s!=id)})}
function msg(t,tipo){$("authMsg").innerHTML=t?'<div class="msg '+(tipo||"erro")+'">'+esc(t)+'</div>':""}
function erroPt(e){
  var m=(e&&e.message)||String(e);
  if(/Invalid login credentials/i.test(m))return "E-mail ou senha incorretos.";
  if(/Email not confirmed/i.test(m))return "Você ainda não confirmou o e-mail. Abra o link que enviamos para sua caixa de entrada.";
  if(/already registered|already been registered/i.test(m))return "Este e-mail já tem conta. Use a aba Entrar.";
  if(/Password should be at least/i.test(m))return "A senha precisa ter pelo menos 6 caracteres.";
  if(/rate limit/i.test(m))return "Muitas tentativas. Espere alguns minutos e tente de novo.";
  if(/Signups not allowed/i.test(m))return "O cadastro está desligado no Supabase (Entrar / Fornecedores).";
  if(/Invalid API key/i.test(m))return "Chave do Supabase inválida no site.";
  return m;
}

// ===== Entrar / Cadastro =====
function telaAuth(t){
  msg("");
  $("fEntrar").classList.toggle("hide",t!="entrar");
  $("fCadastro").classList.toggle("hide",t!="cadastro");
  $("fEsqueci").classList.toggle("hide",t!="esqueci");
  $("fNovaSenha").classList.toggle("hide",t!="novasenha");
  $("tEntrar").classList.toggle("on",t=="entrar"||t=="esqueci");
  $("tCadastro").classList.toggle("on",t=="cadastro");
}
async function comBotao(e,fn){
  e.preventDefault();var b=e.target.querySelector("button[type=submit]");b.disabled=true;
  try{await fn()}catch(x){msg(erroPt(x))}finally{b.disabled=false}
}
function entrar(e){comBotao(e,async function(){
  var r=await sb.auth.signInWithPassword({email:$("eEmail").value.trim(),password:$("eSenha").value});
  if(r.error)throw r.error;
})}
function cadastrar(e){comBotao(e,async function(){
  var tipo=document.querySelector("input[name=cTipo]:checked").value;
  var r=await sb.auth.signUp({email:$("cEmail").value.trim(),password:$("cSenha").value,
    options:{data:{nome:$("cNome").value.trim(),tipo:tipo},emailRedirectTo:location.origin+location.pathname}});
  if(r.error)throw r.error;
  if(!r.data.session){
    telaAuth("entrar");
    msg("Conta criada! Enviamos um e-mail de confirmação. Clique no link do e-mail e depois entre aqui.","ok");
  }
})}
function esqueci(e){comBotao(e,async function(){
  var r=await sb.auth.resetPasswordForEmail($("rEmail").value.trim(),{redirectTo:location.origin+location.pathname});
  if(r.error)throw r.error;
  telaAuth("entrar");msg("Pronto! Confira seu e-mail para criar uma senha nova.","ok");
})}
function salvarNovaSenha(e){comBotao(e,async function(){
  var r=await sb.auth.updateUser({password:$("nSenha").value});
  if(r.error)throw r.error;
  carregarPerfil();
})}
async function sair(){await sb.auth.signOut();}

async function carregarPerfil(){
  so("carregando");
  var r=await sb.from("perfis").select("nome,tipo").eq("id",usuario.id).maybeSingle();
  if(r.error){so("auth");msg("Erro ao carregar o perfil: "+r.error.message+". Confira se o arquivo SQL foi rodado no Supabase.");return}
  perfil=r.data;
  if(!perfil||!perfil.tipo){
    $("pNome").value=(perfil&&perfil.nome)||(usuario.user_metadata&&usuario.user_metadata.nome)||"";
    so("perfil");return;
  }
  mostrarArea();
}
function salvarPerfil(e){e.preventDefault();(async function(){
  var tipo=document.querySelector("input[name=pTipo]:checked").value;
  var r=await sb.from("perfis").upsert({id:usuario.id,nome:$("pNome").value.trim(),tipo:tipo});
  if(r.error){alert(r.error.message);return}
  carregarPerfil();
})()}
function mostrarArea(){
  $("userBox").classList.remove("hide");
  $("userNome").textContent=({agricultor:"🚜 ",comprador:"🔍 ",oficina:"🔧 "}[perfil.tipo]||"")+(perfil.nome||usuario.email);
  if(perfil.tipo=="oficina"){
    so("oficina");checarOficina();
    if(codigoLink){$("ofCodigo").value=codigoLink;codigoLink=null;buscarOf()}
    return;
  }
  if(codigoLink){so("comprador");$("codigo").value=codigoLink;codigoLink=null;buscar();return}
  if(perfil.tipo=="agricultor"){so("agricultor");voltar()}else{so("comprador")}
}

sb.auth.onAuthStateChange(function(ev,session){
  setTimeout(function(){
    if(ev=="PASSWORD_RECOVERY"){usuario=session&&session.user;so("auth");telaAuth("novasenha");msg("Crie sua nova senha.","ok");return}
    if(session&&session.user){
      var novo=!usuario||usuario.id!=session.user.id;
      usuario=session.user;
      if(novo)carregarPerfil();
    }else{
      usuario=null;perfil=null;$("userBox").classList.add("hide");so("auth");telaAuth("entrar");
      if(codigoLink)msg("Entre ou crie uma conta de comprador para ver o passaporte desta máquina.","ok");
    }
  },0);
});

// ===== Selo =====
function pct(c){c=c||{};var n=0;CHECK.forEach(function(_,i){if(c[i])n++});return Math.round(n*100/CHECK.length)}
function selo(c,nReg){
  var p=pct(c);
  if(p==100&&nReg>=3)return "Ouro";
  if(p>=80&&nReg>=2)return "Prata";
  if(p>=60&&nReg>=1)return "Bronze";
  return "Sem";
}
function seloHtml(c,nReg){var s=selo(c,nReg);return '<span class="selo '+s+'">'+(s=="Sem"?"Sem selo ainda":"Selo "+s)+'</span>'}

// ===== Fotos =====
var BUCKET="fotos";
// Diminui a foto antes de enviar (economiza internet e espaço)
function reduzir(file){return new Promise(function(ok){
  if(!/^image\//.test(file.type)||/gif|svg/.test(file.type)){ok(file);return}
  var img=new Image(),u=URL.createObjectURL(file);
  img.onload=function(){
    var k=Math.min(1,1600/Math.max(img.width,img.height));
    var c=document.createElement("canvas");c.width=Math.round(img.width*k);c.height=Math.round(img.height*k);
    c.getContext("2d").drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(u);
    c.toBlob(function(b){ok(b||file)},"image/jpeg",0.8);
  };
  img.onerror=function(){URL.revokeObjectURL(u);ok(file)};
  img.src=u;
})}
async function enviarFotos(files){
  var paths=[];files=files||[];
  for(var i=0;i<files.length;i++){
    var f=files[i];
    if(f.size>10*1024*1024&&!/^image\//.test(f.type))throw new Error("O arquivo "+f.name+" passa de 10 MB.");
    var b=await reduzir(f);
    var ext=b.type=="image/jpeg"?"jpg":((f.name.split(".").pop()||"bin").toLowerCase().replace(/[^a-z0-9]/g,"")||"bin");
    var p=usuario.id+"/"+Date.now()+"-"+Math.random().toString(36).slice(2,8)+"."+ext;
    var r=await sb.storage.from(BUCKET).upload(p,b,{contentType:b.type||f.type||"application/octet-stream"});
    if(r.error)throw r.error;
    paths.push(p);
  }
  return paths;
}
function todasFotos(m){
  var p=[],f=m.fotos||{};Object.keys(f).forEach(function(k){if(f[k])p.push(f[k])});
  (m.registros||[]).forEach(function(x){p=p.concat(x.fotos||[])});
  return p;
}
async function urlsFotos(paths){
  var u={};if(!paths.length)return u;
  var r=await sb.storage.from(BUCKET).createSignedUrls(paths,3600);
  (r.data||[]).forEach(function(x){if(x.signedUrl)u[x.path]=x.signedUrl});
  return u;
}
function fotosHtml(paths,urls){
  if(!paths||!paths.length)return "";
  var h='<div class="fotos">';
  paths.forEach(function(p){
    var u=urls[p];if(!u)return;
    if(/\.(jpe?g|png|webp|heic|gif)$/i.test(p))h+='<a href="'+esc(u)+'" target="_blank" rel="noopener"><img src="'+esc(u)+'" alt="Comprovante" loading="lazy"></a>';
    else h+='<a class="doc" href="'+esc(u)+'" target="_blank" rel="noopener">📄 Ver documento</a>';
  });
  return h+'</div>';
}
var FOTOS_MAQ=[["chassi","Plaqueta do chassi"],["horimetro","Horímetro (horas)"]];
function regHtml(x,urls){
  return '<div class="hist'+(x.por_oficina?' of':'')+'"><b>'+esc(x.tipo)+'</b> <small>· '+dt(x.data)+(x.horas!=null?' · '+esc(x.horas)+' h':'')+'</small>'+
    (x.por_oficina?'<br><span class="tag">🔧 Lançado pela oficina '+esc(x.oficina_nome||"")+'</span>':'')+
    '<br>'+esc(x.descricao)+fotosHtml(x.fotos,urls)+'</div>';
}
function porData(a,b){return a.data<b.data?1:-1}
function camposReg(px,botao){
  return '<div class="grid">'+
   '<div><label>Data</label><input id="'+px+'data" type="date" required></div>'+
   '<div><label>Tipo</label><select id="'+px+'tipo"><option>Revisão</option><option>Troca de peça</option><option>Troca de óleo/filtros</option><option>Reparo</option><option>Outro</option></select></div>'+
   '<div><label>Horas na máquina</label><input id="'+px+'horas" type="number" min="0"></div></div>'+
   '<div style="margin-top:12px"><label>Descrição (ex.: peça trocada, oficina, nota fiscal nº)</label><textarea id="'+px+'desc" rows="2" required></textarea></div>'+
   '<div style="margin-top:12px"><label>Fotos da nota fiscal ou do serviço (opcional, pode escolher várias)</label><input id="'+px+'fotos" type="file" accept="image/*,application/pdf" multiple></div>'+
   '<div style="margin-top:12px"><button class="btn" type="submit">'+botao+'</button></div>';
}
async function salvarReg(e,px,maq){
  e.preventDefault();var b=e.target.querySelector("button[type=submit]"),t=b.textContent;b.disabled=true;b.textContent="Enviando…";
  try{
    var fotos=await enviarFotos($(px+"fotos").files);
    var r=await sb.from("registros").insert({maquina:maq,data:$(px+"data").value,tipo:$(px+"tipo").value,
      horas:num($(px+"horas").value),descricao:$(px+"desc").value.trim(),fotos:fotos});
    if(r.error)throw r.error;
    return true;
  }catch(x){alert("Não foi possível salvar: "+((x&&x.message)||x));return false}
  finally{b.disabled=false;b.textContent=t}
}

// ===== Agricultor =====
async function listar(){
  $("maquinas").innerHTML='<div class="vazio">Carregando…</div>';
  var r=await sb.from("maquinas").select("id,tipo,marca,modelo,ano,serie,checagem,registros(count)").order("criado",{ascending:false});
  if(r.error){$("maquinas").innerHTML='<div class="vazio">Erro: '+esc(r.error.message)+'</div>';return}
  var ra=await sb.from("apolices").select("maquina,fim");
  var temApolices=!ra.error, fimPor={};
  (ra.data||[]).forEach(function(a){if(a.fim&&(!fimPor[a.maquina]||a.fim>fimPor[a.maquina]))fimPor[a.maquina]=a.fim});
  var h="", cont={ok:0,aviso:0,venc:0,sem:0};
  if(!r.data.length)h='<div class="vazio">Nenhuma máquina cadastrada ainda.</div>';
  r.data.forEach(function(m){
    var n=(m.registros&&m.registros[0]&&m.registros[0].count)||0;
    var v=vigStatus(fimPor[m.id]);cont[v.st]++;
    h+='<div class="maq" data-id="'+esc(m.id)+'" onclick="abrir(this.dataset.id)"><div><b>'+esc(m.tipo)+' '+esc(m.marca)+' '+esc(m.modelo)+'</b><small>'+esc(m.ano)+' · chassi '+esc(m.serie||m.id)+'</small>'+
       (temApolices?'<span class="tag seg-'+v.st+'">🛡️ '+esc(v.curto)+'</span>':'')+'</div>'+seloHtml(m.checagem,n)+'</div>';
  });
  $("maquinas").innerHTML=h;
  $("frota").innerHTML=(temApolices&&r.data.length)?'<div class="frota">'+
    '<div><b>'+r.data.length+'</b><small>máquina(s) na frota</small></div>'+
    '<div><b>'+(cont.ok+cont.aviso)+'</b><small>com seguro em dia</small></div>'+
    '<div class="'+(cont.aviso?'alerta':'')+'"><b>'+cont.aviso+'</b><small>seguro vence em até 30 dias</small></div>'+
    '<div class="'+(cont.venc+cont.sem?'alerta':'')+'"><b>'+(cont.venc+cont.sem)+'</b><small>sem seguro ou vencido</small></div></div>':'';
}
function mostrarForm(){$("lista").classList.add("hide");$("detalhe").classList.add("hide");$("formMaq").classList.remove("hide")}
function voltar(){$("formMaq").classList.add("hide");$("detalhe").classList.add("hide");$("lista").classList.remove("hide");listar()}
function num(v){return v===""||v==null?null:Number(v)}
async function salvarMaquina(e){
  e.preventDefault();var b=e.target.querySelector("button[type=submit]");b.disabled=true;
  var id=chassi($("serie").value);
  if(id.length<5){b.disabled=false;alert("Digite o número do chassi completo.");return}
  var r=await sb.from("maquinas").insert({id:id,tipo:$("tipo").value,marca:$("marca").value.trim(),modelo:$("modelo").value.trim(),
    ano:num($("ano").value),serie:id,horas:num($("horas").value),preco:num($("preco").value),checagem:{}});
  b.disabled=false;
  if(r.error){
    if(r.error.code=="23505"||/duplicate|unique/i.test(r.error.message))alert("Já existe uma máquina cadastrada com o chassi "+id+".");
    else alert("Não foi possível salvar: "+r.error.message);
    return}
  e.target.reset();$("formMaq").classList.add("hide");abrir(id);
}
async function abrir(id){
  atual=id;
  var r=await sb.from("maquinas").select("*,registros(data,tipo,horas,descricao,fotos,por_oficina,oficina_nome)").eq("id",id).maybeSingle();
  if(r.error||!r.data){alert("Máquina não encontrada.");voltar();return}
  maqAtual=r.data;var m=r.data,regs=m.registros||[],fm=m.fotos||{};
  var urls=await urlsFotos(todasFotos(m));
  var padrao=(!m.plano&&marcaPlano(m))?await buscarPadrao(m):[];
  padraoAtual=padrao;
  var cot=await buscarCotacoes(id);
  var ap=await buscarApolices(id);
  var urlsAp=ap.lista?await urlsFotos(ap.lista.map(function(a){return a.arquivo}).filter(Boolean)):{};
  $("lista").classList.add("hide");$("formMaq").classList.add("hide");$("detalhe").classList.remove("hide");
  var p=pct(m.checagem),h='';
  h+='<div class="card"><div class="row" style="justify-content:space-between"><div><h2 style="margin:0">'+esc(m.tipo)+' '+esc(m.marca)+' '+esc(m.modelo)+'</h2><small class="aviso">'+esc(m.ano)+' · chassi <b>'+esc(m.serie||id)+'</b> · <span id="horasMaq">'+esc(m.horas)+'</span> h'+(chassi(m.serie)!=id?' · código '+esc(id):'')+'</small></div><span id="seloMaq">'+seloHtml(m.checagem,regs.length)+'</span></div>';
  if(m.preco)h+='<p style="margin:12px 0 0"><span class="preco">≈ '+brl(m.preco)+'</span><br><span class="aviso">Preço aproximado, não é preço fixo.</span></p>';
  h+='<div class="row" style="margin-top:12px"><button class="btn sec" onclick="voltar()">← Voltar</button><button class="btn sec" onclick="qr()">Gerar QR Code</button><button class="mini" onclick="excluir()">Excluir máquina</button></div><div id="qr" style="margin-top:12px"></div></div>';

  h+='<div class="card"><h2>Fotos de comprovação</h2><p class="aviso" style="margin-top:0">Tire foto da plaqueta do chassi e do horímetro. Isso aumenta a confiança do comprador.</p><div class="grid">';
  FOTOS_MAQ.forEach(function(f){
    var p=fm[f[0]];
    h+='<div class="slot"><label>'+f[1]+'</label>'+(p&&urls[p]?'<a href="'+esc(urls[p])+'" target="_blank" rel="noopener"><img src="'+esc(urls[p])+'" alt="'+esc(f[1])+'"></a>':'<div class="semfoto">Sem foto</div>')+
      '<label class="arq"><span>'+(p?'Trocar foto':'Enviar foto')+'</span><input type="file" accept="image/*" onchange="fotoMaq(\''+f[0]+'\',this)"></label></div>';
  });
  h+='</div></div>';

  h+=planoHtml(m,padrao);

  h+=checkHtml(m);

  h+='<div class="card"><h2>Histórico de manutenção</h2>';
  var rs=regs.slice().sort(porData);
  if(!rs.length)h+='<div class="vazio">Nenhum registro ainda.</div>';
  rs.forEach(function(x){h+=regHtml(x,urls)});
  h+='<hr style="border:0;border-top:1px solid var(--borda);margin:14px 0"><h2>Novo registro</h2><form onsubmit="addReg(event)"><div id="pmForm">'+planoChecks(m)+'</div>'+camposReg("r","Adicionar ao histórico")+'</form></div>';
  h+=apoliceHtml(ap,urlsAp,cot);
  h+=seguroHtml(m,cot);
  $("detalhe").innerHTML=h;
}
function checkHtml(m){
  var p=pct(m.checagem),h='<div class="card" id="cardCheck"><h2>Checagem da máquina</h2><div class="bar"><div style="width:'+p+'%"></div></div><small class="aviso">'+p+'% dos itens conferidos</small>';
  CHECK.forEach(function(t,i){h+='<label class="check" style="font-size:1rem;color:inherit;margin:0"><input type="checkbox" '+((m.checagem||{})[i]?'checked':'')+' onchange="marcar('+i+',this.checked)"><span>'+esc(t)+'</span></label>'});
  return h+'</div>';
}
async function marcar(i,v){
  var antes=maqAtual.checagem||{};
  var c=Object.assign({},antes);c[i]=v;
  maqAtual.checagem=c;redesenhar();
  var r=await sb.from("maquinas").update({checagem:c}).eq("id",atual);
  if(r.error){maqAtual.checagem=antes;redesenhar();alert("Não foi possível salvar: "+r.error.message)}
}
async function addReg(e){
  if(await salvarReg(e,"r",atual)){try{await aplicarRegistroNoPlano()}catch(x){}var y=window.scrollY;await abrir(atual);window.scrollTo(0,y)}
}
async function fotoMaq(k,inp){
  if(!inp.files.length)return;
  var txt=inp.parentNode.querySelector("span");txt.textContent="Enviando…";
  try{
    var p=(await enviarFotos([inp.files[0]]))[0];
    var f=Object.assign({},maqAtual.fotos||{});f[k]=p;
    var r=await sb.from("maquinas").update({fotos:f}).eq("id",atual);
    if(r.error)throw r.error;
    var y=window.scrollY;await abrir(atual);window.scrollTo(0,y);
  }catch(x){alert("Não foi possível enviar a foto: "+((x&&x.message)||x));txt.textContent="Enviar foto"}
}
async function excluir(){
  if(!confirm("Excluir esta máquina e todo o histórico?"))return;
  var r=await sb.from("maquinas").delete().eq("id",atual);
  if(r.error){alert(r.error.message);return}
  voltar();
}

// ===== Plano de manutenção preventiva =====
var MARGEM_HORAS=50, MARGEM_DIAS=30;
function acento(t){var d={"Oleo":"Óleo","oleo":"óleo","combustivel":"combustível","primario":"primário","hidraulico":"hidráulico","transmissao":"transmissão","recirculacao":"recirculação","carvao":"carvão","sao":"são","Limpar":"Limpar"};return String(t||"").replace(/[A-Za-z]+/g,function(w){return d[w]||w})}
function normMod(s){return String(s==null?"":s).toUpperCase().replace(/[\s\-\.]/g,"")}
function marcaPlano(m){var b=normMod(m.marca);return (b=="JOHNDEERE"||b=="JD"||b=="JOHNDERE"||b=="DEERE")?"John Deere":null}
function hojeISO(){var d=new Date();d.setMinutes(d.getMinutes()-d.getTimezoneOffset());return d.toISOString().slice(0,10)}
function somaMeses(iso,n){var p=iso.split("-").map(Number);var d=new Date(Date.UTC(p[0],p[1]-1+n,p[2]));return d.toISOString().slice(0,10)}
function diasAte(iso){return Math.round((Date.parse(iso)-Date.parse(hojeISO()))/86400000)}
function horAtual(m){var h=Number(m.horas)||0;(m.registros||[]).forEach(function(r){if(r.horas!=null&&Number(r.horas)>h)h=Number(r.horas)});return h}
async function buscarPadrao(m){
  var marca=marcaPlano(m);if(!marca)return [];
  var r=await sb.from("planos_padrao").select("*").eq("marca",marca);
  if(r.error)return [];
  var mod=normMod(m.modelo);
  return (r.data||[]).filter(function(x){return normMod(x.modelo)==mod});
}
function seriesDe(lista){var s=[];lista.forEach(function(x){var k=x.serie_chassi||"";if(s.indexOf(k)<0)s.push(k)});return s}
function statusItem(it,hor){
  var nuncaFeito=it.ult_h==null&&!it.ult_d;
  var baseH=it.ult_h!=null?Number(it.ult_h):0;
  var proxH=null,proxD=null;
  if(it.h!=null||it.prim!=null){
    if(nuncaFeito)proxH=it.prim!=null?it.prim:it.h; else proxH=it.h!=null?baseH+Number(it.h):null;
  }
  if(it.m!=null)proxD=somaMeses(it.ult_d||it.desde||hojeISO(),Number(it.m));
  var faltaH=proxH!=null?proxH-hor:null, faltaD=proxD?diasAte(proxD):null;
  var st;
  if(proxH==null&&!proxD)st="SEM";
  else if(nuncaFeito&&faltaH!=null&&faltaH<0)st="SEM";
  else if((faltaH!=null&&faltaH<=0)||(faltaD!=null&&faltaD<=0))st="VERMELHO";
  else if((faltaH!=null&&faltaH<=MARGEM_HORAS)||(faltaD!=null&&faltaD<=MARGEM_DIAS))st="AMARELO";
  else st="VERDE";
  return {st:st,proxH:proxH,proxD:proxD,faltaH:faltaH,faltaD:faltaD,nunca:nuncaFeito};
}
var ORDEM_ST={VERMELHO:0,AMARELO:1,SEM:2,VERDE:3};
function textoStatus(s,it){
  if(s.st=="SEM"&&s.proxH==null&&!s.proxD)return "Intervalo a confirmar com a oficina ou no manual.";
  if(s.st=="SEM")return "Sem registro. Registre a última vez que foi feito para calcular a próxima.";
  var p=[];
  if(s.proxH!=null)p.push(s.faltaH<=0?"venceu há "+(-s.faltaH)+" h":"faltam "+s.faltaH+" h (com "+s.proxH+" h)");
  if(s.proxD)p.push(s.faltaD<=0?"venceu em "+dt(s.proxD):"até "+dt(s.proxD));
  return (s.st=="VERMELHO"?"Vencido: ":"Próxima: ")+p.join(" ou ")+(s.proxH!=null&&s.proxD?", o que vier primeiro":"")+".";
}
function planoHtml(m,padrao){
  var h='<div class="card" id="cardPlano"><h2>Próximas manutenções</h2>';
  var pl=m.plano;
  if(!pl||!pl.itens||!pl.itens.length){
    if(padrao.length){
      var ss=seriesDe(padrao);
      h+='<p style="margin-top:0">Temos o plano preventivo oficial do <b>'+esc(m.marca)+' '+esc(m.modelo)+'</b> ('+padrao.filter(function(x){return (x.serie_chassi||"")==ss[0]}).length+' itens: filtros, óleo e mais). Ative para receber o aviso de quando fazer cada troca.</p>';
      if(ss.length>1){
        h+='<div class="campo"><label>Qual a faixa do número de chassi?</label><select id="pmSerie">'+ss.map(function(s){return '<option value="'+esc(s)+'">'+esc(s||"Padrão")+'</option>'}).join("")+'</select></div>';
      }
      h+='<button class="btn" onclick="ativarPlano(this)">Ativar plano preventivo</button>';
    }else{
      h+='<div class="vazio">Ainda não temos o plano preventivo para este modelo. Por enquanto temos os tratores John Deere das linhas 5E, 6J, 6M e 7J.</div>';
    }
    return h+'</div>';
  }
  var hor=horAtual(m);
  var lista=pl.itens.map(function(it,i){return {it:it,i:i,s:statusItem(it,hor)}});
  lista.sort(function(a,b){return ORDEM_ST[a.s.st]-ORDEM_ST[b.s.st]});
  var cont={VERMELHO:0,AMARELO:0,VERDE:0,SEM:0};lista.forEach(function(x){cont[x.s.st]++});
  h+='<div class="row" style="justify-content:space-between"><span>Horímetro atual: <b>'+hor+' h</b></span>'+
     '<span class="row"><input id="pmHor" type="number" min="0" placeholder="Novas horas" style="width:140px"><button class="btn sec" onclick="atualizarHorimetro(this)">Atualizar horas</button></span></div>';
  h+='<div class="pmres"><span>🔴 '+cont.VERMELHO+' vencido(s)</span><span>🟡 '+cont.AMARELO+' chegando</span><span>🟢 '+cont.VERDE+' em dia</span>'+(cont.SEM?'<span>⚪ '+cont.SEM+' sem registro</span>':'')+'</div>';
  lista.forEach(function(x){
    var it=x.it,s=x.s;
    h+='<div class="pm"><span class="bola '+s.st+'"></span><div style="flex:1"><b>'+esc(acento(it.item))+'</b>'+
       '<small>'+esc(textoStatus(s,it))+'</small>'+
       (it.ult_d||it.ult_h!=null?'<small>Última vez: '+(it.ult_d?dt(it.ult_d):'')+(it.ult_h!=null?' · '+esc(it.ult_h)+' h':'')+'</small>':'')+
       (it.cod?'<small>Peça: '+esc(it.cod)+'</small>':'')+
       (it.conf===false?'<span class="tag conf">Confirmar com a oficina</span>':'')+
       '<div><button class="link" onclick="feitoAgora('+x.i+',this)">✓ Marcar como feito hoje</button></div></div></div>';
  });
  h+='<p class="aviso">Intervalos tirados do guia oficial do fabricante. Em serviço pesado ou com muita poeira, as trocas podem precisar ser antes. Confirme com sua oficina.</p>';
  h+='<button class="mini" onclick="desativarPlano()">Desativar plano</button>';
  return h+'</div>';
}
function planoChecks(m){
  var pl=m.plano;if(!pl||!pl.itens||!pl.itens.length)return "";
  return '<div class="pmitens"><label style="font-weight:600;color:var(--verde)">Itens do plano feitos neste serviço (opcional)</label>'+
    pl.itens.map(function(it,i){return '<label><input type="checkbox" class="pmChk" value="'+i+'"><span>'+esc(acento(it.item))+'</span></label>'}).join("")+
    '<p class="aviso" style="margin:4px 0 0">Os itens marcados voltam a contar a partir da data e das horas deste registro.</p></div>';
}
var padraoAtual=[];
function trocar(id,html){var el=$(id);if(!el)return;var t=document.createElement("div");t.innerHTML=html;el.replaceWith(t.firstChild)}
function redesenhar(){
  var m=maqAtual;if(!m)return;
  trocar("cardPlano",planoHtml(m,padraoAtual));
  trocar("cardCheck",checkHtml(m));
  if($("seloMaq"))$("seloMaq").innerHTML=seloHtml(m.checagem,(m.registros||[]).length);
  if($("horasMaq"))$("horasMaq").textContent=m.horas==null?"":m.horas;
  if($("pmForm"))$("pmForm").innerHTML=planoChecks(m);
}
function erroPlano(r){
  if(/plano/.test(r.error.message))alert("Falta criar a coluna \"plano\" na tabela maquinas do Supabase. Rode o arquivo plano_no_site.sql no SQL Editor.");
  else alert("Não foi possível salvar: "+r.error.message);
}
// Muda na tela na hora e salva no Supabase em seguida; se der erro, desfaz.
async function salvarMaq(campos){
  var antes={};Object.keys(campos).forEach(function(k){antes[k]=maqAtual[k];maqAtual[k]=campos[k]});
  redesenhar();
  var r=await sb.from("maquinas").update(campos).eq("id",atual);
  if(r.error){Object.keys(antes).forEach(function(k){maqAtual[k]=antes[k]});redesenhar();erroPlano(r);return false}
  return true;
}
async function salvarPlano(pl){return salvarMaq({plano:pl})}
async function ativarPlano(b){
  b.disabled=true;
  var padrao=padraoAtual.length?padraoAtual:await buscarPadrao(maqAtual);
  var serie=$("pmSerie")?$("pmSerie").value:(seriesDe(padrao)[0]||"");
  var itens=padrao.filter(function(x){return (x.serie_chassi||"")==serie}).map(function(x){
    return {item:x.item,tipo:x.tipo,h:x.intervalo_horas,m:x.intervalo_meses,prim:x.primeira_troca_horas,cod:x.codigo_peca,obs:x.observacao,conf:x.confirmado,ult_h:null,ult_d:null,desde:hojeISO()};
  });
  if(!itens.length){b.disabled=false;alert("Plano não encontrado para este modelo.");return}
  await salvarPlano({marca:padrao[0].marca,modelo:padrao[0].modelo,serie:serie||null,ativado:hojeISO(),itens:itens});
  if(b.isConnected)b.disabled=false;
}
async function desativarPlano(){
  if(!confirm("Desativar o plano preventivo desta máquina? As datas das últimas trocas do plano serão apagadas (o histórico de manutenção continua)."))return;
  if(!padraoAtual.length)padraoAtual=await buscarPadrao(maqAtual);
  await salvarPlano(null);
}
async function feitoAgora(i,b){
  var pl=JSON.parse(JSON.stringify(maqAtual.plano));var it=pl.itens[i];
  var hor=horAtual(maqAtual);
  var hs=prompt("Com quantas horas no horímetro foi feito \""+acento(it.item)+"\"?",hor);
  if(hs===null)return;
  hs=Number(String(hs).replace(",","."));if(!(hs>=0)){alert("Digite um número de horas válido.");return}
  it.ult_h=Math.round(hs);it.ult_d=hojeISO();
  var campos={plano:pl};if(hs>(Number(maqAtual.horas)||0))campos.horas=Math.round(hs);
  await salvarMaq(campos);
}
async function atualizarHorimetro(b){
  var v=Number($("pmHor").value);
  if(!($("pmHor").value!=="")||!(v>=0)){alert("Digite as horas atuais do horímetro.");return}
  if(v<horAtual(maqAtual)&&!confirm("O valor é menor que o horímetro registrado ("+horAtual(maqAtual)+" h). Salvar mesmo assim?"))return;
  await salvarMaq({horas:Math.round(v)});
}
async function aplicarRegistroNoPlano(){
  var marcados=[].slice.call(document.querySelectorAll(".pmChk:checked")).map(function(c){return Number(c.value)});
  var hs=num($("rhoras").value),d=$("rdata").value||hojeISO();
  if(hs!=null&&hs>(Number(maqAtual.horas)||0))await sb.from("maquinas").update({horas:hs}).eq("id",atual);
  if(!marcados.length||!maqAtual.plano)return;
  var pl=JSON.parse(JSON.stringify(maqAtual.plano));
  var hor=hs!=null?hs:horAtual(maqAtual);
  marcados.forEach(function(i){if(pl.itens[i]){pl.itens[i].ult_h=hor;pl.itens[i].ult_d=d}});
  await salvarPlano(pl);
}
// ===== Cotação de seguro =====
// O pedido fica salvo na tabela cotacoes_seguro. A equipe AgroPass vê os pedidos no painel do Supabase,
// repassa ao corretor/seguradora e atualiza o status e a resposta, que aparecem para o agricultor aqui.
var SEG_OUTRA="Outra / meu corretor";
var SEGURADORAS=["Sem preferência (a melhor oferta)","Brasilseg (Banco do Brasil)","Mapfre","Allianz","Tokio Marine","Sompo","Porto Seguro","Sicredi","Sicoob","Essor",SEG_OUTRA];
var COBERTURAS=["Roubo e furto","Incêndio, raio e explosão","Colisão, capotagem e tombamento","Danos elétricos","Responsabilidade civil (danos a terceiros)"];
var ST_COT={novo:"Pedido recebido",enviado:"Enviado à seguradora",cotado:"Cotação pronta",fechado:"Seguro contratado",cancelado:"Cancelado"};
var MAX_SEG=6;
async function buscarCotacoes(id){
  var r=await sb.from("cotacoes_seguro").select("id,pedido,criado,seguradora,status,resposta,premio_cotado").eq("maquina",id).order("criado",{ascending:false});
  if(r.error){console.warn("Cotação de seguro:",r.error.message,"(rode o seguro_no_site.sql no Supabase)");return {erro:true}}
  return {lista:r.data||[]};
}
function gruposCot(lista){
  var g=[],por={};
  lista.forEach(function(c){var k=c.pedido||c.id;if(!por[k]){por[k]={criado:c.criado,itens:[]};g.push(por[k])}por[k].itens.push(c)});
  return g;
}
function seguroHtml(m,cot){
  var h='<div class="card" id="cardSeguro"><h2>🛡️ Cotação de seguro</h2>';
  if(cot.erro)return h+'<div class="vazio">Cotação de seguro indisponível no momento.</div></div>';
  h+='<p class="aviso" style="margin-top:0">Peça cotação em várias seguradoras de uma vez e compare os preços aqui. O histórico de manutenção do AgroPass mostra que a máquina é bem cuidada.</p>';
  gruposCot(cot.lista||[]).forEach(function(g){
    var precos=g.itens.filter(function(c){return c.premio_cotado!=null&&c.status!="cancelado"}).map(function(c){return Number(c.premio_cotado)});
    var menor=precos.length>1?Math.min.apply(null,precos):null;
    var itens=g.itens.slice().sort(function(a,b){
      var pa=a.premio_cotado==null?Infinity:Number(a.premio_cotado),pb=b.premio_cotado==null?Infinity:Number(b.premio_cotado);return pa-pb});
    h+='<div class="cot" style="background:var(--bg)"><b>Pedido de '+dt(String(g.criado).slice(0,10))+' · '+g.itens.length+' seguradora(s)</b>'+
       (precos.length?'<small>'+precos.length+' de '+g.itens.length+' já responderam</small>':'<small>Aguardando as respostas</small>');
    itens.forEach(function(c){
      h+='<div class="cot" style="margin:8px 0 0;background:#fff"><b>'+esc(c.seguradora)+'</b>'+
         (c.premio_cotado!=null?'<span class="preco" style="font-size:1.2rem">'+brl(c.premio_cotado)+'</span><small>por ano</small>':'')+
         '<span class="tag st-'+esc(c.status)+'">'+esc(ST_COT[c.status]||c.status)+'</span> '+
         (menor!=null&&Number(c.premio_cotado)==menor&&c.status!="cancelado"?'<span class="tag seg-ok">💰 Menor preço</span>':'')+
         (c.resposta?'<small style="margin-top:6px;color:var(--texto)">'+esc(c.resposta)+'</small>':'')+'</div>';
    });
    h+='</div>';
  });
  h+='<hr style="border:0;border-top:1px solid var(--borda);margin:14px 0"><h2>Novo pedido de cotação</h2><form onsubmit="pedirSeguro(event)">'+
     '<div class="cobs"><label style="font-weight:600;color:var(--verde)">Em quais seguradoras? Marque pelo menos 3 para comparar (até '+MAX_SEG+')</label>'+
     SEGURADORAS.filter(function(s){return s!=SEG_OUTRA}).map(function(s,i){return '<label><input type="checkbox" class="sSeg" value="'+esc(s)+'"><span>'+esc(s)+'</span></label>'}).join("")+
     '</div><div class="grid" style="margin-top:8px">'+
     '<div><label>Outra seguradora ou seu corretor (opcional)</label><input id="sOutra" maxlength="80"></div>'+
     '<div><label>Valor aproximado da máquina (R$)</label><input id="sValor" type="number" min="0" value="'+esc(m.preco||"")+'"></div>'+
     '<div><label>Cidade</label><input id="sCidade" required maxlength="80"></div>'+
     '<div><label>UF</label><input id="sUf" required maxlength="2" placeholder="Ex.: PR" style="text-transform:uppercase"></div>'+
     '<div><label>Telefone / WhatsApp</label><input id="sTel" type="tel" required maxlength="20" placeholder="(00) 00000-0000"></div>'+
     '</div><div class="cobs" style="margin-top:12px"><label style="font-weight:600;color:var(--verde)">Coberturas de interesse</label>'+
     COBERTURAS.map(function(c,i){return '<label><input type="checkbox" class="sCob" value="'+i+'" '+(i<3?'checked':'')+'><span>'+esc(c)+'</span></label>'}).join("")+'</div>'+
     '<div style="margin-top:12px"><label>Observação (opcional)</label><textarea id="sObs" rows="2" maxlength="500"></textarea></div>'+
     '<div class="cobs" style="margin-top:8px">'+
     '<label><input type="checkbox" id="sLink" checked><span>Enviar o link do passaporte (histórico de manutenção) junto com o pedido</span></label>'+
     '<label><input type="checkbox" id="sOk" required><span>Autorizo o AgroPass a enviar meus dados e os da máquina aos corretores ou seguradoras escolhidos para fazer a cotação.</span></label></div>'+
     '<p class="aviso">A cotação é feita por corretor ou seguradora habilitados. O AgroPass só encaminha o seu pedido e não cobra nada por isso.</p>'+
     '<button class="btn" type="submit">Pedir cotações</button></form></div>';
  return h;
}
function novoId(){return (window.crypto&&crypto.randomUUID)?crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,function(c){var r=Math.random()*16|0;return (c=="x"?r:(r&3|8)).toString(16)})}
async function pedirSeguro(e){
  e.preventDefault();var b=e.target.querySelector("button[type=submit]");b.disabled=true;b.textContent="Enviando…";
  try{
    var segs=[].slice.call(document.querySelectorAll(".sSeg:checked")).map(function(c){return c.value});
    var o=$("sOutra").value.trim();if(o)segs.push("Outra: "+o);
    if(!segs.length)throw new Error("Escolha pelo menos uma seguradora.");
    if(segs.length>MAX_SEG)throw new Error("Escolha no máximo "+MAX_SEG+" seguradoras por pedido.");
    if(segs.length<3&&!confirm("Você escolheu só "+segs.length+" seguradora(s). Com 3 ou mais dá para comparar melhor. Enviar assim mesmo?"))throw null;
    var cobs=[].slice.call(document.querySelectorAll(".sCob:checked")).map(function(c){return COBERTURAS[Number(c.value)]});
    var m=maqAtual,pedido=novoId();
    var base={pedido:pedido,maquina:atual,maquina_desc:[m.tipo,m.marca,m.modelo,m.ano].join(" "),horas:horAtual(m),
      valor:num($("sValor").value),coberturas:cobs,
      cidade:$("sCidade").value.trim(),uf:$("sUf").value.trim().toUpperCase(),telefone:$("sTel").value.trim(),
      obs:$("sObs").value.trim()||null,link_passaporte:$("sLink").checked?linkMaq(atual):null};
    var r=await sb.from("cotacoes_seguro").insert(segs.map(function(s){return Object.assign({seguradora:s},base)}));
    if(r.error)throw r.error;
    var y=window.scrollY;await abrir(atual);window.scrollTo(0,y);
    alert("Pedido enviado para "+segs.length+" seguradora(s)! Os preços aparecem aqui, lado a lado, conforme chegam as respostas.");
  }catch(x){if(x)alert("Não foi possível enviar o pedido: "+((x&&x.message)||x));if(b.isConnected){b.disabled=false;b.textContent="Pedir cotações"}}
}

// ===== Apólices (gestão do seguro da máquina e da frota) =====
// A apólice fica visível só para o dono da máquina e para a equipe AgroPass (painel do Supabase).
// O comprador vê apenas "segurada até dd/mm/aaaa", se o dono deixar.
var AVISO_SEGURO_DIAS=30;
function vigStatus(fim){
  if(!fim)return {st:"sem",curto:"Sem seguro cadastrado",txt:"Sem seguro cadastrado"};
  var d=diasAte(fim);
  if(d<0)return {st:"venc",curto:"Seguro vencido",txt:"Vencido em "+dt(fim)};
  if(d<=AVISO_SEGURO_DIAS)return {st:"aviso",curto:"Seguro vence em "+d+" dia(s)",txt:"Vence em "+d+" dia(s), em "+dt(fim)};
  return {st:"ok",curto:"Segurada até "+dt(fim),txt:"Em vigor até "+dt(fim)};
}
async function buscarApolices(id){
  var r=await sb.from("apolices").select("*").eq("maquina",id).order("fim",{ascending:false});
  if(r.error){console.warn("Apólices:",r.error.message,"(rode o apolice_no_site.sql no Supabase)");return {erro:true}}
  return {lista:r.data||[]};
}
function apoliceHtml(ap,urls,cot){
  var h='<div class="card" id="cardApolice"><h2>📄 Seguro da máquina</h2>';
  if(ap.erro)return h+'<div class="vazio">Gestão de seguro indisponível no momento.</div></div>';
  if(!ap.lista.length)h+='<div class="vazio">Nenhuma apólice cadastrada. Guarde aqui a apólice desta máquina para acompanhar a vigência e não deixar vencer.</div>';
  ap.lista.forEach(function(a,i){
    var v=vigStatus(a.fim);
    h+='<div class="cot"><b>'+esc(a.seguradora)+(a.numero?' · apólice '+esc(a.numero):'')+'</b>'+
       '<small>Vigência: '+dt(a.inicio)+' a '+dt(a.fim)+(a.valor_segurado!=null?' · valor segurado '+brl(a.valor_segurado):'')+(a.premio!=null?' · prêmio '+brl(a.premio):'')+'</small>'+
       (i==0||v.st!="venc"?'<span class="tag seg-'+v.st+'">'+esc(v.txt)+'</span> ':'<span class="tag seg-sem">Apólice antiga</span> ')+
       (a.mostrar_no_passaporte?'':'<span class="tag">Oculta do comprador</span> ')+
       '<div class="row" style="margin-top:6px">'+(a.arquivo&&urls[a.arquivo]?'<a class="doc" href="'+esc(urls[a.arquivo])+'" target="_blank" rel="noopener">📄 Ver apólice</a>':'')+
       '<button class="mini" data-id="'+esc(a.id)+'" onclick="excluirApolice(this.dataset.id)">Excluir</button></div></div>';
  });
  var ult=ap.lista[0]&&vigStatus(ap.lista[0].fim);
  if(ult&&(ult.st=="aviso"||ult.st=="venc"))h+='<div class="msg erro">Hora de renovar: peça uma nova cotação no cartão abaixo.</div>';
  var fechada=((cot&&cot.lista)||[]).filter(function(c){return c.status=="fechado"})[0];
  h+='<hr style="border:0;border-top:1px solid var(--borda);margin:14px 0"><h2>Cadastrar apólice</h2><form onsubmit="salvarApolice(event)"><div class="grid">'+
     '<div><label>Seguradora</label><input id="aSeg" required maxlength="80" list="listaSeg" value="'+esc(fechada&&!/^Sem prefer/.test(fechada.seguradora)?fechada.seguradora.replace(/^Outra: /,""):"")+'"><datalist id="listaSeg">'+
       SEGURADORAS.slice(1,-1).map(function(s){return '<option value="'+esc(s)+'">'}).join("")+'</datalist></div>'+
     '<div><label>Nº da apólice</label><input id="aNum" maxlength="40"></div>'+
     '<div><label>Início da vigência</label><input id="aIni" type="date" required></div>'+
     '<div><label>Fim da vigência</label><input id="aFim" type="date" required></div>'+
     '<div><label>Valor segurado (R$)</label><input id="aValor" type="number" min="0"></div>'+
     '<div><label>Prêmio pago (R$/ano)</label><input id="aPremio" type="number" min="0"></div>'+
     '</div><div style="margin-top:12px"><label>Arquivo da apólice (PDF ou foto)</label><input id="aArq" type="file" accept="application/pdf,image/*"></div>'+
     '<div class="cobs" style="margin-top:8px"><label><input type="checkbox" id="aMostra" checked><span>Mostrar no passaporte que a máquina está segurada (só a data de vigência, nunca o documento nem valores)</span></label></div>'+
     '<p class="aviso">O documento da apólice fica visível só para você e para a equipe AgroPass.</p>'+
     '<button class="btn" type="submit">Salvar apólice</button></form></div>';
  return h;
}
async function salvarApolice(e){
  e.preventDefault();var b=e.target.querySelector("button[type=submit]");b.disabled=true;b.textContent="Enviando…";
  try{
    var ini=$("aIni").value,fim=$("aFim").value;
    if(fim<=ini)throw new Error("O fim da vigência precisa ser depois do início.");
    var f=$("aArq").files,arq=f.length?(await enviarFotos([f[0]]))[0]:null;
    var r=await sb.from("apolices").insert({maquina:atual,seguradora:$("aSeg").value.trim(),numero:$("aNum").value.trim()||null,
      inicio:ini,fim:fim,valor_segurado:num($("aValor").value),premio:num($("aPremio").value),arquivo:arq,
      mostrar_no_passaporte:$("aMostra").checked});
    if(r.error)throw r.error;
    var y=window.scrollY;await abrir(atual);window.scrollTo(0,y);
  }catch(x){alert("Não foi possível salvar a apólice: "+((x&&x.message)||x));if(b.isConnected){b.disabled=false;b.textContent="Salvar apólice"}}
}
async function excluirApolice(id){
  if(!confirm("Excluir esta apólice da máquina?"))return;
  var r=await sb.from("apolices").delete().eq("id",id);
  if(r.error){alert(r.error.message);return}
  var y=window.scrollY;await abrir(atual);window.scrollTo(0,y);
}

function linkMaq(id){return location.origin+location.pathname+"?m="+encodeURIComponent(id)}
function qr(){
  var el=$("qr");
  if(typeof qrcode==="undefined"){el.innerHTML='<span class="aviso">Não foi possível carregar o gerador de QR Code. Verifique a internet.</span>';return}
  var q=qrcode(0,"M");q.addData(linkMaq(atual));q.make();
  el.innerHTML=q.createSvgTag(5,2)+'<p class="aviso">Aponte a câmera do celular para abrir o passaporte desta máquina.<br>Link: '+esc(linkMaq(atual))+'</p>';
}

// ===== Comprador =====
async function consultar(id){
  var r=await sb.rpc("ver_maquina",{codigo:id});
  if(r.error)throw r.error;
  var m=r.data;if(!m)return null;
  m._urls=await urlsFotos(todasFotos(m));
  var s=await sb.rpc("seguro_ate",{codigo:id});
  m._seguro=s.error?null:s.data;
  return m;
}
function passaporteHtml(m){
  var regs=(m.registros||[]).slice().sort(porData),fm=m.fotos||{},urls=m._urls||{},h="";
  var nOf=regs.filter(function(x){return x.por_oficina}).length;
  h+='<div class="card"><div class="row" style="justify-content:space-between"><div><h2 style="margin:0">'+esc(m.tipo)+' '+esc(m.marca)+' '+esc(m.modelo)+'</h2><small class="aviso">'+esc(m.ano)+' · chassi '+esc(m.serie||m.id)+' · '+esc(m.horas)+' h</small></div>'+seloHtml(m.checagem,regs.length)+'</div>';
  if(m.preco)h+='<p style="margin:12px 0 0"><span class="preco">≈ '+brl(m.preco)+'</span><br><span class="aviso">Preço aproximado, não é preço fixo.</span></p>';
  h+='<p class="aviso">Checagem do dono: '+pct(m.checagem)+'% dos itens conferidos · '+regs.length+' registro(s) de manutenção'+(nOf?' · <b>'+nOf+' lançado(s) por oficina parceira</b>':'')+'.</p>'+
    (m._seguro?'<span class="tag seg-ok">🛡️ Máquina segurada até '+dt(m._seguro)+'</span>':'')+'</div>';
  var temFoto=FOTOS_MAQ.some(function(f){return fm[f[0]]&&urls[fm[f[0]]]});
  if(temFoto){
    h+='<div class="card"><h2>Fotos de comprovação</h2><div class="grid">';
    FOTOS_MAQ.forEach(function(f){var p=fm[f[0]];if(p&&urls[p])h+='<div class="slot"><label>'+f[1]+'</label><a href="'+esc(urls[p])+'" target="_blank" rel="noopener"><img src="'+esc(urls[p])+'" alt="'+esc(f[1])+'"></a></div>'});
    h+='</div></div>';
  }
  h+='<div class="card"><h2>Histórico de manutenção</h2>';
  if(!regs.length)h+='<div class="vazio">Sem registros.</div>';
  regs.forEach(function(x){h+=regHtml(x,urls)});
  h+='</div><div class="card"><h2>Itens da checagem</h2>';
  CHECK.forEach(function(t,i){h+='<div>'+((m.checagem||{})[i]?'✅':'⬜')+' '+esc(t)+'</div>'});
  h+='</div>';
  return h;
}
function naoAchou(id){return '<div class="card vazio">Nenhuma máquina encontrada com o chassi '+esc(id)+'. Confira o número e tente de novo.</div>'}
async function buscar(){
  var id=chassi($("codigo").value);
  if(!id)return;
  $("codigo").value=id;
  $("resultado").innerHTML='<div class="card vazio">Buscando…</div>';
  try{var m=await consultar(id)}catch(x){$("resultado").innerHTML='<div class="card vazio">Erro: '+esc(x.message)+'</div>';return}
  $("resultado").innerHTML=m?passaporteHtml(m):naoAchou(id);
}

// ===== Oficina parceira =====
var ofAprovada=false,ofMaq=null;
async function checarOficina(){
  var r=await sb.from("oficinas_aprovadas").select("id").eq("id",usuario.id).maybeSingle();
  ofAprovada=!!(r.data);
  $("ofAviso").innerHTML=ofAprovada?'':'<div class="msg erro">Seu cadastro de oficina está aguardando aprovação do AgroPass. Enquanto isso você pode consultar máquinas, mas ainda não pode lançar serviços. Informe este e-mail ao AgroPass: <b>'+esc(usuario.email)+'</b></div>';
  if(ofMaq)mostrarOf();
}
async function buscarOf(){
  var id=chassi($("ofCodigo").value);
  if(!id)return;
  $("ofCodigo").value=id;
  $("ofResultado").innerHTML='<div class="card vazio">Buscando…</div>';
  try{ofMaq=await consultar(id)}catch(x){$("ofResultado").innerHTML='<div class="card vazio">Erro: '+esc(x.message)+'</div>';return}
  if(!ofMaq){$("ofResultado").innerHTML=naoAchou(id);return}
  mostrarOf();
}
function mostrarOf(){
  var h="";
  if(ofAprovada)h+='<div class="card"><h2>Lançar serviço nesta máquina</h2><form onsubmit="addRegOf(event)">'+camposReg("o","Lançar no passaporte")+'</form></div>';
  $("ofResultado").innerHTML=h+passaporteHtml(ofMaq);
}
async function addRegOf(e){
  if(await salvarReg(e,"o",ofMaq.id)){alert("Serviço lançado no passaporte da máquina.");buscarOf()}
}
$("ofCodigo").addEventListener("keydown",function(e){if(e.key==="Enter")buscarOf()});
$("codigo").addEventListener("keydown",function(e){if(e.key==="Enter")buscar()});
</script>
</body>
</html>
