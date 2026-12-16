# Nahidur-Rahman-Nahid
Study Tracer 

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>HSC 2027 Smart Tracker</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#f1f5f9;color:#172033;font-family:Arial,sans-serif}
header{background:#123b70;color:white;padding:22px;border-radius:16px}
h1{font-size:23px;margin:0 0 8px}
h2{font-size:19px}
.small{font-size:12px;color:#64748b}
header .small{color:#dbeafe}
.card{background:white;padding:15px;border-radius:13px;margin:12px 0}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{background:white;padding:14px;border-radius:12px}
.stat strong{font-size:24px;color:#176bdb}
select,input,button{width:100%;padding:11px;margin:5px 0;border:1px solid #cbd5e1;border-radius:8px;font-size:14px}
button{background:#176bdb;color:white;border:0;font-weight:bold}
button.secondary{background:#64748b}
button.red{background:#dc3545}
.progress{height:9px;background:#e2e8f0;border-radius:20px;overflow:hidden;margin:9px 0}
.bar{height:100%;background:#16a36a}
.chapter{border:1px solid #e2e8f0;padding:12px;border-radius:10px;margin:10px 0}
.chapter h3{font-size:15px;margin:0 0 8px}
label{font-size:12px;display:block;margin-top:8px;color:#475569}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.actions{display:flex;gap:8px}
.actions button{flex:1}
.hidden{display:none}
footer{text-align:center;color:#64748b;padding:20px;font-size:12px}
</style>
</head>
<body>

<header>
<h1>📚 HSC 2027 SMART TRACKER</h1>
<div class="small">Chapter-wise preparation and progress</div>
</header>

<div class="stats">
 <div class="stat"><div class="small">Total Chapters</div><strong id="total">0</strong></div>
 <div class="stat"><div class="small">Completed</div><strong id="complete">0</strong></div>
 <div class="stat"><div class="small">Overall Progress</div><strong id="percent">0%</strong></div>
 <div class="stat"><div class="small">Subjects</div><strong id="subjects">13</strong></div>
</div>

<div class="card">
<h2>📊 Overall Progress</h2>
<div class="progress"><div class="bar" id="overallBar"></div></div>
<p id="overallText" class="small">0% completed</p>
</div>

<div class="card">
<h2>বিষয় নির্বাচন</h2>
<select id="subject" onchange="render()"></select>
<div id="subjectProgress"></div>
<div class="actions">
<button onclick="addChapter()">+ অধ্যায় যোগ</button>
<button class="secondary" onclick="addSubject()">+ বিষয় যোগ</button>
</div>
</div>

<div id="list"></div>

<div class="card">
<h2>💾 Backup & Restore</h2>
<p class="small">তথ্য এই Browser-এ সেভ থাকবে। নিয়মিত Backup রাখবে।</p>
<div class="actions">
<button onclick="backup()">Backup Download</button>
<button class="secondary" onclick="document.getElementById('restore').click()">Restore</button>
</div>
<input type="file" id="restore" accept=".json" hidden onchange="restore(event)">
</div>

<footer>HSC 2027 | Study Smart, Achieve A+</footer>

<script>
// অধ্যায়ের নামগুলো বইয়ের সূচির সঙ্গে মিলিয়ে প্রয়োজনে সম্পাদনা করবে।
const initial = {
"বাংলা ১ম পত্র":[
"গদ্য পাঠ ১","গদ্য পাঠ ২","গদ্য পাঠ ৩","গদ্য পাঠ ৪",
"গদ্য পাঠ ৫","কবিতা পাঠ ১","কবিতা পাঠ ২","কবিতা পাঠ ৩",
"কবিতা পাঠ ৪","সহপাঠ"
],
"বাংলা ২য় পত্র":[
"বাংলা উচ্চারণের নিয়ম","বাংলা বানানের নিয়ম",
"শব্দশ্রেণি","শব্দ গঠন","উপসর্গ ও প্রত্যয়",
"সমাস","বাক্যতত্ত্ব","শুদ্ধ প্রয়োগ",
"পারিভাষিক শব্দ","অনুবাদ","চিঠিপত্র ও আবেদন",
"প্রতিবেদন","প্রবন্ধ রচনা"
],
"English 1st Paper":[
"Myths and Literature","Education and Life","Art and Craft",
"History","Human Rights","Dreams","Youthful Achievers",
"Relationships","Adolescence","Lifestyle",
"Environment and Nature","Peace and Conflict",
"Reading for Pleasure"
],
"English 2nd Paper":[
"Parts of Speech","Noun and Pronoun","Adjective and Adverb",
"Verb and Tense","Article","Preposition","Right Form of Verbs",
"Completing Sentences","Sentence Transformation",
"Narration","Voice","Modifiers","Connectors",
"Suffix and Prefix","Punctuation","Paragraph Writing",
"Application and Email","Report Writing","Composition"
],
"ICT":[
"তথ্য ও যোগাযোগ প্রযুক্তি: বিশ্ব ও বাংলাদেশ",
"কমিউনিকেশন সিস্টেমস ও নেটওয়ার্কিং",
"সংখ্যা পদ্ধতি ও ডিজিটাল ডিভাইস",
"ওয়েব ডিজাইন ও HTML",
"প্রোগ্রামিং ভাষা",
"ডেটাবেজ ম্যানেজমেন্ট সিস্টেম"
],
"হিসাববিজ্ঞান ১ম পত্র":[
"হিসাববিজ্ঞানের পরিচিতি","হিসাবের বইসমূহ",
"দ্বৈত সত্তা ও হিসাব সমীকরণ","জাবেদা",
"খতিয়ান","রেওয়ামিল","ব্যাংক সমন্বয় বিবরণী",
"কার্যপত্র","আর্থিক বিবরণী","অসম্পূর্ণ হিসাব"
],
"হিসাববিজ্ঞান ২য় পত্র":[
"অংশীদারি ব্যবসায়ের হিসাব","অংশীদারি পরিবর্তন",
"যৌথ মূলধনী কোম্পানির হিসাব","শেয়ার ও ঋণপত্র",
"নগদ প্রবাহ বিবরণী","আর্থিক বিবরণী বিশ্লেষণ",
"উৎপাদন ব্যয় হিসাব","ব্যবস্থাপনা হিসাববিজ্ঞান"
],
"ব্যবসায় সংগঠন ও ব্যবস্থাপনা ১ম":[
"ব্যবসায়ের মৌলিক ধারণা","ব্যবসায়ের পরিবেশ",
"একমালিকানা ব্যবসায়","অংশীদারি ব্যবসায়",
"যৌথ মূলধনী কোম্পানি","সমবায় সমিতি",
"রাষ্ট্রীয় ব্যবসায়","ব্যবসায়ের আইনগত দিক",
"ব্যবসায় উদ্যোগ"
],
"ব্যবসায় সংগঠন ও ব্যবস্থাপনা ২য়":[
"ব্যবস্থাপনার ধারণা","ব্যবস্থাপনার নীতি",
"পরিকল্পনা","সংগঠিতকরণ","কর্মীসংস্থান",
"নেতৃত্ব ও নির্দেশনা","প্রেষণা","যোগাযোগ",
"সমন্বয়","নিয়ন্ত্রণ"
],
"ফিন্যান্স, ব্যাংকিং ও বিমা ১ম":[
"অর্থায়নের পরিচিতি","অর্থের সময়মূল্য",
"ঝুঁকি ও মুনাফা","মূলধন ব্যয়",
"মূলধন বাজেটিং","দীর্ঘমেয়াদি অর্থায়ন",
"স্বল্পমেয়াদি অর্থায়ন","লভ্যাংশ নীতি"
],
"ফিন্যান্স, ব্যাংকিং ও বিমা ২য়":[
"ব্যাংক ব্যবস্থার পরিচিতি","কেন্দ্রীয় ব্যাংক",
"বাণিজ্যিক ব্যাংক","ব্যাংক হিসাব",
"চেক ও বিনিময় বিল","বিমার ধারণা",
"জীবন বিমা","সাধারণ বিমা"
],
"উৎপাদন ব্যবস্থাপনা ও বিপণন ১ম":[
"উৎপাদন ব্যবস্থাপনার ধারণা","উৎপাদন ও উৎপাদনশীলতা",
"উৎপাদন প্রক্রিয়া","কারখানার অবস্থান",
"কারখানার বিন্যাস","উৎপাদন পরিকল্পনা",
"মান নিয়ন্ত্রণ","মজুত ব্যবস্থাপনা"
],
"উৎপাদন ব্যবস্থাপনা ও বিপণন ২য়":[
"বিপণনের ধারণা","বাজার ও বিপণন পরিবেশ",
"বাজার বিভক্তিকরণ","পণ্য ও পণ্যের জীবনচক্র",
"মূল্য নির্ধারণ","বিতরণ প্রণালি",
"প্রচার ও বিজ্ঞাপন","বিপণন মিশ্রণ"
]
};

function blankChapter(name){
 return {
 name,basic:0,cq:0,mcq:0,
 // English subjects use a separate skill tracker
 reading:0,grammar:0,writing:0,
 vocabulary:0,speaking:0
 };
}
function createData(){
 let d={};
 for(let s in initial)d[s]=initial[s].map(blankChapter);
 return d;
}
let data;
try{
 data=JSON.parse(localStorage.getItem("hsc2027smart"))||createData();
}catch(e){data=createData();}
let current=Object.keys(data)[0];

function save(){
 localStorage.setItem("hsc2027smart",JSON.stringify(data));
 updateStats();
}

function esc(s){
 return String(s).replace(/[&<>"']/g,x=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[x]));
}

function isEnglish(){
 return current.startsWith("English");
}

function chapterScore(c){
 if(isEnglish()){
  return Math.round(
   (c.basic+c.reading+c.grammar+c.writing+c.vocabulary+c.speaking)/6
  );
 }
 return Math.round((c.basic+c.cq+c.mcq)/3);
}

function setup(){
 let select=document.getElementById("subject");
 select.innerHTML="";
 Object.keys(data).forEach(s=>{
  let o=document.createElement("option");
  o.value=s;o.textContent=s;select.appendChild(o);
 });
 if(!data[current])current=Object.keys(data)[0];
 select.value=current;
 render();
}

function updateStats(){
 let all=Object.values(data).flat();
 let total=all.length;
 let done=all.filter(c=>chapterScore(c)>=100).length;
 let p=total?Math.round(all.reduce((a,c)=>a+chapterScore(c),0)/total):0;
 document.getElementById("total").textContent=total;
 document.getElementById("complete").textContent=done;
 document.getElementById("percent").textContent=p+"%";
 document.getElementById("subjects").textContent=Object.keys(data).length;
 document.getElementById("overallBar").style.width=p+"%";
 document.getElementById("overallText").textContent=p+"% completed";
}

function field(c,key,label){
 return `
 <div>
 <label>${label} (%)</label>
 <input type="number" min="0" max="100"
 value="${c[key]||0}" data-key="${key}">
 </div>`;
}

function render(){
 current=document.getElementById("subject").value;
 if(!current||!data[current])return;
 let chapters=data[current];
 let avg=chapters.length?
 Math.round(chapters.reduce((a,c)=>a+chapterScore(c),0)/chapters.length):0;

 document.getElementById("subjectProgress").innerHTML=`
 <p><b>Subject Progress: ${avg}%</b></p>
 <div class="progress"><div class="bar" style="width:${avg}%"></div></div>
 <p class="small">${chapters.filter(c=>chapterScore(c)===100).length} / ${chapters.length} অধ্যায় সম্পন্ন</p>`;

 let list=document.getElementById("list");
 list.innerHTML="";
 chapters.forEach((c,i)=>{
  let card=document.createElement("div");
  card.className="card chapter";
  let english=isEnglish();

  let fields=english?
   field(c,"basic","Basic Understanding")+
   field(c,"reading","Reading Practice")+
   field(c,"grammar","Grammar Practice")+
   field(c,"writing","Writing Practice")+
   field(c,"vocabulary","Vocabulary")+
   field(c,"speaking","Speaking Practice"):
   field(c,"basic","Basic Understanding")+
   field(c,"cq","CQ Preparation")+
   field(c,"mcq","MCQ Preparation");

  card.innerHTML=`
   <h3>Chapter ${i+1}</h3>
   <label>অধ্যায়ের নাম</label>
   <input data-key="name" value="${esc(c.name)}">
   <div class="grid">${fields}</div>
   <p class="small">Chapter Progress: ${chapterScore(c)}%</p>
   <div class="progress"><div class="bar" style="width:${chapterScore(c)}%"></div></div>
   <button class="red">অধ্যায় মুছুন</button>`;

  card.querySelectorAll("[data-key]").forEach(input=>{
   input.addEventListener("change",()=>{
    let k=input.dataset.key;
    if(k==="name")c.name=input.value;
    else c[k]=Math.min(100,Math.max(0,Number(input.value)||0));
    save();render();
   });
  });

  card.querySelector("button").onclick=()=>{
   if(confirm("এই অধ্যায় মুছে ফেলবে?")){
    data[current].splice(i,1);save();render();
   }
  };
  list.appendChild(card);
 });
 updateStats();
}

function addChapter(){
 let name=prompt("নতুন অধ্যায়ের নাম লিখো:");
 if(!name)return;
 data[current].push(blankChapter(name));
 save();render();
}
function addSubject(){
 let name=prompt("নতুন বিষয়ের নাম লিখো:");
 if(!name||data[name])return;
 data[name]=[];
 current=name;setup();save();
}
function backup(){
 let blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
 let url=URL.createObjectURL(blob);
 let a=document.createElement("a");
 a.href=url;a.download="HSC2027-Backup.json";a.click();
 URL.revokeObjectURL(url);
}
function restore(e){
 let file=e.target.files[0];if(!file)return;
 let r=new FileReader();
 r.onload=()=>{
  try{
   let d=JSON.parse(r.result);
   if(!d||typeof d!=="object"||Array.isArray(d))throw Error();
   data=d;current=Object.keys(data)[0];setup();save();
   alert("Backup সফলভাবে Restore হয়েছে!");
  }catch(err){alert("ভুল Backup File!");}
 };
 r.readAsText(file);
}
setup();
</script>
</body>
</html>
