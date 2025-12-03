<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Benzeri Soru Sistemi</title>
<style>
body { font-family: Arial; background:#f2f2f2; margin:0; padding:20px; }
#app { max-width:700px; margin:auto; }
.card { background:#fff; padding:20px; border-radius:10px; margin-bottom:20px; }
input, select { width:100%; padding:10px; margin:5px 0; border-radius:6px; border:1px solid #aaa; }
button { padding:10px 15px; border:none; background:#007bff; color:#fff; border-radius:6px; cursor:pointer; margin-top:5px; }
.hidden { display:none; }
pre { white-space: pre-wrap; background:#eee; padding:10px; border-radius:6px; }
.adminBox { background:#ffe6c7; padding:10px; border-radius:6px; margin-top:10px; }
</style>
</head>
<body>
<div id="app">

<!-- Giriş - Kayıt -->
<div id="authCard" class="card">
  <h2>Kayıt / Giriş</h2>
  <input id="username" placeholder="Kullanıcı Adı">
  <input type="password" id="password" placeholder="Şifre">
  <div>
    <button onclick="register()">Kayıt Ol</button>
    <button onclick="login()">Giriş Yap</button>
  </div>
  <p id="authMsg" style="color:red;"></p>
</div>

<!-- Ana Sayfa -->
<div id="homeCard" class="card hidden">
  <h2>Hoşgeldin <span id="userText"></span></h2>

  <!-- Admin Panel -->
  <div id="adminPanel" class="adminBox hidden">
    <h3>👑 Admin Paneli</h3>
    <p>Bu panel sadece adminlerde görünür.</p>
    <div id="userList"></div>
  </div>

  <label>Ders</label>
  <select id="dersSelect">
    <option value="Matematik">Matematik</option>
    <option value="Fen">Fen</option>
    <option value="Tarih">Tarih</option>
    <option value="Coğrafya">Coğrafya</option>
  </select>

  <label>Konu</label>
  <select id="konuSelect">
    <option value="Konu 1">Konu 1</option>
    <option value="Konu 2">Konu 2</option>
  </select>

  <button onclick="generateQuestion()">Soru Üret</button>
  <pre id="questionOutput" class="hidden"></pre>

  <button onclick="logout()" style="background:red;">Çıkış Yap</button>
</div>

</div>

<script>
// ---------- VERİ TABANI ----------
let users = JSON.parse(localStorage.getItem('users')||'[]');

// Varsayılan 2 admin kullanıcı
const defaultAdmins = [
  { username:"LATIF_ARVAS", password:"arvas1453", role:"ADMIN" },
  { username:"RONAS_YUSUF", password:"rns*2013", role:"ADMIN" }
];

// Adminler yoksa ekle
defaultAdmins.forEach(admin=>{
  if(!users.some(u=>u.username===admin.username)){
    users.push(admin);
  }
});

saveUsers();
let currentUser = null;

function saveUsers(){ localStorage.setItem('users', JSON.stringify(users)); }

// ---------- KAYIT ----------
function register(){
  const u = username.value.trim();
  const p = password.value.trim();
  const msg = document.getElementById('authMsg');
  msg.textContent = '';

  if(!u || !p){ msg.textContent='Boş alan bırakılamaz!'; return; }
  if(users.some(x=>x.username===u)){ msg.textContent='Bu kullanıcı var!'; return; }

  users.push({username:u, password:p, role:"USER"});
  saveUsers();
  msg.style.color='green';
  msg.textContent='Kayıt başarılı!';
}

// ---------- GİRİŞ ----------
function login(){
  const u = username.value.trim();
  const p = password.value.trim();
  const msg = document.getElementById('authMsg');

  const user = users.find(x=>x.username===u && x.password===p);
  if(!user){ msg.textContent='Hatalı giriş!'; return; }

  currentUser = user;
  localStorage.setItem("currentUser", JSON.stringify(user));
  showHome();
}

// ---------- ANA SAYFA ----------
function showHome(){
  authCard.classList.add('hidden');
  homeCard.classList.remove('hidden');
  userText.textContent = currentUser.username;

  // Admin panel göster
  if(currentUser.role === "ADMIN"){
    adminPanel.classList.remove('hidden');
    showUserList();
  }
  else adminPanel.classList.add('hidden');
}

// Admin kullanıcı listesi
function showUserList(){
  let html = "<b>Kayıtlı kullanıcılar:</b><br><br>";
  users.forEach(u=>{
    html += `${u.username} — <i>${u.role}</i><br>`;
  });
  userList.innerHTML = html;
}

// ---------- SORU ÜRET ----------
const wikiQuestions = {
  "Matematik":[
    {q:"5 + 7 kaçtır?", options:["10","11","12","13"], answer:"12"},
    {q:"Bir dik üçgenin dik açıları toplamı kaçtır?", options:["45","90","180","60"], answer:"90"}
  ],
  "Fen":[
    {q:"Su kaç derecede kaynar?", options:["50°C","75°C","100°C","125°C"], answer:"100°C"},
    {q:"Dünya hangi gezegenin yörüngesinde döner?", options:["Güneş","Mars","Ay","Venüs"], answer:"Güneş"}
  ],
  "Tarih":[
    {q:"İstanbul'un fethi hangi yıldır?", options:["1453","1492","1300","1600"], answer:"1453"},
    {q:"Cumhuriyet hangi yıl ilan edildi?", options:["1923","1918","1930","1945"], answer:"1923"}
  ],
  "Coğrafya":[
    {q:"Dünyanın en büyük okyanusu?", options:["Atlantik","Hint","Pasifik","Arktik"], answer:"Pasifik"},
    {q:"Nil nehri hangi kıtadadır?", options:["Asya","Afrika","Avrupa","Amerika"], answer:"Afrika"}
  ]
};

function generateQuestion(){
  const ders = dersSelect.value;
  const list = wikiQuestions[ders];
  const s = list[Math.floor(Math.random()*list.length)];

  let txt = `Ders: ${ders}\n\nSoru: ${s.q}\n\n`;
  s.options.forEach((o,i)=> txt += `${String.fromCharCode(65+i)}) ${o}\n`);

  questionOutput.textContent = txt;
  questionOutput.classList.remove("hidden");
}

// ---------- ÇIKIŞ ----------
function logout(){
  localStorage.removeItem("currentUser");
  location.reload();
}

// Otomatik giriş kontrolü
window.onload = ()=>{
  const saved = JSON.parse(localStorage.getItem('currentUser'));
  if(saved){ currentUser = saved; showHome(); }
};
</script>

</body>
</html>
