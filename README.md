<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Sha Won Measurement Converter</title>
<style>
:root{color-scheme:dark;--bg:#080e19;--panel:#101c2e;--line:#168cff;--blue:#159cff;--muted:#aab9ce;--white:#f4f8ff}
*{box-sizing:border-box}body{margin:0;padding:20px 14px 40px;background:radial-gradient(ellipse at top,#142947,#080e19 60%);font-family:system-ui,Arial,sans-serif;color:var(--white)}
main{max-width:650px;margin:auto}.brand{font-size:30px;font-weight:850;letter-spacing:.3px}.brand span{color:#36aaff}.sub{color:var(--muted);margin:2px 0 18px}
.card{background:rgba(16,28,46,.96);border:1px solid #1c75c5;border-radius:20px;padding:17px;margin:13px 0;box-shadow:0 8px 28px #0005}
h2{font-size:19px;margin:0 0 13px}.tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px}.tab,button{border:0;border-radius:13px;padding:13px;font-weight:750;font-size:15px;cursor:pointer}.tab{background:#1a2b43;color:#c5d4e8}.tab.active{background:#147fe0;color:white}
label{display:block;color:#a8d8ff;font-weight:700;margin:14px 0 7px}input{width:100%;padding:15px;border:1px solid #52677f;border-radius:13px;background:#0a1423;color:white;font-size:22px;outline:none}input:focus{border-color:#32aaff;box-shadow:0 0 0 2px #168cff33}
.fields{display:grid;grid-template-columns:1fr 1fr;gap:10px}.primary{width:100%;margin-top:16px;background:linear-gradient(90deg,#159cff,#1765e8);color:white;font-size:18px}.result{font-size:28px;font-weight:850;color:#60d6a5;line-height:1.3;overflow-wrap:anywhere}.muted{color:var(--muted);font-size:14px}.resultrow{display:flex;justify-content:space-between;gap:10px;margin:10px 0}.copy{background:#1b3857;color:#d9efff;padding:10px 13px}.history-head{display:flex;align-items:center;justify-content:space-between;gap:10px}.history-item{border-top:1px solid #293c55;padding:12px 0}.history-item:first-child{border-top:0}.history-item strong{display:block;margin-bottom:4px}.history-item small{color:var(--muted)}.empty{color:var(--muted);padding:12px 0}.note{color:#a9c9ed;font-size:13px;line-height:1.6}
</style></head>
<body><main>
<div class="brand">Sha <span>Won</span></div><div class="sub">MM ↔ Inch + Suta Measurement Converter</div>
<section class="card">
<h2>কোন হিসাব করতে চান?</h2>
<div class="tabs">
<button id="tabMM" class="tab active" onclick="setMode('mm')">MM → Inch / Suta</button>
<button id="tabIS" class="tab" onclick="setMode('is')">Inch / Suta → MM</button>
</div>
<div id="mmFields">
<label>Millimetre (MM)</label><input id="mmInput" type="number" min="0" step="any" placeholder="যেমন 1000" value="1000">
</div>
<div id="isFields" hidden>
<div class="fields"><div><label>Inch</label><input id="inchInput" type="number" min="0" step="1" value="26"></div><div><label>Suta (0–7)</label><input id="sutaInput" type="number" min="0" max="7" step="1" value="6"></div></div>
</div>
<button class="primary" onclick="convert()">হিসাব করুন</button>
</section>
<section class="card" id="resultCard" hidden>
<h2>ফলাফল</h2><div class="result" id="mainResult">—</div>
<div class="resultrow"><span class="muted">Decimal Inch</span><strong id="decimalIn">—</strong></div>
<div class="resultrow"><span class="muted">Millimetre</span><strong id="resultMM">—</strong></div>
<button class="copy" onclick="copyResult()">ফলাফল Copy করুন</button>
<div class="muted" id="copyStatus" aria-live="polite"></div>
</section>
<section class="card">
<div class="history-head"><h2>হিসাবের History</h2><button class="copy" onclick="clearHistory()">Clear</button></div>
<div id="history"><div class="empty">এখনো কোনো হিসাব নেই।</div></div>
</section>
<section class="card note">নিয়ম: ১ Inch = ৮ Suta • ১ Inch = ২৫.৪ mm<br>MM থেকে রূপান্তরে নিকটতম সুতা অনুযায়ী ফলাফল দেখানো হবে।</section>
</main>
<script>
let mode='mm',lastCopy='';
function setMode(m){mode=m;document.getElementById('tabMM').classList.toggle('active',m==='mm');document.getElementById('tabIS').classList.toggle('active',m==='is');document.getElementById('mmFields').hidden=m!=='mm';document.getElementById('isFields').hidden=m!=='is';document.getElementById('resultCard').hidden=true;}
function convert(){
 let totalIn,source;
 if(mode==='mm'){
  const mm=Number(document.getElementById('mmInput').value);
  if(!Number.isFinite(mm)||mm<0){alert('সঠিক MM লিখুন');return;}
  totalIn=mm/25.4;source=`${mm} mm`;
 }else{
  const inch=Number(document.getElementById('inchInput').value),suta=Number(document.getElementById('sutaInput').value);
  if(!Number.isInteger(inch)||inch<0||!Number.isInteger(suta)||suta<0||suta>7){alert('Inch পূর্ণ সংখ্যা এবং Suta ০ থেকে ৭ দিন');return;}
  totalIn=inch+suta/8;source=`${inch} Inch ${suta} Suta`;
 }
 const whole=Math.floor(totalIn+1e-10);let su=Math.round((totalIn-whole)*8);let wi=whole;if(su===8){wi++;su=0;}
 const mm=totalIn*25.4;
 const formatted=`${wi} Inch ${su} Suta`;
 document.getElementById('mainResult').textContent=mode==='mm'?formatted:`${mm.toFixed(3)} mm`;
 document.getElementById('decimalIn').textContent=totalIn.toFixed(4)+' inch';
 document.getElementById('resultMM').textContent=mm.toFixed(3)+' mm';
 document.getElementById('resultCard').hidden=false;
 lastCopy=mode==='mm'?`${source} = ${formatted} (≈ ${mm.toFixed(3)} mm)`:`${source} = ${mm.toFixed(3)} mm`;
 addHistory(source,mode==='mm'?formatted:mm.toFixed(3)+' mm');
}
function copyResult(){if(!lastCopy)return;const status=document.getElementById('copyStatus');if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(lastCopy).then(()=>status.textContent='কপি হয়েছে!').catch(()=>fallbackCopy(status));}else fallbackCopy(status);}
function fallbackCopy(status){const ta=document.createElement('textarea');ta.value=lastCopy;document.body.appendChild(ta);ta.select();try{document.execCommand('copy');status.textContent='কপি হয়েছে!';}catch(e){status.textContent='কপি করা যায়নি।';}ta.remove();}
function getHistory(){try{return JSON.parse(localStorage.getItem('shaWonHistory')||'[]')}catch(e){return []}}
function addHistory(a,b){let h=getHistory();h.unshift({a,b,time:new Date().toLocaleString()});h=h.slice(0,20);try{localStorage.setItem('shaWonHistory',JSON.stringify(h))}catch(e){}renderHistory();}
function renderHistory(){const h=getHistory(),el=document.getElementById('history');if(!h.length){el.innerHTML='<div class="empty">এখনো কোনো হিসাব নেই।</div>';return;}el.innerHTML=h.map(x=>`<div class="history-item"><strong>${escapeHTML(x.a)} → ${escapeHTML(x.b)}</strong><small>${escapeHTML(x.time)}</small></div>`).join('');}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function clearHistory(){try{localStorage.removeItem('shaWonHistory')}catch(e){}renderHistory();}
renderHistory();convert();
</script></body></html>
