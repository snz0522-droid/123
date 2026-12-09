[dice.html](https://github.com/user-attachments/files/36080078/dice.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#17172f">
<title>雙骰子大富翁對決</title>
<style>
:root{--bg:#111329;--panel:#202342;--panel2:#292d52;--gold:#ffd166;--mint:#7ce7c4;--pink:#ff8fab;--blue:#83c5ff;--text:#f7f7ff;--muted:#b9bfdc;--line:#ffffff20}
*{box-sizing:border-box}body{margin:0;min-height:100vh;color:var(--text);font-family:system-ui,-apple-system,"Noto Sans TC",sans-serif;background:radial-gradient(ellipse at 15% 0%,#34376c 0,transparent 42%),radial-gradient(ellipse at 90% 20%,#45305f 0,transparent 35%),var(--bg)}
button,input{font:inherit}button{cursor:pointer;border:0}
.wrap{width:min(1120px,100%);margin:auto;padding:24px 16px 44px}
header{text-align:center;margin-bottom:20px}header .eyebrow{color:var(--mint);font-size:12px;letter-spacing:3px;font-weight:800}h1{font-size:clamp(27px,5vw,44px);margin:7px 0;color:var(--gold);text-shadow:0 4px 25px #ffd16635}header p{margin:0;color:var(--muted)}
.layout{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(310px,.85fr);gap:18px;align-items:start}
.card{background:linear-gradient(145deg,#25294bF2,#1b1e3bed);border:1px solid var(--line);border-radius:22px;padding:18px;box-shadow:0 18px 50px #0003;backdrop-filter:blur(12px)}
.card h2{font-size:17px;margin:0 0 14px;color:var(--mint)}
.board{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:8px}
.tile{position:relative;min-height:105px;padding:9px 5px;border:1px solid #ffffff20;border-radius:15px;background:#30365e;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;transition:transform .25s,border-color .25s,box-shadow .25s;overflow:hidden}
.tile .emoji{font-size:27px;line-height:1.25}.tile strong{font-size:12px;margin-top:4px}.tile small{font-size:10px;color:#d1d5ed;margin-top:3px}
.tile.start{background:linear-gradient(145deg,#73572c,#4c3c2b);border-color:#ffda7a}.tile.chance{background:linear-gradient(145deg,#24566b,#253d5b)}.tile.wish{background:linear-gradient(145deg,#225c55,#24464e)}.tile.fate{background:linear-gradient(145deg,#633e6b,#39345d)}.tile.boost{background:linear-gradient(145deg,#72512b,#51412d)}.tile.swamp{background:linear-gradient(145deg,#394b54,#2b344b)}
.tile.current{transform:translateY(-3px);box-shadow:0 0 0 2px var(--gold),0 0 22px #ffd16655}
.tile .pieces{display:flex;gap:5px;min-height:20px;margin-top:3px;font-size:17px}
.board-center{grid-column:2/4;grid-row:2/4;border:1px dashed #ffffff35;border-radius:17px;background:radial-gradient(circle,#343a68,#202442);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:10px}
.board-center b{font-size:19px;color:var(--gold)}.board-center span{font-size:11px;color:var(--muted);line-height:1.7;margin-top:6px}
.legend{display:flex;gap:14px;flex-wrap:wrap;color:var(--muted);font-size:12px;margin-top:13px}.legend b{color:var(--text)}
.setup label{display:block;color:var(--muted);font-size:13px;margin:12px 0 6px}.setup input{width:100%;padding:12px;border:1px solid var(--line);border-radius:12px;background:#12152d;color:white;outline:none}
.skills{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:9px}
.skill{background:#151932;color:var(--text);border:1px solid var(--line);border-radius:14px;padding:11px;text-align:left;transition:.2s}
.skill:hover{transform:translateY(-2px);border-color:#ffffff66}.skill.selected{border-color:var(--gold);box-shadow:0 0 0 2px #ffd16620;background:#302c45}
.skill b{display:block;font-size:14px;margin-bottom:4px}.skill span{font-size:11px;color:var(--muted);line-height:1.5}
.primary,.secondary{width:100%;padding:13px 16px;border-radius:13px;font-weight:850;margin-top:14px;transition:transform .15s,filter .15s}
.primary{background:linear-gradient(100deg,#ffdf83,#ffb84d);color:#33243a;box-shadow:0 8px 22px #ffbe5540}.secondary{background:#83dff0;color:#15243b}
.primary:hover,.secondary:hover{filter:brightness(1.06);transform:translateY(-2px)}button:disabled{opacity:.45;cursor:not-allowed;transform:none}
.scoregrid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.scorebox{background:#141832;border:1px solid var(--line);border-radius:14px;padding:12px}.scorebox small{display:block;color:var(--muted);font-size:11px}.scorebox strong{display:block;font-size:22px;margin:3px 0}.scorebox .pos{font-size:11px;color:#d9def4}
.progress{height:7px;border-radius:20px;background:#ffffff17;overflow:hidden;margin-top:8px}.progress i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--mint),var(--gold));transition:width .35s}
.status{margin:13px 0;background:#141832;border:1px solid var(--line);border-radius:14px;padding:13px;line-height:1.6;min-height:68px;font-size:14px}
.dicegrid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.dicebox{background:#141832;border:1px solid var(--line);border-radius:14px;padding:12px;text-align:center}.dicebox small{color:var(--muted)}.dice{font-size:34px;letter-spacing:4px;margin:5px 0}.total{font-size:12px;color:#e6e9ff}.rollanim{animation:shake .48s ease}
@keyframes shake{0%,100%{transform:rotate(0) scale(1)}20%{transform:rotate(-9deg) scale(1.12)}45%{transform:rotate(8deg) scale(1.12)}70%{transform:rotate(-5deg)}}
.actions{display:grid;grid-template-columns:1.4fr 1fr;gap:9px}.actions button{margin-top:12px}
.active-skill{font-size:12px;color:var(--gold);line-height:1.6;margin:10px 2px 0;min-height:20px}
.log{max-height:190px;overflow:auto;background:#141832;border-radius:13px;padding:10px 12px;font-size:12px;line-height:1.65;color:#dce1fa}.log p{margin:4px 0;border-bottom:1px solid #ffffff10;padding-bottom:4px}
.rules{font-size:11px;line-height:1.7;color:var(--muted);margin:12px 2px 0}
.hidden{display:none!important}
.overlay{position:fixed;inset:0;background:#080a19d9;display:flex;align-items:center;justify-content:center;padding:20px;z-index:5}
.modal{max-width:420px;width:100%;background:linear-gradient(145deg,#30345e,#1d203e);border:1px solid #ffffff35;border-radius:24px;padding:28px;text-align:center;box-shadow:0 25px 80px #0008;animation:pop .35s ease}
@keyframes pop{from{transform:scale(.8);opacity:0}to{transform:scale(1);opacity:1}}
.modal .trophy{font-size:58px}.modal h2{font-size:25px;color:var(--gold);margin:8px}.modal p{color:var(--muted);line-height:1.6}
@media(max-width:820px){.layout{grid-template-columns:1fr}.board{max-width:600px;margin:auto}.tile{min-height:90px}}
@media(max-width:420px){.wrap{padding:18px 10px 30px}.card{padding:13px;border-radius:18px}.board{gap:5px}.tile{min-height:78px;padding:5px 2px}.tile .emoji{font-size:22px}.tile strong{font-size:10px}.tile small{font-size:9px}.skills{gap:6px}.skill{padding:9px}.dice{font-size:29px}}
</style>
</head>
<body>
<div class="wrap">
<header><div class="eyebrow">LUCKY DICE ADVENTURE</div><h1>🎲 雙骰子大富翁對決</h1><p>擲出豹子、觸發奇遇，率先完成兩圈奪得冠軍！</p></header>
<div class="layout">
<section class="card">
<h2>🗺️ 冒險地圖｜12 格一圈・兩圈奪冠</h2>
<div class="board" id="board"></div>
<div class="legend"><span>🟡 <b>玩家</b>棋子</span><span>🔴 <b>電腦</b>棋子</span><span>🏁 起點／終點</span></div>
<p class="rules">地圖事件：❓ 機會卡、🔮 命運卡、💰 許願池、⚡ 加速站、🕳️ 泥沼區。只有對決勝者能移動；事件額外移動也會計入總步數。</p>
</section>
<section class="card">
<div id="setup" class="setup">
<h2>✨ 冒險者設定</h2>
<label for="playerName">你的冒險者名字</label><input id="playerName" maxlength="16" value="冒險者" placeholder="輸入名字">
<label>選擇一種本場限定技能（每種技能每場可用一次）</label>
<div class="skills">
<button class="skill selected" data-skill="purple"><b>💜 魔法紫</b><span>3 回合：玩家其中一顆骰子固定 6 點</span></button>
<button class="skill" data-skill="blue"><b>💙 星空藍</b><span>1 回合：玩家必定擲出豹子，點數隨機</span></button>
<button class="skill" data-skill="red"><b>❤️ 勇氣紅</b><span>1 回合：若電腦獲勝，抵銷勝利並禁止前進</span></button>
<button class="skill" data-skill="gold"><b>💛 幸運金</b><span>3 回合：電腦擲出豹子時持續重擲</span></button>
</div>
<button class="primary" id="startBtn">🚀 開始冒險</button>
</div>
<div id="game" class="hidden">
<h2>📊 對決戰況</h2>
<div class="scoregrid">
<div class="scorebox"><small id="playerLabel">🟡 玩家</small><strong id="playerLap">0 / 2 圈</strong><div class="pos" id="playerPos">🏁 起點</div><div class="progress"><i id="playerBar"></i></div></div>
<div class="scorebox"><small>🔴 電腦</small><strong id="computerLap">0 / 2 圈</strong><div class="pos" id="computerPos">🏁 起點</div><div class="progress"><i id="computerBar"></i></div></div>
</div>
<div class="status" id="status" aria-live="polite">冒險開始！準備好擲骰了嗎？</div>
<div class="dicegrid">
<div class="dicebox"><small id="playerDiceLabel">🟡 你</small><div class="dice" id="pdice">⚀ ⚀</div><div class="total" id="ptotal">總點數：—</div></div>
<div class="dicebox"><small>🔴 電腦</small><div class="dice" id="cdice">⚀ ⚀</div><div class="total" id="ctotal">總點數：—</div></div>
</div>
<div class="active-skill" id="skillStatus"></div>
<div class="actions"><button class="primary" id="rollBtn">🎲 擲骰對決</button><button class="secondary" id="resetBtn">↻ 重新開始</button></div>
<h2 style="margin-top:20px">📜 冒險紀錄</h2><div class="log" id="log"></div>
<p class="rules">規則：豹子通殺一般組合；雙方都是豹子或都不是豹子時比較總點數。總點數相同則平手，雙方不移動。技能從發動當回合起算。</p>
</div>
</section>
</div>
</div>
<div class="overlay hidden" id="resultOverlay" role="dialog" aria-modal="true">
<div class="modal"><div class="trophy" id="trophy">🏆</div><h2 id="resultTitle">冠軍！</h2><p id="resultText"></p><button class="primary" id="playAgain">再玩一場</button></div>
</div>
<script>
"use strict";
const BOARD=[
 {name:"起點",emoji:"🏁",type:"start"},{name:"草原",emoji:"🌿",type:"normal"},{name:"機會",emoji:"❓",type:"chance"},
 {name:"許願池",emoji:"💰",type:"wish"},{name:"加速站",emoji:"⚡",type:"boost"},{name:"命運",emoji:"🔮",type:"fate"},
 {name:"森林",emoji:"🌲",type:"normal"},{name:"機會",emoji:"❓",type:"chance"},{name:"泥沼區",emoji:"🕳️",type:"swamp"},
 {name:"許願池",emoji:"💰",type:"wish"},{name:"命運",emoji:"🔮",type:"fate"},{name:"加速站",emoji:"⚡",type:"boost"}
];
const SIZE=BOARD.length,TARGET=SIZE*2,FACES=["⚀","⚁","⚂","⚃","⚄","⚅"];
const SKILLS={
 purple:{name:"💜 魔法紫",duration:3,desc:"一顆骰子保證 6 點"},
 blue:{name:"💙 星空藍",duration:1,desc:"必定擲出豹子"},
 red:{name:"❤️ 勇氣紅",duration:1,desc:"抵銷電腦勝利"},
 gold:{name:"💛 幸運金",duration:3,desc:"電腦不能擲出豹子"}
};
let selected="purple",playerName="冒險者",playerPos=0,computerPos=0,round=1,activeSkill=null,skillLeft=0,skillUsed={},running=false;
const $=id=>document.getElementById(id);
function buildBoard(){
 const board=$("board");board.innerHTML="";
 // 以 4x4 方框路線排列：上排 0-3，右側 4-5，底排 6-9 反向，左側 10-11。
 const positions=[[1,1],[1,2],[1,3],[1,4],[2,4],[3,4],[4,4],[4,3],[4,2],[4,1],[3,1],[2,1]];
 for(let i=0;i<BOARD.length;i++){const s=BOARD[i],el=document.createElement("div");el.className="tile "+s.type;el.id="tile"+i;el.style.gridRow=positions[i][0];el.style.gridColumn=positions[i][1];el.innerHTML=`<div class="emoji">${s.emoji}</div><strong>${s.name}</strong><small>${i===0?"起點":s.type==="normal"?"安全路段":""}</small><div class="pieces" id="pieces${i}"></div>`;board.appendChild(el);}
 const center=document.createElement("div");center.className="board-center";center.style.gridArea="2 / 2 / 4 / 4";center.innerHTML="<b>🎲 兩圈奪冠</b><span>豹子通殺・命運奇遇<br>勇者與電腦的骰子對決<br>先抵達 24 步者獲勝</span>";board.appendChild(center);renderPieces();
}
function renderPieces(){for(let i=0;i<SIZE;i++)$("pieces"+i).textContent="";$("tile"+(playerPos%SIZE)).classList.add("current");$("tile"+(computerPos%SIZE)).classList.add("current");$("pieces"+(playerPos%SIZE)).textContent+="🟡";$("pieces"+(computerPos%SIZE)).textContent+="🔴";}
function log(message){const p=document.createElement("p");p.textContent=message;$("log").prepend(p);}
function update(){
 $("playerLap").textContent=Math.min(2,Math.floor(playerPos/SIZE))+" / 2 圈";$("computerLap").textContent=Math.min(2,Math.floor(computerPos/SIZE))+" / 2 圈";
 $("playerPos").textContent=playerPos>=TARGET?"🏆 已抵達終點":`📍 ${BOARD[playerPos%SIZE].emoji} ${BOARD[playerPos%SIZE].name}（${playerPos}/${TARGET}）`;
 $("computerPos").textContent=computerPos>=TARGET?"🏆 已抵達終點":`📍 ${BOARD[computerPos%SIZE].emoji} ${BOARD[computerPos%SIZE].name}（${computerPos}/${TARGET}）`;
 $("playerBar").style.width=Math.min(100,playerPos/TARGET*100)+"%";$("computerBar").style.width=Math.min(100,computerPos/TARGET*100)+"%";
 for(let i=0;i<SIZE;i++)$("tile"+i).classList.remove("current");renderPieces();
 $("skillStatus").textContent=activeSkill&&skillLeft>0?`${SKILLS[activeSkill].name} 生效中：${SKILLS[activeSkill].desc}（剩餘 ${skillLeft} 回合）`:"技能目前未生效";
}
function startGame(){playerName=$("playerName").value.trim()||"冒險者";playerPos=computerPos=0;round=1;activeSkill=null;skillLeft=0;skillUsed={purple:false,blue:false,red:false,gold:false};running=true;$("setup").classList.add("hidden");$("game").classList.remove("hidden");$("playerLabel").textContent="🟡 "+playerName;$("playerDiceLabel").textContent="🟡 "+playerName;$("log").innerHTML="";$("status").textContent="冒險開始！每回合可發動一種尚未使用的技能。";$("rollBtn").disabled=false;$("resultOverlay").classList.add("hidden");update();log("🏁 "+playerName+" 與電腦從起點出發！");}
function activateSkill(key){if(!key)return;if(skillUsed[key]){log("⚠️ 該技能本場已經使用過。");return;}skillUsed[key]=true;activeSkill=key;skillLeft=SKILLS[key].duration;log(`✨ 發動 ${SKILLS[key].name}！${SKILLS[key].desc}，持續 ${skillLeft} 回合。`);}
function triggerTileEvent(pos,label){
 if(pos>=TARGET)return pos;
 const tile=BOARD[pos%SIZE];$("status").textContent=`📍 ${label} 停在【${tile.emoji} ${tile.name}】！`;
 if(tile.type==="chance"){
  const choices=[["機會卡：順風前進 2 步！",2],["機會卡：幸運女神祝福，前進 3 步！",3],["機會卡：微風吹拂，前進 1 步！",1]];
  const [msg,n]=choices[Math.floor(Math.random()*choices.length)];log("❓ "+label+" "+msg);pos+=n;
 }else if(tile.type==="fate"){
  const choices=[["命運卡：遇到迷霧，後退 2 步！",-2],["命運卡：踩到香蕉皮，後退 1 步！",-1],["命運卡：神秘傳送門，前進 2 步！",2]];
  const [msg,n]=choices[Math.floor(Math.random()*choices.length)];log("🔮 "+label+" "+msg);pos=Math.max(0,pos+n);
 }else if(tile.type==="wish"){const n=Math.floor(Math.random()*3)+1;log(`💰 ${label} 許願成功！額外前進 ${n} 步！`);pos+=n;
 }else if(tile.type==="boost"){log("⚡ "+label+" 踩到加速裝置，衝刺前進 3 步！");pos+=3;
 }else if(tile.type==="swamp"){log("🕳️ "+label+" 陷入泥沼區，艱難地後退 2 步！");pos=Math.max(0,pos-2);}
 return pos;
}
function moveWinner(who,steps,label){
 const old=who==="player"?playerPos:computerPos;let next=old+steps;
 log(`🏃 ${label} 因獲勝前進 ${steps} 步！`);
 // 踩到的第一格觸發事件；事件移動也計入總步數，並以 0 為下限。
 if(next<TARGET){const landing=BOARD[next%SIZE];log(`📍 ${label} 停在【${landing.emoji} ${landing.name}】。`);next=triggerTileEvent(next,label);}
 if(who==="player")playerPos=Math.max(0,next);else computerPos=Math.max(0,next);
 if(playerPos>=TARGET||computerPos>=TARGET){finish(playerPos>=TARGET);return;}
 update();
}
function finish(playerWon){running=false;$("rollBtn").disabled=true;$("trophy").textContent=playerWon?"🏆":"🤖";$("resultTitle").textContent=playerWon?"恭喜奪冠！":"電腦獲得冠軍！";$("resultText").textContent=playerWon?`${playerName} 率先完成兩圈，成為雙骰子大富翁冠軍！`:"電腦率先完成兩圈。再挑戰一次，贏回冠軍吧！";$("resultOverlay").classList.remove("hidden");}
function rollDice(){
 if(!running)return;
 const chosen=$("skillChoice")?.value||"";
 if(chosen){activateSkill(chosen);$("skillChoice").value="";}
 let p1,p2,c1,c2;
 if(activeSkill==="blue"&&skillLeft>0){p1=Math.ceil(Math.random()*6);p2=p1;}
 else if(activeSkill==="purple"&&skillLeft>0){p1=6;p2=Math.ceil(Math.random()*6);}
 else{p1=Math.ceil(Math.random()*6);p2=Math.ceil(Math.random()*6);}
 c1=Math.ceil(Math.random()*6);c2=Math.ceil(Math.random()*6);
 if(activeSkill==="gold"&&skillLeft>0){while(c1===c2){c1=Math.ceil(Math.random()*6);c2=Math.ceil(Math.random()*6);}}
 const pt=p1+p2,ct=c1+c2,pairP=p1===p2,pairC=c1===c2;
 $("pdice").textContent=FACES[p1-1]+" "+FACES[p2-1];$("cdice").textContent=FACES[c1-1]+" "+FACES[c2-1];
 $("ptotal").textContent=`總點數：${pt}${pairP?" 🔥 豹子":""}`;$("ctotal").textContent=`總點數：${ct}${pairC?" 🔥 豹子":""}`;
 ["pdice","cdice"].forEach(id=>{$(id).classList.remove("rollanim");void $(id).offsetWidth;$(id).classList.add("rollanim");});
 log(`第 ${round} 回合｜${playerName} 擲出 ${p1}+${p2}=${pt}${pairP?"（豹子）":""}；電腦擲出 ${c1}+${c2}=${ct}${pairC?"（豹子）":""}。`);
 let winner="tie";if(pairP&&!pairC)winner="player";else if(pairC&&!pairP)winner="computer";else if(pt>ct)winner="player";else if(ct>pt)winner="computer";
 if(winner==="tie"){$("status").textContent="🤝 雙方點數相同，平手！雙方原地不動。";log("🤝 本回合平手，雙方不移動。");}
 else if(winner==="player"){$("status").textContent=pairP&&!pairC?"🔥 你的豹子通殺！你贏得本回合！":`🎉 你獲勝！依總點數前進 ${pt} 步。`;moveWinner("player",pt,"🟡 "+playerName);}
 else if(activeSkill==="red"&&skillLeft>0){$("status").textContent="🛡️ 勇氣紅發動！抵銷電腦勝利，電腦本回合不前進！";log("❤️ 勇氣紅成功抵銷電腦勝場，電腦不移動。");}
 else{$("status").textContent=pairC&&!pairP?"💀 電腦擲出豹子通殺！":"🤖 電腦獲勝！電腦依總點數前進。";moveWinner("computer",ct,"🔴 電腦");}
 if(!running)return;
 if(skillLeft>0){skillLeft--;if(skillLeft===0){log(`${SKILLS[activeSkill].name} 效果結束。`);activeSkill=null;}}
 round++;update();
}
function resetToSetup(){running=false;$("game").classList.add("hidden");$("setup").classList.remove("hidden");$("resultOverlay").classList.add("hidden");}
document.querySelectorAll(".skill").forEach(btn=>btn.addEventListener("click",()=>{document.querySelectorAll(".skill").forEach(x=>x.classList.remove("selected"));btn.classList.add("selected");selected=btn.dataset.skill;}));
$("startBtn").addEventListener("click",startGame);$("rollBtn").addEventListener("click",rollDice);$("resetBtn").addEventListener("click",resetToSetup);$("playAgain").addEventListener("click",startGame);
buildBoard();
</script>
</body>
</html>
