

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>Bloxd Code Studio v3.0</title>

<style>

:root {

 --bg:#0b1120;--panel:#151f32;--panel2:#1d2b43;

 --line:#30415d;--text:#edf3ff;--muted:#9aabc4;

 --blue:#579cff;--green:#5bd69a;--red:#ff8585;

}

*{box-sizing:border-box}

body{margin:0;background:var(--bg);color:var(--text);

 font:14px/1.6 system-ui,-apple-system,sans-serif}

button,input,textarea,select{font:inherit}

button{background:#223552;color:white;border:1px solid var(--line);

 border-radius:8px;padding:9px 12px;cursor:pointer}

button:hover{border-color:var(--blue)}

.primary{background:#2869bd;border-color:#4389dc}

.danger{background:#482832}

header{height:60px;background:#111b2c;border-bottom:1px solid var(--line);

 display:flex;align-items:center;justify-content:space-between;

 padding:0 16px;position:sticky;top:0;z-index:5}

.brand{font-size:17px;font-weight:800}

.layout{display:grid;grid-template-columns:210px 1fr;min-height:calc(100vh - 60px)}

aside{background:#111a29;border-right:1px solid var(--line);padding:12px}

.nav{display:block;width:100%;text-align:left;margin:4px 0;background:transparent;border-color:transparent}

.nav.active{background:#233a5b;border-color:#3a5c89}

main{padding:20px;max-width:1450px;width:100%;margin:auto;min-width:0}

.page{display:none}.page.active{display:block}

h1{font-size:24px;margin:0 0 5px}

h2{font-size:18px;margin:0 0 12px}

h3{font-size:15px;margin:0 0 8px}

p{color:var(--muted)}

.card{background:var(--panel);border:1px solid var(--line);

 border-radius:12px;padding:16px;margin-bottom:14px;min-width:0}

.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}

.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}

.between{justify-content:space-between}

.field,textarea,select{width:100%;background:#0c1627;color:var(--text);

 border:1px solid var(--line);border-radius:8px;padding:11px}

textarea{min-height:180px;resize:vertical;font:13px/1.6 monospace}

#code{min-height:380px}

label{display:block;color:var(--muted);margin:10px 0 5px}

.muted{color:var(--muted)}

.small{font-size:12px}

.result{background:#0b1525;border:1px solid var(--line);

 border-radius:9px;padding:12px;white-space:pre-wrap;overflow-wrap:anywhere}

.good{border-color:#397e5c}.bad{border-color:#984c4c}

.navtitle{font-size:11px;color:#7186a5;margin:18px 8px 5px}

.tag{display:inline-block;background:#243a59;border-radius:5px;

 padding:3px 7px;font-size:11px;margin:2px}

pre{white-space:pre-wrap;overflow-wrap:anywhere}

.rule{border:1px solid var(--line);padding:10px;border-radius:8px;margin:8px 0}

footer{color:var(--muted);padding:20px 0;font-size:12px}

@media(max-width:760px){

 .layout{grid-template-columns:1fr}

 aside{display:flex;overflow-x:auto;padding:6px;gap:3px}

 .navtitle{display:none}

 .nav{white-space:nowrap;width:auto}

 main{padding:12px}

 .grid{grid-template-columns:1fr}

 header{padding:0 10px}

}

</style>

</head>

<body>

<header>

 <div class="brand">🧠 Bloxd Code Studio <span class="muted">v3.0</span></div>

 <div class="row">

  <span class="small" style="color:#5bd69a">● ローカル処理</span>

  <button id="newBtn">＋ 新規</button>

  <button class="primary" id="saveBtn">保存</button>

 </div>

</header>

<div class="layout">

<aside>

 <div class="navtitle">WORKSPACE</div>

 <button class="nav active" data-page="home">⌂ ホーム</button>

 <button class="nav" data-page="builder">✦ 日本語から生成</button>

 <button class="nav" data-page="editor">⌘ コードエディター</button>

 <button class="nav" data-page="brain">🧠 解析エンジン</button>

 <button class="nav" data-page="rules">📚 学習ルール</button>

 <button class="nav" data-page="api">⌕ API辞典</button>

 <button class="nav" data-page="templates">▤ テンプレート</button>

 <div class="navtitle">PROJECT</div>

 <button class="nav" data-page="projects">▣ 保存したプロジェクト</button>

</aside>

<main>

<section class="page active" id="page-home">

 <h1>開発ワークスペース</h1>

 <p>日本語の指示からBloxd用JavaScriptを生成する開発環境。</p>

 <div class="grid">

  <div class="card">

   <h2>✦ 日本語コード生成</h2>

   <p>文章を解析して、プログラムを組み立てます。</p>

   <button class="primary" data-go="builder">開く →</button>

  </div>

  <div class="card">

   <h2>🧠 解析エンジン</h2>

   <p>文章をどのように理解したのか確認できます。</p>

   <button data-go="brain">開く →</button>

  </div>

  <div class="card">

   <h2>📚 学習ルール</h2>

   <p>新しい言葉や処理を自分で登録できます。</p>

   <button data-go="rules">開く →</button>

  </div>

  <div class="card">

   <h2>⌘ コードエディター</h2>

   <p>生成したコードの編集・保存・ダウンロード。</p>

   <button data-go="editor">開く →</button>

  </div>

 </div>

 <div class="card">

  <h2>このエンジンの仕組み</h2>

  <div class="result">

   ① 日本語入力

       ↓

   ② 文章の分割・正規化

       ↓

   ③ イベント・条件・処理の抽出

       ↓

   ④ AST（プログラムの内部構造）を作成

       ↓

   ⑤ JavaScriptに変換

       ↓

   ⑥ エラー・未対応部分を確認

  </div>

 </div>

 <div class="card">

  <h3>重要な制限</h3>

  <p>AIモデルは搭載していません。対応できる文章は解析ルールによって決まります。未知のAPIや処理は勝手に作らず、未対応として表示します。</p>

 </div>

</section>

<section class="page" id="page-builder">

 <h1>日本語からコードを生成</h1>

 <p>作りたいプログラムを普通の日本語で入力してください。</p>

 <div class="card">

  <label>作りたいプログラム</label>

  <textarea id="request" style="min-height:160px"

   placeholder="例：プレイヤーが参加したら、ようこそとメッセージを送る。"></textarea>

  <div class="row" style="margin-top:10px">

   <button class="primary" id="generate">文章を解析してコード生成</button>

   <button id="example">サンプルを入力</button>

   <button id="clearRequest">クリア</button>

  </div>

 </div>

 <div class="card">

  <h2>解析結果</h2>

  <div id="analysisResult" class="result">まだ解析されていません。</div>

 </div>

 <div class="card">

  <h2>生成されたコード</h2>

  <textarea id="generatedCode" style="min-height:280px"

   placeholder="ここにコードが生成されます。"></textarea>

  <div class="row" style="margin-top:10px">

   <button class="primary" id="toEditor">エディターに送る</button>

   <button id="copyGenerated">コピー</button>

  </div>

 </div>

 <div class="card">

  <h2>未対応の指示</h2>

  <div id="unknownResult" class="result">なし</div>

 </div>

</section>

<section class="page" id="page-editor">

 <h1>コードエディター</h1>

 <div class="card">

  <label>プロジェクト名</label>

  <input class="field" id="projectName" value="新しいプロジェクト">

  <label>JavaScript</label>

  <textarea id="code" spellcheck="false">// Bloxd World Code

onPlayerJoin = (playerId) => {

    api.sendMessage(playerId, "Hello, Bloxd!");

};</textarea>

  <div class="row" style="margin-top:10px">

   <button id="check" class="primary">構文チェック</button>

   <button id="copyCode">コピー</button>

   <button id="download">.js ダウンロード</button>

  </div>

  <p id="checkResult" class="result">チェック待ち</p>

  <div class="small muted" id="counts"></div>

 </div>

 <div class="card">

  <label>メモ</label>

  <textarea id="notes" style="min-height:90px"></textarea>

 </div>

</section>

<section class="page" id="page-brain">

 <h1>解析エンジン</h1>

 <p>文章をプログラムに変換する内部処理を確認できます。</p>

 <div class="card">

  <h2>現在の解析ルール</h2>

  <div id="engineStats" class="result"></div>

 </div>

 <div class="card">

  <h2>ASTとは？</h2>

  <p>ASTはAbstract Syntax Treeの略です。文章をそのままコードに置き換えるのではなく、処理の意味を整理したデータ構造に変換します。</p>

  <pre class="result">{

  "type": "event",

  "name": "onPlayerJoin",

  "actions": [

    {

      "type": "message",

      "target": "playerId",

      "text": "ようこそ"

    }

  ]

}</pre>

 </div>

 <div class="card">

  <h2>直近の解析AST</h2>

  <pre id="astOutput" class="result">まだ解析されていません。</pre>

 </div>

</section>

<section class="page" id="page-rules">

 <h1>学習ルール管理</h1>

 <p>この機能は機械学習ではありません。自分で登録したルールをブラウザに保存し、次回の解析にも利用します。</p>

 <div class="card">

  <h2>新しい言葉・処理を登録</h2>

  <label>認識させたい言葉</label>

  <input class="field" id="rulePhrase" placeholder="例：参加したとき">

  <label>生成するJavaScriptコード</label>

  <textarea id="ruleCode" placeholder="例：api.sendMessage(playerId, &quot;ようこそ&quot;);"></textarea>

  <p class="small muted">使用可能な置換文字：{{playerId}}。コードは自分で内容を確認して登録してください。</p>

  <button class="primary" id="addRule">ルールを保存</button>

 </div>

 <div class="card">

  <div class="row between">

   <h2>登録済みルール</h2>

   <button id="exportRules">ルールを書き出す</button>

  </div>

  <div id="ruleList"></div>

 </div>

 <div class="card">

  <h2>ルールの読み込み</h2>

  <input type="file" id="importRules" accept=".json,application/json">

 </div>

</section>

<section class="page" id="page-api">

 <h1>Bloxd API辞典</h1>

 <div class="card">

  <p>APIの仕様は公式資料で確認してください。</p>

  <div class="rule">

   <b>公式API Reference</b>

   <p>APIの関数・引数・戻り値など。</p>

   <a href="https://github.com/Bloxdy/code-api/blob/main/API_REFERENCE.md" target="_blank" rel="noopener">公式API Referenceを開く</a>

  </div>

  <div class="rule">

   <b>公式GitHub</b>

   <p>API資料や関連ドキュメント。</p>

   <a href="https://github.com/Bloxdy/code-api" target="_blank" rel="noopener">GitHubを開く</a>

  </div>

  <div class="notice">このサイトはAPIの仕様を自動取得していません。未知の関数を自動で使用しないようにしています。</div>

 </div>

</section>

<section class="page" id="page-templates">

 <h1>テンプレート</h1>

 <div class="grid" id="templateList"></div>

</section>

<section class="page" id="page-projects">

 <h1>保存したプロジェクト</h1>

 <div class="card">

  <div class="row between">

   <h2>プロジェクト一覧</h2>

   <button id="refreshProjects">更新</button>

  </div>

  <div id="projectList"></div>

 </div>

</section>

<footer>Bloxd Code Studio v3.0 · AI APIなし · ブラウザ内処理</footer>

</main>

</div>

<script>

"use strict";

/* ===================================

   1. 基本設定・データ保存

=================================== */

const $ = id => document.getElementById(id);

const STORE = {

 projects:"bcs3_projects",

 rules:"bcs3_rules"

};

function readStore(key, fallback=[]) {

 try {

  const v=JSON.parse(localStorage.getItem(key)||"null");

  return v===null?fallback:v;

 } catch(e) {

  return fallback;

 }

}

function writeStore(key,value) {

 localStorage.setItem(key,JSON.stringify(value));

}

let lastAST=[];

let lastUnknown=[];

function go(page) {

 document.querySelectorAll(".page").forEach(p=>{

  p.classList.toggle("active",p.id==="page-"+page);

 });

 document.querySelectorAll(".nav").forEach(b=>{

  b.classList.toggle("active",b.dataset.page===page);

 });

 if(page==="rules")renderRules();

 if(page==="projects")renderProjects();

 if(page==="brain")renderBrain();

 window.scrollTo(0,0);

}

document.querySelectorAll("[data-page]").forEach(b=>{

 b.onclick=()=>go(b.dataset.page);

});

document.querySelectorAll("[data-go]").forEach(b=>{

 b.onclick=()=>go(b.dataset.go);

});

/* ===================================

   2. 日本語解析エンジン

=================================== */

/*

  このエンジンはルールベースです。

  未知の処理を推測してAPIを作ることはしません。

*/

function normalize(text) {

 return text

  .replace(/[　]/g," ")

  .replace(/[！!]/g,"。")

  .replace(/[？?]/g,"。")

  .replace(/、/g,"、")

  .replace(/\s+/g," ")

  .trim();

}

function splitSentences(text) {

 return normalize(text)

  .split(/[。\n]+/)

  .map(x=>x.trim())

  .filter(Boolean);

}

function getRules() {

 return readStore(STORE.rules,[]);

}

/* 文章からメッセージの内容を取り出す */

function extractMessage(text) {

 const patterns=[

  /「([^」]+)」/,

  /『([^』]+)』/,

  /"([^"]+)"/,

  /'([^']+)'/

 ];

 for(const p of patterns) {

  const m=text.match(p);

  if(m)return m[1];

 }

 return null;

}

/* 数字を取得 */

function extractNumber(text) {

 const m=text.match(/(\d+(?:\.\d+)?)/);

 return m?Number(m[1]):null;

}

/* イベントを判定 */

function detectEvent(text) {

 if(/プレイヤー.*(参加|入室|入って|ログイン)|参加したら|入室したら/.test(text)) {

  return "onPlayerJoin";

 }

 if(/プレイヤー.*(退出|退室|離脱)|退出したら/.test(text)) {

  return "onPlayerLeave";

 }

 if(/チャット|発言|メッセージ.*送信/.test(text)) {

  return "onPlayerChat";

 }

 if(/毎フレーム|毎回|定期的|tick/.test(text)) {

  return "tick";

 }

 return null;

}

/* 条件を解析 */

function parseCondition(text) {

 let m;

 m=text.match(/(?:メッセージ|チャット).*(?:に|が).*「([^」]+)」.*(?:含|入)/);

 if(m) {

  return {

   type:"includes",

   target:"message",

   value:m[1]

  };

 }

 m=text.match(/(?:メッセージ|チャット).*(?:が|は).*「([^」]+)」.*(?:一致|同じ)/);

 if(m) {

  return {

   type:"equals",

   target:"message",

   value:m[1]

  };

 }

 m=text.match(/(\d+)\s*(?:以上|を超えたら|を超える)/);

 if(m) {

  return {

   type:"threshold",

   value:Number(m[1]),

   operator:">="

  };

 }

 return null;

}

/* 処理を解析 */

function parseAction(text,event) {

 const msg=extractMessage(text);

 /* メッセージ */

 if(msg!==null && /(送|表示|伝え|知らせ|メッセージ)/.test(text)) {

  return {

   type:"message",

   target:"playerId",

   text:msg

  };

 }

 /* 登録済みの自作ルール */

 const rules=getRules();

 for(const rule of rules) {

  if(rule.phrase && text.includes(rule.phrase)) {

   return {

    type:"custom",

    phrase:rule.phrase,

    code:rule.code

   };

  }

 }

 /* 明確に対応している処理だけを許可 */

 if(/位置を取得|座標を取得/.test(text)) {

  return {

   type:"unsupported",

   reason:"位置取得APIは、このバージョンの確認済みAPI辞典に登録されていません。"

  };

 }

 if(/ブロックを置|ブロックを設置/.test(text)) {

  return {

   type:"unsupported",

   reason:"ブロック設置処理はAPI仕様の確認が必要です。"

  };

 }

 if(/車を出|乗り物を出|スポーン/.test(text)) {

  return {

   type:"unsupported",

   reason:"乗り物生成はAPIの引数や実行条件を確認してから追加します。"

  };

 }

 return null;

}

/* 一文をASTへ */

function parseSentence(sentence) {

 const event=detectEvent(sentence);

 const condition=parseCondition(sentence);

 const action=parseAction(sentence,event);

 return {

  type:"sentence",

  source:sentence,

  event,

  condition,

  action

 };

}

/* 全体の解析 */

function analyze(text) {

 const sentences=splitSentences(text);

 const ast=[];

 const unknown=[];

 for(const sentence of sentences) {

  const node=parseSentence(sentence);

  if(node.action && node.action.type==="unsupported") {

   unknown.push(sentence+"："+node.action.reason);

   continue;

  }

  if(!node.event && !node.action) {

   unknown.push(sentence+"：対応する処理を認識できませんでした。");

   continue;

  }

  ast.push(node);

 }

 return {ast,unknown};

}

/* ===================================

   3. ASTからJavaScriptを生成

=================================== */

function indent(code,spaces=4) {

 const pad=" ".repeat(spaces);

 return code.split("\n").map(x=>pad+x).join("\n");

}

function jsString(value) {

 return JSON.stringify(String(value));

}

function generateAction(action) {

 if(!action)return "";

 if(action.type==="message") {

  return `api.sendMessage(playerId, ${jsString(action.text)});`;

 }

 if(action.type==="custom") {

  return action.code.replace(/\{\{playerId\}\}/g,"playerId");

 }

 return "";

}

function generateNode(node) {

 const action=generateAction(node.action);

 if(!action)return "";

 let body=action;

 if(node.condition) {

  const c=node.condition;

  if(c.type==="includes") {

   body=`if (message.includes(${jsString(c.value)})) {\n${indent(action)}\n}`;

  }

  if(c.type==="equals") {

   body=`if (message === ${jsString(c.value)}) {\n${indent(action)}\n}`;

  }

  if(c.type==="threshold") {

   return "// 条件の対象となる変数を指定する必要があります。\n"+

    "// 例：if (score >= "+c.value+") { ... }";

  }

 }

 if(node.event==="onPlayerJoin") {

  return `onPlayerJoin = (playerId) => {\n${indent(body)}\n};`;

 }

 if(node.event==="onPlayerChat") {

  return `onPlayerChat = (playerId, message) => {\n${indent(body)}\n};`;

 }

 if(node.event==="onPlayerLeave") {

  return `onPlayerLeave = (playerId) => {\n${indent(body)}\n};`;

 }

 if(node.event==="tick") {

  return `tick = (dt) => {\n${indent(body)}\n};`;

 }

 if(!node.event) {

  return "// イベントが指定されていません。\n"+body;

 }

 return "";

}

function compile(ast) {

 const output=[];

 for(const node of ast) {

  const code=generateNode(node);

  if(code)output.push(code);

 }

 return output.join("\n\n") || "// 生成できるコードがありません。";

}

/* ===================================

   4. 生成ボタン

=================================== */

$("generate").onclick=()=>{

 const input=$("request").value.trim();

 if(!input) {

  alert("文章を入力してください。");

  return;

 }

 const result=analyze(input);

 lastAST=result.ast;

 lastUnknown=result.unknown;

 const code=compile(result.ast);

 $("generatedCode").value=code;

 $("analysisResult").textContent=

  "解析した文章："+splitSentences(input).length+"件\n"+

  "認識した処理："+result.ast.length+"件\n"+

  "未対応："+result.unknown.length+"件\n\n"+

  result.ast.map((n,i)=>

   `${i+1}. イベント: ${n.event||"指定なし"}\n`+

   `   条件: ${JSON.stringify(n.condition)}\n`+

   `   処理: ${JSON.stringify(n.action)}`

  ).join("\n\n");

 $("unknownResult").textContent=

  result.unknown.length

   ?result.unknown.map((x,i)=>(i+1)+". "+x).join("\n")

   :"未対応の文章はありません。";

 renderBrain();

};

$("example").onclick=()=>{

 $("request").value=

  "プレイヤーが参加したら「ようこそ！」とメッセージを送る。\n"+

  "プレイヤーがチャットで「こんにちは」を含む発言をしたら「こんにちは！」とメッセージを送る。";

};

$("clearRequest").onclick=()=>{

 $("request").value="";

 $("generatedCode").value="";

 $("analysisResult").textContent="まだ解析されていません。";

 $("unknownResult").textContent="なし";

};

$("toEditor").onclick=()=>{

 $("code").value=$("generatedCode").value;

 updateCounts();

 go("editor");

};

$("copyGenerated").onclick=async()=>{

 await copyText($("generatedCode").value);

};

/* ===================================

   5. 解析エンジン情報

=================================== */

function renderBrain() {

 $("astOutput").textContent=JSON.stringify(lastAST,null,2);

 $("engineStats").textContent=

  "文章分割：有効\n"+

  "イベント解析：有効\n"+

  "条件解析：有効\n"+

  "処理解析：有効\n"+

  "AST生成：有効\n"+

  "JavaScript生成：有効\n"+

  "独自ルール数："+getRules().length+"\n"+

  "直近の認識処理数："+lastAST.length+"\n"+

  "直近の未対応数："+lastUnknown.length;

}

/* ===================================

   6. 自作ルール・辞書

=================================== */

function renderRules() {

 const list=getRules();

 const root=$("ruleList");

 root.replaceChildren();

 if(!list.length) {

  root.textContent="登録されたルールはありません。";

  return;

 }

 list.forEach((rule,index)=>{

  const div=document.createElement("div");

  div.className="rule";

  const title=document.createElement("b");

  title.textContent=rule.phrase;

  const pre=document.createElement("pre");

  pre.textContent=rule.code;

  const del=document.createElement("button");

  del.textContent="削除";

  del.className="danger";

  del.onclick=()=>{

   const current=getRules();

   current.splice(index,1);

   writeStore(STORE.rules,current);

   renderRules();

  };

  div.append(title,pre,del);

  root.append(div);

 });

}

$("addRule").onclick=()=>{

 const phrase=$("rulePhrase").value.trim();

 const code=$("ruleCode").value.trim();

 if(!phrase||!code) {

  alert("言葉とコードを入力してください。");

  return;

 }

 if(code.length>5000) {

  alert("コードが長すぎます。");

  return;

 }

 const list=getRules();

 list.push({phrase,code});

 writeStore(STORE.rules,list);

 $("rulePhrase").value="";

 $("ruleCode").value="";

 renderRules();

 alert("ルールを保存しました。");

};

$("exportRules").onclick=()=>{

 downloadFile(

  JSON.stringify(getRules(),null,2),

  "bloxd-rules.json",

  "application/json"

 );

};

$("importRules").onchange=async e=>{

 const file=e.target.files[0];

 if(!file)return;

 try {

  const data=JSON.parse(await file.text());

  if(!Array.isArray(data))throw Error("形式が違います");

  const valid=data.every(x=>

   x && typeof x.phrase==="string" &&

   typeof x.code==="string"

  );

  if(!valid)throw Error("ルールの形式が不正です");

  writeStore(STORE.rules,data);

  renderRules();

  alert("読み込みました。");

 } catch(err) {

  alert("読み込みに失敗しました："+err.message);

 }

 e.target.value="";

};

/* ===================================

   7. コードエディター

=================================== */

function updateCounts() {

 const code=$("code").value;

 $("counts").textContent=

  "行数："+(code?code.split("\n").length:0)+

  " / 文字数："+code.length;

}

$("code").addEventListener("input",updateCounts);

$("check").onclick=()=>{

 try {

  new Function($("code").value);

  $("checkResult").className="result good";

  $("checkResult").textContent=

   "構文チェック成功。\n"+

   "JavaScriptの構文エラーは見つかりませんでした。\n"+

   "※Bloxd APIの存在やゲーム内での動作は確認していません。";

 } catch(e) {

  $("checkResult").className="result bad";

  $("checkResult").textContent="構文エラー："+e.message;

 }

};

async function copyText(text) {

 try {

  await navigator.clipboard.writeText(text);

  alert("コピーしました。");

 } catch(e) {

  alert("コピーできませんでした。文章を選択してコピーしてください。");

 }

}

$("copyCode").onclick=()=>copyText($("code").value);

function downloadFile(content,name,type) {

 const blob=new Blob([content],{type:type+";charset=utf-8"});

 const url=URL.createObjectURL(blob);

 const a=document.createElement("a");

 a.href=url;

 a.download=name;

 a.click();

 setTimeout(()=>URL.revokeObjectURL(url),1000);

}

$("download").onclick=()=>{

 const name=($("projectName").value||"bloxd-code")

  .replace(/[\\/:*?"<>|]/g,"_");

 downloadFile($("code").value,name+".js","text/javascript");

};

function saveCurrent() {

 const list=readStore(STORE.projects,[]);

 const name=$("projectName").value.trim()||"無題";

 const item={

  id:Date.now(),

  name,

  code:$("code").value,

  notes:$("notes").value,

  updated:new Date().toLocaleString("ja-JP")

 };

 const index=list.findIndex(x=>x.name===name);

 if(index>=0) {

  item.id=list[index].id;

  list[index]=item;

 } else {

  list.unshift(item);

 }

 writeStore(STORE.projects,list);

 renderProjects();

 alert("プロジェクトを保存しました。");

}

$("saveBtn").onclick=saveCurrent;

function renderProjects() {

 const root=$("projectList");

 root.replaceChildren();

 const list=readStore(STORE.projects,[]);

 if(!list.length) {

  root.textContent="保存されたプロジェクトはありません。";

  return;

 }

 list.forEach(p=>{

  const div=document.createElement("div");

  div.className="rule";

  const title=document.createElement("b");

  title.textContent=p.name;

  const date=document.createElement("p");

  date.textContent=p.updated||"";

  const open=document.createElement("button");

  open.textContent="開く";

  open.onclick=()=>{

   $("projectName").value=p.name;

   $("code").value=p.code;

   $("notes").value=p.notes||"";

   updateCounts();

   go("editor");

  };

  const del=document.createElement("button");

  del.textContent="削除";

  del.className="danger";

  del.onclick=()=>{

   if(!confirm("削除しますか？"))return;

   writeStore(STORE.projects,

    readStore(STORE.projects,[]).filter(x=>x.id!==p.id)

   );

   renderProjects();

  };

  div.append(title,date,open,del);

  root.append(div);

 });

}

$("refreshProjects").onclick=renderProjects;

$("newBtn").onclick=()=>{

 if(!confirm("新しいプロジェクトを作りますか？"))return;

 $("projectName").value="新しいプロジェクト";

 $("code").value="// Bloxd World Code\n";

 $("notes").value="";

 updateCounts();

 go("editor");

};

/* ===================================

   8. テンプレート

=================================== */

const templates=[

 {

  name:"プレイヤー参加",

  description:"参加したプレイヤーにメッセージ",

  code:`onPlayerJoin = (playerId) => {

    api.sendMessage(playerId, "ようこそ！");

};`

 },

 {

  name:"チャットイベント",

  description:"チャットを受け取る",

  code:`onPlayerChat = (playerId, message) => {

    // チャットに応じた処理

};`

 },

 {

  name:"定期処理",

  description:"ゲームの更新処理",

  code:`tick = (dt) => {

    // 定期的に実行する処理

};`

 },

 {

  name:"メッセージ送信",

  description:"プレイヤーにメッセージ",

  code:`api.sendMessage(playerId, "こんにちは！");`

 }

];

function renderTemplates() {

 const root=$("templateList");

 root.replaceChildren();

 templates.forEach(t=>{

  const div=document.createElement("div");

  div.className="card";

  const title=document.createElement("h3");

  title.textContent=t.name;

  const desc=document.createElement("p");

  desc.textContent=t.description;

  const btn=document.createElement("button");

  btn.className="primary";

  btn.textContent="エディターに挿入";

  btn.onclick=()=>{

   $("code").value=t.code;

   updateCounts();

   go("editor");

  };

  div.append(title,desc,btn);

  root.append(div);

 });

}

/* ===================================

   9. 初期化

=================================== */

renderRules();

renderProjects();

renderTemplates();

renderBrain();

updateCounts();

</script>

</body>

</html>
