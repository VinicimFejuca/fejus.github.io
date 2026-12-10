<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Período de um sistema massa-mola</title>
<meta name="claude:search" content="Site de relatório experimental de física sobre o período de oscilação de um sistema massa-mola (movimento harmônico simples), do IFMS Três Lagoas. Dividido em três etapas: variação da massa, da constante elástica e da amplitude, com tabelas, gráficos e um simulador de mola animado. Visual de caderno de laboratório em tons de azul-petróleo.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700&family=IBM+Plex+Sans:wght@400;500&display=swap">
<style>
:root{--bg:#eef3f3;--card:#fff;--ink:#12262b;--mute:#5a6e73;--line:#cfdcdc;--acc:#0b6e78;--acc2:#c2571a;--soft:#dcebec;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1b1e;--card:#16272b;--ink:#e6f0f0;--mute:#93a9ad;--line:#2a4046;--acc:#4fc3cf;--acc2:#f0955a;--soft:#1d3338;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1b1e;--card:#16272b;--ink:#e6f0f0;--mute:#93a9ad;--line:#2a4046;--acc:#4fc3cf;--acc2:#f0955a;--soft:#1d3338;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 "IBM Plex Sans",system-ui,sans-serif;
background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);background-size:32px 32px;background-attachment:fixed}
body::after{content:"";position:fixed;inset:0;background:var(--bg);opacity:.82;z-index:-1}
h1,h2,h3{font-family:"Bricolage Grotesque",system-ui,sans-serif;line-height:1.15;margin:0 0 .5em}
header{max-width:960px;margin:0 auto;padding:40px 20px 8px}
h1{font-size:clamp(1.9rem,6vw,3.2rem);font-weight:700;max-width:16ch}
.sub{color:var(--mute);max-width:60ch;margin:0 0 20px}
.hero{display:grid;gap:20px;grid-template-columns:1fr;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px}
@media(min-width:720px){.hero{grid-template-columns:200px 1fr;align-items:center}}
.hero svg{width:100%;height:300px}
.ctl label{display:block;font-size:.9rem;margin-top:8px}
.ctl input{width:100%;accent-color:var(--acc)}
.big{font-family:"Bricolage Grotesque";font-size:2rem;color:var(--acc);font-weight:700}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);border-bottom:1px solid var(--line);margin-top:20px}
nav div{max-width:960px;margin:0 auto;padding:8px 20px;display:flex;gap:6px;overflow-x:auto}
nav button{font:500 .9rem "IBM Plex Sans";white-space:nowrap;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:20px;padding:6px 14px;cursor:pointer}
nav button[aria-selected=true]{background:var(--acc);color:var(--bg);border-color:var(--acc)}
nav button:focus-visible{outline:2px solid var(--acc2);outline-offset:2px}
main{max-width:960px;margin:0 auto;padding:20px}
section{display:none}section.on{display:block}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:18px;margin-bottom:16px}
.fx{font-family:"Bricolage Grotesque";font-size:1.3rem;text-align:center;padding:10px;background:var(--soft);border-radius:8px;margin:12px 0}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-size:.9rem;min-width:420px}
th,td{padding:6px 10px;text-align:right;border-bottom:1px solid var(--line)}
th{background:var(--soft);font-weight:500}
.chart svg{width:100%;height:auto;display:block}
.chart figcaption{font-size:.85rem;color:var(--mute);text-align:center}
figure{margin:0 0 16px}
.res{display:flex;flex-wrap:wrap;gap:12px}
.res div{flex:1 1 150px;border-left:4px solid var(--acc);padding:4px 12px;background:var(--soft);border-radius:0 8px 8px 0}
.res b{display:block;font:700 1.4rem "Bricolage Grotesque";color:var(--acc)}
.res span{font-size:.85rem;color:var(--mute)}
.pn{display:flex;justify-content:space-between;margin-top:10px}
.pn button{font:500 .95rem "IBM Plex Sans";border:1px solid var(--acc);background:none;color:var(--acc);padding:8px 16px;border-radius:8px;cursor:pointer}
footer{max-width:960px;margin:0 auto;padding:10px 20px 40px;color:var(--mute);font-size:.85rem}
.ax{stroke:var(--mute)}.gd{stroke:var(--line)}.tx{fill:var(--mute);font-size:11px}
</style>
</head>
<body>
<header>
<h1>O período de um sistema massa-mola</h1>
<p class="sub">Relatório experimental de Movimento Harmônico Simples. IFMS, campus Três Lagoas, 1º ano de Informática. Mexa nos controles e veja o período mudar.</p>
<div class="hero">
<svg id="sp" viewBox="0 0 200 300" aria-label="Mola oscilando"></svg>
<div class="ctl">
<div class="big" id="tout">T = 0,60 s</div>
<div>T = 2π√(m/k)</div><div style="font-size:.8rem;color:var(--mute)">Animação 3× mais lenta que o real.</div>
<label>Massa: <span id="mv">0,024</span> kg<input id="m" type="range" min="10" max="80" value="24"></label>
<label>Constante elástica: <span id="kv">2,25</span> N/m<input id="k" type="range" min="2" max="15" step="0.25" value="2.25"></label>
</div>
</div>
</header>
<nav><div role="tablist" id="tabs"></div></nav>
<main>

<section id="intro">
<div class="card"><h2>Introdução</h2>
<p>Um corpo de massa m preso a uma mola de constante elástica k, quando afastado do equilíbrio e solto, oscila porque a força elástica é restauradora: ela sempre aponta de volta para a posição de equilíbrio. Dentro do limite elástico, o movimento é descrito pelo Movimento Harmônico Simples (MHS).</p><p>O <b>período</b> (T) é o tempo de um ciclo completo, e a <b>constante elástica</b> (k) mede a rigidez da mola: quanto maior, mais força ela faz para o mesmo esticamento. Molas e oscilações aparecem em suspensões de veículos, relógios, instrumentos musicais e sismógrafos, por isso entender de que o período depende é útil muito além da sala de aula.</p><p>Este experimento muda <b>uma grandeza por vez</b> (massa, constante elástica ou amplitude) e mede o efeito no período. Esse cuidado de manter todo o resto constante é o que permite atribuir a mudança a uma única causa.</p>
<p><b>Pergunta:</b> como a massa, a constante elástica e a amplitude inicial influenciam o período?</p>
<p><b>Hipóteses:</b> T cresce com √m, diminui com o aumento de k e fica praticamente constante quando a amplitude varia.</p><p>A lógica por trás delas: uma massa maior tem mais inércia e demora mais para inverter o movimento; uma mola mais rígida puxa com mais força e acelera a massa mais depressa; e, no modelo ideal, uma amplitude maior só faz a massa percorrer um caminho maior com velocidade proporcionalmente maior, o que deixa o tempo do ciclo igual.</p></div>
<div class="card"><h2>Teoria</h2>
<p>Lei de Hooke: F = −kx. Para o sistema ideal:</p>
<div class="fx">T = 2π√(m/k)</div>
<p>De onde vem essa fórmula? Pela segunda lei de Newton, ma = −kx, ou seja, a = −(k/m)·x. A aceleração é proporcional ao deslocamento e de sinal oposto, que é a marca do MHS. Isso dá a frequência angular ω = √(k/m), e como T = 2π/ω, chega-se a T = 2π√(m/k).</p><p>Repare no que a fórmula diz: m aparece no numerador e k no denominador, e a amplitude <b>não aparece</b>. Esse é o isocronismo: o período não depende de quão longe se puxa a mola.</p><p><b>Linearização.</b> T não é linear em m nem em k, mas elevando ao quadrado obtêm-se retas: T² = (4π²/k)·m e T² = 4π²m·(1/k). Num gráfico de T² por m, o coeficiente angular é 4π²/k e permite estimar k. Num gráfico de T² por 1/k, o coeficiente angular é 4π²m e permite estimar m. Retas são fáceis de ajustar e de avaliar pelo R².</p><p>O modelo supõe mola de massa desprezível, ausência de atrito e resistência do ar, e deformação dentro do limite elástico.</p></div>
<div class="card"><h2>Montagem e método</h2>
<p>Mola helicoidal presa a um suporte rígido, conjunto de massas, régua milimetrada, marcador de posição e cronômetro digital. Em cada condição, foram cronometradas <b>dez oscilações completas, cinco vezes</b>. O período é T̄ = t̄/10 e a dispersão é ΔT = (t<sub>máx</sub> − t<sub>mín</sub>)/20.</p>
<div class="tw"><table><tr><th style="text-align:left">Etapa</th><th>Varia</th><th>Mantido constante</th></tr>
<tr><td style="text-align:left">1</td><td>massa m</td><td>k = 2,25 N/m; A₀ = 3 cm</td></tr>
<tr><td style="text-align:left">2</td><td>constante k</td><td>m = 0,024 kg; A₀ = 3 cm</td></tr>
<tr><td style="text-align:left">3</td><td>amplitude A₀</td><td>m = 0,048 kg; k = 3 N/m</td></tr></table></div></div><div class="card"><h3>Por que dez oscilações?</h3><p>O erro ao apertar o botão do cronômetro é de décimos de segundo e não depende de quanto tempo se mede. Medindo dez ciclos e dividindo por dez, esse erro é dividido por dez também. Repetir cinco vezes mostra o quanto as medidas se espalham.</p><h3>Cuidados</h3><p>Iniciar e parar o cronômetro sempre quando a massa passa pela mesma posição de referência, manter o movimento estritamente vertical, evitar esticar demais a mola, conferir a fixação do suporte e não posicionar os pés sob as massas suspensas.</p></div>
</section>

<section id="massa">
<div class="card"><h2>Etapa 1: variação da massa</h2><p>k = 2,25 N/m e A₀ = 3 cm. O período subiu de 0,5134 s para 0,9714 s quando a massa foi de 0,013 kg a 0,054 kg, compatível com T ∝ √m.</p>
<div class="tw"><table id="t1"></table></div></div>
<div class="card chart"><h3>Gráficos</h3><figure id="g1"></figure><p>A curva sobe cada vez mais devagar: dobrar a massa não dobra o período. Isso é o que se espera de T ∝ √m, e o expoente ajustado (0,448) ficou bem próximo de 0,5.</p><figure id="g2"></figure><p>Ao elevar T ao quadrado, os pontos se alinham numa reta (R² = 0,9998). Esse é o sinal mais forte de que a dependência com √m está correta.</p></div>
<div class="card"><h3>Constante elástica obtida</h3>
<p>Regressão: T² = 16,6216·m + 0,0501, com R² = 0,9998. Como o coeficiente angular vale 4π²/k:</p>
<div class="res"><div><b>2,375 N/m</b><span>k experimental</span></div><div><b>2,25 N/m</b><span>k de referência</span></div><div><b>5,56%</b><span>diferença relativa</span></div></div>
<p>O intercepto diferente de zero pode vir de efeitos não ideais e das incertezas.</p></div><div class="card"><h3>Comparando com a teoria</h3><p>Com k = 2,25 N/m, a fórmula ideal prevê T ≈ 0,478 s para m = 0,013 kg e T ≈ 0,973 s para m = 0,054 kg. Os valores medidos foram 0,513 s e 0,971 s. A diferença é maior com massas pequenas, onde o peso da própria mola pesa mais em relação ao conjunto.</p><p>Uma hipótese é que parte da massa da mola também oscile. Nesse caso T² = 4π²(m + mₛ/3)/k, e o intercepto de 0,0501 s² corresponderia a mₛ ≈ 8,6 g. É uma estimativa a verificar pesando a mola, não um resultado medido.</p></div>
</section>

<section id="constante">
<div class="card"><h2>Etapa 2: variação da constante elástica</h2><p>m = 0,024 kg e A₀ = 3 cm. O período caiu de 0,6594 s para 0,2932 s quando k passou de 2,25 para 15 N/m, compatível com T ∝ 1/√k. Uma mola mais rígida exerce maior força restauradora e oscila mais rápido.</p>
<div class="tw"><table id="t2"></table></div></div>
<div class="card chart"><h3>Gráficos</h3><figure id="g3"></figure><p>O período cai rapidamente nas primeiras molas e depois mais devagar. O expoente ajustado (−0,444) ficou próximo de −0,5, como em T ∝ 1/√k.</p><figure id="g4"></figure><p>Em T² por 1/k, os pontos seguem uma reta (R² = 0,9906), mas com mais dispersão que na etapa 1. Aqui só há quatro pontos, e as constantes das molas foram usadas como indicadas, sem conferência própria.</p></div>
<div class="card"><h3>Massa obtida</h3>
<p>Regressão: T² = 0,9612·(1/k) + 0,0239, com R² = 0,9906. Aqui o coeficiente angular vale 4π²m.</p>
<div class="res"><div><b>0,0243 kg</b><span>m experimental (24,35 g)</span></div><div><b>0,024 kg</b><span>m de referência</span></div><div><b>1,45%</b><span>diferença relativa</span></div></div><p>Um detalhe: todos os períodos medidos ficaram entre 8% e 17% acima do valor ideal para m = 0,024 kg (por exemplo, 0,607 s medido contra 0,562 s previsto para k = 3 N/m). Esse desvio sistemático para cima é coerente com a massa da mola e com o atraso humano ao cronometrar.</p></div>
</section>

<section id="amplitude">
<div class="card"><h2>Etapa 3: variação da amplitude</h2><p>m = 0,048 kg e k = 3 N/m, com amplitudes de 2, 4 e 8 cm. A diferença entre o maior e o menor período foi de apenas 0,0050 s.</p>
<div class="tw"><table id="t3"></table></div></div>
<div class="card chart"><figure id="g5"></figure>
<p>Com o eixo vertical começando em zero, os três pontos ficam praticamente alinhados numa horizontal: quadruplicar a amplitude (de 2 para 8 cm) mudou o período em apenas 0,005 s, cerca de 0,9%. Essa diferença está dentro da dispersão das medidas (ΔT entre 0,0035 s e 0,0085 s), então não há evidência de que a amplitude altere o período.</p><p>As razões T(A₀)/T₀ ficaram entre 1,0000 e 1,0087, compatíveis com o isocronismo do modelo ideal. Como só três amplitudes foram testadas, a conclusão vale para a faixa de 2 a 8 cm. Amplitudes muito maiores podem sair do regime elástico e quebrar o isocronismo.</p><p><b>Observação.</b> Com m = 0,048 kg e k = 3 N/m, a fórmula ideal prevê T ≈ 0,795 s, mas o período medido foi cerca de 0,58 s. Isso sugere que a massa ou a constante efetivas nesta etapa eram diferentes das indicadas. A conclusão sobre a amplitude não é afetada, pois compara períodos medidos entre si com o mesmo conjunto, mas vale conferir os valores de m e k antes de repetir a etapa.</p></div>
</section>

<section id="conclusao">
<div class="card"><h2>Incertezas e fontes de erro</h2>
<p>A principal fonte é o tempo de reação ao iniciar e parar o cronômetro. Medir dez oscilações reduz o efeito, mas não o elimina. Também contam oscilações laterais, atrito interno da mola, resistência do ar, a massa da mola real e a instabilidade do suporte.</p>
<div class="tw"><table><tr><th style="text-align:left">Etapa</th><th>Faixa de ΔT (s)</th></tr>
<tr><td style="text-align:left">Massa</td><td>0,0030 a 0,0070</td></tr><tr><td style="text-align:left">Constante elástica</td><td>0,0010 a 0,0065</td></tr><tr><td style="text-align:left">Amplitude</td><td>0,0035 a 0,0085</td></tr></table></div>
<p>Esses valores são a dispersão entre repetições, não a incerteza total. A resolução do cronômetro e as incertezas de m e k não foram informadas.</p><h3>Como melhorar</h3><p>Usar cronometragem eletrônica ou análise de vídeo, pesar as massas e a mola, conferir previamente as constantes elásticas, medir mais valores de massa e de amplitude e manter a mesma posição de referência em todas as medições.</p></div>
<div class="card"><h2>Conclusão</h2>
<p><b>Massa:</b> o período aumentou com a massa (T ∝ √m) e a linearização (R² = 0,9998) deu k = 2,375 N/m, próximo de 2,25 N/m.</p>
<p><b>Constante elástica:</b> o período diminuiu com k (T ∝ 1/√k) e a regressão (R² = 0,9906) deu m = 0,0243 kg, próximo de 0,024 kg.</p>
<p><b>Amplitude:</b> os períodos ficaram praticamente iguais de 2 a 8 cm.</p>
<p>No conjunto, os resultados concordam com T = 2π√(m/k), dentro dos intervalos medidos.</p></div>
</section>

<div class="pn"><button id="prev">Anterior</button><button id="next">Próxima</button></div>
</main>
<footer>Fontes: roteiro experimental da atividade e dados brutos do relatório do estudante, com médias, dispersões e regressões conferidas.</footer>

<script>
const S=[["intro","Introdução"],["massa","Etapa 1: massa"],["constante","Etapa 2: constante k"],["amplitude","Etapa 3: amplitude"],["conclusao","Conclusão"]];
const tabs=document.getElementById("tabs"),prev=document.getElementById("prev"),next=document.getElementById("next");
S.forEach(([id,l])=>{const b=document.createElement("button");b.textContent=l;b.dataset.id=id;b.setAttribute("role","tab");b.onclick=()=>go(id);tabs.appendChild(b)});
function go(id,q){if(!S.some(s=>s[0]===id))id="intro";
document.querySelectorAll("section").forEach(s=>s.classList.toggle("on",s.id===id));
tabs.querySelectorAll("button").forEach(b=>b.setAttribute("aria-selected",b.dataset.id===id));
const i=S.findIndex(s=>s[0]===id);prev.style.visibility=i?"visible":"hidden";next.style.visibility=i<S.length-1?"visible":"hidden";prev.dataset.t=S[i-1]?S[i-1][0]:"";next.dataset.t=S[i+1]?S[i+1][0]:"";
if(location.hash!=="#"+id)history.replaceState(null,"","#"+id);if(!q)scrollTo(0,document.querySelector("nav").offsetTop)}
prev.onclick=()=>go(prev.dataset.t);next.onclick=()=>go(next.dataset.t);
addEventListener("hashchange",()=>go(location.hash.slice(1)));
const f=(v,d)=>v.toFixed(d).replace(".",",");
function tbl(id,head,rows){document.getElementById(id).innerHTML="<tr>"+head.map(h=>"<th>"+h+"</th>").join("")+"</tr>"+rows.map(r=>"<tr>"+r.map(c=>"<td>"+c+"</td>").join("")+"</tr>").join("")}
const D1=[[.013,5.134,.070,.5134,.2636],[.023,6.594,.030,.6594,.4348],[.033,7.726,.050,.7726,.5969],[.043,8.778,.035,.8778,.7705],[.054,9.714,.070,.9714,.9436]];
const D2=[[2.25,6.594,.030,.6594,.4444,.4348],[3,6.068,.010,.6068,.3333,.3682],[9.81,3.412,.030,.3412,.1019,.1164],[15,2.932,.065,.2932,.0667,.0860]];
const D3=[[2,5.758,.035,.5758,1],[4,5.808,.070,.5808,1.0087],[8,5.800,.085,.5800,1.0073]];
tbl("t1",["m (kg)","t̄ (s)","Δt (s)","T̄ (s)","T̄² (s²)"],D1.map(r=>[f(r[0],3),f(r[1],3),f(r[2],3),f(r[3],4),f(r[4],4)]));
tbl("t2",["k (N/m)","t̄ (s)","Δt (s)","T̄ (s)","1/k (m/N)","T̄² (s²)"],D2.map(r=>[f(r[0],2),f(r[1],3),f(r[2],3),f(r[3],4),f(r[4],4),f(r[5],4)]));
tbl("t3",["A₀ (cm)","t̄ (s)","Δt (s)","T̄ (s)","T(A₀)/T₀"],D3.map(r=>[r[0],f(r[1],3),f(r[2],3),f(r[3],4),f(r[4],4)]));
function chart(id,pts,xl,yl,fn,cap,o){o=o||{};const W=640,H=330,L=64,R=14,T=12,B=48;
const xs=pts.map(p=>p[0]),ys=pts.map(p=>p[1]);let x0=Math.min(...xs),x1=Math.max(...xs),px=(x1-x0)*.08;x0-=px;x1+=px;
const cv=[];if(fn)for(let i=0;i<=60;i++){const x=x0+(x1-x0)*i/60;cv.push([x,fn(x)])}
const ya=ys.concat(cv.map(c=>c[1]));let y0=Math.min(...ya),y1=Math.max(...ya),py=(y1-y0)*.1;y0-=py;y1+=py;if(o.y){y0=o.y[0];y1=o.y[1]}
const X=v=>L+(v-x0)/(x1-x0)*(W-L-R),Y=v=>H-B-(v-y0)/(y1-y0)*(H-B-T),n=v=>String(+v.toPrecision(3)).replace(".",",");
let s='<svg viewBox="0 0 '+W+' '+H+'" role="img" aria-label="'+cap+'">';
for(let i=0;i<=4;i++){const a=x0+(x1-x0)*i/4,b=y0+(y1-y0)*i/4;
s+='<line class="gd" x1="'+X(a)+'" x2="'+X(a)+'" y1="'+T+'" y2="'+(H-B)+'"/><text class="tx" x="'+X(a)+'" y="'+(H-B+16)+'" text-anchor="middle">'+n(a)+'</text>';
s+='<line class="gd" y1="'+Y(b)+'" y2="'+Y(b)+'" x1="'+L+'" x2="'+(W-R)+'"/><text class="tx" x="'+(L-6)+'" y="'+(Y(b)+4)+'" text-anchor="end">'+n(b)+'</text>'}
s+='<rect class="ax" x="'+L+'" y="'+T+'" width="'+(W-L-R)+'" height="'+(H-B-T)+'" fill="none"/>';
if(cv.length)s+='<polyline fill="none" stroke="var(--acc)" stroke-width="2.5" points="'+cv.map(c=>X(c[0]).toFixed(1)+","+Y(c[1]).toFixed(1)).join(" ")+'"/>';
pts.forEach(p=>s+='<circle cx="'+X(p[0])+'" cy="'+Y(p[1])+'" r="5.5" fill="var(--acc2)"/>');
s+='<text class="tx" x="'+(L+(W-L-R)/2)+'" y="'+(H-8)+'" text-anchor="middle" style="font-size:12px">'+xl+'</text><text class="tx" transform="translate(14 '+(T+(H-B-T)/2)+') rotate(-90)" text-anchor="middle" style="font-size:12px">'+yl+'</text></svg><figcaption>'+cap+'</figcaption>';
document.getElementById(id).innerHTML=s}
chart("g1",D1.map(r=>[r[0],r[3]]),"Massa m (kg)","Período T (s)",x=>3.587*Math.pow(x,.448),"Gráfico 1. Período em função da massa. Ajuste: T = 3,587·m^0,448 (R² = 0,9997).");
chart("g2",D1.map(r=>[r[0],r[4]]),"Massa m (kg)","T² (s²)",x=>16.6216*x+.0501,"Gráfico 2. T² em função de m. Ajuste linear: T² = 16,6216·m + 0,0501 (R² = 0,9998).");
chart("g3",D2.map(r=>[r[0],r[3]]),"Constante k (N/m)","Período T (s)",x=>.9619*Math.pow(x,-.444),"Gráfico 3. Período em função de k. Ajuste: T = 0,9619·k^−0,444 (R² = 0,9953).");
chart("g4",D2.map(r=>[r[4],r[5]]),"1/k (m/N)","T² (s²)",x=>.9612*x+.0239,"Gráfico 4. T² em função de 1/k. Ajuste linear: T² = 0,9612·(1/k) + 0,0239 (R² = 0,9906).");
chart("g5",D3.map(r=>[r[0],r[3]]),"Amplitude inicial A₀ (cm)","Período T (s)",null,"Gráfico 5. Período em função da amplitude, com eixo vertical a partir de zero: a variação é quase nula.",{y:[0,.8]});
/* simulador */
const sp=document.getElementById("sp"),mI=document.getElementById("m"),kI=document.getElementById("k"),mv=document.getElementById("mv"),kv=document.getElementById("kv"),tout=document.getElementById("tout");
let m,k,T;function upd(){m=mI.value/1000;k=+kI.value;T=2*Math.PI*Math.sqrt(m/k);
mv.textContent=f(m,3);kv.textContent=f(k,2);tout.textContent="T = "+f(T,2)+" s"}
mI.oninput=kI.oninput=upd;upd();
const rm=matchMedia("(prefers-reduced-motion: reduce)").matches;
function draw(t){const y=140+(rm?0:50*Math.cos(2*Math.PI*t/1000/(3*T))),n=14,top=20;let p="100,"+top+" 100,40";
for(let i=1;i<=n;i++){p+=" "+(i%2?80:120)+","+(40+(y-40-30)*i/(n+1))}
p+=" 100,"+(y-30)+" 100,"+y;const s=26+m*600;
sp.innerHTML='<line x1="50" x2="150" y1="'+top+'" y2="'+top+'" stroke="var(--mute)" stroke-width="6"/><polyline fill="none" stroke="var(--acc)" stroke-width="3" points="'+p+'"/><rect x="'+(100-s/2)+'" y="'+y+'" width="'+s+'" height="'+s*.8+'" rx="4" fill="var(--acc2)"/>';
if(!rm)requestAnimationFrame(draw)}
requestAnimationFrame(draw);
go(location.hash.slice(1),true);
</script>
</body>
</html>
