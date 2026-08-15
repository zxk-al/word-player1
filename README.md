<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>生词播放器</title>
    <style>
        :root {
            --bg:#ffffff;
            --text:#222222;
            --card:#f7f7f7;
            --primary:#2563eb;
            --border:#dddddd;
        }
        .dark{
            --bg:#121212;
            --text:#eeeeee;
            --card:#1e1e1e;
            --primary:#3b82f6;
            --border:#333333;
        }
        *{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,-apple-system,sans-serif;}
        body{background:var(--bg);color:var(--text);min-height:100vh;padding:16px;transition:background 0.3s,color 0.3s;}
        .container{max-width:720px;margin:0 auto;}
        .header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;flex-wrap:wrap;gap:8px;}
        h1{font-size:22px;font-weight:600;}
        button{background:var(--primary);color:white;border:none;padding:8px 14px;border-radius:8px;font-size:15px;cursor:pointer;margin:3px;}
        button.secondary{background:#666666;}
        textarea{width:100%;min-height:140px;background:var(--card);color:var(--text);border:1px solid var(--border);border-radius:8px;padding:10px;font-size:15px;margin-bottom:12px;}
        .panel{background:var(--card);border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:14px;}
        .word-display{font-size:32px;text-align:center;padding:30px 10px;font-weight:500;}
        .expand-desc{font-size:18px;text-align:center;margin-top:12px;color:#888;}
        .list-item{padding:6px;border-bottom:1px solid var(--border);display:flex;gap:8px;align-items:center;}
        .list-item input{flex:1;background:transparent;color:var(--text);border:1px solid var(--border);padding:4px;border-radius:4px;}
        .state-text{margin:8px 0;font-size:15px;display:flex;align-items:center;gap:10px;flex-wrap:wrap;}
        .slider-wrap{display:flex;align-items:center;gap:10px;margin:8px 0;flex-wrap:wrap;}
        select{background:var(--card);color:var(--text);border:1px solid var(--border);padding:6px;border-radius:6px;font-size:15px;}

        details{margin-top:10px;}
        summary{cursor:pointer;padding:6px 4px;font-weight:500;font-size:15px;user-select:none;}
    </style>
</head>
<body>
<div class="container">
    <div class="header">
        <h1>生词播放器</h1>
        <button id="toggleTheme">切换深色/浅色</button>
    </div>

    <div class="panel">
        <h3>导入新词表（格式：单词,释义，一行一条）</h3>
        <textarea id="importText" placeholder="例：
ambition,n.野心，志向
dilemma,n.困境"></textarea>
        <div>
            <button id="btnImport">导入并生成新词表</button>
            <button id="btnExport" class="secondary">导出当前词表txt</button>
        </div>
        <div class="state-text">
            词表切换：
            <select id="listSelector"></select>
            <button id="deleteListBtn" class="secondary">删除当前词表</button>
            <label><input type="checkbox" id="shuffleCheck"> 随机播放</label>
        </div>
        <div id="previewWrap"></div>
    </div>

    <div class="panel">
        <div class="state-text">播放状态：<span id="playStatus">已暂停</span></div>
        <div class="slider-wrap">
            <span>语速：</span>
            <input type="range" id="rateSlider" min="0.6" max="1.8" step="0.1" value="1">
            <span id="rateVal">1.0</span>
        </div>
        <div class="word-display" id="wordBox">—</div>
        <div class="expand-desc">
            <button id="toggleDescBtn">显示释义</button>
            <div id="descBox" style="display:none;margin-top:8px;"></div>
        </div>
        <div style="text-align:center;margin-top:20px;">
            <button id="prevBtn">上一条</button>
            <button id="playBtn">播放/暂停</button>
            <button id="nextBtn">下一条</button>
        </div>
    </div>
</div>

<script>
const synth = window.speechSynthesis;
let listData = JSON.parse(localStorage.getItem("wordPlayerLists")||"{}");
let currentListId = localStorage.getItem("currentListId")||"";
let currentIndex = 0;
let isPlaying = false;
let showDesc = false;
let speakingLock = false;
let timerHandles = [];

const importText = document.getElementById("importText");
const btnImport = document.getElementById("btnImport");
const btnExport = document.getElementById("btnExport");
const listSelector = document.getElementById("listSelector");
const deleteListBtn = document.getElementById("deleteListBtn");
const previewWrap = document.getElementById("previewWrap");
const playStatus = document.getElementById("playStatus");
const rateSlider = document.getElementById("rateSlider");
const rateVal = document.getElementById("rateVal");
const wordBox = document.getElementById("wordBox");
const toggleDescBtn = document.getElementById("toggleDescBtn");
const descBox = document.getElementById("descBox");
const prevBtn = document.getElementById("prevBtn");
const playBtn = document.getElementById("playBtn");
const nextBtn = document.getElementById("nextBtn");
const toggleTheme = document.getElementById("toggleTheme");
const shuffleCheck = document.getElementById("shuffleCheck");

if(localStorage.getItem("darkMode")==="1") document.body.classList.add("dark");
toggleTheme.onclick=()=>{
    document.body.classList.toggle("dark");
    localStorage.setItem("darkMode",document.body.classList.contains("dark")?"1":"0");
}

rateSlider.oninput=()=>{
    rateVal.innerText = parseFloat(rateSlider.value).toFixed(1);
}

function saveStorage(){
    localStorage.setItem("wordPlayerLists",JSON.stringify(listData));
    localStorage.setItem("currentListId",currentListId);
}

function refreshListSelector(){
    listSelector.innerHTML="";
    const keys = Object.keys(listData).sort((a,b)=>b.localeCompare(a));
    keys.forEach(k=>{
        const opt = document.createElement("option");
        opt.value=k;
        opt.innerText = listData[k].name;
        if(k===currentListId) opt.selected=true;
        listSelector.appendChild(opt);
    })
    if(keys.length===0){
        currentListId="";
        saveStorage();
    }
}

listSelector.onchange=()=>{
    currentListId = listSelector.value;
    currentIndex=0;
    stopPlay();
    saveStorage();
    renderPreview();
    renderWord();
}

deleteListBtn.onclick=()=>{
    if(!currentListId) return;
    if(!confirm("确定删除该词表？")) return;
    delete listData[currentListId];
    currentListId="";
    stopPlay();
    saveStorage();
    refreshListSelector();
    renderPreview();
    renderWord();
}

function renderPreview(){
    previewWrap.innerHTML="";
    if(!currentListId||!listData[currentListId]) return;
    const arr = listData[currentListId].words;

    let html = `
    <details>
        <summary>📝 点击展开/收起词条编辑列表（共${arr.length}条）</summary>
    `;
    arr.forEach((w,i)=>{
        html += `
            <div class="list-item">
                <span>${i+1}</span>
                <input class="iw" data-idx="${i}" type="text" value="${w.word}" placeholder="单词">
                <input class="id" data-idx="${i}" type="text" value="${w.desc}" placeholder="释义">
            </div>
        `;
    })
    html += `</details>`;
    previewWrap.innerHTML = html;

    document.querySelectorAll(".iw,.id").forEach(inp=>{
        inp.onchange=()=>{
            const idx = parseInt(inp.dataset.idx);
            if(inp.classList.contains("iw")) listData[currentListId].words[idx].word = inp.value.trim();
            else listData[currentListId].words[idx].desc = inp.value.trim();
            saveStorage();
            renderWord();
        }
    })
}

btnImport.onclick=()=>{
    const txt = importText.value.trim();
    if(!txt){alert("请粘贴词表内容");return;}
    const lines = txt.split("\n").filter(line=>line.trim());
    const words = [];
    for(let l of lines){
        const sp = l.split(",");
        const w = sp[0]?.trim()||"";
        const d = sp.slice(1).join(",")?.trim()||"";
        if(w) words.push({word:w,desc:d});
    }
    if(words.length===0){alert("未能解析词条");return;}
    const lid = Date.now().toString();
    listData[lid]={
        name:"词表_"+new Date().toLocaleDateString(),
        words:words
    }
    currentListId = lid;
    currentIndex=0;
    stopPlay();
    saveStorage();
    refreshListSelector();
    renderPreview();
    renderWord();
    importText.value="";
}

btnExport.onclick = ()=>{
    if(!currentListId || !listData[currentListId]){
        alert("没有选中词表");
        return;
    }
    const arr = listData[currentListId].words;
    let content = "";
    arr.forEach(item=>{
        content += `${item.word},${item.desc}\n`;
    })
    const blob = new Blob([content],{type:"text/plain;charset=utf-8"});
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = listData[currentListId].name + ".txt";
    a.click();
    URL.revokeObjectURL(a.href);
}

function getCurrentWord(){
    if(!currentListId||!listData[currentListId]) return null;
    const arr = listData[currentListId].words;
    if(arr.length===0) return null;
    return arr[currentIndex];
}

function renderWord(){
    const wd = getCurrentWord();
    if(!wd){
        wordBox.innerText="无词条";
        descBox.innerText="";
        return;
    }
    wordBox.innerText = wd.word;
    descBox.innerText = wd.desc;
}

toggleDescBtn.onclick=()=>{
    showDesc = !showDesc;
    if(showDesc){
        descBox.style.display="block";
        toggleDescBtn.innerText="隐藏释义";
    }else{
        descBox.style.display="none";
        toggleDescBtn.innerText="显示释义";
    }
}

function clearAllTimer(){
    timerHandles.forEach(t=>clearTimeout(t));
    timerHandles = [];
}

function stopPlay(){
    isPlaying=false;
    synth.cancel();
    speakingLock = false;
    clearAllTimer();
    playStatus.innerText="已暂停";
}
function startPlay(){
    if(!getCurrentWord()) return;
    isPlaying=true;
    playStatus.innerText="播放中";
    playOne();
}

function sleep(ms){
    return new Promise(res=>{
        const tid = setTimeout(res,ms);
        timerHandles.push(tid);
    })
}

function playOne(){
    if(!isPlaying || speakingLock) return;
    const wd = getCurrentWord();
    if(!wd){stopPlay();return;}
    synth.cancel();
    const rate = parseFloat(rateSlider.value);
    speakingLock = true;

    async function runSequence(){
        try{
            for(let r=0;r<3;r++){
                if(!isPlaying){speakingLock=false;return;}
                await speak(wd.word,rate);
                await sleep(500);
            }
            await sleep(2000);
            if(wd.desc.trim()){
                await speak(wd.desc,rate);
                await sleep(3000);
            }

            if(!isPlaying){speakingLock=false;return;}
            const arr = listData[currentListId].words;
            if(shuffleCheck.checked){
                let newIdx;
                do{
                    newIdx = Math.floor(Math.random()*arr.length);
                }while(arr.length>1 && newIdx === currentIndex);
                currentIndex = newIdx;
            }else{
                currentIndex++;
                if(currentIndex>=arr.length) currentIndex=0;
            }
            renderWord();
            speakingLock = false;
            const tid = setTimeout(()=>{if(isPlaying) playOne();},100);
            timerHandles.push(tid);
        }catch(e){
            speakingLock = false;
        }
    }
    runSequence();
}

function speak(text,rate){
    return new Promise(resolve=>{
        if(!text||text.trim()===""){resolve();return;}
        const u = new SpeechSynthesisUtterance(text);
        u.rate = rate;
        u.lang = "en‑US";
        u.onend = ()=>{resolve();};
        u.onerror = ()=>{resolve();};
        synth.speak(u);
    })
}

playBtn.onclick=()=>{
    if(isPlaying){stopPlay();}else{startPlay();}
}
prevBtn.onclick=()=>{
    stopPlay();
    if(!currentListId) return;
    const arr = listData[currentListId].words;
    currentIndex--;
    if(currentIndex<0) currentIndex=arr.length-1;
    renderWord();
}
nextBtn.onclick=()=>{
    stopPlay();
    if(!currentListId) return;
    const arr = listData[currentListId].words;
    currentIndex++;
    if(currentIndex>=arr.length) currentIndex=0;
    renderWord();
}

refreshListSelector();
renderPreview();
renderWord();
</script>
</body>
</html>
