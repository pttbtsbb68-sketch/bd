
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نزاهة | وعي يحمي وطناً</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap');

:root{
--green:#103d32;
--green2:#1c5b48;
--gold:#d9bd77;
--cream:#f6f7f1;
--white:#fff;
--text:#203d33;
}
*{box-sizing:border-box;scroll-behavior:smooth}
body{
margin:0;
font-family:Cairo,sans-serif;
background:var(--cream);
color:var(--text);
}
header{
background:var(--green);
color:white;
padding:15px 6%;
display:flex;
align-items:center;
justify-content:space-between;
gap:15px;
flex-wrap:wrap;
position:sticky;
top:0;
z-index:10;
}
.logo{font-size:26px;font-weight:800}
.logo span{color:var(--gold)}
nav{display:flex;gap:15px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:13px}
nav a:hover{color:var(--gold)}
.hero{
min-height:570px;
background:linear-gradient(120deg,#103d32,#28664d);
color:white;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:70px 20px;
position:relative;
overflow:hidden;
}
.hero:after{
content:"✦";
position:absolute;
font-size:280px;
color:#ffffff09;
left:5%;bottom:-90px;
}
.hero-content{max-width:800px;position:relative;z-index:1}
.hero small{color:var(--gold);letter-spacing:3px}
.hero h1{font-size:65px;margin:15px 0}
.hero h1 span{color:var(--gold)}
.hero p{line-height:2.2;font-size:17px;color:#e4eee9}
.btn{
border:0;
border-radius:30px;
padding:12px 26px;
background:var(--gold);
color:var(--green);
font-family:inherit;
font-weight:800;
cursor:pointer;
display:inline-block;
text-decoration:none;
margin-top:15px;
transition:.3s;
}
.btn:hover{transform:translateY(-4px);background:#f0d99c}
section{padding:75px 8%}
.heading{text-align:center;margin-bottom:40px}
.heading h2{font-size:32px;margin:0}
.heading p{color:#71847a;line-height:2}
.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}
.card{
background:white;
border-radius:18px;
padding:25px;
box-shadow:0 5px 25px #00000009;
border-bottom:4px solid var(--gold);
transition:.3s;
}
.card:hover{transform:translateY(-7px)}
.card .icon{font-size:38px}
.card h3{color:var(--green)}
.card p{font-size:14px;line-height:2;color:#66766d}
.dark{background:var(--green);color:white}
.dark .heading p{color:#c4d6cd}
.dark .card{color:var(--text)}
.about{
background:white;
padding:35px;
border-radius:20px;
line-height:2.2;
}
.highlight{color:#a18135;font-weight:800}
.timeline{
border-right:3px solid var(--gold);
padding-right:25px;
margin-right:15px;
}
.timeline-item{margin:25px 0;position:relative}
.timeline-item:before{
content:"";
position:absolute;
right:-34px;top:10px;
width:14px;height:14px;
background:var(--gold);
border-radius:50%;
}
.stats{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
gap:15px;
margin-top:30px;
}
.stat{
background:#ffffff12;
padding:22px;
text-align:center;
border-radius:15px;
}
.stat b{font-size:28px;color:var(--gold)}
.quiz{
background:white;
color:var(--text);
padding:30px;
border-radius:20px;
max-width:700px;
margin:auto;
}
.option{
display:block;
width:100%;
text-align:right;
background:#f5f7f3;
border:1px solid #dce5dd;
padding:14px;
border-radius:10px;
margin:10px 0;
font-family:inherit;
cursor:pointer;
}
.option:hover{background:#e4eee6}
.option:disabled{cursor:default}
#feedback{line-height:2;margin:15px 0;font-weight:bold}
.progress{
height:9px;
background:#e4e9e3;
border-radius:20px;
overflow:hidden;
margin:20px 0;
}
#progressBar{
height:100%;width:0;
background:var(--gold);
transition:.3s;
}
.result{
background:#eaf3e9;
padding:20px;
border-radius:15px;
text-align:center;
}
.scenario{
max-width:750px;
margin:auto;
background:white;
padding:30px;
border-radius:20px;
}
.scenario button{margin:5px}
.certificate{
background:white;
border:7px double var(--gold);
padding:35px 20px;
text-align:center;
margin-top:25px;
border-radius:15px;
}
.certificate h2{color:var(--green)}
input{
font-family:inherit;
padding:12px;
border:1px solid #cbd7cd;
border-radius:10px;
width:100%;
margin:10px 0;
}
.faq details{
background:white;
padding:18px;
border-radius:12px;
margin:12px 0;
}
.faq summary{font-weight:bold;cursor:pointer;color:var(--green)}
.faq p{line-height:2;color:#66766d}
footer{
background:#0b3027;
color:white;
text-align:center;
padding:40px 15px;
line-height:2;
}
footer span{color:var(--gold)}
#top{
position:fixed;
bottom:20px;
left:20px;
border:0;
background:var(--gold);
padding:12px 17px;
border-radius:50%;
cursor:pointer;
display:none;
}
body.night{
--cream:#101c18;
--text:#e5eee8;
}
body.night .card,
body.night .about,
body.night .quiz,
body.night .scenario,
body.night .faq details{
background:#20372e;color:white;
}
body.night .card p,
body.night .faq p{color:#c8d5ce}
body.night .option{background:#304a3d;color:white}
body.night .heading p{color:#bacbc0}
@media(max-width:650px){
.hero h1{font-size:42px}
section{padding:55px 6%}
header{justify-content:center}
nav{justify-content:center}
}
@media print{
header,footer,.btn,#top{display:none}
body{background:white}
}
</style>
</head>
<body>

<header>
<div class="logo">نـزاهـة <span>✦</span></div>
<nav>
<a href="#about">عن نزاهة</a>
<a href="#types">أنواع الفساد</a>
<a href="#effects">الآثار</a>
<a href="#role">دورنا</a>
<a href="#quiz">الاختبار</a>
<a href="#pledge">الميثاق</a>
</nav>
<button class="btn" onclick="toggleNight()">☾ الوضع الليلي</button>
</header>

<div class="hero">
<div class="hero-content">
<small>مشروع توعوي تفاعلي</small>
<h1>وعيٌ يحمي <span>وطناً</span></h1>
<p>
النزاهة ليست مجرد كلمة نرددها، بل قيمة نعيشها،
وسلوك نمارسه، ومسؤولية نحملها جميعاً.
فلنجعل الأمانة والشفافية أساس مستقبلنا.
</p>
<a class="btn" href="#about">اكتشف المشروع ↓</a>
</div>
</div>

<section id="about">
<div class="heading">
<h2>ما معنى النزاهة؟</h2>
<p>القيم التي تصنع مجتمعاً قوياً</p>
</div>
<div class="about">
<h2>النزاهة تبدأ من الفرد</h2>
<p>
النزاهة هي الالتزام بالقيم الأخلاقية والمبادئ الصحيحة،
وأداء المسؤوليات بأمانة وصدق وعدالة، دون استغلال
للسلطة أو المصالح الشخصية.
</p>
<p>
أما الشفافية فهي الوضوح في التعاملات والقرارات،
وتعزيز الثقة بين المؤسسات والمجتمع.
</p>
<p class="highlight">كل قرار نزيه هو خطوة نحو مجتمع أفضل.</p>
</div>
</section>

<section class="dark">
<div class="heading">
<h2>هيئة الرقابة ومكافحة الفساد</h2>
<p>دور مهم في حماية النزاهة في المملكة العربية السعودية</p>
</div>
<div class="grid">
<div class="card">
<div class="icon">⚖️</div>
<h3>الرقابة</h3>
<p>تعزيز الرقابة على الجهات المشمولة باختصاص الهيئة وفق الأنظمة.</p>
</div>
<div class="card">
<div class="icon">🛡️</div>
<h3>مكافحة الفساد</h3>
<p>العمل على مواجهة جرائم الفساد المالي والإداري ضمن الاختصاصات النظامية.</p>
</div>
<div class="card">
<div class="icon">📢</div>
<h3>التوعية</h3>
<p>نشر ثقافة النزاهة وتعزيز الوعي المجتمعي بمخاطر الفساد.</p>
</div>
<div class="card">
<div class="icon">🤝</div>
<h3>التعاون</h3>
<p>تعزيز التعاون مع الجهات والمجتمع لحماية النزاهة.</p>
</div>
</div>
</section>

<section>
<div class="heading">
<h2>النزاهة ورؤية السعودية 2030</h2>
<p>نحو وطن طموح ومجتمع حيوي واقتصاد مزدهر</p>
</div>
<div class="about">
<p>
تؤكد رؤية المملكة 2030 أهمية بناء مجتمع حيوي واقتصاد مزدهر
ووطن طموح. وتُعد النزاهة والشفافية والمساءلة من القيم
المهمة لدعم الثقة في المؤسسات وتحسين جودة الخدمات.
</p>
<p>
عندما تُحفظ الحقوق وتُستخدم الموارد بمسؤولية،
تزداد فرص التنمية ويصبح المجتمع أكثر قدرة على تحقيق أهدافه.
</p>
</div>
</section>

<section id="types" class="dark">
<div class="heading">
<h2>أشكال الفساد</h2>
<p>التعرف على المشكلة هو أول خطوات مواجهتها</p>
</div>
<div class="grid">
<div class="card">
<div class="icon">💰</div>
<h3>الرشوة</h3>
<p>طلب أو قبول أو تقديم منفعة غير مشروعة للتأثير في أداء العمل.</p>
</div>
<div class="card">
<div class="icon">🏢</div>
<h3>استغلال النفوذ</h3>
<p>استخدام المكانة أو السلطة للحصول على منفعة غير مستحقة.</p>
</div>
<div class="card">
<div class="icon">📄</div>
<h3>التزوير</h3>
<p>تغيير الحقيقة في مستند أو بيانات بطريقة غير مشروعة.</p>
</div>
<div class="card">
<div class="icon">🔒</div>
<h3>إساءة استخدام المال العام</h3>
<p>التصرف في الموارد العامة على نحو مخالف للأنظمة أو للأغراض المخصصة لها.</p>
</div>
<div class="card">
<div class="icon">👥</div>
<h3>المحسوبية</h3>
<p>تقديم أشخاص للحصول على فرص أو امتيازات دون مراعاة الاستحقاق والأنظمة.</p>
</div>
<div class="card">
<div class="icon">📊</div>
<h3>التلاعب بالبيانات</h3>
<p>تحريف المعلومات أو إخفاؤها لتحقيق أهداف غير مشروعة.</p>
</div>
</div>
</section>

<section id="effects">
<div class="heading">
<h2>آثار الفساد على المجتمع</h2>
<p>الفساد لا يؤثر على شخص واحد فقط، بل يمتد أثره إلى الجميع</p>
</div>
<div class="grid">
<div class="card">
<div class="icon">👤</div>
<h3>على الفرد</h3>
<p>ضعف الثقة بالعدالة، وضياع الحقوق، وتراجع تكافؤ الفرص.</p>
</div>
<div class="card">
<div class="icon">🏘️</div>
<h3>على المجتمع</h3>
<p>انتشار عدم الثقة، وإضعاف التعاون، وتراجع الشعور بالمسؤولية.</p>
</div>
<div class="card">
<div class="icon">🌍</div>
<h3>على الوطن</h3>
<p>هدر الموارد، وإعاقة التنمية، والإضرار بكفاءة المؤسسات.</p>
</div>
<div class="card">
<div class="icon">📉</div>
<h3>على الاقتصاد</h3>
<p>إضعاف الاستثمار والإنتاجية وزيادة تكاليف الخدمات والمشروعات.</p>
</div>
</div>
</section>

<section class="dark" id="role">
<div class="heading">
<h2>كيف نكون جزءاً من الحل؟</h2>
<p>كل فرد يستطيع أن يصنع فرقاً</p>
</div>
<div class="grid">
<div class="card">
<div class="icon">🎓</div>
<h3>دور الطالب</h3>
<p>الصدق في الاختبارات، احترام حقوق الآخرين، المحافظة على الممتلكات، ورفض الغش.</p>
</div>
<div class="card">
<div class="icon">🏫</div>
<h3>دور المدرسة</h3>
<p>تعزيز الأمانة والعدالة، وتقديم الأنشطة التوعوية، وتكريم السلوك الإيجابي.</p>
</div>
<div class="card">
<div class="icon">🏡</div>
<h3>دور الأسرة</h3>
<p>تربية الأبناء على الصدق وتحمل المسؤولية واحترام الأنظمة.</p>
</div>
<div class="card">
<div class="icon">🌱</div>
<h3>دور المجتمع</h3>
<p>نشر الوعي، والالتزام بالقوانين، والإبلاغ المسؤول عن المخالفات.</p>
</div>
</div>
</section>

<section>
<div class="heading">
<h2>رحلة القرار النزيه</h2>
<p>خطوات بسيطة تساعدنا على اتخاذ القرار الصحيح</p>
</div>
<div class="timeline">
<div class="timeline-item">
<h3>1. تعرّف على الموقف</h3>
<p>افهم المشكلة ولا تتسرع في الحكم.</p>
</div>
<div class="timeline-item">
<h3>2. راجع المبادئ والأنظمة</h3>
<p>اسأل نفسك: هل هذا التصرف عادل ومسموح؟</p>
</div>
<div class="timeline-item">
<h3>3. اختر التصرف الصحيح</h3>
<p>ارفض أي منفعة غير مشروعة واحفظ الحقوق.</p>
</div>
<div class="timeline-item">
<h3>4. تصرف بمسؤولية</h3>
<p>استخدم القنوات الرسمية المناسبة عند الحاجة.</p>
</div>
</div>
</section>

<section class="dark">
<div class="heading">
<h2>لعبة: ماذا ستفعل؟</h2>
<p>اتخذ القرار الصحيح في هذه المواقف</p>
</div>
<div class="scenario">
<h3 id="scene">وجدت مبلغاً زائداً في حسابك بالخطأ، ماذا تفعل؟</h3>
<div id="sceneOptions">
<button class="btn" onclick="scenarioAnswer(0)">أحتفظ به</button>
<button class="btn" onclick="scenarioAnswer(1)">أبلغ الجهة وأعيد المبلغ</button>
<button class="btn" onclick="scenarioAnswer(0)">أتجاهل الأمر</button>
</div>
<p id="sceneFeedback"></p>
<button class="btn" id="sceneNext" style="display:none" onclick="nextScene()">الموقف التالي ←</button>
</div>
</section>

<section id="quiz">
<div class="heading">
<h2>اختبار النزاهة الشامل</h2>
<p>عشرة أسئلة لقياس معرفتك بالنزاهة ومكافحة الفساد</p>
</div>
<div class="quiz">
<div id="quizCount">السؤال 1 من 10</div>
<div class="progress"><div id="progressBar"></div></div>
<h3 id="question"></h3>
<div id="options"></div>
<div id="feedback"></div>
<button class="btn" id="next" onclick="nextQuestion()" style="display:none">التالي ←</button>
<div id="result"></div>
</div>
</section>

<section id="pledge" class="dark">
<div class="heading">
<h2>ميثاق النزاهة</h2>
<p>تعهد بأن تكون جزءاً من مجتمع نزيه</p>
</div>
<div class="quiz">
<h3>أنا أتعهد بأن:</h3>
<label><input type="checkbox" class="promise"> ألتزم بالصدق والأمانة في جميع أعمالي.</label>
<label><input type="checkbox" class="promise"> أرفض الغش والرشوة وجميع أشكال الفساد.</label>
<label><input type="checkbox" class="promise"> أحترم حقوق الآخرين والأنظمة.</label>
<label><input type="checkbox" class="promise"> أكون قدوة حسنة في النزاهة والمسؤولية.</label>
<input id="studentName" placeholder="اكتب اسمك هنا">
<button class="btn" onclick="makeCertificate()">إصدار شهادة التعهد</button>
<div id="certificate"></div>
</div>
</section>

<section>
<div class="heading">
<h2>أسئلة شائعة</h2>
<p>معلومات تساعدك على فهم النزاهة بشكل أفضل</p>
</div>
<div class="faq">
<details>
<summary>ما الفرق بين النزاهة والشفافية؟</summary>
<p>النزاهة هي الالتزام بالأمانة والقيم الصحيحة، أما الشفافية فهي الوضوح وإتاحة المعلومات وفق الأنظمة.</p>
</details>
<details>
<summary>هل مكافحة الفساد مسؤولية جهة واحدة؟</summary>
<p>تتولى الجهات المختصة أدوارها النظامية، لكن تعزيز النزاهة مسؤولية مشتركة بين المؤسسات والأفراد.</p>
</details>
<details>
<summary>لماذا نرفض الرشوة؟</summary>
<p>لأنها تضر بالعدالة وتؤثر في تكافؤ الفرص وتؤدي إلى ضياع الحقوق.</p>
</details>
<details>
<summary>كيف أتصرف عند ملاحظة شبهة فساد؟</summary>
<p>يمكن الاستفادة من القنوات الرسمية لهيئة الرقابة ومكافحة الفساد، مع تقديم معلومات صحيحة وتجنب نشر الاتهامات غير المثبتة.</p>
</details>
<details>
<summary>هل النزاهة مهمة للطلاب؟</summary>
<p>نعم، فالالتزام بالصدق في الدراسة والاختبارات واحترام حقوق الآخرين من صور النزاهة اليومية.</p>
</details>
</div>
</section>

<section>
<div class="heading">
<h2>مصادر ومراجع</h2>
<p>للمزيد من المعلومات الموثوقة</p>
</div>
<div class="grid">
<div class="card">
<h3>هيئة نزاهة</h3>
<p>الموقع الرسمي لهيئة الرقابة ومكافحة الفساد.</p>
<a class="btn" href="https://nazaha.gov.sa/" target="_blank">زيارة الموقع</a>
</div>
<div class="card">
<h3>رؤية السعودية 2030</h3>
<p>الموقع الرسمي لرؤية المملكة وأهدافها وبرامجها.</p>
<a class="btn" href="https://www.vision2030.gov.sa/" target="_blank">زيارة الموقع</a>
</div>
</div>
</section>

<footer>
<h2>نـزاهـة <span>✦</span></h2>
<p>وعيك اليوم يصنع مستقبل الغد</p>
<p>مشروع توعوي لتعزيز قيم النزاهة والشفافية ومكافحة الفساد</p>
<p>جميع الحقوق محفوظة © 2026</p>
</footer>

<button id="top" onclick="window.scrollTo(0,0)">↑</button>

<script>
function toggleNight(){
document.body.classList.toggle("night");
}

window.onscroll=function(){
document.getElementById("top").style.display=
window.scrollY>300?"block":"none";
};

// لعبة المواقف
const scenes=[
{q:"وجدت مبلغاً زائداً في حسابك بالخطأ، ماذا تفعل؟",
o:["أحتفظ به","أبلغ الجهة وأعيد المبلغ","أتجاهل الأمر"],a:1,
f:"أحسنت! إعادة الحقوق إلى أصحابها دليل على الأمانة."},
{q:"طلب منك صديق مساعدته على الغش في الاختبار، ماذا تفعل؟",
o:["أساعده","أرفض الغش وأشجعه على الاجتهاد","أعطيه الإجابات"],a:1,
f:"صحيح! الأمانة تبدأ من المواقف اليومية."},
{q:"شاهدت إساءة استخدام للممتلكات العامة، ماذا تفعل؟",
o:["أتجاهلها","أشارك في ذلك","أتصرف بمسؤولية وأبلغ الجهة المختصة عند الحاجة"],a:2,
f:"رائع! المحافظة على الممتلكات العامة مسؤولية الجميع."}
];
let si=0;
function scenarioAnswer(i){
let correct=i===scenes[si].a;
document.querySelectorAll("#sceneOptions button").forEach(b=>b.disabled=true);
document.getElementById("sceneFeedback").textContent=
correct?"✓ إجابة صحيحة! ":"✗ حاول أن تتذكر القيم الصحيحة. ";
document.getElementById("sceneFeedback").textContent+=scenes[si].f;
document.getElementById("sceneNext").style.display="inline-block";
}
function nextScene(){
si++;
if(si>=scenes.length)si=0;
document.getElementById("scene").textContent=scenes[si].q;
document.getElementById("sceneOptions").innerHTML="";
scenes[si].o.forEach((v,i)=>{
let b=document.createElement("button");
b.className="btn";
b.textContent=v;
b.onclick=()=>scenarioAnswer(i);
document.getElementById("sceneOptions").appendChild(b);
});
document.getElementById("sceneFeedback").textContent="";
document.getElementById("sceneNext").style.display="none";
}

// الاختبار
const questions=[
{q:"ما المقصود بالنزاهة؟",o:["الالتزام بالأمانة والصدق","تحقيق المصلحة الشخصية بأي طريقة","تجاهل المسؤولية"],a:0},
{q:"ما الهدف الأساسي من مكافحة الفساد؟",o:["زيادة الإجراءات","حماية الحقوق وتعزيز العدالة والنزاهة","تقليل فرص العمل"],a:1},
{q:"أي مما يلي يُعد رشوة؟",o:["تقديم هدية عادية دون مقابل أو تأثير","تقديم منفعة غير مشروعة للتأثير على قرار","مساعدة شخص محتاج"],a:1},
{q:"ما التصرف الصحيح عند اكتشاف خطأ مالي؟",o:["إخفاؤه","تجاهله","الإبلاغ عنه عبر القنوات الرسمية المناسبة"],a:2},
{q:"ما أثر الفساد على الاقتصاد؟",o:["إهدار الموارد وإعاقة التنمية","زيادة العدالة","تحسين تكافؤ الفرص"],a:0},
{q:"كيف يمارس الطالب النزاهة؟",o:["الغش","الصدق في الاختبارات والواجبات","نقل أعمال الآخرين"],a:1},
{q:"ما معنى الشفافية؟",o:["إخفاء المعلومات","الوضوح في التعاملات والقرارات","تجاهل الأسئلة"],a:1},
{q:"من المسؤول عن تعزيز النزاهة؟",o:["المجتمع كله وفق مسؤولياته","الطلاب فقط","المؤسسات فقط"],a:0},
{q:"لماذا نحافظ على المال العام؟",o:["لأنه ملك لفرد واحد","لأنه مورد يخدم المجتمع","لأنه بلا قيمة"],a:1},
{q:"ما أفضل وصف للنزاهة؟",o:["سلوك يومي ومسؤولية","شعار فقط","تصرف مؤقت"],a:0}
];

let qi=0,score=0,locked=false;

function loadQuestion(){
let q=questions[qi];
locked=false;
document.getElementById("quizCount").textContent=
"السؤال "+(qi+1)+" من "+questions.length;
document.getElementById("progressBar").style.width=
(qi/questions.length*100)+"%";
document.getElementById("question").textContent=q.q;
document.getElementById("feedback").textContent="";
document.getElementById("next").style.display="none";
document.getElementById("options").innerHTML="";
q.o.forEach((v,i)=>{
let b=document.createElement("button");
b.className="option";
b.textContent=v;
b.onclick=()=>chooseAnswer(i);
document.getElementById("options").appendChild(b);
});
}
function chooseAnswer(i){
if(locked)return;
locked=true;
let correct=i===questions[qi].a;
if(correct)score++;
document.querySelectorAll(".option").forEach((b,j)=>{
b.disabled=true;
if(j===questions[qi].a)b.style.background="#d9eddd";
else if(j===i)b.style.background="#f8dddd";
});
document.getElementById("feedback").textContent=
correct?"✓ إجابة صحيحة، أحسنت!":"✗ إجابة غير صحيحة، استمر في التعلم.";
document.getElementById("next").style.display="inline-block";
document.getElementById("next").textContent=
qi===questions.length-1?"عرض النتيجة":"السؤال التالي ←";
}
function nextQuestion(){
qi++;
if(qi>=questions.length){
document.getElementById("quiz").querySelector(".quiz").innerHTML=
"<div class='result'><h2>انتهى الاختبار! 🎉</h2>"+
"<h1>"+score+" / 10</h1><p>نتيجتك في اختبار النزاهة</p>"+
"<p>"+(score>=8?"ممتاز! لديك معرفة رائعة بقيم النزاهة.":"بداية جيدة! راجع المعلومات وحاول مرة أخرى.")+"</p>"+
"<button class='btn' onclick='restartQuiz()'>إعادة الاختبار</button></div>";
return;
}
loadQuestion();
}
function restartQuiz(){
qi=0;score=0;
document.getElementById("quiz").querySelector(".quiz").innerHTML=
"<div id='quizCount'></div><div class='progress'><div id='progressBar'></div></div><h3 id='question'></h3><div id='options'></div><div id='feedback'></div><button class='btn' id='next' onclick='nextQuestion()' style='display:none'>التالي</button><div id='result'></div>";
loadQuestion();
}
loadQuestion();

// ميثاق النزاهة والشهادة
function makeCertificate(){
let name=document.getElementById("studentName").value.trim();
let checks=document.querySelectorAll(".promise");
if(!name){alert("يرجى كتابة الاسم أولاً");return}
if(![...checks].every(c=>c.checked)){
alert("يرجى الموافقة على جميع بنود الميثاق");return
}
document.getElementById("certificate").innerHTML=
"<div class='certificate' id='printCertificate'>"+
"<h2>✦ شهادة تعهد بالنزاهة ✦</h2>"+
"<p>نفخر بأن</p><h2>"+escapeHTML(name)+"</h2>"+
"<p>قد تعهد بالالتزام بقيم النزاهة والأمانة والشفافية،"+
" ورفض الغش والفساد، واحترام الحقوق والأنظمة.</p>"+
"<h3>كن أنت التغيير</h3>"+
"<p>وعي يحمي وطناً</p>"+
"<button class='btn' onclick='window.print()'>طباعة الشهادة</button>"+
"</div>";
}
function escapeHTML(str){
return str.replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}
</script>
</body>
</html>