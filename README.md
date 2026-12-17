# restaurant-menu<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Cafeteria &amp; Co. – Digital Menu</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,700;1,500&family=Montserrat:wght@300;500&display=swap">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--gold:#d4af6a;--cream:#f4eadb;--bg:#17110d}
html{scroll-padding-top:60px}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--cream);font-family:"Montserrat",system-ui,sans-serif;font-weight:300;transition:background-color 1.6s;overflow-x:hidden}
h1,h2,h3,.ser{font-family:"Cormorant Garamond",Georgia,serif}
.gold{background:linear-gradient(100deg,#a8854a,#f3d99b 40%,#a8854a 60%,#f3d99b);background-size:250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 6s linear infinite}
@keyframes shine{to{background-position:-250% 0}}
.top{position:fixed;top:0;left:0;right:0;z-index:30;display:flex;justify-content:space-between;align-items:center;padding:calc(10px + env(safe-area-inset-top,0px)) 18px 10px;background:linear-gradient(rgba(10,7,5,.85),transparent);font-size:.7rem;letter-spacing:.25em;text-transform:uppercase}
.bar{position:fixed;left:0;top:0;height:2px;width:0;background:var(--gold);z-index:40}
.dust{position:fixed;bottom:-10px;width:4px;height:4px;border-radius:50%;background:var(--gold);opacity:0;z-index:1;pointer-events:none;animation:rise linear infinite}
@keyframes rise{10%{opacity:.7}to{transform:translate(var(--x),-110vh);opacity:0}}
.hero{height:100svh;position:relative;display:grid;place-items:center;text-align:center;overflow:hidden}
.hero img{position:absolute;inset:-5%;width:110%;height:110%;object-fit:cover;animation:ken 24s ease-in-out infinite alternate}
@keyframes ken{to{transform:scale(1.12) translate(-2%,-2%)}}
.hero::after{content:"";position:absolute;inset:0;background:radial-gradient(circle,rgba(15,10,6,.45),rgba(15,10,6,.92))}
.hero .in{position:relative;z-index:2;padding:20px}
.lamp{position:absolute;z-index:1;width:120px;height:120px;border-radius:50%;background:radial-gradient(circle,rgba(255,214,140,.55),transparent 70%);animation:glow 4s ease-in-out infinite}
@keyframes glow{50%{opacity:.35;transform:translateY(14px) scale(1.15)}}
.eyebrow{letter-spacing:.5em;font-size:.7rem;text-transform:uppercase;color:var(--gold);opacity:0;animation:fade 1.5s .3s forwards}
@keyframes fade{to{opacity:1}}
.hero h1{font-size:clamp(3rem,13vw,6.5rem);font-weight:500;line-height:1;margin:16px 0}
.hero h1 span{display:inline-block;opacity:0;animation:up 1.1s forwards cubic-bezier(.2,1,.3,1);animation-delay:calc(var(--i)*60ms + 500ms)}
@keyframes up{from{opacity:0;transform:translateY(60px) rotateX(70deg)}to{opacity:1;transform:none}}
.line{width:0;height:1px;background:var(--gold);margin:18px auto;animation:w 1.6s 1.4s forwards}
@keyframes w{to{width:120px}}
.hero p{font-size:.8rem;letter-spacing:.2em;opacity:0;animation:fade 1.5s 1.8s forwards}
.scroll{position:absolute;bottom:26px;left:50%;z-index:2;font-size:.65rem;letter-spacing:.4em;color:var(--gold);animation:bob 2s infinite}
@keyframes bob{50%{transform:translate(-50%,10px)}}
.act{position:relative;padding:110px 20px 60px;max-width:760px;margin:0 auto}
.act header{position:relative;z-index:1;text-align:center;margin-bottom:40px}
.act h2{font-size:clamp(2.2rem,9vw,3.6rem);font-weight:500}
.act header em{display:block;font-family:"Cormorant Garamond",serif;font-size:1.15rem;opacity:.75;margin-top:6px}
.rv{opacity:0;transform:translateY(40px);transition:opacity 1s,transform 1s cubic-bezier(.2,1,.3,1);transition-delay:calc(var(--i,0)*70ms)}
.rv.in{opacity:1;transform:none}
.cat{position:relative;z-index:1;margin-bottom:70px}
.imgs{display:flex;gap:14px;justify-content:center;margin-bottom:26px}
.arch{flex:1;max-width:340px;aspect-ratio:4/5;border-radius:999px 999px 14px 14px;overflow:hidden;border:1px solid var(--gold);padding:7px;position:relative;clip-path:inset(100% 0 0 0);transition:clip-path 1.4s cubic-bezier(.7,0,.2,1)}
.arch.in{clip-path:inset(0)}
.arch div{width:100%;height:100%;border-radius:999px 999px 8px 8px;overflow:hidden}
.arch img{width:100%;height:100%;object-fit:cover;transform:scale(1.15)}
.imgs.two .arch:nth-child(2){margin-top:46px}.imgs.stack{flex-direction:column;align-items:center}.imgs.stack .arch{width:100%;max-width:640px;margin-top:0!important;border-radius:200px 200px 14px 14px}.imgs.stack .arch div{border-radius:200px 200px 8px 8px}
.cat h3{font-size:clamp(1.8rem,7vw,2.6rem);font-weight:500;text-align:center;font-style:italic}
.note{text-align:center;font-size:.72rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin:6px 0 22px}
.it{padding:11px 0;border-bottom:1px solid rgba(212,175,106,.18);position:relative}
.it::after{content:"";position:absolute;left:0;bottom:-1px;height:1px;width:0;background:var(--gold);transition:width 1.2s;transition-delay:calc(var(--i)*70ms + .3s)}
.it.in::after{width:100%}
.it .r{display:flex;justify-content:space-between;gap:14px;align-items:baseline}
.it b{font-family:"Cormorant Garamond",serif;font-size:1.3rem;font-weight:700;letter-spacing:.02em;transition:transform .4s,color .4s}
.it:hover b{transform:translateX(8px);color:var(--gold)}
.it .p{font-family:"Cormorant Garamond",serif;font-style:italic;font-size:1.25rem;color:var(--gold);white-space:nowrap}
.it small{display:block;opacity:.65;font-size:.78rem;margin-top:2px}
.end{text-align:center;padding:80px 20px 110px;position:relative;z-index:2}
.end h2{font-size:clamp(2rem,8vw,3.4rem)}
.end p{opacity:.7;font-size:.8rem;letter-spacing:.15em;margin-top:12px;line-height:2}
.cat::before{content:"✦";display:block;text-align:center;color:var(--gold);font-size:1.3rem;margin-bottom:28px;animation:orb 4s ease-in-out infinite}
@keyframes orb{50%{transform:scale(1.5) rotate(180deg);opacity:.45}}
.arch.in{animation:fl 7s ease-in-out infinite,gb 4s ease-in-out infinite}
@keyframes fl{50%{transform:translateY(-9px)}}
@keyframes gb{50%{box-shadow:0 0 34px rgba(212,175,106,.38)}}
.arch::after{content:"";position:absolute;inset:0;pointer-events:none;background:linear-gradient(110deg,transparent 40%,rgba(255,255,255,.3) 50%,transparent 60%);transform:translateX(-130%)}
.arch.in::after{animation:sw 6s 2s infinite}
@keyframes sw{40%,100%{transform:translateX(130%)}}
.cat h3.rv{letter-spacing:.35em}
.cat h3.rv.in{letter-spacing:.02em;transition:letter-spacing 1.8s cubic-bezier(.2,1,.3,1),opacity 1s,transform 1s}
.it.in .p{animation:pp .8s calc(var(--i)*70ms + .4s) both cubic-bezier(.3,1.6,.5,1)}
@keyframes pp{from{opacity:0;transform:scale(.3) translateY(10px)}}
.spark{position:fixed;width:6px;height:6px;border-radius:50%;background:var(--gold);pointer-events:none;z-index:60;transition:transform .9s cubic-bezier(.1,.8,.3,1),opacity .9s}
@media print{.rv,.arch,.it,.arch img{opacity:1!important;transform:none!important;clip-path:none!important}.it::after{width:100%!important}.dust,.top,.bar,.lamp,.scroll{display:none!important}body{-webkit-print-color-adjust:exact;print-color-adjust:exact}.cat,.it{break-inside:avoid}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition-duration:.01s!important}.arch{clip-path:none}.rv{opacity:1;transform:none}.hero h1 span,.eyebrow,.hero p{opacity:1}}
</style>
</head>
<body>
<div class="bar" id="bar"></div>
<div class="top"><span>Cafeteria &amp; Co.</span></div>
<div class="hero">
  <img id="hero" alt="Cafeteria &amp; Co. dining room">
  <i class="lamp" style="left:12%;top:14%"></i><i class="lamp" style="left:60%;top:8%;animation-delay:-1s"></i><i class="lamp" style="left:78%;top:30%;animation-delay:-2s"></i><i class="lamp" style="left:30%;top:36%;animation-delay:-3s"></i>
  <div class="in">
    <div class="eyebrow">Welcome to</div>
    <h1 class="gold" id="t"></h1>
    <div class="line"></div>
    <p>UNITY ONE ELEGANTE MALL · NSP</p>
    <p style="margin-top:10px;animation-delay:2.2s">THE MENU</p>
  </div>
  <div class="scroll">SCROLL ↓</div>
</div>
<main id="main"></main>
<div class="end"><h2 class="gold ser">Thank you for dining with us</h2><p>CAFETERIA &amp; CO. · UNITY ONE ELEGANTE MALL, NSP<br>*All govt taxes as applicable · We don’t levy service charge</p></div>

<script>
const IMG={
 "hot": "images/hot.jpg",
 "iced": "images/iced.jpg",
 "juice": "images/juice.jpg",
 "cool": "images/cool.jpg",
 "cock1": "images/cock1.jpg",
 "cock2": "images/cock2.jpg",
 "pitch": "images/pitch.jpg",
 "teq": "images/teq.jpg",
 "sour": "images/sour.jpg",
 "beer": "images/beer.jpg",
 "drinks": "images/drinks.jpg",
 "wine": "images/wine.jpg",
 "sang": "images/sang.jpg",
 "burger": "images/burger.jpg",
 "pizzaV": "images/pizzaV.jpg",
 "pizzaN": "images/pizzaN.jpg",
 "pasta": "images/pasta.jpg",
 "dip": "images/dip.jpg",
 "khow": "images/khow.jpg",
 "momos": "images/momos.jpg",
 "sushi": "images/sushi.jpg",
 "spring": "images/spring.jpg",
 "kebab": "images/kebab.jpg",
 "sizz": "images/sizz.jpg",
 "hero": "images/hero.jpg"
};
const DAY=[
{n:"Coffee",s:"Rich pours, slow sips",bg:"#2a1a10",c:[
{h:"Hot Coffee",i:["hot"],note:"Make it yours · oat milk +₹89",l:`Espresso|159 / 199|single shot / double shot
Americano|259|1 part espresso, 2 parts hot water
Cappuccino|279|1 part espresso, 1 part steamed milk foam
Café Latte|279|1 part espresso, 2 parts steamed milk foam
Cinnamon Spanish Latte|289|a smooth sugar rush in a velvety latte
Sea Salt Caramel Velvet Latte|289|sweet caramel balanced with sea salt
Brown Butter Latte|289|nutty flavours from brown butter
Biscoff Latte|289|Lotus Biscoff in a cozy latte form
Caramel Popcorn Macchiato|289|caramel popcorn, espresso & foamed milk
Classic Vanilla Affogato|259|double shot espresso, vanilla ice cream`},
{h:"Iced Coffee",i:["iced"],note:"All iced lattes ₹329",l:`Dirty Matcha Iced Latte|329|Japanese matcha, espresso & milk
Purple Ube Iced Latte|329|purple taro, espresso & milk
Vietnamese Iced Latte|329|condensed milk, espresso & milk
Classic Iced Latte|329
Caramel Popcorn Iced Latte|329
Spiced Apple & Honey Iced Latte|329
Coffee Tonic|329
Coffee Ginger Ale|329
Cranberry Coffee|329`}]},
{n:"Fresh & Light",s:"Cold-pressed, blended, chilled",bg:"#1d2a22",c:[
{h:"Juices & Smoothies",i:["juice"],note:"All ₹339",l:`Apple, Beetroot, Carrot, Lime, Celery & Ginger Juice|339
Orange, Carrot & Ginger Juice|339
Fresh Fig, Custard Apple, Flax Seed, Yoghurt & Honey Smoothie|339
Cucumber, Apple, Mint, Lime & Moringa Juice|339
Orange Juice|339
Chikoo, Banana, Cocoa, Oat & Honey Smoothie|339
Coke Can|179
Diet Coke Can|189
Red Bull|289
Perrier Sparkling Water (330 mL)|339`},
{h:"Spring Coolers",i:["cool"],note:"All ₹349",l:`Mulberry & Kokum Spritz|349|fizzy blend of tangy kokum and sweet mulberries
Lychee & Rose Spice Surprise|349|fruity & floral with an element of surprise
Hibiscus & Pineapple Agua Fresca|349|tropical pineapple balanced with hibiscus
Ginger Berry Mint Julep|349|muddled fresh berries with peppery ginger beer
Holiday Sangria Punch|349|non-alcoholic sangria of fresh fruits
Brain Freezer|349|cucumber, mint & green apple, frozen
Frozen Jamun Margarita|349|a slushy treat of ripe jamun
Watermelon Thyme Crusher|349
Paan & Basil Mojito|349
Butterfly Pea Flower Lemonade|349|layered butterfly pea tea with lemonade`}]},
{n:"Small Plates & Starters",s:"Made for sharing",bg:"#2b2118",c:[
{h:"Small Plates",i:["khow","momos"],l:`Garden Greens Salad|439 / 469|avocado | chicken · yuzu & sriracha dressing
Khow Suey|399 / 459|veg | chicken · Burmese coconut milk soup
Famous Seasoned Chicago Fries|399 – 469|triple dip · fajita · three way chicken
Loaded Nachos|419 / 449|veg | chicken
Creamy Peri-Peri Jhol Momos|419 / 439|veg | chicken · 6 pc`},
{h:"Appetizers · Vegetarian",i:["spring"],l:`“I’m Stuffed!” Mushrooms|479
Basil Pesto & Sundried Tomato Arancini|479
Spicy Sriracha Potatoes|479
Crispy Chili Pepper Corn|479
Cheesy Vegetable Spring Roll|479
Cottage Cheese Schezwan Stir Fry|489
Corn & Cheese Seekh Kebab|499
Parmesan Basil Soya Tikka|499
Peri-Peri Paneer Tikka|519
Tandoori Garlic Broccoli|519`},
{h:"Appetizers · Non-Vegetarian",i:["kebab"],l:`Zinger Fried Chicken|519
Chicken Wings 65|519
Bird Eye Chili Garlic Chicken|519
Mumbai Style Chicken & Cheese Spring Roll|519
Amritsari Fish Fingers|529
Black Pepper Prawn|529
Kaffir Lime & Cheddar Chicken Tikka|549
Peri-Peri Chicken Tikka|549
Lamb Galouti with Mint Chutney|549
Lamb Adana Seekh Kebab|569
Garlic Fish Stir Fry|549`},
{h:"Dippers",i:["dip"],l:`Vegetarian Ultimate Dipper|729
Vegetarian Triple Tandoori Dipper|749
Shawarma Platter Vegetarian|649
Non-Vegetarian Ultimate Dipper|749
Non-Vegetarian Triple Tandoori Dipper|779
Shawarma Platter Non-Vegetarian|689`},
{h:"Sliders & Sushi",i:["sushi"],l:`Hummus with Pita|419
Garlic Bread|419|classic | peri-peri
Chowpatty Pao Bhaji with Butter Garlic Pao|429
Falafel Pita Pockets|429
Mushroom Galouti Sliders|429
Gochujang Cottage Cheese Crispy Tacos|429
Chicken Parche with Chips|479
Fireball Fritters|479
Mutton Keema Pao|479
Mutton Galouti Slider|479
Gochujang Fried Chicken Crispy Tacos|479
Philadelphia & Cucumber Temptation Sushi|489
Paneer Tikka, Asparagus & Mango Sushi|489
Sunkissed Chicken Teriyaki Sushi|529
Crispy Prawn Tempura Sushi|549`}]},
{n:"From the Kitchen",s:"Fired, tossed, sizzled",bg:"#2a1511",c:[
{h:"Hand Tossed Pizza · Veg",i:["pizzaV"],note:"13 inch · add burrata +₹149",l:`Classic White Pizza|529|all time favourite plain cheese pizza
Paneer Tikka & Paprika Pizza|599
Fresh Burrata & Sun Dried Tomato Pizza|599|arugula, sun dried tomato pesto
Asparagus, Edamame, Saffron, Buffalo Mozzarella|629
Mushroom, Truffle Oil & Camembert Pizza|629
Greek Chargrilled Pizza|599|pesto, onions, tomatoes, corn, jalapenos & ricotta`},
{h:"Hand Tossed Pizza · Non-Veg",i:["pizzaN"],l:`Ultimate Chicken Pizza|629|grilled chicken, chicken sausages, Jamaican chicken
Pesto Chicken, Asparagus, Burrata Pizza|629
Peri-Peri Chicken, Onion, Jalapeño & Olives|629
Pepperoni Overload Pizza|649|100% pork pepperoni`},
{h:"Pasta",i:["pasta"],note:"Penne · Spaghetti · Fusilli · add chicken +₹99 · burrata +₹149",l:`Charcoal Gnocchi in Truffle Porcini Mushroom Sauce|549|new
Smoked Red Pepper & Burrata Risotto|549|new · contains wine
Creamy Alfredo|529
Creamy Peri-Peri Sauce|529
Spicy Arrabbiata|529`},
{h:"Burgers & Sandwiches",i:["burger"],l:`Mixed Vegetable Burger|419
Johnson Paneer Burger|429
Sourdough Vegetarian Club Sandwich|419
Grilled Chicken Burger|439|cajun spiced, pan-grilled, spiced mayo
Fried Chicken Burger|439|crispy chicken, purple cabbage slaw
Sourdough Chicken Sandwich|449`},
{h:"Sizzlers & Mains",i:["sizz"],l:`Grilled Chicken Burrito Bowl|589
Chicken Lasagna|589|contains wine
Grilled Chicken Steak Black Pepper Sauce|589
Captain Fish and Chips|589
Dragon Chili Chicken|589|with garlic noodles
Asian Chicken Rice Bowl|589|new
The Great Indian Chicken Platter|549
Grilled Chicken Sizzler|749
Accidental Fish & Prawn Sizzler|749
Korean Ssamjang Chicken Sizzler|749
Street Style Chili Chicken Sizzler|749
Chicken Tikka Lababdar Sizzler|749`}]},
{n:"Cocktails",s:"Designer pours & bold twists",bg:"#101826",c:[
{h:"Designer Cocktails",i:["cock1","cock2"],note:"₹509 each",l:`Fig & Ginger Gin Fizz|509|oven roasted figs, ginger, London dry gin & club soda
Smoked Cinnamon Old Fashioned|509|bourbon, smoked cinnamon, honey, orange
Dalgona White Russian|509|vodka & kahlua, topped with tiramisu cream
Mix Berry Moscow Mule|509|muddled berries, ginger beer, lime & vodka
Bhut Jolokia Bloody Mary|509|vodka, tomato juice & worcestershire
Hawaiian Long Island Beach Tea|529|pineapple juice, sweet & sour, grenadine`},
{h:"Tequilanas",i:["teq"],note:"₹549 each",l:`Wasabi & Peach Tequilana|549
Lychee & Mint Tequilana|549
Naga Chili & Passion Fruit Tequilana|549
Tamarind & Mulberry Tequilana|549
Frozen Pineapple & Jalapeno Tequilana|549
All Berry Sorbet Tequilana|549`},
{h:"Innovative Sours",i:["sour"],note:"₹519 each",l:`Kala Khatta Jamun Sour|519
Spiced Whiskey Sour|519
Espresso Mocha Sour|519|contains egg`},
{h:"Cocktail Pitchers",i:["pitch"],note:"Serves 3–4 · ₹1799 each",l:`Bahama Mama Planter’s Punch|1799|orange & pineapple juice, white & dark rum, bitters
Sunset Strawberry Mojito|1799|white rum, strawberries, mint & lime
Pineapple & Basil Gin Smash|1799
Ocean’s Long Island Iced Tea|1799|white spirits, lemonade & blue curacao`}]},
{n:"Wine, Beer & Spirits",s:"Poured with care",bg:"#0b0b10",c:[
{h:"Wine & Sangria",i:["wine","sang"],note:"Glass 150 mL · by glass / by bottle",l:`House Red · Indian|479 / 1999
House Red · Imported|529 / 2399
House White · Indian|479 / 1999
House White · Imported|529 / 2399
House Seco Rosé · India (sparkling)|579 / 2699|light bodied, semi-sweet, crisp
Berry & Ginger Infused Red Wine Sangria|549
Mexican Mule White Wine Sangria|549
Sparkling Rosé Lush Sangria|579`},
{h:"Beer & Breezers",i:["beer"],note:"1 pint / 5 pint bucket",l:`Budweiser|349 / 1399
Budweiser Magnum|369 / 1499
Corona|479 / 1899
Hoegaarden|479 / 1899
Bacardi Breezer|359 / 1399|Jamaican Passion · Cranberry
Draught Beer|329|ask your server for the brand of the day`},
{h:"Straight Drinks",i:["drinks"],note:"30 mL · mixers charged extra",l:`Vodka|Smirnoff 249 · Grey Goose 449
Gin|House 289 · Tanqueray 339 · Bombay Sapphire 369 · Hendrick’s 499
Tequila & Liqueur|House Tequila 399 · Jägermeister 399
Rum|Old Monk Dark 249 · Bacardi White 279
Whisky|Teacher’s 50 279 · Black & White 259 · Jim Beam 299 · Black Dog Reserve 319
Premium Whisky|JW Blonde 379 · JW Black 479 · Monkey Shoulder 499 · Toki Suntory 489
Single Malts & More|Laphroaig Select 549 · Glenfiddich 12 549 · 15 649 · 18 899 · Dewars 15 649`}]}
];
function ar(i){const r=i.naturalWidth/i.naturalHeight,a=i.closest(".arch");a.style.aspectRatio=Math.min(2.6,Math.max(.8,r));if(r>1.3)i.closest(".imgs").classList.add("stack")}
const $=s=>document.querySelector(s),main=$("#main");
$("#hero").src=IMG.hero;
"Cafeteria & Co.".split("").forEach((c,i)=>{const s=document.createElement("span");s.style.setProperty("--i",i);s.innerHTML=c===" "?"&nbsp;":c;$("#t").appendChild(s)});
DAY.forEach((a,n)=>{
 const s=document.createElement("section");s.className="act";s.dataset.bg=a.bg;
 s.innerHTML=`<header class="rv"><h2 class="gold ser">${a.n}</h2><em>${a.s}</em></header>`+a.c.map(c=>{
  const im=c.i.map(k=>`<div class="arch"><div><img src="${IMG[k]}" alt="${c.h}" loading="lazy" onload="ar(this)"></div></div>`).join("");
  const its=c.l.split("\n").map((r,j)=>{const[x,p,d]=r.split("|");return `<div class="it rv" style="--i:${j%6}"><div class="r"><b>${x}</b><span class="p">${p&&!/^[A-Za-z]/.test(p)?"₹"+p:""}</span></div>${d||(p&&/^[A-Za-z]/.test(p)?p:"")?`<small>${d||p}</small>`:""}</div>`}).join("");
  return `<div class="cat"><div class="imgs ${c.i.length>1?"two":""}">${im}</div><h3 class="rv">${c.h}</h3>${c.note?`<div class="note rv">${c.note}</div>`:""}${its}</div>`}).join("");
 main.appendChild(s)});
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}}),{threshold:.15});
document.querySelectorAll(".rv,.arch,.it").forEach(e=>io.observe(e));
const acts=[...document.querySelectorAll(".act")];
const ao=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting)document.body.style.backgroundColor=e.target.dataset.bg}),{rootMargin:"-45% 0px -45% 0px"});
acts.forEach(a=>ao.observe(a));
const par=[...document.querySelectorAll(".arch img")];
let tk=0;
function upd(){tk=0;const max=document.documentElement.scrollHeight-innerHeight,p=Math.min(1,Math.max(0,scrollY/max));
 $("#bar").style.width=p*100+"%";
 par.forEach(i=>{const r=i.parentNode.getBoundingClientRect();if(r.bottom<-50||r.top>innerHeight+50)return;i.style.transform=`translateY(${(r.top+r.height/2-innerHeight/2)/innerHeight*-34}px) scale(1.15)`});
 const hi=$(".hero .in");hi.style.transform=`translateY(${scrollY*.35}px)`;hi.style.opacity=Math.max(0,1-scrollY/(innerHeight*.7))}
addEventListener("pointerdown",e=>{for(let k=0;k<10;k++){const s=document.createElement("i");s.className="spark";s.style.left=e.clientX+"px";s.style.top=e.clientY+"px";document.body.appendChild(s);const a=k/10*6.283,d=30+Math.random()*40;requestAnimationFrame(()=>{s.style.transform=`translate(${Math.cos(a)*d}px,${Math.sin(a)*d}px) scale(.2)`;s.style.opacity=0});setTimeout(()=>s.remove(),950)}});
addEventListener("scroll",()=>{if(!tk)tk=requestAnimationFrame(upd)},{passive:true});upd();
for(let i=0;i<22;i++){const d=document.createElement("i");d.className="dust";d.style.left=Math.random()*100+"%";d.style.setProperty("--x",(Math.random()*120-60)+"px");d.style.animationDuration=10+Math.random()*12+"s";d.style.animationDelay=-Math.random()*20+"s";document.body.appendChild(d)}
</script>
</body>
</html>
