<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>أكاديمية الشبكات التفاعلية</title>
<meta name="claude:search" content="منصة عربية تفاعلية لتعليم الشبكات: طبقات OSI وTCP/IP مع محاكاة التغليف، حاسبة IP والشبكات الفرعية، دليل البروتوكولات والمنافذ، محاكي تدفق الرسائل مثل TCP وDNS وDHCP وTLS وARP، الأجهزة والأمان، واختبار قصير. تعمل بالكامل داخل المتصفح بدون تسجيل.">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;700&family=IBM+Plex+Mono&display=swap" rel="stylesheet">
<style>
:root{--bg:#f4f6fa;--sf:#fff;--tx:#18202e;--mu:#5b6578;--bd:#dde3ee;--ac:#3d4fd6;--ac2:#0f9d8a;--wn:#b36f0e;--ok:#12805c;--er:#c4373b;--hd:rgba(244,246,250,.92);color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10141d;--sf:#171d2a;--tx:#e6eaf3;--mu:#9aa5ba;--bd:#283044;--ac:#8c9bff;--ac2:#3fd0bb;--wn:#f0b45a;--ok:#4fd1a0;--er:#ff7b7f;--hd:rgba(16,20,29,.92);color-scheme:dark}}
:root[data-theme="dark"]{--bg:#10141d;--sf:#171d2a;--tx:#e6eaf3;--mu:#9aa5ba;--bd:#283044;--ac:#8c9bff;--ac2:#3fd0bb;--wn:#f0b45a;--ok:#4fd1a0;--er:#ff7b7f;--hd:rgba(16,20,29,.92);color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:400 16px/1.8 "IBM Plex Sans Arabic",Tahoma,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--hd);z-index:10}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:9;background:var(--hd);backdrop-filter:blur(8px);border-bottom:1px solid var(--bd)}
.bar{max-width:1040px;margin:auto;display:flex;align-items:center;gap:18px;padding:8px 16px}
.brand{font-weight:700;font-size:18px;white-space:nowrap}
nav{display:flex;gap:4px;overflow-x:auto;scrollbar-width:none}
nav button{font:inherit;font-size:14px;padding:6px 14px;border:0;border-radius:99px;background:none;color:var(--mu);cursor:pointer;white-space:nowrap}
nav button[aria-selected=true]{background:var(--ac);color:#fff}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--ac2);outline-offset:2px}
main{max-width:1040px;margin:auto;padding:28px 16px 60px}
section{display:none}section.on{display:block}
h1{font-size:28px;margin:0 0 6px}h2{font-size:20px;margin:30px 0 10px}p{margin:0 0 10px}
.lead{color:var(--mu);max-width:62ch;margin-bottom:22px}
.card{background:var(--sf);border:1px solid var(--bd);border-radius:14px;padding:18px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
@media(max-width:720px){.g2{grid-template-columns:1fr}.bar{gap:10px}}
.ltr{direction:ltr;unicode-bidi:isolate;font-family:"IBM Plex Mono",monospace;text-align:left}
.mu{color:var(--mu)}.tag{display:inline-block;font-size:12px;padding:0 9px;border-radius:99px;background:color-mix(in srgb,var(--ac) 14%,transparent);color:var(--ac)}
.btn{font:inherit;font-size:14px;padding:7px 16px;border-radius:10px;border:1px solid var(--bd);background:var(--sf);color:var(--tx);cursor:pointer}
.btn.p{background:var(--ac);border-color:var(--ac);color:#fff}.btn:disabled{opacity:.4;cursor:default}
input,select{font:inherit;font-size:15px;padding:8px 12px;border-radius:10px;border:1px solid var(--bd);background:var(--sf);color:var(--tx)}
/* layers */
#stack{display:flex;flex-direction:column;gap:6px}
.ly{display:flex;align-items:center;gap:12px;text-align:start;font:inherit;padding:11px 14px;border-radius:12px;border:1px solid var(--bd);background:var(--sf);color:var(--tx);cursor:pointer;border-inline-start:6px solid var(--c)}
.ly b{width:26px;height:26px;border-radius:8px;background:var(--c);color:#fff;display:grid;place-items:center;font-size:14px}
.ly[aria-pressed=true]{background:color-mix(in srgb,var(--c) 16%,var(--sf));border-color:var(--c)}
.ly small{margin-inline-start:auto;color:var(--mu);font-family:"IBM Plex Mono",monospace}
.kv{display:grid;grid-template-columns:auto 1fr;gap:6px 14px;margin-top:12px}.kv dt{color:var(--mu)}.kv dd{margin:0}
.pk{display:flex;gap:4px;direction:ltr;margin:14px 0;min-height:46px;flex-wrap:wrap}
.pk span{padding:10px 12px;border-radius:8px;font:13px "IBM Plex Mono",monospace;color:#fff;animation:pop .3s}
@keyframes pop{from{transform:scale(.6);opacity:0}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
/* subnet */
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.bits{display:flex;gap:10px;flex-wrap:wrap;direction:ltr;margin:12px 0}
.oc{display:flex;gap:2px}.oc i{width:16px;height:26px;border-radius:4px;font:12px/26px "IBM Plex Mono",monospace;text-align:center;font-style:normal;color:#fff}
.n{background:var(--ac)}.h{background:var(--ac2)}
.res{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px;margin-top:8px}
.res div{padding:10px 12px;border:1px solid var(--bd);border-radius:10px;background:var(--bg)}.res small{display:block;color:var(--mu)}
table{width:100%;border-collapse:collapse;font-size:14px}td,th{padding:7px 10px;border-bottom:1px solid var(--bd);text-align:start}
.tw{overflow-x:auto}
/* protocols */
.chips{display:flex;gap:6px;flex-wrap:wrap;margin:12px 0}
.chip{font:inherit;font-size:13px;padding:4px 14px;border-radius:99px;border:1px solid var(--bd);background:var(--sf);color:var(--mu);cursor:pointer}
.chip[aria-pressed=true]{background:var(--ac2);border-color:var(--ac2);color:#fff}
.pc h3{margin:0 0 4px;font-size:16px;display:flex;justify-content:space-between;gap:8px}
.pc p{font-size:14px;color:var(--mu);margin:0 0 8px}
/* flows */
.dg{direction:ltr;display:flex;flex-direction:column;gap:2px;margin:16px 0}
.dg .r{display:grid;gap:0;min-height:54px;align-items:end}
.dg .hd{font-weight:700;text-align:center;font-size:14px;padding:6px 4px;border-radius:8px;margin:0 6px;background:color-mix(in srgb,var(--ac) 14%,transparent)}
.m{text-align:center;font-size:13px;direction:rtl;animation:pop .3s}
.ln{height:2px;background:var(--ac2);position:relative;margin:4px 12px 12px}
.ln.r2::after,.ln.l2::after{content:"";position:absolute;top:-4px;border:5px solid transparent}
.ln.r2::after{right:-1px;border-left:8px solid var(--ac2);border-right:0}
.ln.l2::after{left:-1px;border-right:8px solid var(--ac2);border-left:0}
.m.cur .ln{background:var(--wn)}.m.cur .ln.r2::after{border-left-color:var(--wn)}.m.cur .ln.l2::after{border-right-color:var(--wn)}
.note{min-height:64px;border-inline-start:4px solid var(--wn)}
/* quiz */
.op{display:block;width:100%;text-align:start;font:inherit;margin:8px 0;padding:10px 14px;border-radius:10px;border:1px solid var(--bd);background:var(--sf);color:var(--tx);cursor:pointer}
.op.ok{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 14%,var(--sf))}.op.no{border-color:var(--er);background:color-mix(in srgb,var(--er) 14%,var(--sf))}
.pg{height:6px;border-radius:9px;background:var(--bd);overflow:hidden;margin-bottom:14px}.pg i{display:block;height:100%;background:var(--ac2);transition:width .3s}
</style>
</head>
<body>
<header><div class="bar"><div class="brand">أكاديمية الشبكات</div>
<nav role="tablist" id="nav"></nav></div></header>
<main>

<section id="layers"><h1>طبقات الشبكة</h1>
<p class="lead">كل بيانات تُرسل عبر الشبكة تمر بطبقات، وكل طبقة لها مهمة واحدة. اضغط على أي طبقة لترى بروتوكولاتها وأجهزتها.</p>
<div class="g2"><div id="stack"></div><div class="card" id="ld"></div></div>
<h2>كيف تُغلَّف البيانات؟</h2>
<div class="card"><p class="mu" id="encCap"></p><div class="pk" id="pk"></div>
<div class="row"><button class="btn" id="eb">رجوع</button><button class="btn p" id="ef">الخطوة التالية</button></div></div>
</section>

<section id="subnet"><h1>عناوين IP والشبكات الفرعية</h1>
<p class="lead">اكتب أي عنوان IPv4 وحرّك طول البادئة (CIDR) لترى كيف يتقسم العنوان إلى شبكة ومضيف.</p>
<div class="card"><div class="row"><input id="ip" class="ltr" value="192.168.10.77" size="16" aria-label="عنوان IP">
<span class="ltr">/</span><input id="cd" type="range" min="0" max="32" value="24" aria-label="CIDR"><b class="ltr" id="cv">24</b></div>
<div class="bits" id="bits"></div>
<p class="mu" style="font-size:13px"><span class="tag" style="background:var(--ac);color:#fff">أزرق</span> بتات الشبكة &nbsp; <span class="tag" style="background:var(--ac2);color:#fff">أخضر</span> بتات المضيف</p>
<div class="res" id="res"></div></div>
<h2>تقسيم الشبكة</h2>
<div class="card"><div class="row"><label for="sp">البادئة الجديدة</label><select id="sp" class="ltr"></select><span class="mu" id="spn"></span></div>
<div class="tw"><table id="st"></table></div></div>
</section>

<section id="protocols"><h1>البروتوكولات والمنافذ</h1>
<p class="lead">ابحث بالاسم أو برقم المنفذ، أو صفِّ حسب الفئة.</p>
<input id="q" placeholder="ابحث: dns أو 443" style="width:100%;max-width:340px">
<div class="chips" id="cats"></div><div class="grid" id="pl"></div></section>

<section id="flows"><h1>محاكي تدفق الرسائل</h1>
<p class="lead">شاهد الرسائل بين الأجهزة خطوة بخطوة كما تحدث فعلاً.</p>
<div class="chips" id="fc"></div>
<div class="card"><div class="dg" id="dg"></div><div class="card note" id="fn"></div>
<div class="row" style="margin-top:12px"><button class="btn" id="fb">رجوع</button><button class="btn p" id="ff">الخطوة التالية</button><button class="btn" id="fr">إعادة</button></div></div></section>

<section id="devices"><h1>الأجهزة والتصاميم والأمان</h1>
<h2>أجهزة الشبكة</h2><div class="grid" id="dv"></div>
<h2>أشكال الشبكة (Topologies)</h2><div class="grid" id="tp"></div>
<h2>هجمات شائعة وطرق الدفاع</h2><div class="grid" id="sc"></div></section>

<section id="quiz"><h1>اختبر نفسك</h1><div class="card" id="qz"></div></section>
</main>
<script>
const $=s=>document.querySelector(s),H=(e,h)=>{e.innerHTML=h};
const col=n=>`hsl(${170+(7-n)*13} 52% 42%)`;
/* ---------- tabs ---------- */
const T=[['layers','الطبقات'],['subnet','IP والشبكات'],['protocols','البروتوكولات'],['flows','المحاكي'],['devices','الأجهزة والأمان'],['quiz','اختبار']];
H($('#nav'),T.map(t=>`<button role="tab" data-t="${t[0]}">${t[1]}</button>`).join(''));
function route(){let id=location.hash.slice(1);if(!T.some(t=>t[0]==id))id='layers';
document.querySelectorAll('section').forEach(s=>s.classList.toggle('on',s.id==id));
document.querySelectorAll('#nav button').forEach(b=>b.setAttribute('aria-selected',b.dataset.t==id));scrollTo(0,0)}
$('#nav').onclick=e=>{if(e.target.dataset.t)location.hash=e.target.dataset.t};
addEventListener('hashchange',route);
/* ---------- layers ---------- */
const L=[
[7,'التطبيقات','Application','بيانات Data','HTTP, DNS, SMTP, DHCP','لا يوجد','الطبقة التي تتعامل معها البرامج مباشرة كالمتصفح والبريد. تحدد كيف يطلب التطبيق خدمة من الشبكة.','التطبيق'],
[6,'العرض','Presentation','بيانات Data','TLS, JPEG, MPEG','لا يوجد','تترجم البيانات وتشفّرها وتضغطها ليفهمها الطرف الآخر.','التطبيق'],
[5,'الجلسة','Session','بيانات Data','RPC, SIP, NetBIOS','لا يوجد','تفتح الحوار بين الطرفين وتديره وتغلقه.','التطبيق'],
[4,'النقل','Transport','قطعة Segment','TCP, UDP','جدار الحماية (المنافذ)','تنقل البيانات بين تطبيقين عبر أرقام المنافذ. TCP موثوق ومرتب، وUDP سريع بلا ضمان.','النقل'],
[3,'الشبكة','Network','حزمة Packet','IP, ICMP, OSPF, BGP','الراوتر','العنونة المنطقية واختيار أفضل مسار بين شبكات مختلفة.','الإنترنت'],
[2,'ربط البيانات','Data Link','إطار Frame','Ethernet, Wi-Fi, ARP, VLAN','السويتش، نقطة الوصول','التسليم داخل الشبكة المحلية بعناوين MAC مع كشف الأخطاء.','وصول الشبكة'],
[1,'الفيزيائية','Physical','بت Bit','UTP, ألياف, راديو','الهاب، الكابلات','تنقل البتات كإشارات كهربائية أو ضوئية أو لاسلكية.','وصول الشبكة']];
H($('#stack'),L.map((l,i)=>`<button class="ly" style="--c:${col(l[0])}" data-i="${i}"><b>${l[0]}</b>${l[1]}<small>${l[2]}</small></button>`).join(''));
function pick(i){const l=L[i];document.querySelectorAll('.ly').forEach((b,j)=>b.setAttribute('aria-pressed',i==j));
H($('#ld'),`<h2 style="margin-top:0">${l[0]}. ${l[1]}</h2><p>${l[6]}</p><dl class="kv"><dt>وحدة البيانات</dt><dd>${l[3]}</dd><dt>بروتوكولات</dt><dd class="ltr" style="direction:ltr">${l[4]}</dd><dt>الأجهزة</dt><dd>${l[5]}</dd><dt>تقابلها في TCP/IP</dt><dd>${l[7]}</dd></dl>`)}
$('#stack').onclick=e=>{const b=e.target.closest('.ly');if(b)pick(+b.dataset.i)};pick(3);
const E=[['بيانات التطبيق جاهزة للإرسال، مثل طلب صفحة ويب.',['Data']],['طبقة النقل تضيف ترويسة TCP فيها منفذ المصدر والوجهة.',['TCP','Data']],['طبقة الشبكة تضيف ترويسة IP فيها عنوان المرسل والمستقبل.',['IP','TCP','Data']],['طبقة الربط تضيف ترويسة Ethernet فيها عناوين MAC، وذيلاً FCS لكشف الأخطاء.',['Eth','IP','TCP','Data','FCS']],['الطبقة الفيزيائية تحوّل الإطار إلى بتات: 0101…',['0','1','0','1','1','0','1','0']]];
const ec={Data:7,TCP:4,IP:3,Eth:2,FCS:2,0:1,1:1};let es=0;
function enc(){H($('#encCap'),E[es][0]);H($('#pk'),E[es][1].map(x=>`<span style="background:${col(ec[x])}">${x}</span>`).join(''));$('#eb').disabled=!es;$('#ef').disabled=es==E.length-1}
$('#eb').onclick=()=>{es--;enc()};$('#ef').onclick=()=>{es++;enc()};enc();
/* ---------- subnet ---------- */
const ip2n=s=>{const p=s.trim().split('.');return p.length==4&&p.every(x=>/^\d{1,3}$/.test(x)&&+x<256)?p.reduce((a,x)=>a*256+ +x,0):null};
const n2ip=n=>[24,16,8,0].map(b=>(n>>>b)&255).join('.');
const bin=n=>(n>>>0).toString(2).padStart(32,'0');
function kind(n,f){if(f==10)return 'خاص (RFC 1918)';if(f==127)return 'Loopback';if(f==172&&((n>>>16)&255)>>4==1)return 'خاص (RFC 1918)';if(f==192&&((n>>>16)&255)==168)return 'خاص (RFC 1918)';if(f==169&&((n>>>16)&255)==254)return 'APIPA ذاتي';if(f>=224&&f<240)return 'Multicast';if(f>=240)return 'محجوز';return 'عام Public'}
function calc(){const c=+$('#cd').value;$('#cv').textContent=c;const ip=ip2n($('#ip').value);
if(ip===null){H($('#res'),'<div style="color:var(--er)">عنوان غير صالح. اكتب أربعة أرقام بين 0 و255 تفصلها نقاط.</div>');H($('#bits'),'');return}
const m=c?(0xFFFFFFFF<<(32-c))>>>0:0,net=(ip&m)>>>0,bc=(net|~m)>>>0,f=ip>>>24;
const hosts=c==32?1:c==31?2:2**(32-c)-2,fi=c>=31?net:net+1,la=c>=31?bc:bc-1;
const b=bin(ip);H($('#bits'),[0,1,2,3].map(o=>`<div class="oc">${[...b.slice(o*8,o*8+8)].map((x,k)=>`<i class="${o*8+k<c?'n':'h'}">${x}</i>`).join('')}</div>`).join(''));
const cl=f<128?'A':f<192?'B':f<224?'C':f<240?'D':'E';
const R=[['عنوان الشبكة',n2ip(net)],['البث Broadcast',n2ip(bc)],['أول مضيف',n2ip(fi)],['آخر مضيف',n2ip(la)],['قناع الشبكة',n2ip(m)],['Wildcard',n2ip(~m)],['عدد المضيفين',hosts.toLocaleString('en')],['الفئة / النوع',cl+' / '+kind(ip,f)]];
H($('#res'),R.map(r=>`<div><small>${r[0]}</small><b class="ltr" style="direction:ltr;display:block">${r[1]}</b></div>`).join(''));
const sp=$('#sp');if(sp.dataset.c!=c){sp.dataset.c=c;let o='';for(let p=c+1;p<=Math.min(30,c+8);p++)o+=`<option>${p}</option>`;H(sp,o)}
if(c>=30||!sp.value){H($('#st'),'');$('#spn').textContent='لا يمكن تقسيم هذه البادئة أكثر.';return}
const p=+sp.value,cnt=2**(p-c),sz=2**(32-p);$('#spn').textContent=`ينتج ${cnt} شبكة، في كل منها ${Math.max(sz-2,0)} مضيف`;
let t='<tr><th>#</th><th>الشبكة</th><th>النطاق</th><th>البث</th></tr>';
for(let i=0;i<Math.min(cnt,16);i++){const s=net+i*sz;t+=`<tr class="ltr"><td>${i+1}</td><td>${n2ip(s)}/${p}</td><td>${n2ip(s+1)} – ${n2ip(s+sz-2)}</td><td>${n2ip(s+sz-1)}</td></tr>`}
if(cnt>16)t+=`<tr><td colspan="4" class="mu">… و${cnt-16} شبكة أخرى</td></tr>`;H($('#st'),t)}
$('#ip').oninput=$('#cd').oninput=$('#sp').onchange=calc;calc();
/* ---------- protocols ---------- */
const P=[['HTTP','تطبيق','80/TCP','نقل صفحات الويب كنص غير مشفّر. نموذج طلب ورد.'],['HTTPS','تطبيق','443/TCP','HTTP داخل نفق TLS مشفّر. هو الأساس اليوم.'],['DNS','تطبيق','53/UDP,TCP','يحوّل الأسماء مثل example.com إلى عناوين IP.'],['DHCP','تطبيق','67-68/UDP','يمنح الأجهزة عنوان IP وبوابة وDNS تلقائياً.'],['SMTP','تطبيق','25,587/TCP','إرسال البريد بين الخوادم ومن العميل.'],['IMAP','تطبيق','143,993/TCP','قراءة البريد من الخادم مع بقائه عليه.'],['POP3','تطبيق','110/TCP','تنزيل البريد إلى الجهاز ثم حذفه غالباً من الخادم.'],['FTP','تطبيق','20,21/TCP','نقل الملفات، غير مشفّر؛ يفضّل SFTP.'],['SSH','تطبيق','22/TCP','إدارة الأجهزة عن بعد بجلسة مشفّرة.'],['Telnet','تطبيق','23/TCP','إدارة عن بعد بنص صريح؛ قديم وغير آمن.'],['NTP','تطبيق','123/UDP','مزامنة الوقت بين الأجهزة.'],['SNMP','تطبيق','161/UDP','مراقبة أجهزة الشبكة وجمع حالتها.'],['TCP','نقل','—','اتصال موثوق: مصافحة ثلاثية، ترتيب، إعادة إرسال، تحكم بالازدحام.'],['UDP','نقل','—','إرسال سريع بلا اتصال ولا ضمان؛ للصوت والألعاب وDNS.'],['IP','شبكة','—','العنونة والتوجيه. IPv4 بطول 32 بت وIPv6 بطول 128.'],['ICMP','شبكة','—','رسائل الأخطاء والتشخيص؛ أساس ping وtraceroute.'],['OSPF','شبكة','IP 89','توجيه داخلي يحسب أقصر مسار بخوارزمية Dijkstra.'],['BGP','شبكة','179/TCP','يربط شبكات الإنترنت الكبرى (AS) ببعضها.'],['ARP','ربط','—','يعرف عنوان MAC من عنوان IP داخل الشبكة المحلية.'],['Ethernet','ربط','—','معيار الشبكات السلكية المحلية (IEEE 802.3).'],['VLAN','ربط','802.1Q','يقسم سويتش واحداً إلى شبكات منطقية معزولة.'],['STP','ربط','802.1D','يمنع الحلقات اللانهائية في شبكات السويتشات.']];
let cat='الكل';const cats=['الكل','تطبيق','نقل','شبكة','ربط'];
function pl(){const q=$('#q').value.toLowerCase();H($('#cats'),cats.map(c=>`<button class="chip" aria-pressed="${c==cat}" data-c="${c}">${c}</button>`).join(''));
H($('#pl'),P.filter(p=>(cat=='الكل'||p[1]==cat)&&(p[0]+p[2]).toLowerCase().includes(q)).map(p=>`<div class="card pc"><h3><span class="ltr" style="direction:ltr">${p[0]}</span><span class="tag">${p[1]}</span></h3><p>${p[3]}</p><span class="ltr mu" style="font-size:13px">${p[2]}</span></div>`).join('')||'<p class="mu">لا نتائج.</p>')}
$('#q').oninput=pl;$('#cats').onclick=e=>{if(e.target.dataset.c){cat=e.target.dataset.c;pl()}};pl();
/* ---------- flows ---------- */
const F={
tcp:['مصافحة TCP',['العميل','الخادم'],[[0,1,'SYN seq=x','العميل يطلب فتح اتصال ويقترح رقماً تسلسلياً ابتدائياً.'],[1,0,'SYN-ACK','الخادم يوافق، ويرسل رقمه التسلسلي ويؤكد استلام رقم العميل.'],[0,1,'ACK','العميل يؤكد. الاتصال الآن مفتوح في الاتجاهين.'],[0,1,'GET /','تبدأ البيانات الفعلية، مثل طلب HTTP.'],[1,0,'200 OK + ACK','الخادم يرد ويؤكد الاستلام. أي بيانات مفقودة تُعاد.'],[0,1,'FIN','العميل يطلب الإغلاق.'],[1,0,'FIN-ACK','الخادم يؤكد ويغلق من جهته؛ الاتصال انتهى.']]],
dns:['استعلام DNS',['المتصفح','Resolver','Root','TLD .com','Authoritative'],[[0,1,'example.com؟','المتصفح يسأل خادم DNS الخاص بمزوّد الخدمة (Resolver) بعد أن لم يجد الجواب في الكاش.'],[1,2,'من يعرف .com؟','الـ Resolver يسأل أحد الخوادم الجذرية.'],[2,1,'اسأل TLD','الجذر لا يعرف العنوان لكنه يدل على خوادم .com.'],[1,3,'example.com؟','يسأل خادم النطاق العلوي .com.'],[3,1,'اسأل Auth','يدل على الخادم المسؤول عن example.com.'],[1,4,'example.com؟','يسأل الخادم صاحب السلطة.'],[4,1,'A 203.0.113.10','الجواب النهائي مع مدة صلاحية TTL.'],[1,0,'203.0.113.10','يعيد الجواب للمتصفح ويحفظه في الكاش لتسريع الطلبات القادمة.']]],
dhcp:['DHCP DORA',['الجهاز','خادم DHCP'],[[0,1,'Discover','الجهاز ينادي الجميع (Broadcast): أحتاج عنواناً.'],[1,0,'Offer','الخادم يعرض عنواناً ومدة تأجير وبوابة وDNS.'],[0,1,'Request','الجهاز يطلب رسمياً العنوان المعروض.'],[1,0,'Ack','الخادم يثبّت الحجز، ويبدأ الجهاز باستخدام العنوان.']]],
tls:['مصافحة TLS',['المتصفح','الموقع'],[[0,1,'ClientHello','المتصفح يعرض الإصدارات وخوارزميات التشفير المدعومة.'],[1,0,'ServerHello + شهادة','الموقع يختار الخوارزمية ويرسل شهادته الموقّعة.'],[0,1,'تبادل المفتاح','المتصفح يتحقق من الشهادة ثم يتفق مع الموقع على مفتاح سري مشترك.'],[1,0,'Finished','الطرفان أكّدا الاتفاق.'],[0,1,'بيانات مشفّرة','كل ما بعد ذلك مشفّر بالمفتاح المشترك.']]],
arp:['ARP',['الجهاز A','الجميع','الجهاز B'],[[0,1,'من يملك 192.168.1.20؟','A يعرف IP لكنه لا يعرف MAC، فيسأل كل الشبكة المحلية.'],[1,2,'(بث)','السويتش ينشر السؤال على كل المنافذ.'],[2,0,'أنا هنا، MAC=bb:..','B وحده يرد مباشرة على A بعنوان MAC الخاص به.'],[0,2,'إطار بيانات','A يحفظ النتيجة في جدول ARP ويرسل الإطار إلى B.']]]};
let fk='tcp',fs=0;
function fl(){const f=F[fk],n=f[1].length,msgs=f[2];
H($('#fc'),Object.keys(F).map(k=>`<button class="chip" aria-pressed="${k==fk}" data-k="${k}">${F[k][0]}</button>`).join(''));
let h=`<div class="r" style="grid-template-columns:repeat(${n},1fr);align-items:center">${f[1].map(a=>`<div class="hd">${a}</div>`).join('')}</div>`;
msgs.slice(0,fs).forEach((m,i)=>{const a=Math.min(m[0],m[1]),b=Math.max(m[0],m[1]);
h+=`<div class="r" style="grid-template-columns:repeat(${n},1fr)"><div class="m ${i==fs-1?'cur':''}" style="grid-column:${a+1}/${b+2}">${m[2]}<div class="ln ${m[0]<m[1]?'r2':'l2'}"></div></div></div>`});
H($('#dg'),h);H($('#fn'),fs?`<b>الخطوة ${fs} من ${msgs.length}:</b> ${msgs[fs-1][3]}`:'<span class="mu">اضغط «الخطوة التالية» لبدء المحاكاة.</span>');
$('#fb').disabled=!fs;$('#ff').disabled=fs==msgs.length}
$('#fc').onclick=e=>{if(e.target.dataset.k){fk=e.target.dataset.k;fs=0;fl()}};
$('#ff').onclick=()=>{fs++;fl()};$('#fb').onclick=()=>{fs--;fl()};$('#fr').onclick=()=>{fs=0;fl()};fl();
/* ---------- devices ---------- */
const card=(t,g,d)=>`<div class="card pc"><h3>${t}<span class="tag">${g}</span></h3><p style="margin:0">${d}</p></div>`;
H($('#dv'),[['Hub','L1','يكرر الإشارة على كل المنافذ؛ يسبب تصادمات وقليل الاستخدام اليوم.'],['Switch','L2','يتعلم عناوين MAC ويرسل الإطار إلى المنفذ الصحيح فقط.'],['Router','L3','يربط شبكات مختلفة ويقرر المسار التالي من جدول التوجيه.'],['Firewall','L3-L7','يسمح أو يمنع الحركة حسب قواعد العناوين والمنافذ والتطبيقات.'],['Access Point','L2','يربط الأجهزة اللاسلكية بالشبكة السلكية.'],['Load Balancer','L4-L7','يوزع الطلبات على عدة خوادم لرفع الأداء والتوفر.']].map(x=>card(...x)).join(''));
H($('#tp'),[['نجمة Star','الأشيع','كل جهاز متصل بسويتش مركزي. سهلة الإدارة، لكن السويتش نقطة فشل.'],['ناقل Bus','قديمة','كابل واحد مشترك. رخيصة لكن عطل الكابل يوقف الجميع.'],['حلقة Ring','نادرة','كل جهاز يتصل بجاره وتدور البيانات في حلقة.'],['شبكة Mesh','أعلى توفراً','عدة مسارات بين الأجهزة؛ مكلفة لكنها تتحمل الأعطال.']].map(x=>card(...x)).join(''));
H($('#sc'),[['ARP Spoofing','L2','ردود ARP مزورة لتحويل الحركة. الدفاع: Dynamic ARP Inspection وبروتوكولات مشفّرة.'],['DDoS','L3-L7','إغراق الخدمة بطلبات هائلة. الدفاع: تصفية الحركة وCDN وتحديد المعدل.'],['Man-in-the-Middle','L2-L7','اعتراض الاتصال بين طرفين. الدفاع: TLS والتحقق من الشهادات وVPN.'],['DNS Spoofing','L7','إرجاع عنوان مزيف لموقع. الدفاع: DNSSEC وDNS عبر HTTPS.'],['فحص المنافذ','L4','البحث عن خدمات مفتوحة. الدفاع: إغلاق ما لا يلزم وجدار حماية ورصد.']].map(x=>card(...x)).join(''));
/* ---------- quiz ---------- */
const Q=[['أي طبقة مسؤولة عن عناوين IP والتوجيه؟',['الربط','الشبكة','النقل','الجلسة'],1,'طبقة الشبكة (3) تتعامل مع العنونة المنطقية والتوجيه.'],
['أي جهاز يعمل أساساً بعناوين MAC؟',['Router','Hub','Switch','Firewall'],2,'السويتش يبني جدول MAC ويرسل الإطار للمنفذ الصحيح.'],
['كم عدد المضيفين الصالحين في الشبكة 192.168.1.0/24؟',['256','254','255','252'],1,'2⁸ = 256 ناقص عنوان الشبكة وعنوان البث = 254.'],
['ما خطوات المصافحة الثلاثية في TCP؟',['SYN, ACK, FIN','SYN, SYN-ACK, ACK','ACK, SYN, SYN','GET, OK, ACK'],1,'العميل SYN، الخادم SYN-ACK، ثم العميل ACK.'],
['أي بروتوكول يحوّل اسم الموقع إلى عنوان IP؟',['DHCP','ARP','DNS','ICMP'],2,'DNS هو دفتر العناوين للإنترنت.'],
['أي بروتوكول مناسب للبث الصوتي المباشر حيث السرعة أهم من الضمان؟',['TCP','UDP','FTP','SMTP'],1,'UDP بلا إعادة إرسال، فلا يؤخر الصوت.'],
['ما الاسم الصحيح لوحدة البيانات في طبقة الربط؟',['Packet','Segment','Frame','Bit'],2,'الإطار Frame في الطبقة الثانية.'],
['ما العنوان 10.4.7.9؟',['عام','خاص','Multicast','Loopback'],1,'النطاق 10.0.0.0/8 مخصص للشبكات الخاصة.']];
let qi=0,sc=0,ans=false;
function qr(){const z=$('#qz');if(qi>=Q.length){H(z,`<h2 style="margin-top:0">نتيجتك: ${sc} من ${Q.length}</h2><p>${sc>=7?'ممتاز. أنت جاهز لمستوى أعمق.':sc>=4?'جيد. راجع الأقسام التي أخطأت فيها.':'ابدأ من قسم الطبقات ثم أعد المحاولة.'}</p><button class="btn p" id="rs">أعد الاختبار</button>`);$('#rs').onclick=()=>{qi=sc=0;qr()};return}
const q=Q[qi];ans=false;H(z,`<div class="pg"><i style="width:${qi/Q.length*100}%"></i></div><p class="mu">السؤال ${qi+1} من ${Q.length}</p><h2 style="margin-top:0">${q[0]}</h2>${q[1].map((o,i)=>`<button class="op" data-i="${i}">${o}</button>`).join('')}<p id="ex" class="mu"></p><button class="btn p" id="nx" hidden>التالي</button>`);
$('#nx').onclick=()=>{qi++;qr()}}
$('#qz').onclick=e=>{const b=e.target.closest('.op');if(!b||ans)return;ans=true;const q=Q[qi],i=+b.dataset.i;if(i==q[2])sc++;
document.querySelectorAll('.op').forEach((o,j)=>{if(j==q[2])o.classList.add('ok');else if(j==i)o.classList.add('no')});
$('#ex').textContent=(i==q[2]?'صحيح. ':'إجابة غير صحيحة. ')+q[3];$('#nx').hidden=false;$('#nx').textContent=qi==Q.length-1?'عرض النتيجة':'التالي'};
qr();route();
</script>
</body>
</html>
