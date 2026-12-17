

<!doctype html>

<html lang="ja">

<head>

<meta charset="utf-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<meta name="theme-color" content="#101827">

<title>Bloxd Code Studio v2.0</title>

<style>

:root{color-scheme:dark;--bg:#0d1421;--panel:#151f30;--line:#2a3a53;--text:#edf3ff;--muted:#9aabc4;--blue:#69a7ff;--green:#70d6a0;--red:#ff8585}

*{box-sizing:border-box}

body{margin:0;background:var(--bg);color:var(--text);font:14px/1.5 system-ui,sans-serif}

button,input,textarea,select{font:inherit}

button{cursor:pointer;border:1px solid var(--line);background:#22324b;color:var(--text);border-radius:9px;padding:9px 12px}

button:hover{border-color:var(--blue)}

.primary{background:#2866b5;border-color:#397fd5}

.danger{background:#42252d}

header{height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 20px;border-bottom:1px solid var(--line);background:#111b2b;position:sticky;top:0;z-index:5}

.brand{font-weight:750;font-size:17px}

.layout{display:grid;grid-template-columns:220px minmax(0,1fr);min-height:calc(100vh - 64px)}

aside{border-right:1px solid var(--line);padding:16px 12px;background:#111a29}

.navlabel{font-size:11px;color:#788ba8;font-weight:700;padding:12px 10px 6px}

.nav{width:100%;display:block;text-align:left;background:transparent;border-color:transparent;margin:2px 0}

.nav.active{background:#203552;border-color:#34577f}

main{padding:20px;max-width:1500px;width:100%;margin:auto;min-width:0}

.page{display:none}.page.active{display:block}

.welcome{margin-bottom:18px}.welcome h1{font-size:24px;margin:0 0 4px}

.muted,p{color:var(--muted)}

.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}

.card{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:16px;min-width:0}

.card h2,.card h3{margin:0 0 10px}

.field,textarea{width:100%;background:#0d1726;border:1px solid var(--line);color:var(--text);border-radius:9px;padding:10px}

textarea{resize:vertical;min-height:240px;font:13px/1.6 monospace}

.row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}

.between{justify-content:space-between}

.editor-layout{display:grid;grid-template-columns:minmax(0,1fr) 260px;gap:14px}

.result{white-space:pre-wrap;background:#0b1523;border:1px solid var(--line);border-radius:9px;padding:12px;overflow-wrap:anywhere;margin-top:10px}

.result.ok{border-color:#347a5b}.result.err{border-color:#8a4545;color:#ffc0c0}

.notice{border:1px solid #67532c;background:#302819;color:#f5d99c;padding:12px;border-radius:10px;margin:12px 0}

.project-list{display:grid;gap:8px}

.project{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:11px;background:#111c2c;border:1px solid var(--line);border-radius:9px}

label{display:block;color:var(--muted);font-size:12px;margin:10px 0 5px}

.apiitem{padding:12px;border:1px solid var(--line);border-radius:9px;margin-top:8px}

a{color:#9ec6ff}

.template{width:100%;text-align:left;margin:4px 0}

footer{padding:24px 0;color:var(--muted);font-size:12px}

@media(max-width:850px){

.layout{grid-template-columns:1fr}

aside{display:flex;overflow:auto;border-right:0;border-bottom:1px solid var(--line);padding:8px;gap:4px}

.navlabel{display:none}.nav{white-space:nowrap;width:auto}

.editor-layout{grid-template-columns:1fr}

}

@media(max-width:560px){

header{padding:0 10px}.brand{font-size:14px}

main{padding:12px}.grid{grid-template-columns:1fr}

}

</style>

</head>

<body>

<header>

  <div class="brand">🅱 Bloxd Code Studio <span class="muted">v2.0</span></div>

  <div class="row">

    <button id="newProject">＋ 新規</button>

    <button class="primary" id="headerSave">保存</button>

  </div>

</header>

<div class="layout">

<aside>

  <div class="navlabel">WORKSPACE</div>

  <button class="nav active" data-page="home">⌂ ホーム</button>

  <button class="nav" data-page="editor">⌘ コードエディター</button>

  <button class="nav" data-page="builder">✦ 文章からコード生成</button>

  <button class="nav" data-page="api">⌕ API辞典</button>

  <button class="nav" data-page="templates">▤ テンプレート</button>

  <div class="navlabel">PROJECT</div>

  <button class="nav" data-page="projects">▣ 保存したプロジェクト</button>

</aside>

<main>

<section class="page active" id="page-home">

  <div class="welcome">

    <h1>開発ワークスペース</h1>

    <p>Bloxd.ioのコードを作成・編集・管理できます。</p>

  </div>

  <div class="grid">

    <div class="card">

      <h3>✦ 文章からコード生成</h3>

      <p>日本語の指示を解析してコードを組み立てます。</p>

      <button class="primary" data-goto="builder">開く</button>

    </div>

    <div class="card">

      <h3>⌘ コードエディター</h3>

      <p>コード編集・構文チェック・コピー・ダウンロード。</p>

      <button data-goto="editor">開く</button>

    </div>

    <div class="card">

      <h3>⌕ API辞典</h3>

      <p>Bloxd公式APIの仕様を確認できます。</p>

      <button data-goto="api">開く</button>

    </div>

    <div class="card">

      <h3>▤ テンプレート</h3>

      <p>基本コードをすぐに利用できます。</p>

      <button data-goto="templates">開く</button>

    </div>

  </div>

  <div class="card" style="margin-top:14px">

    <h3>最近のプロジェクト</h3>

    <div id="recentProjects" class="project-list"></div>

  </div>

  <div class="notice">

    このサイトはAIを使用しません。文章解析とコードテンプレートによってコードを生成します。

  </div>

</section>

<section class="page" id="page-builder">

  <div class="welcome">

    <h1>文章からコード生成</h1>

    <p>作りたい機能を日本語で入力してください。</p>

  </div>

  <div class="card">

    <label>作りたい機能</label>

    <textarea id="taskInput" style="min-height:150px;font-family:inherit"

      placeholder="例：プレイヤーがワールドに参加したら、こんにちは！とメッセージを送ってください。"></textarea>

    <div class="row" style="margin-top:12px">

      <button class="primary" id="generateCode">コードを生成</button>

      <button id="clearTask">クリア</button>

    </div>

    <div id="analysisResult" class="result">ここに解析結果が表示されます。</div>

    <label>生成されたコード</label>

    <textarea id="generatedCode" style="min-height:260px" spellcheck="false"></textarea>

    <div class="row" style="margin-top:10px">

      <button class="primary" id="useGenerated">エディターに送る</button>

      <button id="copyGenerated">コピー</button>

    </div>

  </div>

  <div class="card" style="margin-top:14px">

    <h3>対応している指示の例</h3>

    <button class="template example">プレイヤーが参加したら、ようこそ！と表示する</button>

    <button class="template example">プレイヤーが参加したら、Yellow Kartを出現させて乗せる</button>

    <button class="template example">プレイヤーがチャットしたときに処理する</button>

    <button class="template example">一定時間ごとに処理を実行する</button>

  </div>

</section>

<section class="page" id="page-editor">

  <div class="welcome">

    <h1>コードエディター</h1>

    <p>Bloxd World Code / Code Block向けJavaScript</p>

  </div>

  <div class="row between">

    <input class="field" id="projectName" value="新しいプロジェクト" style="max-width:240px">

    <div class="row">

      <button id="checkCode">構文チェック</button>

      <button id="copyCode" class="primary">コピー</button>

      <button id="downloadCode">.js保存</button>

    </div>

  </div>

  <div class="editor-layout" style="margin-top:12px">

    <div>

      <textarea id="codeEditor" spellcheck="false">// Bloxd World Code

onPlayerJoin = (playerId) => {

    api.sendMessage(playerId, "Hello, Bloxd!");

};</textarea>

      <div class="row between muted">

        <span id="lineCount">行数: 4</span>

        <span id="charCount">文字数: 0</span>

      </div>

      <div id="checkResult" class="result">構文チェック結果がここに表示されます。</div>

    </div>

    <div class="card">

      <h3>クイック操作</h3>

      <button class="template" data-insert="join">プレイヤー参加</button>

      <button class="template" data-insert="chat">チャットイベント</button>

      <button class="template" data-insert="tick">定期処理</button>

      <button class="template" data-insert="message">メッセージ送信</button>

      <label>メモ</label>

      <textarea id="projectNotes" style="min-height:100px;font-family:inherit"></textarea>

      <button id="saveProject" class="primary" style="width:100%;margin-top:10px">保存</button>

    </div>

  </div>

</section>

<section class="page" id="page-api">

  <div class="welcome">

    <h1>Bloxd API辞典</h1>

    <p>公式ドキュメントを検索できます。</p>

  </div>

  <div class="card">

    <div class="row">

      <input id="apiSearch" class="field" placeholder="getPosition / setBlock / onPlayerJoin">

      <button class="primary" id="apiSearchBtn">検索</button>

    </div>

    <div class="apiitem">

      <strong>公式 API Reference</strong>

      <p>apiオブジェクトのメソッド、引数、戻り値。</p>

      <a href="https://bloxd.io/docs/api-reference" target="_blank" rel="noopener">公式API辞典</a>

    </div>

    <div class="apiitem">

      <strong>Callbacks</strong>

      <p>onPlayerJoin、tickなどのイベント。</p>

      <a href="https://bloxd.io/docs/callbacks" target="_blank" rel="noopener">公式Callbacks</a>

    </div>

    <div class="apiitem">

      <strong>GitHub</strong>

      <p>公式API資料のソース。</p>

      <a href="https://github.com/Bloxdy/code-api" target="_blank" rel="noopener">GitHub</a>

    </div>

  </div>

</section>

<section class="page" id="page-templates">

  <div class="welcome"><h1>テンプレート</h1></div>

  <div class="grid">

    <div class="card">

      <h3>プレイヤー参加</h3>

      <p>参加時にメッセージを送信。</p>

      <button data-use="join" class="primary">使用</button>

    </div>

    <div class="card">

      <h3>チャットイベント</h3>

      <p>チャット時の処理。</p>

      <button data-use="chat" class="primary">使用</button>

    </div>

    <div class="card">

      <h3>tickイベント</h3>

      <p>定期的な処理。</p>

      <button data-use="tick" class="primary">使用</button>

    </div>

    <div class="card">

      <h3>メッセージ送信</h3>

      <p>プレイヤーへのメッセージ。</p>

      <button data-use="message" class="primary">使用</button>

    </div>

  </div>

</section>

<section class="page" id="page-projects">

  <div class="welcome"><h1>保存したプロジェクト</h1></div>

  <div class="card">

    <div class="row between">

      <h3>プロジェクト一覧</h3>

      <button id="refreshProjects">更新</button>

    </div>

    <div id="allProjects" class="project-list"></div>

  </div>

</section>

<footer>Bloxd Code Studio v2.0 · 非公式ファン開発ツール</footer>

</main>

</div>

<script>

"use strict";

const $ = id => document.getElementById(id);

const templates = {

 join:`onPlayerJoin = (playerId) => {

    api.sendMessage(playerId, "ワールドへようこそ！");

};`,

 chat:`onPlayerChat = (playerId, message) => {

    // チャット内容に応じた処理

};`,

 tick:`tick = (dt) => {

    // 定期的に実行する処理

};`,

 message:`api.sendMessage(playerId, "こんにちは！");`

};

let currentPage = "home";

function go(page) {

 document.querySelectorAll(".page").forEach(p =>

  p.classList.toggle("active", p.id === "page-" + page)

 );

 document.querySelectorAll(".nav").forEach(n =>

  n.classList.toggle("active", n.dataset.page === page)

 );

 currentPage = page;

 if(page === "projects") renderProjects();

 if(page === "home") renderRecent();

 window.scrollTo(0,0);

}

document.querySelectorAll("[data-page]").forEach(b =>

 b.addEventListener("click", () => go(b.dataset.page))

);

document.querySelectorAll("[data-goto]").forEach(b =>

 b.addEventListener("click", () => go(b.dataset.goto))

);

function updateCounts() {

 const s = $("codeEditor").value;

 $("lineCount").textContent = "行数: " + (s ? s.split("\n").length : 0);

 $("charCount").textContent = "文字数: " + s.length;

}

$("codeEditor").addEventListener("input", updateCounts);

updateCounts();

function insertTemplate(key, replace=false) {

 if(replace || !$("codeEditor").value.trim()) {

  $("codeEditor").value = templates[key];

 } else {

  $("codeEditor").value += "\n\n" + templates[key];

 }

 updateCounts();

 go("editor");

}

document.querySelectorAll("[data-insert]").forEach(b =>

 b.addEventListener("click", () => insertTemplate(b.dataset.insert))

);

document.querySelectorAll("[data-use]").forEach(b =>

 b.addEventListener("click", () => insertTemplate(b.dataset.use,true))

);

// ------------------------------

// 日本語文章解析エンジン

// ------------------------------

function escapeString(s) {

 return s.replace(/\\/g,"\\\\").replace(/"/g,'\\"')

         .replace(/\n/g,"\\n");

}

function parseNaturalLanguage(input) {

 const text = input.trim();

 const lower = text.toLowerCase();

 if(!text) {

  return {code:"",messages:["文章を入力してください。"],ok:false};

 }

 const messages = [];

 let event = "";

 let actions = [];

 // イベントを判定

 if(/参加|入室|ログイン|ワールドに入/.test(text)) {

  event = "join";

 } else if(/チャット|発言|メッセージを送った/.test(text)) {

  event = "chat";

 } else if(/一定時間|毎秒|定期的|時間ごと|tick/.test(lower)) {

  event = "tick";

 } else if(/クリック/.test(text)) {

  messages.push("クリックイベントは、具体的なBloxdコールバック仕様の確認が必要です。");

 } else {

  messages.push("イベントを特定できませんでした。参加・チャット・定期処理などを指定してください。");

 }

 // メッセージを抽出

 const quoted = text.match(/[「『"](.*?)[」』"]/);

 let message = quoted ? quoted[1] : "";

 if(!message && /こんにちは/.test(text)) message = "こんにちは！";

 if(!message && /ようこそ/.test(text)) message = "ようこそ！";

 if(/メッセージ|表示|伝え|送信|こんにちは|ようこそ/.test(text)) {

  actions.push({

   type:"message",

   value:message || "こんにちは！"

  });

 }

 // カート生成

 if(/カート|乗り物|車両/.test(text)) {

  const vehicleMatch = text.match(/(Yellow Kart|Green Kart|Red Kart|Blue Kart)/i);

  const vehicle = vehicleMatch ? vehicleMatch[1] : "Yellow Kart";

  actions.push({type:"vehicle",value:vehicle});

 }

 // 未対応機能の検出

 const knownWords = /参加|入室|ログイン|ワールドに入|チャット|発言|メッセージ|表示|伝え|送信|こんにちは|ようこそ|一定時間|毎秒|定期的|時間ごと|tick|カート|乗り物|車両|Yellow Kart|Green Kart|Red Kart|Blue Kart|プレイヤー|したら|すると|ください|して|を|に|が|は|と|で|の|する|させて|ください|出現|生成|乗せて|乗る|！|。|、|「|」|"|'/gi;

 const leftovers = text.replace(knownWords," ").replace(/\s+/g," ").trim();

 if(leftovers.length > 8) {

  messages.push("一部の指示を解析できなかった可能性があります。生成コードを確認してください。");

 }

 if(!event) {

  return {code:"",messages,ok:false};

 }

 if(actions.length === 0) {

  messages.push("実行する動作を特定できませんでした。");

  return {code:"",messages,ok:false};

 }

 let code = "";

 if(event === "join") {

  code += "onPlayerJoin = (playerId) => {\n";

 }

 if(event === "chat") {

  code += "onPlayerChat = (playerId, message) => {\n";

 }

 if(event === "tick") {

  code += "tick = (dt) => {\n";

 }

 actions.forEach(action => {

  if(action.type === "message") {

   if(event === "tick") {

    messages.push("tick内でメッセージを送る対象プレイヤーは自動判定できないため、コードを確認してください。");

    code += '    // 対象プレイヤーを指定してメッセージを送信してください。\n';

   } else {

    code += '    api.sendMessage(playerId, "' + escapeString(action.value) + '");\n';

   }

  }

  if(action.type === "vehicle") {

   if(event !== "join") {

    messages.push("カート生成はプレイヤー参加イベントとして生成するコードにしています。");

   }

   code +=

`    const pos = api.getPosition(playerId);

    const kart = api.attemptSpawnVehicle("${action.value}",

        pos[0] + 2,

        pos[1],

        pos[2],

        { spawnerId: playerId }

    );

    if (kart !== null) {

        api.setPlayerVehicle(playerId, kart);

    }

`;

  }

 });

 code += "};";

 messages.push("文章の解析が完了しました。");

 messages.push("生成コードは実際のワールドで動作確認してください。");

 return {code,messages,ok:true};

}

$("generateCode").onclick = () => {

 const result = parseNaturalLanguage($("taskInput").value);

 $("generatedCode").value = result.code;

 $("analysisResult").className = result.ok ? "result ok" : "result err";

 $("analysisResult").textContent = result.messages.map(x=>"・"+x).join("\n");

};

$("clearTask").onclick = () => {

 $("taskInput").value = "";

 $("generatedCode").value = "";

 $("analysisResult").textContent = "ここに解析結果が表示されます。";

};

document.querySelectorAll(".example").forEach((b,index) => {

 const examples = [

  "プレイヤーが参加したら、ようこそ！と表示する",

  "プレイヤーが参加したら、Yellow Kartを出現させて乗せる",

  "プレイヤーがチャットしたときに処理する",

  "一定時間ごとに処理を実行する"

 ];

 b.onclick = () => {

  $("taskInput").value = examples[index];

  $("generateCode").click();

 };

});

$("useGenerated").onclick = () => {

 if(!$("generatedCode").value.trim()) {

  alert("先にコードを生成してください。");

  return;

 }

 $("codeEditor").value = $("generatedCode").value;

 updateCounts();

 go("editor");

};

$("copyGenerated").onclick = async () => {

 try {

  await navigator.clipboard.writeText($("generatedCode").value);

  alert("コピーしました！");

 } catch(e) {

  $("generatedCode").select();

  alert("コードを選択しました。コピーしてください。");

 }

};

// ------------------------------

// エディター

// ------------------------------

$("checkCode").onclick = () => {

 try {

  new Function($("codeEditor").value);

  $("checkResult").className = "result ok";

  $("checkResult").textContent =

   "構文チェック成功：JavaScriptの構文エラーは見つかりませんでした。\n※Bloxd APIの存在や実行時の動作は検証していません。";

 } catch(e) {

  $("checkResult").className = "result err";

  $("checkResult").textContent = "構文エラー: " + e.message;

 }

};

$("copyCode").onclick = async () => {

 try {

  await navigator.clipboard.writeText($("codeEditor").value);

  $("copyCode").textContent = "コピーしました！";

  setTimeout(() => $("copyCode").textContent = "コピー",1400);

 } catch(e) {

  alert("コード欄を選択してコピーしてください。");

 }

};

$("downloadCode").onclick = () => {

 const blob = new Blob([$(

  "codeEditor").value],{type:"text/javascript;charset=utf-8"});

 const a = document.createElement("a");

 a.href = URL.createObjectURL(blob);

 a.download = (($("projectName").value || "bloxd-project")

  .replace(/[\\/:*?"<>|]/g,"_")) + ".js";

 a.click();

 URL.revokeObjectURL(a.href);

};

// ------------------------------

// プロジェクト保存

// ------------------------------

function getProjects() {

 try {

  return JSON.parse(localStorage.getItem("bcs_projects") || "[]");

 } catch(e) {

  return [];

 }

}

function saveProject() {

 const name = $("projectName").value.trim() || "無題のプロジェクト";

 const list = getProjects();

 const item = {

  id:Date.now(),

  name,

  code:$("codeEditor").value,

  notes:$("projectNotes").value,

  updated:new Date().toLocaleString("ja-JP")

 };

 const idx = list.findIndex(x=>x.name===name);

 if(idx>=0) {

  item.id=list[idx].id;

  list[idx]=item;

 } else {

  list.unshift(item);

 }

 localStorage.setItem("bcs_projects",JSON.stringify(list));

 renderProjects();

 renderRecent();

 $("saveProject").textContent="保存しました！";

 setTimeout(()=>$("saveProject").textContent="保存",1300);

}

$("saveProject").onclick=saveProject;

$("headerSave").onclick=saveProject;

function openProject(id) {

 const p=getProjects().find(x=>x.id===id);

 if(!p)return;

 $("projectName").value=p.name;

 $("codeEditor").value=p.code;

 $("projectNotes").value=p.notes||"";

 updateCounts();

 go("editor");

}

function deleteProject(id) {

 if(!confirm("このプロジェクトを削除しますか？"))return;

 localStorage.setItem("bcs_projects",

  JSON.stringify(getProjects().filter(x=>x.id!==id)));

 renderProjects();

 renderRecent();

}

function projectNode(p) {

 const d=document.createElement("div");

 d.className="project";

 const info=document.createElement("div");

 const strong=document.createElement("strong");

 strong.textContent=p.name;

 const small=document.createElement("div");

 small.className="muted";

 small.textContent=p.updated||"";

 info.append(strong,small);

 const actions=document.createElement("div");

 actions.className="row";

 const open=document.createElement("button");

 open.textContent="開く";

 open.onclick=()=>openProject(p.id);

 const del=document.createElement("button");

 del.textContent="削除";

 del.className="danger";

 del.onclick=()=>deleteProject(p.id);

 actions.append(open,del);

 d.append(info,actions);

 return d;

}

function renderProjects() {

 const list=getProjects();

 $("allProjects").replaceChildren();

 if(!list.length) {

  $("allProjects").textContent="保存されたプロジェクトはありません。";

  return;

 }

 list.forEach(p=>$("allProjects").append(projectNode(p)));

}

function renderRecent() {

 const list=getProjects().slice(0,3);

 $("recentProjects").replaceChildren();

 if(!list.length) {

  $("recentProjects").textContent="まだ保存されたプロジェクトはありません。";

  return;

 }

 list.forEach(p=>$("recentProjects").append(projectNode(p)));

}

$("refreshProjects").onclick=renderProjects;

$("newProject").onclick=()=>{

 $("projectName").value="新しいプロジェクト";

 $("codeEditor").value="// Bloxd World Code\n";

 $("projectNotes").value="";

 updateCounts();

 go("editor");

};

// ------------------------------

// API検索

// ------------------------------

function apiSearch() {

 const q=$("apiSearch").value.trim();

 const base="https://bloxd.io/docs/api-reference";

 const url=q ? base+"?search="+encodeURIComponent(q) : base;

 window.open(url,"_blank","noopener");

}

$("apiSearchBtn").onclick=apiSearch;

$("apiSearch").addEventListener("keydown",e=>{

 if(e.key==="Enter")apiSearch();

});

renderRecent();

</script>

</body>

</html>
