---
layout: homepage
title: Mateřství a rodinný život
lang: cs
translation_key: home
description: "Osobní blog Josefíny Drbálkové o mateřství, rodině a každodenním životě. Autentické zkušenosti mámy tří synů a podpůrné rozhovory o mateřství."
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
main{min-height:100svh;display:grid;place-items:center;padding:100px 24px 70px}
.tiles{width:min(100%,1000px);display:grid;grid-template-columns:1fr 1.5fr 1fr;align-items:center;gap:26px}
.tile{border:1px solid #dedede;background:#fff;cursor:pointer;text-align:left;position:relative;display:flex;flex-direction:column;justify-content:space-between;padding:30px;min-height:230px;border-radius:4px;box-shadow:0 12px 35px #00000004;transition:transform .2s,box-shadow .2s,border-color .2s}
.tile:hover{transform:translateY(-7px);border-color:#999;box-shadow:0 20px 40px #00000009}.tile:focus-visible,a:focus-visible,.close:focus-visible{outline:3px solid #171717;outline-offset:6px}
.tile-name{font-family:Georgia,'Times New Roman',serif;font-size:clamp(28px,3vw,38px);line-height:1.15;font-weight:400}.tile-note{font-size:14px;color:#666}.tile-arrow{position:absolute;bottom:26px;right:26px;font-size:24px;font-weight:400}
.center{width:100%;aspect-ratio:1;min-height:0;border-radius:50%;background:#e3e3e3;border-color:#e3e3e3;padding:30px;order:2;align-items:center;justify-content:center;text-align:center}.center .tile-name{font-size:clamp(48px,6vw,76px);letter-spacing:-3px}.center .tile-note{color:#555}.write{order:1;transform:translateY(-60px)}.write:hover{transform:translateY(-67px)}.inspire{order:3;transform:translateY(70px)}.inspire:hover{transform:translateY(63px)}
footer{position:absolute;bottom:24px;width:100%;text-align:center;color:#777;font-size:14px}
.footer-contact{border:0;background:transparent;padding:12px;margin:-12px 0;cursor:pointer}
.footer-contact:hover{text-decoration:underline;text-underline-offset:3px}
.footer-contact:focus-visible{outline:2px solid #171717;outline-offset:2px}
dialog{border:1px solid #ddd;border-radius:6px;background:#fff;color:#171717;padding:44px;width:min(680px,calc(100% - 32px));max-height:85svh;box-shadow:0 30px 100px #0002}dialog::backdrop{background:#0004;backdrop-filter:blur(5px)}dialog h2{font:400 42px/1.15 Georgia,serif;margin:0 50px 30px 0}dialog h3{font:400 26px Georgia,serif;margin-top:36px}.close{position:absolute;right:18px;top:16px;border:0;background:#f1f1f1;width:40px;height:40px;border-radius:50%;font-size:26px;cursor:pointer}.contact{font-size:18px;line-height:1.8}.contact p{margin:12px 0}.contact a{text-underline-offset:5px;overflow-wrap:anywhere}.article-list{list-style:none;padding:0;margin:0}.article-list li{border-bottom:1px solid #e5e5e5}.article-list a{padding:18px 0;display:flex;justify-content:space-between;gap:20px;text-decoration:none;font-size:18px;line-height:1.5}.article-list a:hover{text-decoration:underline;text-underline-offset:4px}.article-list span{flex:none;color:#777}.soon{line-height:1.7;color:#666}
@media(max-width:700px){main{padding:90px 22px 60px}.tiles{max-width:440px;grid-template-columns:1fr 1fr;gap:16px}.center{order:0;grid-column:1/-1;min-height:0;width:min(100%,360px);justify-self:center;padding:30px}.center .tile-name{font-size:68px}.write,.inspire{transform:none;min-height:190px;padding:22px}.write:hover,.inspire:hover{transform:translateY(-4px)}.tile-name{font-size:28px}.tile-arrow{right:20px;bottom:20px}.tile-note{max-width:80%}footer{position:static;padding:0 0 22px}dialog{padding:32px 24px}dialog h2{font-size:34px}.languages{top:20px;right:24px}}
@media(prefers-reduced-motion:reduce){.tile{transition:none}}

/* Categories arranged around the central circle. */
main{padding:75px 20px 30px;min-height:calc(100svh - 45px)}
.tiles{display:block;position:relative;width:min(100%,1000px);height:690px}
.tiles .tile{position:absolute;left:var(--x);top:var(--y);width:var(--size);height:var(--size);min-height:0;aspect-ratio:1;padding:22px;border-radius:50%;align-items:center;justify-content:center;text-align:center;gap:12px;transform:translate(-50%,-50%)}
.tiles .tile:hover{transform:translate(-50%,-50%) translateY(-5px)}
.tiles .center{--x:50%;--y:48%;--size:340px;background:#e3e3e3}
.tiles .write{--x:15%;--y:28%;--size:180px}
.tiles .inspire{--x:84%;--y:31%;--size:200px}
.tiles .reading{--x:66%;--y:87%;--size:180px}
.tiles .center .tile-name{font-size:72px}
.tiles .write .tile-name{font-size:48px}
.tiles .inspire .tile-name,.tiles .reading .tile-name{font-size:30px}
.tiles .tile-note{max-width:100%}
.tiles .tile-arrow{position:static;font-size:20px;line-height:1}
footer{position:static;padding:0 0 22px}
@media(min-width:701px) and (max-width:900px){
.tiles .center{--size:280px}.tiles .center .tile-name{font-size:60px}
.tiles .write{--size:150px;--x:14%}.tiles .inspire{--size:170px;--x:86%}
}
@media(max-width:700px){
main{padding:65px 16px 15px}
.tiles{max-width:440px;height:620px}
.tiles .center{--x:50%;--y:49%;--size:230px}
.tiles .center .tile-name{font-size:56px;letter-spacing:-2px}
.tiles .write{--x:19%;--y:14%;--size:112px;padding:12px}
.tiles .write .tile-name{font-size:36px}
.tiles .write .tile-note{font-size:14px}
.tiles .inspire{--x:79%;--y:19%;--size:126px;padding:16px}
.tiles .reading{--x:36%;--y:86%;--size:140px;padding:16px}
.tiles .inspire .tile-name,.tiles .reading .tile-name{font-size:24px}
}

.about-support{width:min(100%,680px);margin:0 auto 55px;text-align:center;line-height:1.75}.about-label{font-size:14px;letter-spacing:.04em;color:#666}.about-support h1{font:400 clamp(28px,5vw,40px)/1.2 Georgia,serif;margin:16px 0 24px}.about-support p{margin:16px 0}.about-scope{font-size:15px;color:#555}.support-contact{border:1px solid #171717;border-radius:30px;padding:13px 26px;background:#171717;color:white;cursor:pointer;margin-top:12px}.support-contact:hover{background:#383838}.support-contact:focus-visible{outline:3px solid #171717;outline-offset:5px}
.tiles .inspire .tile-name{font-size:clamp(22px,3vw,30px);line-height:1.15;max-width:100%;overflow-wrap:normal}.inspiration-names{list-style:none;padding:0;margin:0;font-size:20px;line-height:1.6}.inspiration-names li{padding:14px 0;border-bottom:1px solid #e5e5e5}@media(max-width:700px){.tiles .inspire .tile-name{font-size:22px}.inspiration-names{font-size:18px}}

/* Three circle sizes for the homepage navigation. */
.tiles{height:760px}
.tiles .center{--x:50%;--y:43%;--size:340px}
.tiles .write{--x:15%;--y:24%;--size:180px}
.tiles .offer{--x:85%;--y:24%;--size:180px}
.tiles .work{--x:50%;--y:84%;--size:180px}
.tiles .inspire{--x:18%;--y:67%;--size:120px}
.tiles .reading{--x:82%;--y:67%;--size:120px}
.tiles .write .tile-name,.tiles .offer .tile-name,.tiles .work .tile-name{font-size:36px}
.tiles .inspire .tile-name,.tiles .reading .tile-name{font-size:28px}
.offer-copy{line-height:1.75}.offer-copy .about-scope{font-size:15px;color:#555}
@media(min-width:701px) and (max-width:900px){.tiles .center{--size:280px}.tiles .write,.tiles .offer,.tiles .work{--size:150px}.tiles .write .tile-name,.tiles .offer .tile-name,.tiles .work .tile-name{font-size:30px}}
@media(max-width:700px){
.tiles{height:690px;max-width:440px}
.tiles .center{--x:50%;--y:330px;--size:230px}
.tiles .write{--x:24%;--y:90px;--size:128px}
.tiles .offer{--x:76%;--y:90px;--size:128px}
.tiles .work{--x:50%;--y:610px;--size:128px}
.tiles .inspire{--x:18%;--y:500px;--size:92px}
.tiles .reading{--x:82%;--y:500px;--size:92px}
.tiles .write .tile-name,.tiles .offer .tile-name,.tiles .work .tile-name{font-size:27px}
.tiles .inspire .tile-name,.tiles .reading .tile-name{font-size:23px}
}

/* Larger circles sit near Mama rafiki; smaller circles orbit farther out. */
.tiles .write{--x:25%;--y:23%}
.tiles .offer{--x:75%;--y:23%}
.tiles .work{--x:50%;--y:80%}
.tiles .inspire{--x:12%;--y:70%}
.tiles .reading{--x:88%;--y:70%}
@media(min-width:701px) and (max-width:900px){
.tiles .write{--x:24%;--y:20%}.tiles .offer{--x:76%;--y:20%}
}
@media(max-width:700px){
.tiles{height:750px}
.tiles .write{--x:24%;--y:160px}
.tiles .offer{--x:76%;--y:160px}
.tiles .work{--x:50%;--y:525px}
.tiles .inspire{--x:18%;--y:670px}
.tiles .reading{--x:82%;--y:670px}
}

/* Prevent intrinsic button text width from stretching circles on mobile. */
.tiles .tile{box-sizing:border-box;min-width:0;max-width:none;flex-shrink:0;inline-size:var(--size);block-size:var(--size);padding:12px;border-radius:50%;appearance:none;-webkit-appearance:none}
.tiles .tile .tile-name{min-width:0;max-width:100%;white-space:normal}
@media(max-width:700px){.tiles .offer .tile-name,.tiles .work .tile-name,.tiles .write .tile-name{font-size:25px}.tiles .center{max-width:none}}
.latest-article{width:min(100%,680px);margin:15px auto 20px;padding:24px;text-align:center;background:#fff;border:1px solid #dedede;border-radius:6px}.latest-article p{margin:0 0 12px;line-height:1.6}.latest-article h1{font:400 clamp(24px,4vw,34px)/1.3 Georgia,serif;margin:0 0 20px}.latest-article a{display:inline-block;padding:12px 24px;background:#171717;color:#fff;border-radius:30px;text-decoration:none}.latest-article a:hover{text-decoration:underline}
.daily-reflections h2{font:400 clamp(24px,4vw,34px)/1.3 Georgia,serif;margin:0}.daily-reflection{margin-top:20px;text-align:left}.daily-reflection time{display:block;color:#666;font-size:14px;margin-bottom:12px}.daily-reflection p{margin:0;line-height:1.75}
.tiles .reflections{--x:88%;--y:46%;--size:148px}
.tiles .reflections .tile-name{font-size:26px}
@media(max-width:700px){
.tiles .work{--x:24%}
.tiles .reflections{--x:76%;--y:525px;--size:128px}
.tiles .reflections .tile-name{font-size:22px}
}
</style>
<link rel="stylesheet" href="{{ '/assets/css/typography.css?v=' | append: site.github.build_revision | relative_url }}">
</head>
<body>
{% include language_switcher.html homepage=true %}
<main>
<section class="latest-article daily-reflections" aria-labelledby="daily-reflections-title"><h2 id="daily-reflections-title">Denní reflexe</h2>
<article class="daily-reflection"><time datetime="2026-12-22">22. 12. 2026</time><p>Ráda bych zjistila, co mě přirozeně baví a které z těchto činností mohu sdílet se svými dětmi. Nechci neustále vymýšlet aktivity, jejichž jediným účelem je děti zabavit nebo rozvíjet. Chtěla bych, aby se stávaly součástí mého života, stejně jako jsem já součástí toho jejich. Myslím si, že děti mohou mnoho získat už jen tím, že vidí dospělého člověka, který se s opravdovým zájmem něčemu věnuje. Nemusím se neustále stylizovat do role jejich učitelky, animátorky nebo vychovatelky.</p></article>
</section>
<section class="latest-article" aria-label="Nejnovější článek"><p>Stáhni si nejnovější článek ze čtvrtka 29. 10. 2026</p><h1>Všichni pořád nadávají na starý, ale možná právě oni ví jak žít</h1><a href="{{ '/assets/pdf/vsichni-porad-nadavaji-na-stary-2026-10-29.pdf' | relative_url }}" download>Stáhnout PDF (1,1 MB)</a></section>

<div class="tiles" aria-label="Mama rafiki — rozcestník">
<button class="tile center" data-dialog="contact" aria-haspopup="dialog" aria-label="Mama rafiki – otevřít kontakt"><span class="tile-name">Mama<br>rafiki</span></button>
<button class="tile write" data-dialog="writing" aria-haspopup="dialog"><span class="tile-name">Píšu</span></button>
<button class="tile offer" data-dialog="offering" aria-haspopup="dialog"><span class="tile-name">Nabízím</span></button>
<button class="tile work" data-dialog="working" aria-haspopup="dialog"><span class="tile-name">Pracuji</span></button>
<button class="tile reflections" data-dialog="reflections" aria-haspopup="dialog"><span class="tile-name">Reflexe</span></button>
<button class="tile inspire" data-dialog="inspiration" aria-haspopup="dialog"><span class="tile-name">Věřím</span></button>
<button class="tile reading" data-dialog="reading" aria-haspopup="dialog"><span class="tile-name">Čtu</span></button>
</div>

</main>
<footer><button class="footer-contact" data-dialog="contact" aria-haspopup="dialog" aria-label="Mama rafiki – otevřít kontakt">Mama rafiki</button></footer>
<dialog id="reflections" aria-labelledby="reflections-title"><button class="close" aria-label="Zavřít">×</button><h2 id="reflections-title">Reflexe</h2>
<article class="daily-reflection"><time datetime="2026-12-20">20. 12. 2026</time><p>Přemýšlím o životním stylu rodin v prostředí, ve kterém žijeme. Mám pocit, že jedním z problémů současného rodičovství je skutečnost, že rodiče často nemají vlastní zájmy, kterým by se mohli věnovat společně se svými dětmi. Místo společného života tak organizují život svých dětí, převážejí je z jednoho kroužku na druhý a postupně mohou ztrácet nejen sami sebe, ale i příležitost své děti skutečně poznávat. Vzniká zvláštní situace, kdy rodiče věnují dětem obrovské množství času, a přesto s nimi nemusejí mnoho skutečně prožívat.</p></article>
</dialog>
<dialog id="contact" aria-labelledby="contact-title"><button class="close" aria-label="Zavřít">×</button><h2 id="contact-title">Kontakt</h2><div class="contact"><p>Josefína Drbálková</p><p><a href="tel:+420602316755">+420 602 316 755</a><br><a href="mailto:josefina.drbalkova@email.cz">josefina.drbalkova@email.cz</a></p></div></dialog>
<dialog id="writing" aria-labelledby="writing-title"><button class="close" aria-label="Zavřít">×</button><h2 id="writing-title">Píšu</h2><h3>Články</h3><ul class="article-list"><li><a href="{{ '/assets/pdf/vsichni-porad-nadavaji-na-stary-2026-10-29.pdf' | relative_url }}" download>Všichni pořád nadávají na starý, ale možná právě oni ví jak žít<span>PDF</span></a></li><li><a href="{{ '/assets/pdf/posledni-den-v-druzine-uz-jsem-nic-necitila-2026-10-28.pdf' | relative_url }}" download>Poslední den v družině už jsem nic necítila<span>PDF</span></a></li><li><a href="{{ '/assets/pdf/jak-muze-neci-chyba-ukazat-na-mou-vlastni-2026-10-27.pdf' | relative_url }}" download>Jak může něčí „chyba“ ukázat na mou vlastní<span>PDF</span></a></li><li><a href="{% link cs/clanek_skola_v_albanii.html %}">Zajímavá škola pro syna? Našli jsme ji v Albánii.<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_materstvi_jako_profese.html %}">Mateřství jako profese – Hledání vlastního systému<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_navrat_domu.html %}">Návrat domů – Proč jsem dala výpověď ve školní družině<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kdyz_potkas_druzinarku.html %}">Když pak potkáš svoji družinářku na ulici<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_uz_se_nebojim_zimy.html %}">Už se nebojím zimy<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kde_si_dobijim_baterky.html %}">Kde si doopravdy dobíjím baterky<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_3_posledni_rande_bez_deti.html %}">Poslední rande bez dětí<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_materska_jako_sance.html %}">Mateřská jako šance<span aria-hidden="true">↗</span></a></li><li><a href="{% link cs/clanek_kapacita_time_management.html %}">Musím být mistr time managementu, abych si našla 10 minut denně na španělštinu?<span aria-hidden="true">↗</span></a></li></ul><h3><a href="/cs/laktacni-poradenstvi/">Laktační poradenství</a></h3><ul class="article-list"><li><a href="/cs/problemem-neni-voda-ale-susene-mleko/">Problémem není voda, ale sušené mléko<span aria-hidden="true">↗</span></a></li></ul><h3>Deník</h3><ul class="article-list"><li><a href="{% link cs/denik_vasik_jako_fotbalista.html %}">Vašík jako fotbalista<span aria-hidden="true">↗</span></a></li></ul></dialog>
<dialog id="inspiration" aria-labelledby="inspiration-title"><button class="close" aria-label="Zavřít">×</button><h2 id="inspiration-title">Věřím</h2><ul class="inspiration-names"><li>Jiří Halda</li><li>Milan Studnička</li><li>Štěpánka Cimlová a Robert Čapek</li><li>Dalibor Špok</li><li>Margit Slimáková</li><li>Barbara Paldus</li></ul></dialog>
<dialog id="reading" aria-labelledby="reading-title"><button class="close" aria-label="Zavřít">×</button><h2 id="reading-title">Čtu</h2><h3>Výchova jako teoretický problém od Jiřího Pelikána</h3><p style="line-height:1.7">Kniha se zabývá tím, jak výchova ovlivňuje člověka, co jí chceme dosáhnout a za jakých podmínek se nám to může podařit. Je to odborné přemýšlení o základech výchovy a o vztahu mezi vychovatelem a vychovávaným.</p></dialog>
<dialog id="offering" aria-labelledby="offering-title"><button class="close" aria-label="Zavřít">×</button><h2 id="offering-title">Nabízím</h2><div class="offer-copy">
<p class="about-label">Josefína Drbálková · novinářka a máma</p>
<h3>Prostor pro vás a vaše mateřství</h3>
<p>Nabízím podpůrné rozhovory o kojení a mateřství — prostor pro vaše otázky, naslouchání a sdílení zkušeností.</p>
<p class="about-scope">Vycházím z vlastní zkušenosti s kojením. Nemám odborné vzdělání ani certifikaci v laktačním poradenství. Moje podpora nenahrazuje péči laktační poradkyně nebo zdravotníka.</p>
<button class="support-contact" data-dialog="contact" aria-haspopup="dialog">Ozvěte se mi</button>
</div></dialog>
<dialog id="working" aria-labelledby="working-title"><button class="close" aria-label="Zavřít">×</button><h2 id="working-title">Pracuji</h2><div class="contact"><p>Jsem Josefína Drbálková, novinářka.</p><p><a href="mailto:josefina.drbalkova@email.cz">Napište mi</a></p></div></dialog>
<script>
document.querySelectorAll('[data-dialog]').forEach(button=>button.addEventListener('click',()=>document.getElementById(button.dataset.dialog).showModal()));
document.querySelectorAll('dialog').forEach(dialog=>{
dialog.querySelector('.close').addEventListener('click',()=>dialog.close());
dialog.addEventListener('click',event=>{if(event.target===dialog){const r=dialog.getBoundingClientRect();if(event.clientX<r.left||event.clientX>r.right||event.clientY<r.top||event.clientY>r.bottom)dialog.close();}});
});
</script>
{% include analytics.html %}
</body>
</html>
