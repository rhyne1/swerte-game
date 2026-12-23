# swerte-game
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SWERTE GAME - Demo</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101827;color:white;font-family:Arial,sans-serif}
button{background:#0d9488;color:white;border:0;padding:11px 13px;border-radius:7px;cursor:pointer;margin:3px}
button:disabled{opacity:.5}
input,select{width:100%;padding:12px;margin:7px 0;border-radius:6px;border:1px solid #64748b;background:#26364b;color:white}
.login{max-width:390px;margin:35px auto;background:#1e293b;padding:25px;border-radius:12px;text-align:center}
#app{display:none}
header{background:#0f766e;padding:14px;display:flex;justify-content:space-between;align-items:center}
header h2{margin:0;font-size:20px}
.layout{display:flex;min-height:90vh}
nav{width:205px;background:#1e293b;padding:10px}
nav button{width:100%;background:#334155;text-align:left;margin:4px 0}
main{flex:1;padding:15px;min-width:0}
.page{display:none}
.page.active{display:block}
.card{background:#26364b;padding:16px;border-radius:9px;margin:10px 0}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:10px}
.value{font-size:27px;color:#2dd4bf;font-weight:bold}
.small{font-size:12px;color:#cbd5e1}
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;background:#26364b;min-width:520px}
td,th{padding:10px;border-bottom:1px solid #475569;text-align:left}
.danger{background:#b91c1c}
.secondary{background:#475569}
.full{width:100%}
.number-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
.number-grid button{background:#334155;font-size:20px;padding:15px}
.slots{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.slot{background:#172235;border:2px solid #64748b;padding:10px;text-align:center;border-radius:9px}
.slot.active{border-color:#2dd4bf}
.digit{font-size:28px;font-weight:bold;color:#2dd4bf}
.referral-box{background:#172235;border:1px solid #0d9488;padding:12px;border-radius:8px;overflow-wrap:anywhere}
.pill{display:inline-block;background:#164e63;padding:5px 9px;border-radius:20px;font-size:12px}
@media(max-width:650px){
.layout{display:block}
nav{width:100%;display:grid;grid-template-columns:repeat(2,1fr)}
nav button{text-align:center;font-size:12px}
main{padding:9px}
header h2{font-size:17px}
}
</style>
</head>
<body>

<div class="login" id="login">
<h1>🍀 SWERTE GAME</h1>
<p>DEMO SYSTEM LOGIN</p>
<input id="username" placeholder="Username" autocomplete="username">
<input id="password" type="password" placeholder="Password" autocomplete="current-password">
<button class="full" onclick="loginUser()">LOGIN</button>
<p id="loginError"></p>
<hr>
<h3>CREATE ACCOUNT</h3>
<input id="regName" placeholder="Full name">
<input id="regUsername" placeholder="Choose username">
<input id="regPassword" type="password" placeholder="Choose password (min. 4 characters)">
<input id="regCode" placeholder="Referral code (optional)">
<button class="full secondary" onclick="registerFromReferral()">CREATE ACCOUNT</button>
</div>

<div id="app">
<header>
<div>
<h2>🍀 SWERTE GAME</h2>
<span id="headerUser" class="small"></span>
</div>
<button class="danger" onclick="logout()">LOGOUT</button>
</header>

<div class="layout">
<nav>
<button onclick="showPage('overview')">🏠 Dashboard</button>
<button onclick="showPage('accounts')">👥 My Accounts</button>
<button onclick="showPage('referral')">🔗 Referral Link</button>
<button onclick="showPage('games')">🎮 Number Puzzles</button>
<button onclick="showPage('myentries')">📋 My Entries</button>
<button onclick="showPage('results')">🏆 Demo Results</button>
<button onclick="showPage('profile')">⚙️ My Profile</button>
</nav>

<main>
<section id="overview" class="page active">
<h2 id="dashboardTitle">Dashboard</h2>
<div class="cards">
<div class="card"><h3>My Direct Accounts</h3><div class="value" id="childCount">0</div></div>
<div class="card"><h3>Players Under Me</h3><div class="value" id="playerCount">0</div></div>
<div class="card"><h3>My Demo Entries</h3><div class="value" id="entryCount">0</div></div>
<div class="card"><h3>My Direct Referrals</h3><div class="value" id="referralCount">0</div></div>
</div>
<div class="card">
<h3>Welcome!</h3>
<p id="welcomeText"></p>
</div>
</section>

<section id="accounts" class="page">
<h2 id="accountsTitle">My Accounts</h2>
<div class="card">
<h3 id="createTitle">Create Account</h3>
<input id="newName" placeholder="Full Name">
<input id="newUsername" placeholder="Username">
<input id="newPassword" type="password" placeholder="Temporary Password">
<select id="newRole"></select>
<button onclick="addAccount()">CREATE ACCOUNT</button>
<p class="small" id="createHelp"></p>
</div>
<div class="card">
<h3>Accounts Created / Assigned to Me</h3>
<div class="table-wrap">
<table>
<thead><tr><th>Name</th><th>Username</th><th>Role</th><th>Status</th><th>Action</th></tr></thead>
<tbody id="accountTable"></tbody>
</table>
</div>
</div>
</section>

<section id="referral" class="page">
<h2>🔗 My Referral Link</h2>
<div class="card">
<h3>Your Personal Registration Link</h3>
<div class="referral-box"><b id="myReferralLink"></b></div>
<button class="full" onclick="copyReferral()">COPY REFERRAL LINK</button>
<p>Referral code: <b id="myReferralCode">---</b></p>
<p>Direct referrals: <b id="myReferralCount">0</b></p>
</div>
<div class="card">
<h3>My Referral Accounts</h3>
<div class="table-wrap">
<table>
<thead><tr><th>Name</th><th>Username</th><th>Role</th></tr></thead>
<tbody id="referralTable"></tbody>
</table>
</div>
</div>
</section>

<section id="games" class="page">
<h2>Number Puzzles</h2>
<div class="cards">
<div class="card"><h3>🎯 LASTO</h3><p>Arrange 2 digits</p><button class="full" onclick="openGame('Lasto')">OPEN LASTO</button></div>
<div class="card"><h3>🍀 SWERTRES</h3><p>Arrange 3 digits</p><button class="full" onclick="openGame('Swertres')">OPEN SWERTRES</button></div>
<div class="card"><h3>🔢 4D</h3><p>Arrange 4 digits</p><button class="full" onclick="openGame('4D')">OPEN 4D</button></div>
<div class="card"><h3>🎲 EZ2</h3><p>Arrange 2 digits</p><button class="full" onclick="openGame('EZ2')">OPEN EZ2</button></div>
<div class="card"><h3>🎰 PICK THREE</h3><p>Arrange 3 digits</p><button class="full" onclick="openGame('Pick Three')">OPEN PICK THREE</button></div>
</div>
</section>

<section id="gamePage" class="page">
<h2 id="gameTitle">NUMBER PUZZLE</h2>
<button class="secondary" onclick="showPage('games')">⬅ BACK</button>
<div class="card">
<h3>NUMBER SELECTOR</h3>
<p class="small" id="gameInstruction"></p>
<div class="slots" id="slots"></div>
<p id="numberMessage" class="small"></p>
<div class="number-grid" id="numberGrid"></div>
<button class="full secondary" onclick="clearNumbers()">CLEAR NUMBER</button>
<div class="value" id="selectedNumber">--</div>
<button class="full" onclick="submitDemo()">SAVE PUZZLE ENTRY</button>
</div>
</section>

<section id="myentries" class="page">
<h2>My Puzzle Entries</h2>
<div class="card">
<div class="table-wrap">
<table>
<thead><tr><th>Date</th><th>Game</th><th>Number</th></tr></thead>
<tbody id="entryTable"></tbody>
</table>
</div>
</div>
</section>

<section id="results" class="page">
<h2>Demo Results</h2>
<div class="card" id="postResultCard">
<h3>Post Demo Result</h3>
<select id="gameName">
<option>Lasto</option><option>Swertres</option><option>4D</option><option>EZ2</option><option>Pick Three</option>
</select>
<input id="winningNumber" placeholder="Result number" inputmode="numeric">
<input id="drawDate" type="date">
<button onclick="addResult()">POST DEMO RESULT</button>
</div>
<div class="card">
<h3>Latest Results</h3>
<div id="latestResults">No results yet.</div>
</div>
</section>

<section id="profile" class="page">
<h2>My Profile</h2>
<div class="card">
<p>Name: <b id="profileName"></b></p>
<p>Username: <b id="profileUsername"></b></p>
<p>Role: <b id="profileRole"></b></p>
<p>Referral code: <b id="profileCode"></b></p>
<p>Account status: <span class="pill">Active</span></p>
</div>
</section>
</main>
</div>
</div>

<script>
const KEY='swerteDemoReferralV2';
const ROLE_ORDER=['Admin','General Coordinator','Coordinator','Agent','Player'];
let db=loadDB(),current=null,currentGame='',digits=[],requiredDigits=0;

function loadDB(){
 try{
 const d=JSON.parse(localStorage.getItem(KEY));
 if(d&&Array.isArray(d.users))return d;
 }catch(e){}
 return {users:[],entries:[],results:[]};
}
function save(){
 localStorage.setItem(KEY,JSON.stringify(db));
}
function hashPassword(p){
 let h=2166136261;
 for(let i=0;i<p.length;i++){
 h^=p.charCodeAt(i);
 h=Math.imul(h,16777619);
 }
 return 'demo-'+(h>>>0).toString(16);
}
function esc(v){
 return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function makeCode(){
 return 'SG'+Math.random().toString(36).slice(2,8).toUpperCase();
}
function findByCode(code){
 return db.users.find(u=>u.referralCode===String(code||'').trim().toUpperCase()&&u.active);
}
function initialize(){
 if(!db.users.length){
 db.users.push({
 id:'admin-root',name:'Administrator',username:'admin',
 passwordHash:hashPassword('1234'),role:'Admin',
 parentId:null,referralCode:'ADMINROOT',active:true
 });
 save();
 }
 const code=new URLSearchParams(location.search).get('ref');
 if(code)document.getElementById('regCode').value=code;
}
function loginUser(){
 const u=document.getElementById('username').value.trim().toLowerCase();
 const p=hashPassword(document.getElementById('password').value);
 const found=db.users.find(x=>x.username.toLowerCase()===u&&x.passwordHash===p&&x.active);
 if(!found){
 document.getElementById('loginError').textContent='Incorrect login or inactive account.';
 return;
 }
 current=found;
 document.getElementById('login').style.display='none';
 document.getElementById('app').style.display='block';
 setupRole();
 refresh();
 showPage('overview');
}
function logout(){
 current=null;
 document.getElementById('app').style.display='none';
 document.getElementById('login').style.display='block';
 document.getElementById('password').value='';
}
function childrenOf(id){
 return db.users.filter(u=>u.parentId===id);
}
function descendants(id){
 let out=[];
 for(const c of childrenOf(id))out.push(c,...descendants(c.id));
 return out;
}
function allowedRoles(){
 if(current.role==='Admin')return ['General Coordinator'];
 if(current.role==='General Coordinator')return ['Coordinator'];
 if(current.role==='Coordinator')return ['Agent'];
 if(current.role==='Agent')return ['Player'];
 return [];
}
function setupRole(){
 document.getElementById('headerUser').textContent=current.name+' · '+current.role;
 document.getElementById('dashboardTitle').textContent=current.role+' Dashboard';
 document.getElementById('accountsTitle').textContent=current.role==='Admin'?'General Coordinators':'My '+(allowedRoles()[0]||'Accounts');
 document.getElementById('createTitle').textContent=allowedRoles().length?'Create '+allowedRoles()[0]:'Account Management';
 const sel=document.getElementById('newRole');
 sel.innerHTML=allowedRoles().map(r=>`<option>${esc(r)}</option>`).join('');
 document.getElementById('createHelp').textContent=allowedRoles().length?'You can create only the next level in the account hierarchy.':'No account creation permission for this role.';
 ['newName','newUsername','newPassword'].forEach(id=>document.getElementById(id).disabled=!allowedRoles().length);
 document.querySelector('#accounts .card button').disabled=!allowedRoles().length;
 document.getElementById('postResultCard').style.display=current.role==='Admin'?'block':'none';
 document.getElementById('profileName').textContent=current.name;
 document.getElementById('profileUsername').textContent=current.username;
 document.getElementById('profileRole').textContent=current.role;
 document.getElementById('profileCode').textContent=current.referralCode||'—';
}
function showPage(id){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 refresh();
}
function addAccount(){
 const roles=allowedRoles();
 if(!roles.length)return;
 const name=document.getElementById('newName').value.trim();
 const username=document.getElementById('newUsername').value.trim();
 const password=document.getElementById('newPassword').value;
 const role=document.getElementById('newRole').value;
 if(!name||!username||!password){alert('Complete all account fields.');return}
 if(password.length<4){alert('Password must be at least 4 characters.');return}
 if(!roles.includes(role)){alert('You cannot create that role.');return}
 if(db.users.some(u=>u.username.toLowerCase()===username.toLowerCase())){alert('Username already exists.');return}
 db.users.push({
 id:'u-'+Date.now()+'-'+Math.random().toString(36).slice(2,7),
 name,username,passwordHash:hashPassword(password),role,
 parentId:current.id,referralCode:makeCode(),active:true
 });
 save();
 ['newName','newUsername','newPassword'].forEach(id=>document.getElementById(id).value='');
 refresh();
 alert(role+' demo account created.');
}
function registerFromReferral(){
 const name=document.getElementById('regName').value.trim();
 const username=document.getElementById('regUsername').value.trim();
 const password=document.getElementById('regPassword').value;
 const code=document.getElementById('regCode').value.trim();
 if(!name||!username||!password){alert('Complete all registration fields.');return}
 if(password.length<4){alert('Password must be at least 4 characters.');return}
 if(db.users.some(u=>u.username.toLowerCase()===username.toLowerCase())){alert('Username already exists.');return}
 let parent=findByCode(code);
 if(code&&!parent){alert('Referral code not found or inactive.');return}
 const user={
 id:'u-'+Date.now()+'-'+Math.random().toString(36).slice(2,7),
 name,username,passwordHash:hashPassword(password),role:'Player',
 parentId:parent?parent.id:null,referralCode:makeCode(),active:true
 };
 db.users.push(user);
 save();
 ['regName','regUsername','regPassword','regCode'].forEach(id=>document.getElementById(id).value='');
 alert('Account created. You may now log in.');
}
function copyReferral(){
 const link=document.getElementById('myReferralLink').textContent;
 if(navigator.clipboard&&navigator.clipboard.writeText){
 navigator.clipboard.writeText(link).then(()=>alert('Referral link copied.')).catch(()=>prompt('Copy this link:',link));
 }else prompt('Copy this link:',link);
}
function toggleAccount(id){
 const u=db.users.find(x=>x.id===id);
 if(!u||u.parentId!==current.id)return;
 u.active=!u.active;
 save();
 refresh();
}
function deleteAccount(id){
 const u=db.users.find(x=>x.id===id);
 if(!u||u.parentId!==current.id)return;
 if(descendants(id).length){alert('This account has accounts under it. Disable it instead.');return}
 if(confirm('Delete this demo account?')){
 db.users=db.users.filter(x=>x.id!==id);
 save();
 refresh();
 }
}
function refresh(){
 if(!current)return;
 const kids=childrenOf(current.id);
 const under=descendants(current.id);
 const ownEntries=db.entries.filter(e=>e.userId===current.id);
 document.getElementById('childCount').textContent=kids.length;
 document.getElementById('playerCount').textContent=under.filter(x=>x.role==='Player').length;
 document.getElementById('entryCount').textContent=ownEntries.length;
 document.getElementById('referralCount').textContent=kids.length;
 document.getElementById('welcomeText').textContent='Signed in as '+current.name+'.';
 document.getElementById('accountTable').innerHTML=kids.map(u=>`<tr>
 <td>${esc(u.name)}</td><td>${esc(u.username)}</td><td>${esc(u.role)}</td>
 <td>${u.active?'Active':'Disabled'}</td>
 <td><button class="secondary" onclick="toggleAccount('${u.id}')">${u.active?'Disable':'Enable'}</button>
 <button class="danger" onclick="deleteAccount('${u.id}')">Delete</button></td>
 </tr>`).join('')||'<tr><td colspan="5">No accounts created yet.</td></tr>';
 document.getElementById('entryTable').innerHTML=ownEntries.map(e=>`<tr><td>${esc(e.date)}</td><td>${esc(e.game)}</td><td>${esc(e.number)}</td></tr>`).join('')||'<tr><td colspan="3">No puzzle entries yet.</td></tr>';
 document.getElementById('latestResults').innerHTML=db.results.slice(0,8).map(r=>`<div class="card"><b>${esc(r.game)}</b><div class="value">${esc(r.number)}</div><p>${esc(r.date)}</p></div>`).join('')||'No results yet.';
 const link=location.href.split('?')[0]+'?ref='+encodeURIComponent(current.referralCode||'');
 document.getElementById('myReferralLink').textContent=link;
 document.getElementById('myReferralCode').textContent=current.referralCode||'—';
 document.getElementById('myReferralCount').textContent=kids.length;
 document.getElementById('referralTable').innerHTML=kids.map(u=>`<tr><td>${esc(u.name)}</td><td>${esc(u.username)}</td><td>${esc(u.role)}</td></tr>`).join('')||'<tr><td colspan="3">No referrals yet.</td></tr>';
}
function openGame(game){
 currentGame=game;
 requiredDigits=game==='Lasto'||game==='EZ2'?2:(game==='Swertres'||game==='Pick Three'?3:4);
 digits=[];
 document.getElementById('gameTitle').textContent=game.toUpperCase()+' NUMBER PUZZLE';
 document.getElementById('gameInstruction').textContent='Choose '+requiredDigits+' digits from 0 to 9. Puzzle only.';
 buildSelector();
 updateNumbers();
 showPage('gamePage');
}
function buildSelector(){
 const slots=document.getElementById('slots');
 slots.innerHTML='';
 for(let i=0;i<requiredDigits;i++){
 const s=document.createElement('div');
 s.className='slot';
 s.id='slot'+i;
 s.innerHTML='<p>DIGIT '+(i+1)+'</p><div class="digit" id="digit'+i+'">_</div>';
 slots.appendChild(s);
 }
 const grid=document.getElementById('numberGrid');
 grid.innerHTML='';
 for(let i=0;i<=9;i++){
 const b=document.createElement('button');
 b.textContent=i;
 b.onclick=()=>chooseDigit(i);
 grid.appendChild(b);
 }
}
function chooseDigit(n){
 if(digits.length<requiredDigits)digits.push(String(n));
 else digits=[String(n)];
 updateNumbers();
}
function updateNumbers(){
 for(let i=0;i<requiredDigits;i++){
 document.getElementById('digit'+i).textContent=digits[i]??'_';
 document.getElementById('slot'+i).classList.toggle('active',i===digits.length&&digits.length<requiredDigits);
 }
 document.getElementById('selectedNumber').textContent=digits.length?digits.join(''):'--';
 document.getElementById('numberMessage').textContent=digits.length+'/'+requiredDigits+' digits selected';
}
function clearNumbers(){
 digits=[];
 updateNumbers();
}
function submitDemo(){
 if(digits.length!==requiredDigits){alert('Select '+requiredDigits+' digits first.');return}
 db.entries.unshift({userId:current.id,game:currentGame,number:digits.join(''),date:new Date().toLocaleString()});
 save();
 digits=[];
 updateNumbers();
 refresh();
 alert('Puzzle entry saved.');
}
function addResult(){
 if(current.role!=='Admin')return;
 const game=document.getElementById('gameName').value;
 const number=document.getElementById('winningNumber').value.trim();
 const date=document.getElementById('drawDate').value;
 const lengths={'Lasto':2,'EZ2':2,'Swertres':3,'Pick Three':3,'4D':4};
 if(!/^[0-9]+$/.test(number)||number.length!==lengths[game]||!date){
 alert('Enter a valid result number and date.');
 return;
 }
 db.results.unshift({game,number,date});
 save();
 document.getElementById('winningNumber').value='';
 refresh();
 alert('Demo result posted.');
}
initialize();
</script>
</body>
</html>
