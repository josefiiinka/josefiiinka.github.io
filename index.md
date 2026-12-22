---
layout: homepage
title: Mateřství a rodinný život
lang: cs
translation_key: home
description: "Josefína Drbálková, novinářka a máma tří synů. Články o rodinném životě a podpůrné rozhovory o kojení a mateřství v Dolních Břežanech u Prahy."
locale: cs_CZ
seo:
  type: WebSite
  name: Mama Rafiki
canonical_url: https://mamarafiki.cz/cs/
sitemap: false
permalink: /
---
<html lang="cs">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
{% seo %}
{% include search_metadata.html %}
{% include alternate_languages.html %}
<style>
*{box-sizing:border-box}body{margin:0;background:#f7f7f7;color:#171717;font-family:Arial,Helvetica,sans-serif;font-size:16px}button,a{-webkit-tap-highlight-color:transparent}button{font:inherit;color:inherit}a{color:inherit}
.languages{position:absolute;top:30px;right:5vw;display:flex;gap:20px;font-size:14px;z-index:2}.languages a{text-decoration:none;padding:8px 0}.languages [aria-current]{border-bottom:1px solid #171717}
.footer-contact{border:0;background:transparent;padding:12px;margin:-12px 0;cursor:pointer}
.footer-contact:hover{text-decoration:underline;text-underline-offset:3px}
.footer-contact:focus-visible{outline:2px solid #171717;outline-offset:2px}
main{min-height:calc(100svh - 104px);display:grid;place-items:center;padding:46px 16px 18px}
.tiles{container-type:inline-size;position:relative;width:min(100%,1040px,max(590px,calc(145svh - 246px)));aspect-ratio:960/660}
.tile{position:absolute;left:var(--x);top:var(--y);width:var(--d);aspect-ratio:1;border:1px solid #c8c8c8;border-radius:50%;padding:0;display:flex;align-items:center;justify-content:center;flex-direction:column;background:#fff;cursor:pointer;transform:translate(-50%,-50%);font-size:2.55cqw;transition:transform .18s,border-color .18s}
.tile:hover{transform:translate(-50%,-50%) scale(1.035);border-color:#171717}
button:focus-visible,a:focus-visible{outline:2px solid #171717;outline-offset:4px}
.center{--x:50%;--y:49%;--d:30%;background:#222;color:white;border:0;gap:1.55cqw}
.center .tile-name{font-size:6.4cqw;letter-spacing:-.4cqw;line-height:.94}
.byline{font-size:1.48cqw;line-height:1.42}
.work,.write,.offer{background:#e8e8e8;border-color:#dedede;font-size:3.3cqw}
.work{--x:50%;--y:13%;--d:17%}
.write{--x:21%;--y:32%;--d:21%}
.offer{--x:79%;--y:32%;--d:21%}
.inspire{--x:23%;--y:73%;--d:15%}
.reading{--x:77%;--y:73%;--d:15%}
.reflections{--x:50%;--y:86%;--d:16%}
html[lang=en] .tiles .tile.inspire .tile-name,html[lang=en] .reflections{font-size:1.9cqw}
footer{text-align:center;color:#666;font-size:14px;padding:4px 0 22px}
dialog{border:1px solid #ddd;border-radius:6px;background:#fff;color:#171717;padding:44px;width:min(680px,calc(100% - 32px));max-height:85svh;box-shadow:0 30px 100px #0002}dialog::backdrop{background:#0004;backdrop-filter:blur(5px)}dialog h2{font:400 42px/1.15 Georgia,serif;margin:0 50px 30px 0}dialog h3{font:400 26px Georgia,serif;margin-top:36px}.close{position:absolute;right:18px;top:16px;border:0;background:#f1f1f1;width:40px;height:40px;border-radius:50%;font-size:26px;cursor:pointer}.contact{font-size:18px;line-height:1.8}.contact p{margin:12px 0}.contact a{text-underline-offset:5px;overflow-wrap:anywhere}.article-list{list-style:none;padding:0;margin:0}.article-list li{border-bottom:1px solid #e5e5e5}.article-list a{padding:18px 0;display:flex;justify-content:space-between;gap:20px;text-decoration:none;font-size:18px;line-height:1.5}.article-list a:hover{text-decoration:underline;text-underline-offset:4px}.article-list span{flex:none;color:#777}.soon{line-height:1.7;color:#666}
.offer-copy,.daily-reflection{line-height:1.75}
.about-label,.about-scope,.daily-reflection time{color:#555;font-size:15px}
.daily-reflection+.daily-reflection{border-top:1px solid #ddd;margin-top:24px;padding-top:24px}
.daily-reflection p{margin:8px 0 0}
.offer-copy address{font-style:normal;margin:20px 0}
.support-contact{border:0;border-radius:30px;padding:13px 26px;background:#171717;color:white;cursor:pointer}
.inspiration-names{list-style:none;padding:0;margin:0;font-size:18px;line-height:1.6}
.inspiration-names li{padding:14px 0;border-bottom:1px solid #e5e5e5}
@media(max-width:700px){
.languages{top:12px;right:20px}
.tiles{width:min(100%,460px);aspect-ratio:100/145}
.tile{font-size:4.6cqw}
.center{--y:51%;--d:52%;gap:3cqw}
.center .tile-name{font-size:11cqw;letter-spacing:-.65cqw}
.byline{font-size:2.95cqw}
.work,.write,.offer{--d:34%;font-size:5.7cqw}
.work{--y:12.5%}
.write{--x:18%;--y:27%}
.offer{--x:82%;--y:27%}
.inspire{--x:16%;--y:72%;--d:29%}
.reading{--x:84%;--y:72%;--d:29%}
.reflections{--y:85%;--d:38%;font-size:5.5cqw}
html[lang=en] .tiles .tile.inspire .tile-name{font-size:3.65cqw}
html[lang=en] .reflections{font-size:4.6cqw}
dialog{padding:32px 22px}dialog h2{font-size:32px}.article-list a{font-size:16px;gap:8px}.article-list span{max-width:28%}
}
@media(prefers-reduced-motion:reduce){.tile{transition:none}}
.ticker{display:flex;align-items:stretch;background:#191919;color:white;font-size:15px;margin-bottom:12px}
.ticker strong,.ticker-toggle{display:grid;place-items:center;flex:none;background:white;color:#191919;border:1px solid #191919}
.ticker strong{text-transform:uppercase;letter-spacing:.08em;padding:0 20px;font-size:14px}
.ticker button{cursor:pointer}
.ticker-window{min-width:0;flex:1;overflow-x:auto;scrollbar-width:thin}
.ticker-track,.ticker-items{display:flex;width:max-content;min-width:100%}
.ticker-items{justify-content:space-around;align-items:center}
.ticker-items button{border:0;background:none;white-space:nowrap;min-height:46px;padding:0 18px}
.ticker-items button:before{content:"";display:inline-block;width:5px;height:5px;border-radius:50%;background:currentColor;vertical-align:middle;margin-right:28px}
.ticker-items button:hover{text-decoration:underline;text-underline-offset:4px}
.ticker button:focus-visible{outline:2px solid currentColor;outline-offset:-4px}
.ticker-toggle{width:46px}
.ticker-toggle[hidden]{display:none}
.ticker-toggle:before{content:"";width:5px;height:14px;border:solid currentColor;border-width:0 3px}
.ticker.paused .ticker-toggle:before{width:0;height:0;border-width:8px 0 8px 12px;border-color:transparent transparent transparent currentColor}
.ticker.running .ticker-window{overflow:clip;container-type:inline-size}
.ticker.running .ticker-items{min-width:100cqw;flex:none}
.ticker.running .ticker-track{animation:roll var(--duration,30s) linear infinite}
.ticker.paused .ticker-track,body:has(dialog[open]) .ticker-track{animation-play-state:paused}
@media(hover:hover){.ticker-window:hover .ticker-track{animation-play-state:paused}}
@keyframes roll{to{transform:translateX(-50%)}}
.ticker:not(.running) .ticker-items[aria-hidden]{display:none}
.ticker:not(.running) .ticker-items{flex-wrap:wrap;width:100%}
.ticker:not(.running) .ticker-track{width:100%}
.ticker:not(.running) .ticker-items button{white-space:normal}
@media(max-width:700px){.ticker strong{font-size:12px;padding:0 9px}.ticker{font-size:14px}}
</style>
<link rel="stylesheet" href="{{ '/assets/css/typography.css?v=' | append: site.github.build_revision | relative_url }}">
</head>
<body>
{% include language_switcher.html homepage=true %}
<main>
<div class="tiles" aria-label="Mama rafiki — rozcestník">
<button class="tile center" data-dialog="contact" aria-haspopup="dialog" aria-label="Mama rafiki – otevřít kontakt"><span class="tile-name">Mama<br>rafiki</span><span class="byline">Josefína Drbálková<br>novinářka</span></button>
<button class="tile write" data-dialog="writing" aria-haspopup="dialog"><span class="tile-name">Píšu</span></button>
<button class="tile offer" data-dialog="offering" aria-haspopup="dialog"><span class="tile-name">Nabízím</span></button>
<button class="tile work" data-dialog="working" aria-haspopup="dialog"><span class="tile-name">Pracuji</span></button>
<button class="tile reflections" data-dialog="reflections" aria-haspopup="dialog"><span class="tile-name">Reflexe</span></button>
<button class="tile inspire" data-dialog="inspiration" aria-haspopup="dialog"><span class="tile-name">Věřím</span></button>
<button class="tile reading" data-dialog="reading" aria-haspopup="dialog"><span class="tile-name">Čtu</span></button>
</div>

</main>
<aside class="ticker" aria-label="Aktuálně">
<strong>Aktuálně</strong>
<div class="ticker-window"><div class="ticker-track"><div class="ticker-items">
<button type="button" data-dialog="reflections" aria-haspopup="dialog">22. 12. · Co mě baví a co můžu sdílet s dětmi?</button>
<button type="button" data-dialog="offering" aria-haspopup="dialog">Nabízím podpůrné rozhovory o mateřství</button>
<button type="button" data-dialog="writing" aria-haspopup="dialog">Z archivu · Zajímavá škola pro syna v Albánii</button>
</div></div></div>
<button type="button" class="ticker-toggle" aria-label="Pozastavit pás" hidden></button>
</aside>
<footer><button class="footer-contact" data-dialog="contact" aria-haspopup="dialog" aria-label="Mama rafiki – otevřít kontakt">Mama rafiki</button></footer>
<dialog id="reflections" aria-labelledby="reflections-title"><button class="close" aria-label="Zavřít">×</button><h2 id="reflections-title">Reflexe</h2>
<article class="daily-reflection"><time datetime="2026-12-22">22. 12. 2026</time><p>Ráda bych zjistila, co mě přirozeně baví a které z těchto činností mohu sdílet se svými dětmi. Nechci neustále vymýšlet aktivity, jejichž jediným účelem je děti zabavit nebo rozvíjet. Chtěla bych, aby se stávaly součástí mého života, stejně jako jsem já součástí toho jejich. Myslím si, že děti mohou mnoho získat už jen tím, že vidí dospělého člověka, který se s opravdovým zájmem něčemu věnuje. Nemusím se neustále stylizovat do role jejich učitelky, animátorky nebo vychovatelky.</p></article>
<article class="daily-reflection"><time datetime="2026-12-20">20. 12. 2026</time><p>Přemýšlím o životním stylu rodin v prostředí, ve kterém žijeme. Mám pocit, že jedním z problémů současného rodičovství je skutečnost, že rodiče často nemají vlastní zájmy, kterým by se mohli věnovat společně se svými dětmi. Místo společného života tak organizují život svých dětí, převážejí je z jednoho kroužku na druhý a postupně mohou ztrácet nejen sami sebe, ale i příležitost své děti skutečně poznávat. Vzniká zvláštní situace, kdy rodiče věnují dětem obrovské množství času, a přesto s nimi nemusejí mnoho skutečně prožívat.</p></article>
</dialog>
<dialog id="contact" aria-labelledby="contact-title"><button class="close" aria-label="Zavřít">×</button><h2 id="contact-title">Kontakt</h2><div class="contact"><p>Josefína Drbálková</p><p><a href="tel:+420602316755">+420 602 316 755</a><br><a href="mailto:josefina.drbalkova@email.cz">josefina.drbalkova@email.cz</a></p></div></dialog>
<dialog id="writing" aria-labelledby="writing-title"><button class="close" aria-label="Zavřít">×</button><h2 id="writing-title">Píšu</h2><h3>Články</h3><time datetime="2026-10-29">29. 10. 2026</time><ul class="article-list"><li><a href="{{ '/assets/pdf/vsichni-porad-nadavaji-na-stary-2026-10-29.pdf' | relative_url }}" download>Všichni pořád nadávají na starý, ale možná právě oni ví jak žít<span>PDF</span></a></li><li><a href="{{ '/assets/pdf/posledni-den-v-druzine-uz-jsem-nic-necitila-2026-10-28.pdf' | relative_url }}" download>Poslední den v družině už jsem nic necítila<span>PDF</span></a></li><li><a href="{{ '/assets/pdf/jak-muze-neci-chyba-ukazat-na-mou-vlastni-2026-10-27.pdf' | relative_url }}" download>Jak může něčí „chyba“ ukázat na mou vlastní<span>PDF</span></a></li><li><a href="{% link cs/clanek_skola_v_albanii.html %}">Zajímavá škola pro syna? Našli jsme ji v Albánii.<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_materstvi_jako_profese.html %}">Mateřství jako profese – Hledání vlastního systému<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_navrat_domu.html %}">Návrat domů – Proč jsem dala výpověď ve školní družině<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kdyz_potkas_druzinarku.html %}">Když pak potkáš svoji družinářku na ulici<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_uz_se_nebojim_zimy.html %}">Už se nebojím zimy<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kde_si_dobijim_baterky.html %}">Kde si doopravdy dobíjím baterky<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_3_posledni_rande_bez_deti.html %}">Poslední rande bez dětí<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_materska_jako_sance.html %}">Mateřská jako šance<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kapacita_time_management.html %}">Musím být mistr time managementu, abych si našla 10 minut denně na španělštinu?<span aria-hidden="true">↗</span></a></li></ul><h3><a href="/cs/laktacni-poradenstvi/">Laktační poradenství</a></h3><ul class="article-list"><li><a href="/cs/problemem-neni-voda-ale-susene-mleko/">Problémem není voda, ale sušené mléko<span aria-hidden="true">↗</span></a></li></ul><h3>Deník</h3><ul class="article-list"><li><a href="{% link cs/denik_vasik_jako_fotbalista.html %}">Vašík jako fotbalista<span aria-hidden="true">↗</span></a></li></ul></dialog>
<dialog id="inspiration" aria-labelledby="inspiration-title"><button class="close" aria-label="Zavřít">×</button><h2 id="inspiration-title">Věřím</h2><ul class="inspiration-names"><li>Jiří Halda</li><li>Milan Studnička</li><li>Štěpánka Cimlová a Robert Čapek</li><li>Dalibor Špok</li><li>Margit Slimáková</li><li>Barbara Paldus</li></ul></dialog>
<dialog id="reading" aria-labelledby="reading-title"><button class="close" aria-label="Zavřít">×</button><h2 id="reading-title">Čtu</h2><h3>Výchova jako teoretický problém od Jiřího Pelikána</h3><p style="line-height:1.7">Kniha se zabývá tím, jak výchova ovlivňuje člověka, co jí chceme dosáhnout a za jakých podmínek se nám to může podařit. Je to odborné přemýšlení o základech výchovy a o vztahu mezi vychovatelem a vychovávaným.</p></dialog>
<dialog id="offering" aria-labelledby="offering-title"><button class="close" aria-label="Zavřít">×</button><h2 id="offering-title">Nabízím</h2><div class="offer-copy">
<p class="about-label">Josefína Drbálková · novinářka a máma</p>
<h3>Prostor pro vás a vaše mateřství</h3>
<p>Nabízím podpůrné rozhovory o kojení a mateřství — prostor pro vaše otázky, naslouchání a sdílení zkušeností.</p>
<p class="about-scope">Vycházím z vlastní zkušenosti s kojením. Nemám odborné vzdělání ani certifikaci v laktačním poradenství. Moje podpora nenahrazuje péči laktační poradkyně nebo zdravotníka.</p>
<p><a href="{% link cs/laktacni_poradenstvi.html %}">Podpora při kojení v Dolních Břežanech u Prahy</a></p>
<address>Dělnická 393, Dolní Břežany, 252 41</address>
<button class="support-contact" data-dialog="contact" aria-haspopup="dialog">Ozvěte se mi</button>
</div></dialog>
<dialog id="working" aria-labelledby="working-title"><button class="close" aria-label="Zavřít">×</button><h2 id="working-title">Pracuji</h2><div class="contact"><p>Jsem Josefína Drbálková, novinářka.</p><p><a href="mailto:josefina.drbalkova@email.cz">Napište mi</a></p></div></dialog>
<script>
const ticker=document.querySelector('.ticker'), track=ticker.querySelector('.ticker-track'), items=track.firstElementChild, toggle=ticker.querySelector('.ticker-toggle');
const copy=items.cloneNode(true);
copy.setAttribute('aria-hidden','true');
copy.querySelectorAll('button').forEach(button=>button.tabIndex=-1);
track.append(copy);
const motion=matchMedia('(prefers-reduced-motion: reduce)');
function updateTicker(){
 const run=!motion.matches&&!items.querySelector(':focus-visible');
 ticker.classList.toggle('running',run);
 toggle.hidden=motion.matches;
}
new ResizeObserver(()=>ticker.style.setProperty('--duration',items.offsetWidth/38+'s')).observe(items);
motion.addEventListener('change',updateTicker);
items.addEventListener('focusin',updateTicker);
items.addEventListener('focusout',()=>requestAnimationFrame(updateTicker));
toggle.addEventListener('click',()=>{
 const paused=ticker.classList.toggle('paused');
 toggle.setAttribute('aria-label',paused?'Spustit pás':'Pozastavit pás');
});
updateTicker();
document.querySelectorAll('[data-dialog]').forEach(button=>button.addEventListener('click',()=>document.getElementById(button.dataset.dialog).showModal()));
document.querySelectorAll('dialog').forEach(dialog=>{
dialog.querySelector('.close').addEventListener('click',()=>dialog.close());
dialog.addEventListener('click',event=>{if(event.target===dialog){const r=dialog.getBoundingClientRect();if(event.clientX<r.left||event.clientX>r.right||event.clientY<r.top||event.clientY>r.bottom)dialog.close();}});
});
</script>
{% include analytics.html %}
</body>
</html>
