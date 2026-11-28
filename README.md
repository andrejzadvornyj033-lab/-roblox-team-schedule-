
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROBLOX TEAM SCHEDULE</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#090d18;color:white;
 font-family:Arial,sans-serif;
}
header{
 padding:22px 16px;
 background:#111a30;
 border-bottom:1px solid #293453;
}
.logo{font-size:22px;font-weight:bold;color:#a78bfa}
header p{color:#9ca3af;font-size:12px}
main{max-width:1000px;margin:auto;padding:18px}
.card{
 background:#131c31;border:1px solid #293653;
 border-radius:14px;padding:16px;margin-bottom:16px;
}
h2{font-size:19px}
button{
 background:#7653dc;color:white;border:0;
 padding:12px 16px;border-radius:9px;
 font-weight:bold;cursor:pointer;margin:4px;
}
button.secondary{background:#27334d}
button.danger{background:#a33c52}
input,select{
 width:100%;padding:12px;margin:7px 0;
 border-radius:8px;border:1px solid #35425e;
 background:#0b1222;color:white;
}
table{width:100%;border-collapse:collapse;min-width:620px}
th,td{padding:12px 9px;border-bottom:1px solid #293653;text-align:center}
th{color:#b9a5ff;font-size:12px}
td{font-size:13px}
.table-wrap{overflow-x:auto}
.status{color:#86efac}
.off{color:#fca5a5}
.rest{color:#fcd34d}
.muted{color:#9ca3af;font-size:13px}
.actions{display:flex;flex-wrap:wrap;gap:5px}
.hidden{display:none}
footer{text-align:center;color:#65718b;padding:25px;font-size:12px}
</style>
</head>
<body>

<header>
 <div class="logo">ROBLOX TEAM SCHEDULE</div>
 <p>DEVELOPMENT TEAM • WORK SCHEDULE</p>
</header>

<main>
 <div class="card">
  <h2>📅 График разработчиков</h2>
  <p class="muted">Расписание работы команды на неделю</p>
  <div class="table-wrap">
   <table>
    <thead>
     <tr>
      <th>Разработчик</th>
      <th>Пн</th><th>Вт</th><th>Ср</th>
      <th>Чт</th><th>Пт</th><th>Сб</th><th>Вс</th>
     </tr>
    </thead>
    <tbody id="schedule"></tbody>
   </table>
  </div>
 </div>

 <div class="card">
  <h2>👥 Команда</h2>
  <div id="team"></div>
 </div>

 <div class="card">
  <h2>🔐 Администратор</h2>
  <button onclick="login()" id="loginBtn">Войти в панель</button>
  <div id="admin" class="hidden">
   <h3>Управление командой</h3>
   <input id="newName" placeholder="Ник Roblox">
   <input id="newRole" placeholder="Должность">
   <button onclick="addDeveloper()">+ Добавить разработчика</button>
   <div id="adminList"></div>
   <button class="danger" onclick="logout()">Выйти из панели</button>
  </div>
 </div>
</main>

<footer>ROBLOX TEAM SCHEDULE © 2026</footer>

<script>
const ADMIN_PASSWORD = "CHANGE_ME";

const days = ["Пн","Вт","Ср","Чт","Пт","Сб","Вс"];

let developers = JSON.parse(
 localStorage.getItem("robloxDevelopers") || "[]"
);

if(!developers.length){
 developers = [{
  id:1,
  name:"ScriptMaster",
  role:"Scripter",
  schedule:["15:00-18:00","15:00-18:00","Выходной",
  "15:00-18:00","15:00-18:00","Выходной","Выходной"]
 }];
}

function save(){
 localStorage.setItem(
  "robloxDevelopers",
  JSON.stringify(developers)
 );
 render();
}

function render(){
 const tbody=document.getElementById("schedule");
 const team=document.getElementById("team");
 const list=document.getElementById("adminList");

 tbody.innerHTML="";
 team.innerHTML="";
 list.innerHTML="";

 developers.forEach((dev,index)=>{
  const tr=document.createElement("tr");

  const name=document.createElement("td");
  name.textContent=dev.name;
  tr.appendChild(name);

  dev.schedule.forEach(time=>{
   const td=document.createElement("td");
   td.textContent=time;
   td.className=time==="Выходной"?"off":"status";
   tr.appendChild(td);
  });

  tbody.appendChild(tr);

  const item=document.createElement("p");
  item.textContent="👤 "+dev.name+" — "+dev.role;
  team.appendChild(item);

  const adminItem=document.createElement("div");
  adminItem.className="card";

  const title=document.createElement("b");
  title.textContent=dev.name+" ("+dev.role+")";
  adminItem.appendChild(title);

  const edit=document.createElement("button");
  edit.textContent="Изменить график";
  edit.onclick=()=>editSchedule(index);
  adminItem.appendChild(edit);

  const remove=document.createElement("button");
  remove.textContent="Удалить";
  remove.className="danger";
  remove.onclick=()=>{
   if(confirm("Удалить разработчика?")){
    developers.splice(index,1);
    save();
   }
  };
  adminItem.appendChild(remove);

  list.appendChild(adminItem);
 });
}

function login(){
 const pass=prompt("Пароль администратора:");
 if(pass===null)return;

 if(pass===ADMIN_PASSWORD){
  document.getElementById("admin").classList.remove("hidden");
  document.getElementById("loginBtn").classList.add("hidden");
  alert("Добро пожаловать!");
 }else{
  alert("Неверный пароль!");
 }
}

function logout(){
 document.getElementById("admin").classList.add("hidden");
 document.getElementById("loginBtn").classList.remove("hidden");
}

function addDeveloper(){
 const name=document.getElementById("newName").value.trim();
 const role=document.getElementById("newRole").value.trim();

 if(!name||!role){
  alert("Заполни все поля!");
  return;
 }

 developers.push({
  id:Date.now(),
  name:name,
  role:role,
  schedule:Array(7).fill("Выходной")
 });

 document.getElementById("newName").value="";
 document.getElementById("newRole").value="";
 save();
}

function editSchedule(index){
 const dev=developers[index];
 const day=prompt(
  "Выбери день:\n"+
  days.map((d,i)=>(i+1)+". "+d).join("\n")
 );

 const number=Number(day)-1;
 if(!Number.isInteger(number)||number<0||number>6)return;

 const time=prompt(
  "Введи время, например 15:00-18:00\n"+
  "Или напиши: Выходной / Отдыхает"
 );

 if(time===null||!time.trim())return;

 dev.schedule[number]=time.trim();
 save();
}

render();
</script>
</body>
</html>
