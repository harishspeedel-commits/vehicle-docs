<img width="635" height="692" alt="image" src="https://github.com/user-attachments/assets/7ca593b8-9da9-4028-9730-22cb919ffe68" /><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Vehicle Docs</title>
<meta name="claude:search" content="A mobile-friendly vehicle document organiser. Add vehicles, upload RC, insurance, pollution and licence PDFs or photos, track expiry dates, and edit PDF pages (rotate, delete, reorder, merge, add text). Runs in demo mode with local storage; Google Drive sync is a later step. Similar to a document wallet or DigiLocker for cars.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script src="https://accounts.google.com/gsi/client" async defer></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
<style>
:root{--bg:#f3f1ec;--sf:#fff;--tx:#1d2a2a;--mu:#667373;--ac:#0d6b5f;--ac2:#e8f2ef;--bd:#d9d6cd;--rd:#b3261e;--am:#9a5b00;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121917;--sf:#1b2522;--tx:#e8efed;--mu:#97a8a4;--ac:#4fc3b0;--ac2:#1f3631;--bd:#33423e;--rd:#ff8a80;--am:#ffb74d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121917;--sf:#1b2522;--tx:#e8efed;--mu:#97a8a4;--ac:#4fc3b0;--ac2:#1f3631;--bd:#33423e;--rd:#ff8a80;--am:#ffb74d;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 "Atkinson Hyperlegible","Segoe UI",system-ui,sans-serif}
h1,h2,h3{font-family:"Bitter",Georgia,serif;margin:0;letter-spacing:-.01em}
main{max-width:760px;margin:0 auto;padding:16px}
header{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:12px}
h1{font-size:1.5rem}
.note{background:var(--ac2);border:1px solid var(--bd);border-radius:10px;padding:10px 12px;font-size:.88rem;color:var(--mu);margin-bottom:14px}
button,input,select{font:inherit;color:var(--tx)}
button{background:var(--sf);border:1px solid var(--bd);border-radius:8px;padding:8px 12px;cursor:pointer;min-height:40px}
button.p{background:var(--ac);color:#fff;border-color:var(--ac)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) button.p{color:#06231e}}
button.d{color:var(--rd)}button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
input,select{background:var(--sf);border:1px solid var(--bd);border-radius:8px;padding:8px 10px;min-height:40px;max-width:100%}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:10px 0}
.tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:4px}
.tabs button{white-space:nowrap}.tabs button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
.doc{background:var(--sf);border:1px solid var(--bd);border-radius:10px;padding:12px;margin:8px 0;display:flex;gap:10px;justify-content:space-between;align-items:center;flex-wrap:wrap}
.doc b{display:block}.doc small{color:var(--mu)}
.badge{font-size:.8rem;padding:2px 8px;border-radius:99px;border:1px solid var(--bd)}
.badge.x{color:var(--rd);border-color:var(--rd)}.badge.w{color:var(--am);border-color:var(--am)}
.empty{color:var(--mu);text-align:center;padding:28px 8px;border:1px dashed var(--bd);border-radius:10px}
.bar{position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);padding:8px 0;z-index:5;border-bottom:1px solid var(--bd)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:10px;margin-top:12px}
.pg{background:var(--sf);border:2px solid var(--bd);border-radius:8px;padding:6px;text-align:center}
.pg.sel{border-color:var(--ac)}.pg canvas{max-width:100%;height:auto;display:block;margin:0 auto 6px;cursor:pointer}
.pg .a{display:flex;gap:4px;justify-content:center}.pg .a button{padding:2px 8px;min-height:32px}
.view{overflow:auto;max-width:100%;margin-top:12px;border:1px solid var(--bd);border-radius:8px;background:var(--sf)}
.view canvas{display:block}.view.t canvas{cursor:crosshair}
.hide{display:none}
</style>
</head>
<body>
<main>
<header><h1>Vehicle Docs</h1><button id="drv" >Connect Google Drive</button></header>
<div class="note" id="note">Files are saved in this browser. Tap Connect Google Drive to also keep them in your Drive folder “Vehicle Documents”.</div>
<section id="home">
  <div class="row"><input id="vn" placeholder="Vehicle, e.g. TN 09 AB 1234"><button class="p" id="addv">Add vehicle</button></div>
  <div class="tabs" id="tabs"></div>
  <div class="row">
    <select id="ty"><option>RC book</option><option>Insurance</option><option>Pollution (PUC)</option><option>Driving licence</option><option>Service record</option><option>Other</option></select>
    <label>Expiry <input type="date" id="ex"></label>
  </div>
  <div class="row"><button class="p" id="up">Upload PDF or photo</button><input type="file" id="fi" accept="application/pdf,image/*" multiple class="hide"></div>
  <div id="list"></div>
</section>
<section id="ed" class="hide">
  <div class="bar">
    <div class="row" style="margin:0">
      <button id="back">Back</button><b id="en" style="flex:1"></b>
      <button class="p" id="save">Save</button><button id="dl">Download</button>
    </div>
    <div class="row" style="margin-bottom:0">
      <button id="mg">Add PDF pages</button><input type="file" id="mf" accept="application/pdf" class="hide">
      <input id="tx" placeholder="Text to place" style="flex:1;min-width:120px"><button id="tm">Place text</button>
    </div>
  </div>
  <div id="msg" class="note" style="margin-top:10px">Tap a page to preview it. Rotate, move or delete pages with the buttons under each one.</div>
  <div class="view hide" id="vw"><canvas id="big"></canvas></div>
  <div class="grid" id="gr"></div>
</section>
</main>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
const {PDFDocument,degrees,rgb,StandardFonts}=PDFLib;
const $=id=>document.getElementById(id);
let S={vehicles:[],docs:[],cur:null},cur=null,bytes=null,sel=0,tmode=false,scale=1.4;
// storage (IndexedDB, falls back to memory)
const DB={open(){return new Promise((r,j)=>{try{const q=indexedDB.open('vdocs',1);q.onupgradeneeded=()=>q.result.createObjectStore('kv');q.onsuccess=()=>r(q.result);q.onerror=()=>j(q.error)}catch(e){j(e)}})},
async get(){try{const d=await this.open();return await new Promise(r=>{const q=d.transaction('kv').objectStore('kv').get('s');q.onsuccess=()=>r(q.result);q.onerror=()=>r(null)})}catch(e){return null}},
async set(v){try{const d=await this.open();d.transaction('kv','readwrite').objectStore('kv').put(v,'s')}catch(e){}}};
const persist=()=>DB.set(S);
const uid=()=>Math.random().toString(36).slice(2,9);
function say(t){$('msg').textContent=t}
function badge(d){if(!d)return'';const days=Math.ceil((new Date(d)-new Date())/864e5);
 if(days<0)return`<span class="badge x">Expired ${-days} days ago</span>`;
 if(days<=30)return`<span class="badge w">Expires in ${days} days</span>`;
 return`<span class="badge">Valid until ${d}</span>`}
function home(){
 $('tabs').innerHTML=S.vehicles.map(v=>`<button class="${v===S.cur?'on':''}" data-v="${v}">${v}</button>`).join('');
 const ds=S.docs.filter(d=>d.vehicle===S.cur);
 $('list').innerHTML=!S.cur?'<div class="empty">Add your first vehicle above to start storing documents.</div>':
  ds.length?ds.map(d=>`<div class="doc"><div><b>${esc(d.name)}</b><small>${esc(d.type)}</small> ${badge(d.expiry)}</div><div class="row" style="margin:0"><button data-o="${d.id}" class="p">Open and edit</button><button data-x="${d.id}" class="d">Delete</button></div></div>`).join(''):
  '<div class="empty">No documents for this vehicle yet. Upload a PDF or take a photo of a document.</div>';
}
const esc=s=>s.replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
$('addv').onclick=()=>{const v=$('vn').value.trim().toUpperCase();if(!v)return;if(!S.vehicles.includes(v))S.vehicles.push(v);S.cur=v;$('vn').value='';persist();home()};
$('tabs').onclick=e=>{const v=e.target.dataset.v;if(v){S.cur=v;home()}};
$('up').onclick=()=>{if(!S.cur){alert_('Add a vehicle first.');return}$('fi').click()};
function alert_(t){$('note').textContent=t}
$('fi').onchange=async e=>{
 for(const f of e.target.files){
  try{let b;
   if(f.type==='application/pdf')b=new Uint8Array(await f.arrayBuffer());
   else{const pd=await PDFDocument.create();const ib=new Uint8Array(await f.arrayBuffer());
    const img=f.type==='image/png'?await pd.embedPng(ib):await pd.embedJpg(ib);
    const p=pd.addPage([img.width,img.height]);p.drawImage(img,{x:0,y:0,width:img.width,height:img.height});b=await pd.save()}
   S.docs.push({id:uid(),vehicle:S.cur,type:$('ty').value,expiry:$('ex').value,name:f.name.replace(/\.\w+$/,'')+'.pdf',bytes:b});
  }catch(err){alert_('Could not read '+f.name+'. Use a PDF, JPG or PNG file.')}
 }
 e.target.value='';persist();home();if(tok)sync();};
$('list').onclick=async e=>{
 const o=e.target.dataset.o,x=e.target.dataset.x;
 if(x){if(e.target.dataset.c){const dd=S.docs.find(d=>d.id===x);S.docs=S.docs.filter(d=>d.id!==x);persist();home();if(dd&&dd.driveId&&tok)g('https://www.googleapis.com/drive/v3/files/'+dd.driveId,{method:'PATCH',headers:{'Content-Type':'application/json'},body:'{"trashed":true}'}).catch(()=>{})}else{e.target.textContent='Tap again to delete';e.target.dataset.c=1}}
 if(o){cur=S.docs.find(d=>d.id===o);bytes=cur.bytes.slice();sel=0;$('en').textContent=cur.name;$('home').classList.add('hide');$('ed').classList.remove('hide');await draw()}};
// editor
async function draw(){
 const task=pdfjsLib.getDocument({data:bytes.slice()});const pdf=await task.promise;
 if(sel>=pdf.numPages)sel=pdf.numPages-1;const g=$('gr');g.innerHTML='';
 for(let i=0;i<pdf.numPages;i++){
  const pg=await pdf.getPage(i+1),vp=pg.getViewport({scale:.35}),c=document.createElement('canvas');
  c.width=vp.width;c.height=vp.height;await pg.render({canvasContext:c.getContext('2d'),viewport:vp}).promise;
  const w=document.createElement('div');w.className='pg'+(i===sel?' sel':'');
  w.innerHTML=`<div class="a"></div>`;w.insertBefore(c,w.firstChild);
  const a=w.querySelector('.a');
  [['↻','rot','Rotate page'],['◀','l','Move earlier'],['▶','r','Move later'],['✕','del','Delete page']].forEach(([t,k,l])=>{const b=document.createElement('button');b.textContent=t;b.title=l;b.setAttribute('aria-label',l);if(k==='del')b.className='d';b.onclick=ev=>{ev.stopPropagation();op(k,i)};a.appendChild(b)});
  c.onclick=()=>{sel=i;draw()};g.appendChild(w)}
 if(pdf.numPages){const pg=await pdf.getPage(sel+1),vp=pg.getViewport({scale}),c=$('big');c.width=vp.width;c.height=vp.height;
  await pg.render({canvasContext:c.getContext('2d'),viewport:vp}).promise;$('vw').classList.remove('hide')}
 else $('vw').classList.add('hide')}
async function op(k,i){
 try{const d=await PDFDocument.load(bytes);const n=d.getPageCount();
 if(k==='rot'){const p=d.getPage(i);p.setRotation(degrees((p.getRotation().angle+90)%360))}
 else if(k==='del'){if(n===1){say('A document needs at least one page. Delete the whole document from the list instead.');return}d.removePage(i);}
 else{const j=k==='l'?i-1:i+1;if(j<0||j>=n)return;const o=[...Array(n).keys()];[o[i],o[j]]=[o[j],o[i]];
  const nd=await PDFDocument.create();(await nd.copyPages(d,o)).forEach(p=>nd.addPage(p));bytes=await nd.save();sel=j;await draw();return}
 bytes=await d.save();await draw()}catch(e){say('That edit did not work. Try again.')}}
$('tm').onclick=()=>{if(!$('tx').value.trim()){say('Type the text first, then tap Place text.');return}tmode=!tmode;$('vw').classList.toggle('t',tmode);$('tm').classList.toggle('p',tmode);say(tmode?'Tap on the page preview where the text should go.':'Text placing is off.')};
$('big').onclick=async e=>{
 if(!tmode)return;const t=$('tx').value.trim();if(!t)return;
 try{const d=await PDFDocument.load(bytes),p=d.getPage(sel);
 if(p.getRotation().angle!==0){say('Rotate this page back to its original position before adding text.');return}
 const r=$('big').getBoundingClientRect(),sx=$('big').width/r.width,px=(e.clientX-r.left)*sx/scale,py=(e.clientY-r.top)*sx/scale,{height}=p.getSize();
 const f=await d.embedFont(StandardFonts.Helvetica);p.drawText(t,{x:px,y:height-py-10,size:12,font:f,color:rgb(0,0,0)});
 bytes=await d.save();tmode=false;$('vw').classList.remove('t');$('tm').classList.remove('p');say('Text added. Save to keep your changes.');await draw()}catch(err){say('Text could not be added. Use only plain letters and numbers.')}};
$('mg').onclick=()=>$('mf').click();
$('mf').onchange=async e=>{const f=e.target.files[0];if(!f)return;
 try{const d=await PDFDocument.load(bytes),s=await PDFDocument.load(await f.arrayBuffer());
 (await d.copyPages(s,s.getPageIndices())).forEach(p=>d.addPage(p));bytes=await d.save();say('Pages added at the end.');await draw()}catch(err){say('Could not read that PDF.')}
 e.target.value=''};
$('save').onclick=async()=>{cur.bytes=bytes.slice();persist();say('Saved to this browser.');if(tok){try{await push(cur);persist();say('Saved here and to Google Drive.')}catch(e){say('Saved here, but Drive upload failed. Tap Save again.')}}};
$('dl').onclick=()=>{try{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([bytes],{type:'application/pdf'}));a.download=cur.name;a.click()}catch(e){}say('If nothing downloaded, open the artifact in its own tab and try again.')};
$('back').onclick=()=>{$('ed').classList.add('hide');$('home').classList.remove('hide');home()};
const CLIENT_ID='65249125241-q9aouik9nhra8nv2lsbl4t23tpo4lppp.apps.googleusercontent.com';
let tok=null,tokExp=0,folder=null,tc=null;
function getTok(){return new Promise((res,rej)=>{if(tok&&Date.now()<tokExp)return res(tok);
 if(!window.google||!google.accounts){return rej(new Error('Google sign-in did not load'))}
 tc=tc||google.accounts.oauth2.initTokenClient({client_id:CLIENT_ID,scope:'https://www.googleapis.com/auth/drive.file',callback:()=>{}});
 tc.callback=r=>{if(r.error)return rej(r);tok=r.access_token;tokExp=Date.now()+(r.expires_in-60)*1000;res(tok)};tc.requestAccessToken({prompt:tok?'':'consent'})})}
async function g(url,opt={}){const t=await getTok();const r=await fetch(url,{...opt,headers:{Authorization:'Bearer '+t,...(opt.headers||{})}});if(!r.ok)throw new Error(r.status);return r}
const API='https://www.googleapis.com/drive/v3/files';
async function getFolder(){if(folder)return folder;
 const q=encodeURIComponent("name='Vehicle Documents' and mimeType='application/vnd.google-apps.folder' and trashed=false");
 let j=await(await g(API+'?q='+q+'&fields=files(id)')).json();if(j.files[0])return folder=j.files[0].id;
 j=await(await g(API,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({name:'Vehicle Documents',mimeType:'application/vnd.google-apps.folder'})})).json();return folder=j.id}
async function push(d){const meta={name:d.name,appProperties:{vehicle:d.vehicle,type:d.type,expiry:d.expiry||''}};if(!d.driveId)meta.parents=[await getFolder()];
 const b=new Blob(['--X\r\nContent-Type: application/json\r\n\r\n',JSON.stringify(meta),'\r\n--X\r\nContent-Type: application/pdf\r\n\r\n',new Uint8Array(d.bytes),'\r\n--X--']);
 const r=await g('https://www.googleapis.com/upload/drive/v3/files'+(d.driveId?'/'+d.driveId:'')+'?uploadType=multipart&fields=id',{method:d.driveId?'PATCH':'POST',headers:{'Content-Type':'multipart/related; boundary=X'},body:b});
 d.driveId=(await r.json()).id}
async function sync(){alert_('Syncing with Google Drive…');
 try{const f=await getFolder();
 for(const d of S.docs.filter(d=>!d.driveId))await push(d);
 const q=encodeURIComponent("'"+f+"' in parents and trashed=false");
 const j=await(await g(API+'?q='+q+'&fields=files(id,name,appProperties)&pageSize=200')).json();
 for(const r of j.files){if(S.docs.some(d=>d.driveId===r.id))continue;
  const b=new Uint8Array(await(await g(API+'/'+r.id+'?alt=media')).arrayBuffer()),p=r.appProperties||{};
  const v=p.vehicle||'FROM DRIVE';if(!S.vehicles.includes(v))S.vehicles.push(v);
  S.docs.push({id:uid(),driveId:r.id,vehicle:v,type:p.type||'Other',expiry:p.expiry||'',name:r.name,bytes:b})}
 if(!S.cur)S.cur=S.vehicles[0]||null;persist();home();$('drv').textContent='Sync Drive now';alert_('Synced with Google Drive folder “Vehicle Documents”.')}
 catch(e){alert_('Drive sync failed. Check the Client ID and that this page’s address is an authorised origin in Google Cloud.')}}
$('drv').onclick=sync;
DB.get().then(v=>{if(v)S=v;home()});home();
</script>
</body>
</html>
