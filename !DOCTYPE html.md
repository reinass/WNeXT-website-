```
<!DOCTYPE html>
<html lang="en">
```
```
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>WNeXT – وكالة المواهب أونلاين | The online talent agency</title>
<meta name="description" content="WNeXT books face, body, nail, hair and UGC creators for your campaign. We match, price and manage every booking. Your private details stay with us.">
<meta property="og:title" content="WNeXT – the online talent agency">
<meta property="og:description" content="Faces, hands, hair and stories. Booked by WNeXT.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Inter:wght@400;500;600&family=Noto+Naskh+Arabic:wght@400;600&family=Bodoni+Moda:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{--paper:#f4f3ee;--surface:#fff;--ink:#4f382f;--muted:#6f5d55;--cocoa:#5f463c;--on-cocoa:#f4f3ee;--blue:#5f8fba;--mist:#e4e9ee;--sand:#e9e1d6;--line:#ddd6cb;--r:20px;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--paper:#1d1917;--surface:#292320;--ink:#efe8e1;--muted:#b8aaa0;--cocoa:#e9dccf;--on-cocoa:#1d1917;--blue:#8db4d8;--mist:#2b3139;--sand:#322a25;--line:#40372f;color-scheme:dark}}
:root[data-theme="dark"]{--paper:#1d1917;--surface:#292320;--ink:#efe8e1;--muted:#b8aaa0;--cocoa:#e9dccf;--on-cocoa:#1d1917;--blue:#8db4d8;--mist:#2b3139;--sand:#322a25;--line:#40372f;color-scheme:dark}
html{scroll-behavior:smooth;scroll-padding-top:calc(88px + env(safe-area-inset-top,0px))}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font:400 16px/1.6 Inter,system-ui,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--paper);z-index:60}
h1,h2,h3{font-family:"Cormorant Garamond",Georgia,serif;font-weight:500;line-height:1.05;margin:0;color:var(--cocoa);letter-spacing:-.01em}
h1{font-size:clamp(46px,7vw,84px)}h2{font-size:clamp(34px,4.4vw,52px)}h3{font-size:24px}
p{margin:0}a{color:inherit}
.wrap{max-width:1160px;margin:0 auto;padding:0 24px}
section{padding:88px 0}
:focus-visible{outline:3px solid var(--blue);outline-offset:3px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border:0;border-radius:999px;padding:13px 24px;font:500 15px Inter,sans-serif;cursor:pointer;text-decoration:none;background:var(--cocoa);color:var(--on-cocoa);transition:transform .15s,opacity .15s}
.btn:hover{opacity:.9}.btn:active{transform:scale(.98)}
.btn.alt{background:var(--mist);color:var(--ink)}.btn.line{background:none;border:1.5px solid var(--cocoa);color:var(--cocoa)}.btn.sm{padding:9px 18px;font-size:14px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:50;background:color-mix(in srgb,var(--paper) 92%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.nav{display:flex;align-items:center;gap:28px;height:72px}
.logo{display:block;background:#f4f3ee;border-radius:10px;line-height:0}.logo img{height:46px;width:auto}
.nav nav{display:flex;gap:26px;margin-left:auto;font-size:15px}.nav nav a{text-decoration:none;color:var(--muted)}.nav nav a:hover{color:var(--ink)}
.nav .actions{display:flex;gap:10px;align-items:center}
.link{background:none;border:0;font:500 15px Inter,sans-serif;color:var(--ink);cursor:pointer;padding:8px}
.menu{display:none}
.hero{padding:72px 0 64px}
.hero .wrap{display:grid;grid-template-columns:1.1fr .9fr;gap:56px;align-items:center}
.hero p.lead{font-size:19px;color:var(--muted);max-width:30em;margin:26px 0 32px}
.hero .cta{display:flex;gap:12px;flex-wrap:wrap}
.hero small{display:block;margin-top:22px;color:var(--muted)}
.stack{position:relative;height:460px}
.stack .c{position:absolute;border-radius:28px;overflow:hidden;box-shadow:0 20px 50px -24px rgba(60,40,30,.4)}
.stack .c svg{display:block;width:100%;height:100%}
.c1{left:0;top:56px;width:44%;height:50%}.c2{left:28%;top:0;width:44%;height:76%;z-index:2;border-radius:120px 120px 28px 28px!important}.c3{right:0;bottom:0;width:44%;height:58%;z-index:3}
.tag{position:absolute;z-index:4;background:var(--surface);color:var(--ink);border-radius:999px;padding:7px 14px;font-size:13px;font-weight:500;box-shadow:0 8px 24px -12px rgba(60,40,30,.35)}
.band{background:var(--cocoa);color:var(--on-cocoa);padding:16px 0;overflow:hidden;white-space:nowrap}
.band div{display:inline-block;font:italic 400 28px "Cormorant Garamond",serif;animation:slide 40s linear infinite}
@keyframes slide{to{transform:translateX(-50%)}}
@media(prefers-reduced-motion:reduce){.band div{animation:none}html{scroll-behavior:auto}}
.head{display:flex;justify-content:space-between;align-items:end;gap:24px;flex-wrap:wrap;margin-bottom:36px}
.head p{color:var(--muted);max-width:32em}
.filters{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:28px}
.chip{border:1.5px solid var(--line);background:var(--surface);color:var(--ink);border-radius:999px;padding:8px 18px;font:500 14px Inter,sans-serif;cursor:pointer}
.chip[aria-pressed=true]{background:var(--cocoa);border-color:var(--cocoa);color:var(--on-cocoa)}
select,input,textarea{font:400 15px Inter,sans-serif;color:var(--ink);background:var(--surface);border:1.5px solid var(--line);border-radius:14px;padding:12px 14px;width:100%}
.filters select{width:auto}
.filters label.chk{display:flex;gap:8px;align-items:center;font-size:14px;color:var(--muted);margin-left:auto}.chk input{width:auto}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:20px}
.card{background:var(--surface);border-radius:var(--r);overflow:hidden;display:flex;flex-direction:column}
.card .ph{position:relative;aspect-ratio:4/4.4}.card .ph svg{width:100%;height:100%;display:block}
.vf{position:absolute;left:10px;top:10px;background:var(--surface);color:var(--ink);font-size:12px;font-weight:500;padding:4px 10px;border-radius:999px}
.wm{position:absolute;inset:0;display:grid;place-items:center;font-size:12px;letter-spacing:.3em;color:rgba(40,30,25,.28);transform:rotate(-18deg);pointer-events:none}
.card .b{padding:16px 18px 18px;display:flex;flex-direction:column;gap:6px;flex:1}
.row{display:flex;justify-content:space-between;align-items:baseline}.row h3{font-size:26px}
.meta{font-size:14px;color:var(--muted)}.meta b{color:#3f7a56;font-weight:500}.meta i{font-style:normal;color:#9a6a3a}
.tags{display:flex;gap:6px;flex-wrap:wrap}.tags span{background:var(--mist);color:var(--ink);font-size:12px;padding:3px 10px;border-radius:999px}
.acts{display:flex;gap:8px;margin-top:auto;padding-top:12px}.acts .btn{flex:1;padding:10px}
.empty{grid-column:1/-1;text-align:center;color:var(--muted);padding:40px 0}
.note{margin-top:22px;font-size:14px;color:var(--muted)}
.bar{position:sticky;bottom:calc(16px + env(safe-area-inset-bottom,0px));display:none;justify-content:center;margin-top:24px;z-index:20}
.bar.on{display:flex}.bar .btn{box-shadow:0 14px 34px -10px rgba(60,40,30,.5)}
.how{background:var(--mist)}
.flow{display:grid;grid-template-columns:1fr auto 1fr auto 1fr;gap:16px;align-items:center;margin:36px 0}
.flow div.n{background:var(--surface);border-radius:var(--r);padding:22px}.flow .mid{background:var(--cocoa);color:var(--on-cocoa);border-radius:50%;width:150px;height:150px;display:grid;place-items:center;text-align:center;font-size:13px;padding:16px}
.flow .mid b{font:500 28px "Cormorant Garamond",serif;letter-spacing:.14em;display:block}
.flow p{font-size:14px;color:var(--muted);margin-top:4px}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:0;counter-reset:s;border-top:2px solid var(--cocoa)}
.steps li{list-style:none;counter-increment:s;padding:22px 22px 0 0}
.steps li::before{content:counter(s);display:grid;place-items:center;width:34px;height:34px;border-radius:50%;background:var(--cocoa);color:var(--on-cocoa);font-weight:600;font-size:14px;margin-top:-40px;margin-bottom:14px}
.steps h3{font-size:24px;margin-bottom:6px}.steps p{font-size:15px;color:var(--muted)}
ul.steps{margin:0;padding:0}
.trust{display:grid;grid-template-columns:repeat(2,1fr);gap:0 56px;margin-top:8px}
.trust div{padding:20px 0;border-bottom:1px solid var(--line);display:flex;gap:16px}
.trust svg{flex:none;width:22px;height:22px;margin-top:3px;stroke:var(--blue);fill:none;stroke-width:2}
.trust b{display:block;font-weight:600}.trust span{color:var(--muted);font-size:15px}
.brief{background:var(--sand)}
.brief .wrap{display:grid;grid-template-columns:.8fr 1.2fr;gap:56px}
.brief aside p{color:var(--muted);margin-top:16px}.brief aside ul{margin:22px 0 0;padding:0;list-style:none;display:grid;gap:10px;font-size:15px}
.brief aside li::before{content:"✓  ";color:var(--blue);font-weight:700}
form.f{background:var(--surface);border-radius:28px;padding:32px;display:grid;grid-template-columns:1fr 1fr;gap:18px}
form.f .full{grid-column:1/-1}
label.l{display:grid;gap:6px;font-size:14px;font-weight:500}label.l small{font-weight:400;color:var(--muted)}
fieldset{border:0;padding:0;margin:0}legend{font-size:14px;font-weight:500;margin-bottom:8px}
fieldset .chips{display:flex;gap:8px;flex-wrap:wrap}
.err{color:#b3452f;font-size:13px;min-height:1em}
.done{display:none;text-align:center;padding:30px 10px}.done h3{font-size:34px;margin-bottom:10px}
.creators .box{background:var(--cocoa);color:var(--on-cocoa);border-radius:36px;padding:56px;display:flex;justify-content:space-between;align-items:center;gap:32px;flex-wrap:wrap}
.creators h2{color:var(--on-cocoa);max-width:14em}.creators p{margin-top:14px;max-width:34em;opacity:.85}
.creators .btn{background:var(--on-cocoa);color:var(--cocoa)}
.faq{max-width:780px}
details{background:var(--surface);border-radius:16px;margin-bottom:10px}
summary{cursor:pointer;padding:18px 22px;font-weight:500;list-style:none;display:flex;justify-content:space-between;gap:16px}
summary::-webkit-details-marker{display:none}summary::after{content:"+";font-size:22px;line-height:1;color:var(--blue)}
details[open] summary::after{content:"–"}details p{padding:0 22px 20px;color:var(--muted)}
footer{background:var(--cocoa);color:var(--on-cocoa);padding:48px 0 calc(48px + env(safe-area-inset-bottom,0px))}
footer .wrap{display:flex;justify-content:space-between;gap:24px;flex-wrap:wrap;align-items:end}
footer em{font:italic 400 26px "Cormorant Garamond",serif;display:block;margin-top:6px}
footer b{font:500 30px "Cormorant Garamond",serif;letter-spacing:.2em}
footer nav{display:flex;gap:22px;flex-wrap:wrap;font-size:14px}
dialog{border:0;border-radius:28px;padding:32px;width:min(460px,92vw);background:var(--surface);color:var(--ink)}
dialog::backdrop{background:rgba(40,28,22,.55)}
dialog h2{font-size:38px;margin-bottom:18px}
dialog form{display:grid;gap:14px}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.seg button{text-align:left;border:1.5px solid var(--line);background:var(--surface);color:var(--ink);border-radius:16px;padding:12px 14px;cursor:pointer;font:500 15px Inter,sans-serif}
.seg button small{display:block;font-weight:400;color:var(--muted)}.seg button[aria-pressed=true]{border-color:var(--cocoa);background:var(--mist)}
.x{float:right;background:none;border:0;font-size:26px;cursor:pointer;color:var(--muted)}
@media(max-width:960px){.grid{grid-template-columns:repeat(2,1fr)}.hero .wrap,.brief .wrap{grid-template-columns:1fr}.stack{height:380px;max-width:480px}.steps{grid-template-columns:1fr 1fr;row-gap:44px}.flow{grid-template-columns:1fr}.flow .mid{margin:0 auto}.flow .arr{display:none}.trust{grid-template-columns:1fr}
.nav nav{display:none}.menu{display:inline-flex}}
@media(max-width:560px){section{padding:64px 0}.grid{grid-template-columns:1fr 1fr;gap:12px}.card .b{padding:12px}.row h3{font-size:22px}.acts{flex-direction:column}form.f{grid-template-columns:1fr;padding:22px}.creators .box{padding:34px 26px}.steps{grid-template-columns:1fr}.nav .link{display:none}.filters label.chk{margin-left:0}}

.done:not([hidden]){display:block}form.f[hidden]{display:none}</style>
<style>
.ar{font-family:"Noto Naskh Arabic","Geeza Pro",serif;direction:rtl;unicode-bidi:isolate;font-weight:600}
h1 .ar,h2 .ar{display:block;font-size:.52em;line-height:1.5;margin-top:10px;color:var(--blue)}
.arch{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;align-items:end;height:430px}
.arch div{border-radius:999px 999px 22px 22px;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;padding:0 6px 22px;text-align:center;gap:2px}
.arch div:nth-child(1){height:62%;background:var(--mist);color:var(--ink)}.arch div:nth-child(2){height:82%;background:var(--sand);color:var(--ink)}.arch div:nth-child(3){height:100%;background:var(--cocoa);color:var(--on-cocoa)}.arch div:nth-child(4){height:76%;background:var(--mist);color:var(--ink)}.arch div:nth-child(5){height:56%;background:var(--sand);color:var(--ink)}
.arch .ar{font-size:24px}.arch span{font-size:12px;font-weight:500}
.link{text-decoration:none}
h1,h2,h3{font-family:"Bodoni Moda","Cormorant Garamond",Georgia,serif;font-weight:400;letter-spacing:-.02em}
h1{line-height:1.02}h2{font-size:clamp(32px,4vw,48px)}
.stage{position:relative;height:500px}.stage canvas{width:100%;height:100%;display:block;touch-action:pan-y}
.cap{position:absolute;left:0;right:0;bottom:-8px;margin:0;text-align:center;font-size:13px;color:var(--muted);letter-spacing:.04em}.cap .ar{font-size:15px;color:var(--cocoa)}
.stage.nogl{height:auto}.stage.nogl canvas{display:none}
.rv{opacity:0;transform:perspective(900px) translateY(34px) rotateX(10deg);transition:opacity .9s cubic-bezier(.2,.7,.2,1),transform .9s cubic-bezier(.2,.7,.2,1)}.rv.in{opacity:1;transform:none}
@media(max-width:960px){.stage{height:380px}}
.hello .ar{font-size:34px;color:var(--blue);line-height:1.3}.mean{font:500 12px Inter,sans-serif;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-inline-start:16px}
.ar.sub{font-size:.62em;color:var(--blue);margin-inline-start:12px;vertical-align:middle}.ar.blk{display:block;margin-top:6px;font-weight:400;font-size:15px;color:var(--ink)}
.rv.in{transition:opacity .9s ease,transform .35s ease-out}
.stage{perspective:1200px}
.hello{font-size:22px;color:var(--blue);margin-bottom:14px}
.vis{display:grid;grid-template-columns:1fr 1fr;gap:28px;margin-top:36px;align-items:stretch}
.pan{background:var(--surface);border-radius:28px;padding:32px}
.pan h3{margin-bottom:6px}.pan>p{color:var(--muted);font-size:15px;margin-bottom:20px}
.id{display:grid;grid-template-columns:150px 1fr;gap:20px;align-items:center}
.id .ph{aspect-ratio:3/4;border-radius:75px 75px 16px 16px;background:var(--mist);display:grid;place-items:center;color:var(--muted);font-size:13px;text-align:center;padding:8px}
.id dl{margin:0;display:grid;gap:10px}.id dt{font-size:12px;color:var(--muted)}.id dd{margin:0;font:500 24px "Cormorant Garamond",serif;color:var(--cocoa)}
.lk{list-style:none;margin:0;padding:0;display:grid;gap:12px}.lk li{display:flex;gap:12px;align-items:center;padding-bottom:12px;border-bottom:1px solid var(--line)}.lk li::before{content:"🔒";font-size:15px}
.pan.dark{background:var(--cocoa);color:var(--on-cocoa)}.pan.dark h3{color:var(--on-cocoa)}.pan.dark>p{color:var(--on-cocoa);opacity:.8}.pan.dark li{border-color:rgba(255,255,255,.2)}
.forms{padding:88px 0}
.fwrap{display:grid;grid-template-columns:.8fr 1.2fr;gap:56px;align-items:start}
.fwrap aside p{color:var(--muted);margin-top:16px}.fwrap aside ul{margin:22px 0 0;padding:0;list-style:none;display:grid;gap:10px;font-size:15px}.fwrap aside li::before{content:"✓  ";color:var(--blue);font-weight:700}
.sec-b{background:var(--sand)}.sec-c{background:var(--mist)}
form.f h3{grid-column:1/-1;font-size:26px;margin-top:6px;padding-top:12px;border-top:1px solid var(--line)}form.f h3:first-child{border:0;margin:0;padding:0}
.rad{display:grid;gap:8px}.rad label{display:flex;gap:10px;align-items:flex-start;border:1.5px solid var(--line);border-radius:14px;padding:12px 14px;cursor:pointer;font-size:15px}.rad input{width:auto;margin-top:4px}.rad label:has(input:checked){border-color:var(--cocoa);background:var(--mist)}
.ck{display:flex;gap:10px;font-size:14px;align-items:flex-start}.ck input{width:auto;margin-top:4px}
.priv{background:var(--mist);border-radius:14px;padding:12px 14px;font-size:14px;color:var(--muted)}
.done a.btn{margin-top:14px}
@media(max-width:960px){.vis,.fwrap{grid-template-columns:1fr}.arch{height:300px}.arch .ar{font-size:19px}}
@media(max-width:560px){.id{grid-template-columns:110px 1fr}.pan{padding:22px}.arch{height:240px;gap:6px}.arch .ar{font-size:16px}.arch span{font-size:10px}}
</style>
</head>
<body>
<header><div class="wrap nav">
<a class="logo" href="#top" aria-label="WNeXT home"><img src="data:image/jpeg;base64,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" alt="WNeXT"></a>
<nav aria-label="Main"><a href="#how">How it works</a><a href="#privacy">Your privacy</a><a href="#business">For businesses</a><a href="#creator">For creators</a><a href="#faq">FAQ</a></nav>
<div class="actions"><a class="link" href="#creator">Join as a creator</a><a class="btn sm" href="#business">Send a request</a></div>
</div></header>

<main id="top">
<section class="hero"><div class="wrap">
<div>
<p class="hello"><span class="ar">و بعدين</span><small class="mean">WNeXT · what’s next</small></p>
<h1>Faces, hands, hair and stories. Booked by WNeXT.</h1>
<p class="lead">Face, body, nail, hair and UGC creators for your campaign. Tell us what you need, and we choose the talent, set the price and run the shoot. You only ever deal with WNeXT.</p>
<div class="cta"><a class="btn" href="#business">Send a request</a><a class="btn alt" href="#creator">Join as a creator</a></div>
<small>Free to send a request. Every creator is ID-verified and 18+.</small>
</div>
<div class="stage"><canvas id="gl" aria-hidden="true"></canvas><p class="cap" aria-hidden="true">Face · Body · Nail · Hair · UGC</p></div></div></section>

<div class="band" aria-hidden="true"><div id="band"></div></div>

<section class="how" id="how"><div class="wrap">
<h2>You talk to us. We handle the rest.</h2>
<div class="flow">
<div class="n"><b>Business</b><p>Sends a request. Gets one quote, one invoice and the final content.</p></div><span class="arr" aria-hidden="true">⇄</span>
<div class="mid"><div><b>WNeXT</b>Matches, prices, books and pays</div></div><span class="arr" aria-hidden="true">⇄</span>
<div class="n"><b>Creator</b><p>Gets the job. Shoots and is paid by WNeXT.</p></div>
</div>
<ol class="steps">
<li><h3>Tell us what you need</h3><p>Fill in your business details, budget and the talent you’re looking for.</p></li>
<li><h3>We find the match</h3><p>We pick the right creators and send you their profiles and one all-inclusive quote. Or we set up a meeting.</p></li>
<li><h3>We run the shoot</h3><p>Contract, scheduling and coordination are all handled by us.</p></li>
<li><h3>Receive the content</h3><p>We deliver the final files and pay the creator.</p></li>
</ol></div></section>

<section id="privacy"><div class="wrap">
<h2>Private stays private</h2>
<p style="color:var(--muted);max-width:40em;margin-top:14px">Creators and businesses never contact each other. Every booking goes through WNeXT, and each creator is known to businesses only by a code.</p>
<div class="vis">
<div class="pan"><h3>What businesses see</h3><p>Only what’s needed to choose.</p>
<div class="id"><div class="ph">Photos</div><dl><div><dt>First name</dt><dd>First name only</dd></div><div><dt>Creator code</dt><dd>NX-0000</dd></div><div><dt>Height · Weight</dt><dd>cm · kg</dd></div></dl></div>
<p class="meta" style="margin-top:16px;font-size:14px;color:var(--muted)">Photos carry a WNeXT watermark until the booking is confirmed. To book someone, a business gives us the code.</p></div>
<div class="pan dark"><h3>What only WNeXT sees</h3><p>Never shared with anyone else.</p>
<ul class="lk"><li>Full name and ID</li><li>Phone number and WhatsApp</li><li>Email address</li><li>Home area and location</li><li>Social media accounts</li></ul></div>
</div></div></section>

<section class="forms sec-b" id="business"><div class="wrap fwrap">
<aside><h2>Tell us the idea. We find the talent.</h2>
<p>Share your business details, budget and the talent you’re looking for. We’ll show you exactly who fits, or set up a meeting with you.</p>
<ul><li>Free to send. Pay only when you approve the quote</li><li>One contact at WNeXT for the whole booking</li><li>Contract and usage rights on every booking</li></ul></aside>
<div>
<form class="f" id="bf" novalidate>
<h3>Your business <span class="ar sub">عن شغلك</span></h3>
<label class="l">Business name<input name="business" required></label>
<label class="l">Your name<input name="contact" required></label>
<label class="l">Phone / WhatsApp<input name="phone" type="tel" required placeholder="+961 …"></label>
<label class="l">Email<input name="email" type="email" required></label>
<label class="l">City / location<input name="city" list="cities" required placeholder="e.g. Beirut"></label>
<label class="l">Instagram or website <small>Optional</small><input name="web"></label>
<label class="l full">What do you sell or do?<input name="sell" required placeholder="e.g. Skincare brand, hair salon, jewellery"></label>
<h3>The talent you need <span class="ar sub">مين بدّك</span></h3>
<fieldset class="full"><legend>Type of talent</legend><div class="chips" data-chips="talent"></div></fieldset>
<label class="l">Gender<select name="gender"><option>Any</option><option>Women</option><option>Men</option></select></label>
<label class="l">Age range<select name="age"><option>Any</option><option>18–24</option><option>25–34</option><option>35–44</option><option>45+</option></select></label>
<label class="l">Height range (cm) <small>Optional</small><input name="height" placeholder="e.g. 165–180"></label>
<label class="l">How many creators?<input name="count" type="number" min="1" placeholder="1"></label>
<label class="l full">Look and style notes <small>Optional</small><textarea name="look" rows="2" placeholder="e.g. natural, glowing skin, minimal makeup"></textarea></label>
<h3>The project <span class="ar sub">المشروع</span></h3>
<label class="l">Budget <small>Only WNeXT sees this</small><input name="budget" required placeholder="e.g. $400"></label>
<label class="l">Deadline<input name="deadline" type="date"></label>
<label class="l">Videos needed<input name="videos" type="number" min="0"></label>
<label class="l">Photos needed<input name="photos" type="number" min="0"></label>
<label class="l">Shoot location<select name="shoot"><option>Studio</option><option>On-site at my business</option><option>Remote</option><option>Not sure yet</option></select></label>
<label class="l">Usage rights<select name="rights"><option>Organic social, 6 months</option><option>Paid social ads, 12 months</option><option>Website and email</option><option>Not sure yet</option></select></label>
<label class="l full">Anything else we should know? <small>Optional</small><textarea name="notes" rows="3"></textarea></label>
<fieldset class="full"><legend>What would you like next?</legend><div class="rad"><label><input type="radio" name="next" value="Show me matching talent" checked><span>Show me the matching talent and a quote</span></label><label><input type="radio" name="next" value="Plan a meeting"><span>Plan a meeting with the WNeXT team</span></label></div></fieldset>
<label class="ck full"><input type="checkbox" name="ok"><span>I agree to the <a href="#">Terms</a>, including that all bookings and contact go through WNeXT, and the <a href="#">Privacy Policy</a>.</span></label>
<div class="full"><p class="err" role="alert"></p><button class="btn" style="width:100%">Send to WNeXT · ابعتلنا طلبك</button></div>
</form>
<div class="done pan" hidden></div></div>
</div></section>

<section class="forms sec-c" id="creator"><div class="wrap fwrap">
<aside><h2>Do the work you love. We find the jobs.</h2>
<p>Free to join. Get offers that fit you and get paid by WNeXT after every job. Only our team sees your private details.</p>
<ul><li>Businesses see your first name, code, height, weight and photos only</li><li>We never share your phone, email or location</li><li>You never negotiate or chat with businesses. We do it for you</li></ul></aside>
<div>
<form class="f" id="cf" novalidate>
<h3>About you <small style="font-size:14px;font-family:Inter;color:var(--muted)">(private)</small> <span class="ar sub">عنّك</span></h3>
<label class="l">First name<input name="first" required></label>
<label class="l">Last name<input name="last" required></label>
<label class="l">Phone / WhatsApp<input name="phone" type="tel" required placeholder="+961 …"></label>
<label class="l">Email<input name="email" type="email" required></label>
<label class="l">City / area<input name="city" list="cities" required></label>
<label class="l">Date of birth<input name="dob" type="date" required></label>
<label class="l full">Instagram or TikTok <small>Optional. Only WNeXT sees it</small><input name="social"></label>
<h3>What businesses will see <span class="ar sub">شو رح يشوفوا</span></h3>
<p class="priv full">Businesses see only your first name, your WNeXT code, height, weight and photos.<span class="ar blk">الشركات ما رح تشوف غير اسمك الأول، الكود تبعك، الطول، الوزن والصور. باقي معلوماتك عنّا بس.</span></p>
<fieldset class="full"><legend>What do you do?</legend><div class="chips" data-chips="cats"></div></fieldset>
<label class="l">Height (cm)<input name="height" type="number" min="120" max="230" required></label>
<label class="l">Weight (kg)<input name="weight" type="number" min="30" max="200" required></label>
<label class="l full">Languages<input name="langs" placeholder="e.g. Arabic, English, French"></label>
<label class="l full">Experience <small>Optional</small><textarea name="exp" rows="2" placeholder="Brands, shoots or content you’ve done"></textarea></label>
<fieldset class="full"><legend>Content you’re not comfortable with</legend><div class="chips" data-chips="no"></div></fieldset>
<p class="priv full">Photos: after you apply, our team will contact you to collect your photos. No photos yet? We can book you a session.</p>
<label class="ck full"><input type="checkbox" name="age18"><span>I confirm I am 18 or older.</span></label>
<label class="ck full"><input type="checkbox" name="ok"><span>I agree to the <a href="#">Terms</a>, including that I won’t arrange work with businesses outside WNeXT, and the <a href="#">Privacy Policy</a>.</span></label>
<div class="full"><p class="err" role="alert"></p><button class="btn" style="width:100%">Apply to WNeXT · يلا نبلّش</button></div>
</form>
<div class="done pan" hidden></div></div>
</div></section>

<section id="faq"><div class="wrap faq"><h2 style="margin-bottom:28px">Questions</h2><div id="faqs"></div></div></section>
</main>

<footer><div class="wrap"><div><b>WNeXT</b><em>What’s next. <span class="ar">و بعدين</span></em></div>
<nav aria-label="Footer"><a href="#faq">FAQ</a><a href="#how">How it works</a><a href="#">Terms</a><a href="#">Privacy</a><a id="contact" href="#">Contact WNeXT</a></nav></div></footer>
<datalist id="cities"><option>Beirut</option><option>Mount Lebanon</option><option>Jounieh</option><option>Byblos</option><option>Tripoli</option><option>Saida</option><option>Tyre</option><option>Zahle</option><option>Dubai</option></datalist>

<script>
/* ===== SET THESE BEFORE LAUNCH ===== */
const CONFIG={
 email:'hello@wnext.com',      // where requests arrive if no endpoint is set
 whatsapp:'',                  // e.g. '9613123456' (digits only, with country code)
 endpoint:''                   // optional: Formspree / Google Apps Script URL that receives the form as JSON
};
/* =================================== */
const $=s=>document.querySelector(s),ce=(t,c,h)=>{const e=document.createElement(t);if(c)e.className=c;if(h!=null)e.innerHTML=h;return e};
$('#band').innerHTML=('Face ✦ Body ✦ Nail ✦ Hair ✦ UGC ✦ ').repeat(14);
const SETS={talent:['Face','Body','Nail','Hair','UGC','Other'],cats:['Face','Body','Nail / hands','Hair','UGC','Other'],no:['Swimwear or lingerie','Alcohol or tobacco brands','Nothing in particular']};
document.querySelectorAll('[data-chips]').forEach(w=>SETS[w.dataset.chips].forEach(k=>{const b=ce('button','chip',k);b.type='button';b.setAttribute('aria-pressed','false');b.onclick=()=>b.setAttribute('aria-pressed',b.getAttribute('aria-pressed')!='true');w.append(b)}));
const picked=f=>k=>[...f.querySelectorAll(`[data-chips=${k}] [aria-pressed=true]`)].map(x=>x.textContent);
[['Why does everything go through WNeXT?','We manage every booking from start to finish. Businesses get one point of contact and one invoice. Creators get vetted jobs and guaranteed payment. Both sides are covered by a contract and our team.'],['Can I contact a creator or business directly?','No. Messages, contracts and payments all run through WNeXT so both sides stay protected. We never share phone numbers, emails, locations or social accounts, and the Terms include a non-circumvention clause.'],['What do businesses see about creators?','Only a first name, a WNeXT code (like NX-0000), height, weight and watermarked photos. To book someone, a business tells us their code and we handle the rest.'],['How are creators verified?','Every creator confirms they are 18 or older and is checked by our team before being offered any job.'],['How is the price decided?','You tell us your budget and what you need. We confirm the talent and send one all-inclusive quote covering the creator, usage rights and our fee. You pay only after you approve it.'],['I don’t have good photos yet. What now?','Apply anyway. Our team can arrange a photo session for you, and we’ll build your profile from it.']].forEach(q=>$('#faqs').append(ce('details','',`<summary>${q[0]}</summary><p>${q[1]}</p>`)));
$('#faqs details').open=true;
const em=v=>/^\S+@\S+\.\S+$/.test(v||'');
function age(d){const b=new Date(d),n=new Date();let a=n.getFullYear()-b.getFullYear();if(n<new Date(n.getFullYear(),b.getMonth(),b.getDate()))a--;return a}
async function send(kind,d,box){
 const text=`New ${kind} on WNeXT\n\n`+Object.entries(d).map(([k,v])=>`${k}: ${Array.isArray(v)?v.join(', '):v}`).join('\n');
 let ok=false;
 if(CONFIG.endpoint){try{const r=await fetch(CONFIG.endpoint,{method:'POST',headers:{'Content-Type':'application/json',Accept:'application/json'},body:JSON.stringify({kind,...d})});ok=r.ok}catch(e){}}
 const wa=CONFIG.whatsapp?`<a class="btn alt" target="_blank" rel="noopener" href="https://wa.me/${CONFIG.whatsapp}?text=${encodeURIComponent('Hi WNeXT, I just sent my '+kind+'.')}">WhatsApp us</a>`:'';
 if(ok){box.innerHTML=`<h3>تم، شكراً! Thank you</h3><p>We’ve received your ${kind}. The WNeXT team will contact you soon.</p>${wa}`}
 else{box.innerHTML=`<h3>One last step · خطوة أخيرة</h3><p>Press the button below. Your email app will open with your details ready. Press send and we’ll get it right away.</p><a class="btn" href="mailto:${CONFIG.email}?subject=${encodeURIComponent('WNeXT '+kind)}&body=${encodeURIComponent(text)}">Open email and send</a> ${wa}`}
 box.hidden=false;box.previousElementSibling.hidden=true;box.scrollIntoView({block:'center'})}
function wire(id,kind,check){const f=$(id);f.onsubmit=e=>{e.preventDefault();const d=Object.fromEntries(new FormData(f)),er=f.querySelector('.err');const m=check(d,picked(f));if(m){er.textContent=m;return}er.textContent='';delete d.ok;delete d.age18;send(kind,d,f.nextElementSibling)}}
wire('#bf','request',(d,p)=>{d.talent=p('talent');
 if(!d.business||!d.contact||!d.city||!d.sell)return'Fill in your business name, your name, city and what you sell.';
 if(!d.phone)return'Add a phone or WhatsApp number so we can reach you.';if(!em(d.email))return'Enter a valid email.';
 if(!d.talent.length)return'Choose at least one type of talent.';if(!d.budget)return'Add your budget. Only WNeXT sees it.';
 if(!d.ok)return'Please accept the Terms and Privacy Policy.'});
wire('#cf','application',(d,p)=>{d.categories=p('cats');d.not_comfortable_with=p('no');
 if(!d.first||!d.last||!d.city)return'Fill in your name and city.';if(!d.phone)return'Add your phone or WhatsApp number.';if(!em(d.email))return'Enter a valid email.';
 if(!d.dob||age(d.dob)<18)return'You must be 18 or older to join.';if(!d.categories.length)return'Choose what you do.';
 if(!d.height||!d.weight)return'Add your height and weight.';if(!d.age18||!d.ok)return'Please confirm you are 18+ and accept the Terms and Privacy Policy.'});
$('#contact').href=CONFIG.whatsapp?`https://wa.me/${CONFIG.whatsapp}`:`mailto:${CONFIG.email}`;
/* 3D hero */
(()=>{const cv=$('#gl'),st=cv.parentNode,reduce=matchMedia('(prefers-reduced-motion:reduce)').matches;
try{const R=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true});R.setPixelRatio(Math.min(devicePixelRatio,2));
const S=new THREE.Scene(),C=new THREE.PerspectiveCamera(35,1,.1,100);
S.add(new THREE.AmbientLight(0xffffff,.8));const L=new THREE.DirectionalLight(0xffffff,.9);L.position.set(4,6,8);S.add(L);
const G=new THREE.Group();S.add(G);
const cols=[0xe1e7ee,0xe9e1d6,0x5f463c,0xe1e7ee,0xe9e1d6],hs=[2.6,3.4,4.4,3.1,2.3],r=.75,A=[];
cols.forEach((c,i)=>{const h=hs[i],s=new THREE.Shape();s.moveTo(-r,0);s.lineTo(r,0);s.lineTo(r,h-r);s.absarc(0,h-r,r,0,Math.PI,false);s.lineTo(-r,0);
const m=new THREE.Mesh(new THREE.ExtrudeGeometry(s,{depth:.9,bevelEnabled:true,bevelSize:.07,bevelThickness:.07,bevelSegments:4,curveSegments:32}),new THREE.MeshPhysicalMaterial({color:c,roughness:.35,metalness:.05,clearcoat:1,clearcoatRoughness:.25}));
m.position.set((i-2)*1.85,-2.3,0);m.userData={y:-2.3,p:i};G.add(m);A.push(m)});
const N=140,P=[];for(let i=0;i<=N;i++){const t=i/N;P.push(new THREE.Vector3(-4.5+t*9,Math.sin(t*6.5)*.9+1.2+t*.6,Math.cos(t*6.5)*1.6+1.5))}
const cu=new THREE.CatmullRomCurve3(P),pos=[],ix=[];
for(let i=0;i<=N;i++){const t=i/N,p=cu.getPoint(t),a=t*14,y=Math.cos(a)*.28,z=Math.sin(a)*.28;pos.push(p.x,p.y+y,p.z+z,p.x,p.y-y,p.z-z);if(i<N){const k=i*2;ix.push(k,k+1,k+2,k+1,k+3,k+2)}}
const g=new THREE.BufferGeometry();g.setAttribute('position',new THREE.Float32BufferAttribute(pos,3));g.setIndex(ix);g.computeVertexNormals();
const rib=new THREE.Mesh(g,new THREE.MeshStandardMaterial({color:0x5f8fba,roughness:.35,metalness:.1,side:THREE.DoubleSide}));G.add(rib);
const pr=[];for(let i=0;i<26;i++){const m=new THREE.Mesh(new THREE.SphereGeometry(.06+Math.random()*.14,20,20),new THREE.MeshPhysicalMaterial({color:i%3?0xf4efe8:0x5f8fba,roughness:.15,clearcoat:1}));m.position.set((Math.random()-.5)*11,(Math.random()-.5)*7,(Math.random()-.2)*5);m.userData={p:Math.random()*6,s:.4+Math.random()*.6};G.add(m);pr.push(m)}
const PL=new THREE.PointLight(0x7fb0e0,1.2,30);PL.position.set(-3,2,6);S.add(PL);
function rs(){const w=st.clientWidth,h=st.clientHeight;R.setSize(w,h,false);C.aspect=w/h;C.position.z=Math.max(13,16.5/C.aspect);C.updateProjectionMatrix()}rs();addEventListener('resize',rs);
let mx=0,my=0,vis=true;addEventListener('pointermove',e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
new IntersectionObserver(e=>vis=e[0].isIntersecting).observe(st);
function fr(t){t*=.001;if(vis){const sc=Math.min(scrollY/600,1);G.rotation.y+=((mx*.5+sc*.7)-G.rotation.y)*.05;G.rotation.x+=((my*.25)-G.rotation.x)*.05;
A.forEach(m=>m.position.y=m.userData.y+Math.sin(t*.8+m.userData.p)*.12);rib.position.y=Math.sin(t*.6)*.15;
{const a=g.attributes.position;for(let i=0;i<=N;i++){const ph=i/N*14+t*1.2,y=Math.cos(ph)*.28,z=Math.sin(ph)*.28,p=P[i];a.setXYZ(i*2,p.x,p.y+y,p.z+z);a.setXYZ(i*2+1,p.x,p.y-y,p.z-z)}a.needsUpdate=true;g.computeVertexNormals()}
pr.forEach(m=>{m.position.y+=Math.sin(t*m.userData.s+m.userData.p)*.002;m.position.x+=Math.cos(t*m.userData.s+m.userData.p)*.0015});
PL.position.x=Math.sin(t*.7)*5;C.position.x+=(mx*1.4-C.position.x)*.04;C.position.y+=(-my*.9-C.position.y)*.04;C.lookAt(0,0,0);R.render(S,C)}if(!reduce)requestAnimationFrame(fr)}
requestAnimationFrame(fr);if(reduce)setTimeout(()=>R.render(S,C),100)}catch(e){st.classList.add('nogl')}})();
/* scroll reveals */
if(!matchMedia('(prefers-reduced-motion:reduce)').matches&&'IntersectionObserver' in window){const o=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');o.unobserve(e.target)}}),{threshold:.12});document.querySelectorAll('section:not(.hero) h2,.pan,.steps li,.flow .n,.flow .mid,form.f,details').forEach(e=>{e.classList.add('rv');o.observe(e)})}
if(matchMedia('(hover:hover)').matches&&!matchMedia('(prefers-reduced-motion:reduce)').matches)document.querySelectorAll('.pan,.steps li,.flow .n,.flow .mid').forEach(e=>{e.addEventListener('pointermove',ev=>{const b=e.getBoundingClientRect(),x=(ev.clientX-b.left)/b.width-.5,y=(ev.clientY-b.top)/b.height-.5;e.style.transform=`perspective(900px) rotateX(${-y*8}deg) rotateY(${x*10}deg) translateZ(8px)`});e.addEventListener('pointerleave',()=>e.style.transform='')});
</script>
</body>
</html>
```
