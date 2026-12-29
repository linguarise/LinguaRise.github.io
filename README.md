
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101426">
<title>LinguaRise | Learn English Globally</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{--bg:#101426;--card:#191f36;--text:#fff;--muted:#a6aec5;--accent:#8067ff;--blue:#398cff}
body.light{--bg:#f5f7ff;--card:#fff;--text:#172039;--muted:#66718a;--accent:#7055ed;--blue:#287de8}
body{font-family:Arial,Tahoma,sans-serif;background:var(--bg);color:var(--text);transition:.3s;min-height:100vh}
header{display:flex;justify-content:space-between;align-items:center;padding:20px 7%;border-bottom:1px solid rgba(150,150,150,.12);gap:15px}
.logo{font-size:25px;font-weight:bold;letter-spacing:-.8px;white-space:nowrap}
.logo span{color:var(--accent)}
nav{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--muted);font-size:14px}
nav a:hover{color:var(--accent)}
.control{background:var(--card);border:1px solid rgba(150,150,150,.2);color:var(--text);padding:10px 13px;border-radius:12px;cursor:pointer;font-size:14px}
.hero{text-align:center;padding:95px 20px 70px;max-width:950px;margin:auto}
.badge{display:inline-block;padding:9px 18px;background:rgba(128,103,255,.13);color:var(--accent);border:1px solid rgba(128,103,255,.3);border-radius:30px;font-size:13px;margin-bottom:25px}
.hero h1{font-size:clamp(38px,7vw,72px);line-height:1.12;font-weight:800}
.hero h1 span{background:linear-gradient(90deg,#8b6aff,#35a9ff);-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{color:var(--muted);font-size:17px;line-height:1.8;max-width:620px;margin:25px auto 30px}
.buttons{display:flex;justify-content:center;gap:14px;flex-wrap:wrap}
.btn{padding:15px 27px;border-radius:12px;text-decoration:none;font-weight:bold;font-size:15px;cursor:pointer;border:none;display:inline-block}
.primary{color:white;background:linear-gradient(110deg,#7656ed,#398cff);box-shadow:0 8px 25px rgba(94,92,255,.25)}
.secondary{background:var(--card);color:var(--text);border:1px solid rgba(150,150,150,.2)}
.stats{display:flex;justify-content:center;gap:65px;flex-wrap:wrap;margin:45px auto}
.stat strong{display:block;font-size:25px;color:var(--accent)}
.stat small{color:var(--muted)}
.section{padding:65px 7%}
.section-title{text-align:center;font-size:32px;margin-bottom:12px}
.section-desc{text-align:center;color:var(--muted);margin-bottom:40px}
.courses{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;max-width:1100px;margin:auto}
.course{background:var(--card);padding:28px 23px;border:1px solid rgba(150,150,150,.12);border-radius:18px;transition:.3s}
.course:hover{transform:translateY(-7px);border-color:var(--accent)}
.icon{font-size:35px;margin-bottom:18px}
.course h3{margin-bottom:12px}
.course p{color:var(--muted);line-height:1.7;font-size:14px}
.join{text-align:center;background:linear-gradient(120deg,#242052,#182d52);padding:60px 20px;margin:50px 7%;border-radius:25px;color:white}
.join h2{font-size:32px;margin-bottom:15px}
.join p{color:#c5c9e0;margin-bottom:25px;line-height:1.7}
footer{text-align:center;padding:35px 15px;color:var(--muted);border-top:1px solid rgba(150,150,150,.12);font-size:13px}
footer strong{color:var(--accent)}
body[dir="rtl"]{font-family:Tahoma,Arial,sans-serif}
body[dir="rtl"] .hero p,body[dir="rtl"] .course p,body[dir="rtl"] .join p{line-height:2}
body[dir="rtl"] .logo{letter-spacing:0}
@media(max-width:600px){
 header{padding:17px 5%;flex-wrap:wrap}
 nav{gap:8px}
 nav a{display:none}
 .control{padding:9px 10px}
 .hero{padding-top:75px}
 .stats{gap:30px}
 .section{padding:45px 5%}
 .join{margin:35px 5%}
}
</style>
</head>
<body>
<header>
 <div class="logo">Lingua<span>Rise.</span></div>
 <nav>
  <a href="#home" data-i18n="home">Home</a>
  <a href="#courses" data-i18n="coursesNav">Courses</a>
  <a href="#about" data-i18n="aboutNav">About</a>
  <button class="control" id="languageButton" onclick="toggleLanguage()">فارسی</button>
  <button class="control" onclick="toggleTheme()" aria-label="Toggle light and dark theme">☀️ / 🌙</button>
 </nav>
</header>
<main>
<section class="hero" id="home">
 <div class="badge" data-i18n="badge">🌍 YOUR GLOBAL ENGLISH ACADEMY</div>
 <h1><span data-i18n="headline1">Your Journey to</span><br><span data-i18n="headline2">English Fluency</span><br><span data-i18n="headline3">Starts Here.</span></h1>
 <p data-i18n="intro">Learn English from anywhere in the world. Improve your vocabulary, grammar, speaking and listening skills with LinguaRise.</p>
 <div class="buttons">
  <a href="#courses" class="btn primary" data-i18n="explore">Explore Learning →</a>
  <a href="#about" class="btn secondary" data-i18n="discover">Discover More</a>
 </div>
 <div class="stats">
  <div class="stat"><strong>24/7</strong><small data-i18n="anytime">Learn Anytime</small></div>
  <div class="stat"><strong>100%</strong><small data-i18n="focused">Learning Focused</small></div>
  <div class="stat"><strong data-i18n="global">Global</strong><small data-i18n="access">Worldwide Access</small></div>
 </div>
</section>
<section class="section" id="courses">
 <h2 class="section-title" data-i18n="courseTitle">Explore Our Courses</h2>
 <p class="section-desc" data-i18n="courseDesc">Build your English skills step by step.</p>
 <div class="courses">
  <div class="course"><div class="icon">📚</div><h3 data-i18n="vocab">Vocabulary</h3><p data-i18n="vocabDesc">Learn useful English words and expand your vocabulary every day.</p></div>
  <div class="course"><div class="icon">✍️</div><h3 data-i18n="grammar">Grammar</h3><p data-i18n="grammarDesc">Understand English grammar through simple lessons.</p></div>
  <div class="course"><div class="icon">🗣️</div><h3 data-i18n="speaking">Speaking</h3><p data-i18n="speakingDesc">Improve your speaking skills and communicate confidently.</p></div>
  <div class="course"><div class="icon">🎧</div><h3 data-i18n="listening">Listening</h3><p data-i18n="listeningDesc">Train your ears and understand natural English conversations.</p></div>
  <div class="course"><div class="icon">📖</div><h3 data-i18n="reading">Reading</h3><p data-i18n="readingDesc">Develop your reading skills with interesting English texts.</p></div>
  <div class="course"><div class="icon">🎬</div><h3 data-i18n="videos">Video Lessons</h3><p data-i18n="videosDesc">Watch educational videos and learn English visually.</p></div>
 </div>
</section>
<section class="join" id="about">
 <h2 data-i18n="ready">Ready to Rise?</h2>
 <p data-i18n="joinDesc">Start building your English skills and open new opportunities around the world.</p>
 <a href="#home" class="btn primary" data-i18n="exploreSite">Explore LinguaRise →</a>
</section>
</main>
<footer>
 <p>© 2026 <strong>LinguaRise</strong>. <span data-i18n="rights">All Rights Reserved.</span></p>
 <p style="margin-top:10px" data-i18n="slogan">Learn English. Rise Beyond Limits. 🌍</p>
</footer>
<script>
const translations = {
 en:{
  home:"Home",coursesNav:"Courses",aboutNav:"About",badge:"🌍 YOUR GLOBAL ENGLISH ACADEMY",
  headline1:"Your Journey to",headline2:"English Fluency",headline3:"Starts Here.",
  intro:"Learn English from anywhere in the world. Improve your vocabulary, grammar, speaking and listening skills with LinguaRise.",
  explore:"Explore Learning →",discover:"Discover More",anytime:"Learn Anytime",focused:"Learning Focused",global:"Global",access:"Worldwide Access",
  courseTitle:"Explore Our Courses",courseDesc:"Build your English skills step by step.",
  vocab:"Vocabulary",vocabDesc:"Learn useful English words and expand your vocabulary every day.",
  grammar:"Grammar",grammarDesc:"Understand English grammar through simple lessons.",
  speaking:"Speaking",speakingDesc:"Improve your speaking skills and communicate confidently.",
  listening:"Listening",listeningDesc:"Train your ears and understand natural English conversations.",
  reading:"Reading",readingDesc:"Develop your reading skills with interesting English texts.",
  videos:"Video Lessons",videosDesc:"Watch educational videos and learn English visually.",
  ready:"Ready to Rise?",joinDesc:"Start building your English skills and open new opportunities around the world.",
  exploreSite:"Explore LinguaRise →",rights:"All Rights Reserved.",slogan:"Learn English. Rise Beyond Limits. 🌍"
 },
 fa:{
  home:"خانه",coursesNav:"دوره‌ها",aboutNav:"درباره ما",badge:"🌍 آکادمی جهانی آموزش زبان انگلیسی",
  headline1:"مسیر شما به سوی",headline2:"تسلط به زبان انگلیسی",headline3:"از اینجا آغاز می‌شود.",
  intro:"از هر نقطه جهان زبان انگلیسی را بیاموزید. با لینگوا‌رایز دایره واژگان، دستور زبان، مهارت گفتاری و شنیداری خود را تقویت کنید.",
  explore:"مشاهده دوره‌های آموزشی ←",discover:"بیشتر بدانید",anytime:"هر زمان یاد بگیرید",focused:"تمرکز بر یادگیری",global:"جهانی",access:"دسترسی از سراسر جهان",
  courseTitle:"دوره‌های آموزشی ما",courseDesc:"مهارت‌های انگلیسی خود را گام‌به‌گام تقویت کنید.",
  vocab:"واژگان",vocabDesc:"واژه‌های کاربردی انگلیسی را بیاموزید و هر روز دایره لغات خود را گسترش دهید.",
  grammar:"دستور زبان",grammarDesc:"گرامر زبان انگلیسی را با درس‌های ساده و قابل فهم یاد بگیرید.",
  speaking:"مکالمه",speakingDesc:"مهارت گفتاری خود را تقویت کنید و با اعتمادبه‌نفس صحبت کنید.",
  listening:"شنیداری",listeningDesc:"گوش خود را تقویت کنید و مکالمات طبیعی انگلیسی را بهتر بفهمید.",
  reading:"خواندن",readingDesc:"با متن‌های جالب، مهارت خواندن انگلیسی خود را توسعه دهید.",
  videos:"درس‌های ویدیویی",videosDesc:"ویدیوهای آموزشی تماشا کنید و انگلیسی را به‌صورت تصویری بیاموزید.",
  ready:"آماده پیشرفت هستید؟",joinDesc:"یادگیری انگلیسی را آغاز کنید و فرصت‌های تازه‌ای در سراسر جهان به دست آورید.",
  exploreSite:"ورود به لینگوا‌رایز ←",rights:"تمامی حقوق محفوظ است.",slogan:"انگلیسی بیاموزید؛ فراتر از محدودیت‌ها پیش بروید. 🌍"
 }
};
function setLanguage(lang){
 const dict=translations[lang];
 document.documentElement.lang=lang;
 document.documentElement.dir=lang==="fa"?"rtl":"ltr";
 document.body.dir=lang==="fa"?"rtl":"ltr";
 document.querySelectorAll("[data-i18n]").forEach(el=>{
  const key=el.getAttribute("data-i18n");
  if(dict[key]!==undefined) el.textContent=dict[key];
 });
 document.getElementById("languageButton").textContent=lang==="en"?"فارسی":"English";
 localStorage.setItem("linguarise-language",lang);
}
function toggleLanguage(){
 const current=localStorage.getItem("linguarise-language")||"en";
 setLanguage(current==="en"?"fa":"en");
}
function toggleTheme(){
 document.body.classList.toggle("light");
 localStorage.setItem("linguarise-theme",document.body.classList.contains("light")?"light":"dark");
}
if(localStorage.getItem("linguarise-theme")==="light") document.body.classList.add("light");
setLanguage(localStorage.getItem("linguarise-language")||"en");
</script>
</body>
</html>
