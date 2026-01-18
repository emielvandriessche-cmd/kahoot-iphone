<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">

<!-- iPhone / PWA settings -->
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Helper">

<title>Kahoot Stealth</title>

<style>
:root {
    --main: color-mix(in srgb, rgb(70, 23, 143) 80%, black);
    --main-soft: color-mix(in srgb, rgb(70, 23, 143) 50%, black);
    --main-dark: color-mix(in srgb, rgb(70, 23, 143) 90%, black);
}

body {
    margin: 0;
    background: var(--main-dark);
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, Arial, sans-serif;
    font-size: 13px;
}

#top {
    display: flex;
}

#zoek {
    flex: 1;
    padding: 10px;
    font-size: 15px;
    border: none;
    outline: none;
    background: var(--main);
    color: #fff;
}

#zoek::placeholder {
    color: rgba(255,255,255,0.6);
}

#clear {
    width: 40px;
    border: none;
    background: var(--main-soft);
    color: #fff;
    font-size: 18px;
}

#res {
    background: var(--main-dark);
}

.result {
    padding: 8px 10px;
    border-top: 1px solid rgba(255,255,255,0.15);
}

.result:active {
    background: rgba(255,255,255,0.15);
}

.best {
    background: var(--main-soft);
}

.answer {
    color: #c9b6ff;
    font-weight: bold;
}
</style>
</head>

<body>

<div id="top">
    <input id="zoek" placeholder="typ 1 woord…" autocomplete="off">
    <button id="clear">✕</button>
</div>

<div id="res"></div>

<script>
const data = [
["Christelijke stroming met paus als leider en veel aandacht voor sacramenten","Katholicisme"],
["Handelingen zijn goed als ze het meeste geluk opleveren","Utilitarisme"],
["Oud monotheïstisch geloof rond het verbond tussen God en het Joodse volk","Jodendom"],
["Islamitische stroming die leiderschap via familie van Mohammed benadrukt","Sjiisme"],
["Geluk door eenvoudige genoegens en het vermijden van pijn","Epicurisme"],
["Innerlijke rust door controle over emoties en aanvaarding","Stoïcisme"],
["Geloof in één God, gelijkheid en dienstbaarheid aan anderen","Sikhisme"],
["Levensbeschouwing gericht op het beëindigen van lijden via inzicht","Boeddhisme"],
["Waarheid is wat werkt in de praktijk","Pragmatisme"],
["Christendom met nadruk op de Bijbel en persoonlijk geloof","Protestantisme"],
["Christelijke stroming met oude rituelen en sterke tradities","Orthodoxie"],
["Levensleer met focus op moraal, respect en sociale harmonie","Confucianisme"],
["Grootste stroming binnen de islam, volgt de soenna van Mohammed","Soennisme"],
["Verzameling religies met karma, reïncarnatie en vele goden","Hindoeïsme"],
["Leven in harmonie met de Tao, de natuurlijke weg van het universum","Taoïsme"],
["Geloof dat geweldloosheid en zelfbeheersing centraal stelt","Jainisme / Jaïnisme"],
["Geloof dat natuur en voorwerpen een geest of ziel hebben","Animisme"],
["Mens en menselijke waardigheid staan centraal","Humanisme"],
["God en natuur zijn één","Pantheïsme"],
["Levensvisie die plezier en genot centraal stelt","Hedonisme"],
["Idee dat we niet kunnen weten of God bestaat","Agnosticisme"],
["Bescherming van natuur en milieu staat centraal","Ecologisme"],
["Kennis komt vooral uit het verstand en logisch denken","Rationalisme"],
["Spirituele mix met focus op zelfontwikkeling en energie","New Age"],
["Kennis komt uit ervaring en waarneming","Empirisme"],
["Geloof dat het leven geen vaste zin of waarden heeft","Nihilisme"],
["God schiep de wereld maar grijpt niet meer in","Deïsme"],
["Zoekt een directe, innerlijke ervaring van het goddelijke","Mystiek"],
["Wantrouwen tegenover vaste waarheden en grote verhalen","Postmodernisme"],
["Alles is te verklaren door natuur en wetenschap","Naturalisme"],
["Verbeteren van de mens met technologie","Transhumanisme"],
["Streeft naar gelijkheid tussen mannen en vrouwen","Feminisme"],
["Verborgen kennis voor innerlijke groei","Esoterie"],
["Afwijzing van gezag en staat","Anarchisme"],
["Gemeenschappelijk bezit en geen sociale klassen","Communisme"],
["Economisch systeem gebaseerd op privébezit en winst","Kapitalisme"],
["Vrijheid van het individu staat centraal","Liberalisme"],
["Behoud van tradities en bestaande waarden","Conservatisme"],
["Sterke verbondenheid met eigen volk en land","Nationalisme"]
];

const input = document.getElementById("zoek");
const res = document.getElementById("res");
const clear = document.getElementById("clear");

function score(q, t) {
    q = q.toLowerCase(); t = t.toLowerCase();
    let s = 0;
    for (let c of q) if (t.includes(c)) s++;
    if (t.includes(q)) s += 10;
    return s;
}

function copy(text) {
    navigator.clipboard.writeText(text).catch(()=>{});
}

function render() {
    const q = input.value.trim();
    res.innerHTML = "";
    if (!q) return;

    const m = data
        .map(d => [score(q, d[0]), d[0], d[1]])
        .sort((a,b)=>b[0]-a[0]);

    m.slice(0,6).forEach((r,i)=>{
        const d = document.createElement("div");
        d.className = "result" + (i===0?" best":"");
        d.innerHTML = `<div>${r[1]}</div><div class="answer">${r[2]}</div>`;
        d.onclick = ()=>copy(r[2]);
        res.appendChild(d);
    });
}

input.addEventListener("input", render);
clear.onclick = ()=>{ input.value=""; res.innerHTML=""; input.focus(); };
</script>

</body>
</html>
