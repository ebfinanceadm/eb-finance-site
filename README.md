<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EB Finance | Consórcios e Cartas Contempladas</title>
<meta name="description" content="EB Finance - Especialistas em consórcios imobiliários, veículos e cartas contempladas. Simule seu crédito e fale direto com um especialista.">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box}

body{
margin:0;
font-family:Poppins,Arial;
color:#fff;
background:
linear-gradient(rgba(7,23,58,.92),rgba(7,23,58,.92)),
url('https://images.unsplash.com/photo-1560518883-ce09059eeffa');
background-size:cover;
background-attachment:fixed;
background-position:center;
}

header{position:sticky;top:0;background:#07173a;display:flex;justify-content:space-between;align-items:center;padding:20px 50px;border-bottom:2px solid #d4af37;z-index:1000}
.logo{font-size:26px;font-weight:600;color:#d4af37}
nav a{color:#fff;margin-left:25px;text-decoration:none;font-weight:500}
nav a:hover{color:#d4af37}

.hero{padding:150px 20px 120px;text-align:center}
.hero h1{font-size:48px;color:#d4af37}
.hero p{font-size:20px;max-width:700px;margin:auto}

.btn{display:inline-block;margin-top:20px;padding:16px 32px;background:#d4af37;color:#07173a;text-decoration:none;font-weight:600;border-radius:8px;border:none;cursor:pointer}

.container{max-width:1200px;margin:auto}
.section{padding:90px 20px;text-align:center}
.section h2{font-size:36px;color:#d4af37}

.services-wrapper{margin-top:-60px;padding:0 20px 80px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:30px}
.card{background:#132c6b;padding:35px;border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,.35);transition:.3s}
.card:hover{transform:translateY(-10px)}
.card h3{color:#d4af37}

.offers{padding:80px 20px}
.offer-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:25px;margin-top:40px}
.offer{background:#132c6b;padding:25px;border-radius:10px}
.offer strong{color:#d4af37;font-size:22px}

.simulator{background:#132c6b;padding:40px;max-width:520px;margin:auto;border-radius:10px}
input{width:100%;padding:14px;margin:10px 0;border:none;border-radius:6px}
.result{margin-top:15px;font-size:18px;color:#d4af37;white-space:pre-line}

.testimonials{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:25px;margin-top:40px}
.testimonial{background:#132c6b;padding:25px;border-radius:10px}

.why{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:25px;margin-top:40px}
.why div{background:#132c6b;padding:25px;border-radius:10px}

.whatsapp{position:fixed;bottom:20px;right:20px;background:#25D366;color:white;font-size:24px;padding:16px 18px;border-radius:50%;text-decoration:none}

footer{background:#050f28;text-align:center;padding:40px 20px;border-top:2px solid #d4af37}
.social a{color:#d4af37;margin:0 10px;text-decoration:none}

@media(max-width:768px){
.hero h1{font-size:34px}
header{padding:15px 20px}
nav{display:none}
}

</style>
</head>

<body>

<header>
<div class="logo">EB Finance</div>
<nav>
<a href="#servicos">Serviços</a>
<a href="#ofertas">Cartas</a>
<a href="#simulador">Simulação</a>
<a href="#depoimentos">Clientes</a>
</nav>
</header>

<section class="hero">
<h1>Planejamento financeiro inteligente</h1>
<p>Consórcios, cartas contempladas e oportunidades exclusivas.</p>
<a class="btn" href="https://wa.me/5519974131712">Falar no WhatsApp</a>
</section>

<div class="services-wrapper" id="servicos">
<div class="container">
<div class="cards">

<div class="card"><h3>Consórcio Imobiliário</h3><p>Casas, terrenos e construção.</p></div>
<div class="card"><h3>Consórcio de Veículos</h3><p>Carros, motos e utilitários.</p></div>
<div class="card"><h3>Cartas Contempladas</h3><p>Aquisição rápida de crédito.</p></div>
<div class="card"><h3>Planejamento Financeiro</h3><p>Estratégia para conquistar patrimônio.</p></div>

</div>
</div>
</div>

<section class="offers" id="ofertas">
<div class="container">
<h2>Cartas contempladas</h2>

<div class="offer-grid">
<div class="offer"><strong>R$ 200.000</strong><p>Entrada reduzida</p></div>
<div class="offer"><strong>R$ 300.000</strong><p>Ideal para imóveis</p></div>
<div class="offer"><strong>R$ 400.000</strong><p>Alta procura</p></div>
</div>

</div>
</section>

<section class="section" id="simulador">
<div class="container">
<h2>Simule seu consórcio</h2>

<div class="simulator">

<input id="nome" placeholder="Seu nome">
<input id="credito" placeholder="Valor do crédito desejado (ex: 300000)">
<input id="entrada" placeholder="Entrada disponível (ex: 20000)">
<input id="prazo" placeholder="Prazo em meses (ex: 200)">

<button class="btn" onclick="simular()">Calcular parcela</button>

<div class="result" id="resultado"></div>

<button class="btn" onclick="enviarWhats()">Receber proposta no WhatsApp</button>

</div>

</div>
</section>

<!-- NOVO SIMULADOR ADICIONADO -->
<section class="section">
<div class="container">

<h2>Simulador de crédito imobiliário</h2>

<div style="max-width:600px;margin:40px auto;background:white;padding:30px;border-radius:10px;color:#333;box-shadow:0 0 10px rgba(0,0,0,0.2);">

<input type="number" id="entradaSimulador" placeholder="Valor de entrada">

<input type="number" id="parcelaSimulador" placeholder="Parcela que você consegue pagar">

<button class="btn" onclick="simularCredito()">Buscar opções</button>

<div id="resultadoSimulador" style="margin-top:25px"></div>

</div>

</div>
</section>

<section class="section" id="porque">
<div class="container">
<h2>Por que escolher a EB Finance</h2>

<div class="why">
<div>✔ Especialistas em consórcios</div>
<div>✔ Oportunidades exclusivas</div>
<div>✔ Atendimento rápido</div>
<div>✔ Planejamento financeiro seguro</div>
</div>

</div>
</section>

<section class="section" id="depoimentos">
<div class="container">
<h2>Depoimentos de clientes</h2>

<div class="testimonials">
<div class="testimonial">"Consegui minha carta contemplada com a EB Finance. Atendimento excelente."</div>
<div class="testimonial">"Equipe muito profissional e transparente."</div>
<div class="testimonial">"Consegui comprar meu imóvel graças ao planejamento deles."</div>
</div>

</div>
</section>

<a class="whatsapp" href="https://wa.me/5519974131712">💬</a>

<footer>
<h3>EB Finance</h3>
<p>WhatsApp: (19) 97413-1712</p>
<div class="social">
<a href="https://www.instagram.com/eb_finance_/">Instagram @ebfinance</a>
</div>
</footer>

<script>

let parcelaCalculada = 0

function simular(){

let credito=parseFloat(document.getElementById('credito').value)
let entrada=parseFloat(document.getElementById('entrada').value)
let prazo=parseFloat(document.getElementById('prazo').value)

if(!credito || !prazo){
alert('Preencha crédito e prazo')
return
}

if(!entrada){entrada=0}

let valorFinanciado = credito - entrada
if(valorFinanciado < 0){valorFinanciado = 0}

parcelaCalculada = (valorFinanciado/prazo)*1.25

let resultado = "Parcela aproximada: R$ "+parcelaCalculada.toFixed(2)
resultado += "\nEntrada considerada: R$ "+entrada.toFixed(2)


document.getElementById('resultado').innerText = resultado
}

function enviarWhats(){

let nome=document.getElementById('nome').value
let credito=document.getElementById('credito').value
let entrada=document.getElementById('entrada').value
let prazo=document.getElementById('prazo').value

let mensagem = `Olá, fiz uma simulação no site da EB Finance.%0A%0A`+
`Nome: ${nome}%0A`+
`Crédito desejado: R$ ${credito}%0A`+
`Entrada disponível: R$ ${entrada}%0A`+
`Prazo: ${prazo} meses%0A`+
`Parcela aproximada: R$ ${parcelaCalculada.toFixed(2)}`

let url = `https://wa.me/5519974131712?text=${mensagem}`

window.open(url,'_blank')

}

/* TABELA DO SEGUNDO SIMULADOR */

const tabela = [
{credito:100000, prazo:200, parcela:657},
{credito:100000, prazo:180, parcela:720},
{credito:100000, prazo:160, parcela:799},

{credito:150000, prazo:200, parcela:986},
{credito:150000, prazo:180, parcela:1081},
{credito:150000, prazo:160, parcela:1199},

{credito:180000, prazo:200, parcela:1184},
{credito:180000, prazo:180, parcela:1297},
{credito:180000, prazo:160, parcela:1439},

{credito:200000, prazo:200, parcela:1315},
{credito:200000, prazo:180, parcela:1441},
{credito:200000, prazo:160, parcela:1599},

{credito:250000, prazo:200, parcela:1644},
{credito:250000, prazo:180, parcela:1802},
{credito:250000, prazo:160, parcela:1999},

{credito:300000, prazo:200, parcela:1973},
{credito:300000, prazo:180, parcela:2162},
{credito:300000, prazo:160, parcela:2399}
]

function simularCredito(){

let parcelaCliente = Number(document.getElementById("parcelaSimulador").value)
let entradaCliente = Number(document.getElementById("entradaSimulador").value)

let abaixo = null
let acima = null
let entradaMatch = null

tabela.forEach(plano => {

if(plano.parcela <= parcelaCliente){

if(!abaixo || plano.parcela > abaixo.parcela){
abaixo = plano
}

}

if(plano.parcela > parcelaCliente){

if(!acima || plano.parcela < acima.parcela){
acima = plano
}

}

})

entradaMatch = tabela.find(p => entradaCliente >= p.credito * 0.2)

mostrarResultadosCredito(entradaMatch, abaixo, acima)

}

function mostrarResultadosCredito(entrada, abaixo, acima){

let html = "<h3>Opções encontradas</h3>"

if(entrada){

html += `
<div style="background:#f7f7f7;padding:15px;border-radius:8px;margin-bottom:10px">
<b>Opção baseada na entrada</b><br>
Crédito: R$ ${entrada.credito.toLocaleString()}<br>
Parcela: R$ ${entrada.parcela}<br>
Prazo: ${entrada.prazo} meses
</div>
`

}

if(abaixo){

html += `
<div style="background:#f7f7f7;padding:15px;border-radius:8px;margin-bottom:10px">
<b>Parcela mais próxima abaixo</b><br>
Crédito: R$ ${abaixo.credito.toLocaleString()}<br>
Parcela: R$ ${abaixo.parcela}<br>
Prazo: ${abaixo.prazo} meses
</div>
`

}

if(acima){

html += `
<div style="background:#f7f7f7;padding:15px;border-radius:8px;margin-bottom:10px">
<b>Parcela mais próxima acima</b><br>
Crédito: R$ ${acima.credito.toLocaleString()}<br>
Parcela: R$ ${acima.parcela}<br>
Prazo: ${acima.prazo} meses
</div>
`

}

document.getElementById("resultadoSimulador").innerHTML = html

}

</script>

</body>
</html>
