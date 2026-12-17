<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Dashboard Monev UMKM Naik Kelas</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#F4ECE1}
body{font-family:Figtree,"Segoe UI",Arial,sans-serif;color:#3D2B1F}
#stage{position:absolute;width:1600px;height:900px;transform-origin:0 0;background:#F4ECE1;padding:20px;display:grid;grid-template-columns:260px 760px 504px;grid-template-rows:52px 120px 316px 316px;column-gap:16px;align-content:space-between}
header{grid-column:1/-1;display:flex;justify-content:space-between;align-items:center;border-bottom:3px solid #9A5B2F;padding-bottom:8px}
h1{font:700 32px/1.1 "Source Serif 4",Georgia,serif}
#status{font-size:13px;color:#7A6556;text-align:right;max-width:640px}#status.err{color:#A3321F;font-weight:600}
.panel{background:#FFFCF8;border:1px solid #E6D7C3;border-radius:10px;min-width:0;min-height:0}
aside{grid-column:1;grid-row:2/5;padding:14px;display:flex;flex-direction:column;gap:8px;overflow:hidden}
.sh{display:flex;justify-content:space-between;align-items:center;margin-top:6px}
h2{font-size:16px;font-weight:700}
.clr{border:0;background:none;color:#9A5B2F;font:600 12px Figtree,Arial,sans-serif;cursor:pointer}
.bx{display:flex;flex-direction:column;gap:3px}.bx.g{flex-direction:row}
button.opt{border:1px solid #E6D7C3;background:#FBF5EC;color:#3D2B1F;border-radius:6px;font:500 12px Figtree,Arial,sans-serif;cursor:pointer;height:24px;text-align:left;padding:0 8px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.bx.g button{flex:1;text-align:center}
button.opt:hover{border-color:#9A5B2F}button.opt[aria-pressed=true]{background:#8A4F28;border-color:#8A4F28;color:#fff}
#cards{grid-column:2/4;grid-row:2;display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.card{padding:14px 20px;border-top:5px solid #9A5B2F}.card:nth-child(2){border-top-color:#7A8654}.card:nth-child(3){border-top-color:#D0952F}
.card h2{font-size:15px;color:#7A6556;font-weight:600}
.val{font-size:34px;font-weight:700;margin-top:4px;white-space:nowrap;font-variant-numeric:tabular-nums}
.sub{font-size:13px;color:#7A6556;margin-top:2px;white-space:nowrap}
.chart{padding:14px 16px;display:flex;flex-direction:column}.chart svg{display:block;width:100%;flex:1;min-height:0}
svg text{fill:#3D2B1F;font-family:Figtree,"Segoe UI",Arial,sans-serif;font-size:13px}svg .lb{font-weight:700}
svg .in{fill:#fff;font-weight:700;font-size:15px;paint-order:stroke;stroke:#3D2B1F;stroke-width:2.5px}
</style></head><body>
<main id="stage">
<header><h1>Dashboard Monev UMKM Naik Kelas</h1><div id="status" role="status">Memuat data…</div></header>
<aside class="panel" id="sl"></aside>
<section id="cards">
<div class="panel card"><h2>Jumlah Usaha</h2><div class="val" id="v1">–</div><div class="sub" id="s1"></div></div>
<div class="panel card"><h2>Total Omzet 2025</h2><div class="val" id="v2">–</div><div class="sub" id="s2"></div></div>
<div class="panel card"><h2>Pertumbuhan Omzet 2023 ke 2025</h2><div class="val" id="v3">–</div><div class="sub" id="s3"></div></div>
</section>
<section class="panel chart"><h2>Total Omzet per Tahun</h2><svg id="c1" viewBox="0 0 728 268"></svg></section>
<section class="panel chart"><h2>Pembinaan Paling Berpengaruh pada Omzet</h2><svg id="c2" viewBox="0 0 472 268"></svg></section>
<section class="panel chart"><h2>Omzet 2025 Sesuai Kecamatan</h2><svg id="c3" viewBox="0 0 728 268"></svg></section>
<section class="panel chart"><h2>Perkembangan Omzet Usaha 2023 ke 2025</h2><svg id="c4" viewBox="0 0 472 268"></svg></section>
</main>
<script>
// ====== ISI LINK CSV DI SINI (tab yang hanya berisi kolom untuk dashboard) ======
const CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTxFCTL7f5ZloqF512GOzm_zSDZ4Hbb6n91hBAAUFCRhvZfRevpIgQsmABVmgd_rw/pub?gid=1158212516&single=true&output=csv";
const REFRESH_DETIK = 60;
const SNAPSHOT = /*SNAPSHOT*/null;

const COL=["#8A4F28","#D0952F","#7A8654","#B9604A","#5E7C80","#A98B6F","#C9B037","#8C6B8F"];
const PB=[["Digital Marketing","digital marketing"],["Akses Pasar / Mitra","akses pasar"],["Legalitas Usaha","legalitas"],["Logo dan Kemasan","logo"],["Pencatatan Keuangan","pencatatan"]];
const SL=[["k","Kecamatan","Semua",0],["j","Jenis Usaha","Semua",0],["u","Produk Unggulan","Semua",1]];
const sel={k:new Set(),j:new Set(),u:new Set()};
let DATA=[],lastText=null;
const $=id=>document.getElementById(id);

function cleanNum(v){
  let s=String(v??"").replace(/Rp/gi,"").replace(/\s/g,"");        // buang "Rp" dan spasi
  if(/^-?\d{1,3}(\.\d{3})+(,\d+)?$/.test(s)) s=s.replace(/\./g,"").replace(",","."); // format Indonesia
  else s=s.replace(/,/g,"");                                         // koma = pemisah ribuan
  return s==="-"?"":s;
}
function parseNum(v){ if(typeof v==="number") return Number.isFinite(v)?v:0; return Number(cleanNum(v)); }
function isBad(v){ const s=cleanNum(v); return s!==""&&!/^-?\d+(\.\d+)?$/.test(s); }
function parseCSV(t){
  const rows=[];let row=[],f="",q=false;
  for(let i=0;i<t.length;i++){const c=t[i];
    if(q){if(c==='"'){if(t[i+1]==='"'){f+='"';i++}else q=false}else f+=c}
    else if(c==='"')q=true;else if(c===','){row.push(f);f=""}
    else if(c==='\n'){row.push(f);rows.push(row);row=[];f=""}else if(c!=='\r')f+=c}
  if(f!==""||row.length){row.push(f);rows.push(row)}
  return rows;
}
function nj(x){x=String(x).toLowerCase();
  if(/makanan|minuman|kuliner/.test(x))return"Makanan/Minuman";
  for(const [k,v] of [["kerajinan","Kerajinan"],["jasa","Jasa"],["fashion","Fashion"]]) if(x.includes(k))return v;
  return x.trim()?"Lainnya":"Tidak diisi";}
function toData(text){
  const rows=parseCSV(text.replace(/^\uFEFF/,""));
  const h=(rows.shift()||[]).map(x=>x.trim().toLowerCase().replace(/\s+/g," "));
  const find=p=>h.findIndex(p);
  const ix={k:find(x=>x==="kecamatan"),j:find(x=>x.includes("jenis usaha")),o3:find(x=>x.includes("omzet total tahun 2023")),
    o4:find(x=>x.includes("omzet total tahun 2024")),o5:find(x=>x.includes("omzet total tahun 2025")),
    p:find(x=>x.includes("paling berpengaruh")),u:find(x=>x.includes("produk unggulan"))};
  const miss=Object.keys(ix).filter(k=>ix[k]<0);
  if(miss.length)throw new Error("Kolom tidak ditemukan ("+miss.join(", ")+"). Cek isi tab yang dipublikasikan.");
  let bad=0;const out=[];
  for(const r of rows){ if(r.every(x=>!x.trim()))continue;
    const g=k=>(r[ix[k]]??"").trim();
    if(isBad(g("o3"))||isBad(g("o4"))||isBad(g("o5")))bad++;
    const pl=g("p").toLowerCase();
    out.push({k:g("k")||"Tidak diisi",j:nj(g("j")),u:g("u").toLowerCase().startsWith("y")?"Ya":"Tidak",
      o3:parseNum(g("o3")),o4:parseNum(g("o4")),o5:parseNum(g("o5")),p:PB.reduce((m,[,w],i)=>m|(pl.includes(w)?1<<i:0),0)});}
  if(bad)throw new Error(bad+" baris memiliki angka omzet yang tidak terbaca.");
  return out;
}

const full=n=>Math.round(n).toLocaleString("id-ID");
const pc=n=>n.toLocaleString("id-ID",{minimumFractionDigits:1,maximumFractionDigits:1});
function short(n){for(const [d,u] of [[1e12," T"],[1e9," M"],[1e6," Jt"],[1e3," Rb"]])
  if(Math.abs(n)>=d)return"Rp "+(n/d).toLocaleString("id-ID",{maximumFractionDigits:1})+u;return"Rp "+full(n);}
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const grp=(rows,k,f)=>{const m=new Map();for(const r of rows)m.set(r[k],(m.get(r[k])||0)+f(r));return m};
const empty=w=>`<text x="${w/2}" y="134" text-anchor="middle">Tidak ada data untuk pilihan ini</text>`;
function nice(max,fr){const st=10**Math.floor(Math.log10(max/4));return fr.map(x=>x*st).find(x=>x*4>=max)}

function columns(items,fmt){
  const max=Math.max(1,...items.map(e=>e[1])),nc=nice(max,[1,2,2.5,5,10]),top=nc*4,X=76,W=640,B=238,H=206;let s="";
  for(let i=0;i<=4;i++){const y=B-H*i/4;s+=`<line x1="${X}" x2="${X+W}" y1="${y}" y2="${y}" stroke="#EADDCB"/><text x="${X-8}" y="${y+4}" text-anchor="end" style="fill:#7A6556;font-size:12px">${fmt(nc*i)}</text>`}
  items.forEach(([m,v],i)=>{const sl=W/items.length,w=Math.min(110,sl*.6),x=X+sl*i+(sl-w)/2,h=H*v/top;
    s+=`<rect x="${x}" y="${B-h}" width="${w}" height="${h}" rx="3" fill="${COL[i]}"><title>${m}: Rp ${full(v)}</title></rect><text class="lb" x="${x+w/2}" y="${B-h-7}" text-anchor="middle">${fmt(v)}</text><text x="${x+w/2}" y="${B+20}" text-anchor="middle">${m}</text>`});
  return s+`<text transform="translate(10 ${B-H/2}) rotate(-90)" text-anchor="middle" style="font-size:12px">Total Omzet</text>`;
}
function bars(items,n){
  const X=150,W=220,mx=Math.max(1,...items.map(e=>e[1])),nc=nice(mx,[1,1.5,2,2.5,3,4,5,10]),top=nc*4;let s="";
  for(let i=0;i<=4;i++){const x=X+W*i/4;s+=`<line x1="${x}" x2="${x}" y1="8" y2="226" stroke="${i?"#EADDCB":"#CDB79A"}"/><text x="${x}" y="243" text-anchor="middle" style="fill:#7A6556;font-size:11px">${full(nc*i)}</text>`}
  items.forEach(([nm,v],i)=>{const y=14+i*43,w=W*v/top;
    s+=`<text x="${X-10}" y="${y+20}" text-anchor="end">${nm}</text><rect x="${X}" y="${y}" width="${w}" height="28" rx="3" fill="${COL[i]}"><title>${nm}: ${full(v)} usaha</title></rect><text class="lb" x="${X+w+8}" y="${y+20}">${full(v)} (${pc(100*v/n)}%)</text>`});
  return s+`<text x="${X+W/2}" y="262" text-anchor="middle" style="font-size:12px">Jumlah Usaha</text>`;
}
function pie(id,items,o){
  items=items.filter(e=>e[1]>0).sort((a,b)=>b[1]-a[1]);const tot=items.reduce((a,e)=>a+e[1],0);
  if(!tot){$(id).innerHTML=empty(o.w);return}
  const cy=134,R=122,cx=o.cx,H=o.hole||0,n=items.length,two=n<=4,rh=two?44:Math.min(30,240/n);
  const pt=(a,r)=>[cx+r*Math.sin(a),cy-r*Math.cos(a)];let a=0,s="",lab="",lg="";
  items.forEach(([nm,v,c],i)=>{const f=v/tot,b=a+f*2*Math.PI,p=pc(f*100)+"%",tip=`<title>${esc(nm)}: ${o.tip(v)}</title>`;
    s+=f>.9999?`<circle cx="${cx}" cy="${cy}" r="${R}" fill="${c}">${tip}</circle>`:`<path d="M${cx} ${cy}L${pt(a,R)}A${R} ${R} 0 ${f>.5?1:0} 1 ${pt(b,R)}Z" fill="${c}" stroke="#FFFCF8" stroke-width="2">${tip}</path>`;
    const [x,y]=f>.9999&&!H?[cx,cy]:pt((a+b)/2,H?(R+H)/2:R*.62);
    if(f>=.04)lab+=`<text class="in" x="${x}" y="${y+5}" text-anchor="middle">${p}</text>`;
    const ly=cy-n*rh/2+i*rh+(two?6:0);
    lg+=two?`<rect x="${o.lx}" y="${ly}" width="14" height="14" rx="3" fill="${c}"/><text class="lb" x="${o.lx+22}" y="${ly+12}">${esc(nm)}</text><text x="${o.lx+22}" y="${ly+30}">${o.fmt(v)} (${p})</text>`
      :`<rect x="${o.lx}" y="${ly+3}" width="12" height="12" rx="3" fill="${c}"/><text class="lb" x="${o.lx+20}" y="${ly+14}">${esc(nm)}</text><text x="${o.w-12}" y="${ly+14}" text-anchor="end">${o.fmt(v)} (${p})</text>`;
    a=b});
  if(H)s+=`<circle cx="${cx}" cy="${cy}" r="${H}" fill="#FFFCF8"/><text x="${cx}" y="${cy-4}" text-anchor="middle" style="font-size:12px">Total</text><text class="lb" x="${cx}" y="${cy+14}" text-anchor="middle">${full(tot)} usaha</text>`;
  $(id).innerHTML=s+lab+lg;
}
function fit(el){let z=34;el.style.fontSize=z+"px";while(el.scrollWidth>el.clientWidth&&z>16)el.style.fontSize=(--z)+"px"}

function render(){
  const rows=DATA.filter(r=>SL.every(([f])=>!sel[f].size||sel[f].has(r[f]))),n=rows.length;
  let a=0,b=0,c=0;for(const r of rows){a+=r.o3;b+=r.o4;c+=r.o5}
  $("v1").textContent=full(n);$("s1").textContent="usaha terdata";
  $("v2").textContent="Rp "+full(c);$("s2").textContent=n?"Rata-rata "+short(c/n)+" per usaha":"";
  const g=a>0?(c/a-1)*100:null;
  $("v3").textContent=g===null?"–":(g>=0?"+":"")+pc(g)+"%";$("s3").textContent="2023: "+short(a)+"  →  2025: "+short(c);
  ["v1","v2","v3"].forEach(i=>fit($(i)));
  $("c1").innerHTML=columns([["2023",a],["2024",b],["2025",c]],short);
  const pb=PB.map(([nm],i)=>[nm,rows.filter(r=>r.p&(1<<i)).length]).sort((x,y)=>y[1]-x[1]);
  $("c2").innerHTML=n?bars(pb,n):empty(472);
  const ka=[...grp(DATA,"k",r=>r.o5)].sort((x,y)=>y[1]-x[1]).map(e=>e[0]);
  pie("c3",[...grp(rows,"k",r=>r.o5)].map(([k,v])=>[k,v,COL[ka.indexOf(k)%8]]),{w:728,cx:250,lx:440,fmt:short,tip:v=>"Rp "+full(v)});
  const st={Naik:"#7A8654",Tetap:"#D0952F",Turun:"#B9604A"},cnt={Naik:0,Tetap:0,Turun:0};
  for(const r of rows)cnt[r.o5>r.o3?"Naik":r.o5<r.o3?"Turun":"Tetap"]++;
  pie("c4",Object.entries(cnt).map(([k,v])=>[k,v,st[k]]),{w:472,cx:130,lx:272,hole:68,fmt:v=>full(v)+" usaha",tip:v=>full(v)+" usaha"});
}
function build(){
  const box=$("sl");box.textContent="";
  for(const [f,title,all,grid] of SL){
    const vals=[...new Set(DATA.map(r=>r[f]))].sort((x,y)=>x.localeCompare(y,"id"));
    for(const v of [...sel[f]])if(!vals.includes(v))sel[f].delete(v);
    const h=document.createElement("div");h.className="sh";h.innerHTML=`<h2>${title}</h2>`;
    const cl=document.createElement("button");cl.className="clr";cl.textContent=all;h.appendChild(cl);box.appendChild(h);
    const bx=document.createElement("div");bx.className="bx"+(grid?" g":"");box.appendChild(bx);
    cl.onclick=()=>{sel[f].clear();bx.querySelectorAll("button").forEach(x=>x.setAttribute("aria-pressed","false"));render()};
    for(const v of vals){const bt=document.createElement("button");bt.type="button";bt.className="opt";bt.textContent=v;bt.title=v;
      bt.setAttribute("aria-pressed",sel[f].has(v));
      bt.onclick=()=>{sel[f].has(v)?sel[f].delete(v):sel[f].add(v);bt.setAttribute("aria-pressed",sel[f].has(v));render()};bx.appendChild(bt)}
  }
}
function show(d){DATA=d;build();render()}
function status(m,e){$("status").textContent=m;$("status").className=e?"err":""}
let busy=false;
async function load(){
  if(busy)return;busy=true;
  try{let res;
    try{res=await fetch(CSV_URL+(CSV_URL.includes("?")?"&":"?")+"_="+Date.now())}catch(e1){res=await fetch(CSV_URL)}
    if(!res.ok)throw new Error("HTTP "+res.status);
    const text=await res.text();
    if(/^\s*</.test(text))throw new Error("Link mengembalikan halaman web, bukan CSV");
    if(text!==lastText){show(toData(text));lastText=text}
    status("Tersambung ke Google Sheets. Diperiksa "+new Date().toLocaleTimeString("id-ID"));
  }catch(e){
    const net=e.message==="Load failed"||e.message==="Failed to fetch";
    status("Gagal memperbarui: "+(net?"browser tidak bisa menjangkau link CSV. "+(location.protocol==="file:"?"Halaman ini dibuka dari file lokal; uji lewat Google Sites.":"Pastikan sheet masih dipublikasikan sebagai CSV."):e.message)+(DATA.length?" (menampilkan data terakhir)":""),true);
  }finally{busy=false}
}
function scale(){const k=Math.min(innerWidth/1600,innerHeight/900)||1,s=$("stage").style;
  s.transform=`scale(${k})`;s.left=Math.max(0,(innerWidth-1600*k)/2)+"px";s.top=Math.max(0,(innerHeight-900*k)/2)+"px"}
addEventListener("resize",scale);scale();
if(CSV_URL){load();setInterval(load,REFRESH_DETIK*1000);document.addEventListener("visibilitychange",()=>{if(!document.hidden)load()})}
else if(SNAPSHOT){show(SNAPSHOT.map(([k,j,u,o3,o4,o5,p])=>({k,j,u,o3,o4,o5,p})));status("Pratinjau dari file Excel (belum tersambung ke Google Sheets)")}
else status("Isi CSV_URL di dalam kode dengan link publikasi CSV Google Sheets Anda",true);
if(document.fonts)document.fonts.ready.then(()=>{if(DATA.length)render()});
</script></body></html>
