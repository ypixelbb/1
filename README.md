[단어장 (1).html](https://github.com/user-attachments/files/27561506/1.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>스마트 보카 v13 - 프리미엄 보이스</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css">
    
    <style>
        /* 1. 디자인 시스템 */
        :root {
            --primary: #7F77DD;
            --primary-light: #EEEDFE;
            --bg-page: #f8f9fa;
            --bg-card: #ffffff;
            --text: #333333;
            --text-sub: #888888;
            --border: #ececec;
            --danger: #ff4d4d;
            --success: #4ade80;
            --radius-pill: 50px;
            --radius-card: 16px;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Pretendard', sans-serif; }
        body { background: var(--bg-page); display: flex; justify-content: center; color: var(--text); }
        .app { width: 100%; max-width: 600px; background: #fff; min-height: 100vh; padding: 20px; position: relative; box-shadow: 0 0 20px rgba(0,0,0,0.05); }

        /* Navigation */
        .tabs { display: flex; border-bottom: 1px solid var(--border); margin-bottom: 25px; }
        .tab { flex: 1; padding: 15px; text-align: center; cursor: pointer; border-bottom: 2px solid transparent; color: var(--text-sub); font-size: 14px; transition: 0.3s; }
        .tab.active { color: var(--primary); border-bottom-color: var(--primary); font-weight: bold; }
        .section { display: none; } .section.active { display: block; }

        /* 단어장 애니메이션 */
        .deck-container { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 25px; align-items: center; }
        .deck-pill {
            position: relative; display: flex; align-items: center; width: 44px; height: 44px;
            background: #fff; border: 1px solid var(--border); border-radius: var(--radius-pill);
            cursor: pointer; overflow: hidden; transition: width 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            white-space: nowrap;
        }
        .deck-pill:hover, .deck-pill.active { width: 160px; border-color: var(--primary); background: var(--primary-light); }
        .deck-icon-circle { min-width: 42px; height: 42px; display: flex; align-items: center; justify-content: center; font-size: 20px; }
        .deck-name-text { font-size: 13px; font-weight: 600; opacity: 0; transition: opacity 0.3s; color: var(--text); }
        .deck-pill:hover .deck-name-text, .deck-pill.active .deck-name-text { opacity: 1; }

        /* 단어 관리 섹션 내 단어 리스트 디자인 (요청사항 반영) */
        .word-card {
            display: flex; align-items: center; justify-content: space-between; 
            padding: 15px; border-bottom: 1px solid var(--border); 
            background: #fff; margin-bottom: 8px; border-radius: 12px;
            transition: 0.2s; border: 1px solid transparent;
        }
        .word-card:hover { border-color: var(--primary-light); background: #fafafa; transform: scale(1.01); }
        .tts-btn-cute {
            width: 32px; height: 32px; border-radius: 50%; border: none;
            background: var(--primary-light); color: var(--primary);
            cursor: pointer; display: flex; align-items: center; justify-content: center;
            font-size: 14px; transition: 0.2s;
        }
        .tts-btn-cute:hover { background: var(--primary); color: #fff; transform: scale(1.1); }

        /* 나머지 공통 UI */
        .mgmt-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px; gap: 10px; }
        .search-box { flex: 1; position: relative; }
        .search-box input { width: 100%; padding: 10px 15px 10px 35px; border: 1px solid var(--border); border-radius: 30px; font-size: 14px; }
        .search-box i { position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: var(--text-sub); }
        .circle-btn { width: 40px; height: 40px; border-radius: 50%; border: none; background: var(--primary); color: #fff; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 20px; transition: 0.2s; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        .circle-btn.download { background: #27ae60; }
        .box-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(130px, 1fr)); gap: 12px; }
        .box-card { background: #fff; border: 1px solid var(--border); border-radius: var(--radius-card); padding: 15px; cursor: pointer; position: relative; transition: 0.2s; }
        .box-card.completed { background: #f0fdf4; border-color: var(--success); }
        .review-badge { position: absolute; top: -5px; left: -5px; background: var(--danger); color: #fff; font-size: 10px; padding: 3px 8px; border-radius: 10px; font-weight: bold; animation: pulse 2s infinite; }
        @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.05); } }

        /* Flashcard */
        .card-flip { perspective: 1000px; width: 100%; height: 320px; margin: 20px 0; cursor: pointer; }
        .card-inner { position: relative; width: 100%; height: 100%; transition: transform 0.45s; transform-style: preserve-3d; }
        .card-flip.flipped .card-inner { transform: rotateY(180deg); }
        .card-face { position: absolute; width: 100%; height: 100%; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 25px; border: 1px solid var(--border); border-radius: 20px; background: #fff; }
        .card-back { transform: rotateY(180deg); background: #fdfbf7; }

        .modal-ov { position: fixed; inset: 0; background: rgba(0,0,0,0.6); display: flex; align-items: center; justify-content: center; z-index: 999; }
        .modal { background: #fff; width: 90%; max-width: 400px; border-radius: 20px; padding: 25px; box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
        input, select, textarea { width: 100%; padding: 12px; border: 1px solid #eee; border-radius: 10px; font-size: 14px; margin-bottom: 10px; }
        .btn-m { flex: 1; padding: 12px; border-radius: 10px; border: none; cursor: pointer; font-weight: bold; }
        .btn-p { background: var(--primary); color: #fff; }
        .btn-g { background: #eee; color: #555; }
        .btn-d { background: var(--danger); color: #fff; }

        /* 아이콘 피커 */
        .icon-picker { display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0; }
        .icon-chip { width: 38px; height: 38px; display: flex; align-items: center; justify-content: center; border: 1px solid var(--border); border-radius: 50%; cursor: pointer; font-size: 20px; }
        .icon-chip.selected { border-color: var(--primary); background: var(--primary-light); transform: scale(1.1); }
    </style>
</head>
<body>

<div class="app">
    <div class="tabs">
        <div class="tab active" onclick="showTab('decks')">단어장</div>
        <div class="tab" onclick="showTab('words')">단어 관리</div>
        <div id="tab-study-active" class="tab" style="display:none;" onclick="showTab('study')">학습 중</div>
    </div>

    <!-- 1. 단어장 섹션 -->
    <div id="sec-decks" class="section active">
        <div class="deck-container" id="deck-pill-container"></div>
        <div id="box-area" style="display:none;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px; border-top:1px solid #eee; padding-top:20px;">
                <h4 id="box-title" style="font-size:15px;">📦 학습 박스</h4>
                <select id="box-size-select" onchange="updateBoxSize()" style="width:90px; padding:4px;">
                    <option value="10">10개씩</option><option value="20">20개씩</option><option value="50" selected>50개씩</option>
                </select>
            </div>
            <div id="box-grid-container" class="box-grid"></div>
        </div>
    </div>

    <!-- 2. 단어 관리 섹션 -->
    <div id="sec-words" class="section">
        <div class="mgmt-header">
            <div class="search-box">
                <i class="ti ti-search"></i>
                <input type="text" id="word-search" placeholder="검색..." oninput="renderWordList()">
            </div>
            <div style="display:flex; gap:10px;">
                <button class="circle-btn download" onclick="downloadExcel()"><i class="ti ti-download"></i></button>
                <button class="circle-btn" onclick="openAddChoiceModal()"><i class="ti ti-plus"></i></button>
            </div>
        </div>
        <div id="word-list-container"></div>
    </div>

    <!-- 3. 학습 섹션 -->
    <div id="sec-study" class="section"><div id="study-ui"></div></div>
    <div id="modal-wrap"></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
<script>
// --- 데이터 상태 ---
let state = {
    decks: JSON.parse(localStorage.getItem('fc_decks')) || [{id:'d1', name:'기본 단어장', icon:'📚', lang:'영어'}],
    words: JSON.parse(localStorage.getItem('fc_words')) || [],
    history: JSON.parse(localStorage.getItem('fc_history')) || {},
    curDeckId: localStorage.getItem('fc_cur_deck') || 'd1',
    boxSize: 50, studyWords: [], studyIdx: 0, studyFlipped: false, curBoxIdx: -1, activeTab: 'decks'
};

const iconList = ['📚', '🇺🇸', '🇬🇧', '🇪🇸', '🇩🇪', '🇯🇵', '🇰🇷', '🇨🇳', '✈️', '💼', '📝', '🌟', '🐱'];

function saveData() {
    localStorage.setItem('fc_decks', JSON.stringify(state.decks));
    localStorage.setItem('fc_words', JSON.stringify(state.words));
    localStorage.setItem('fc_history', JSON.stringify(state.history));
    localStorage.setItem('fc_cur_deck', state.curDeckId);
}

// --- 고품질 TTS 기능 (요청 로직 반영) ---
function speak(text) {
    if (!window.speechSynthesis) return;
    window.speechSynthesis.cancel();

    const deck = state.decks.find(d => d.id === state.curDeckId);
    const msg = new SpeechSynthesisUtterance(text);
    const voices = window.speechSynthesis.getVoices();

    const langMap = {'영어':'en','스페인어':'es','독일어':'de','일본어':'ja','한국어':'ko','프랑스어':'fr'};
    const targetLangCode = langMap[deck.lang] || 'en';

    // Google이나 Microsoft Online 고품질 목소리를 우선 선택
    const premiumVoice = voices.find(v => (v.name.includes('Google') || v.name.includes('Online')) && v.lang.startsWith(targetLangCode)) 
                       || voices.find(v => v.lang.startsWith(targetLangCode));

    if (premiumVoice) msg.voice = premiumVoice;
    msg.lang = targetLangCode;
    window.speechSynthesis.speak(msg);
}

// 음성 초기 로드 (브라우저용)
window.speechSynthesis.onvoiceschanged = () => window.speechSynthesis.getVoices();

// --- 공통 기능 ---
function showTab(name) {
    state.activeTab = name;
    document.querySelectorAll('.tab').forEach(t => t.classList.toggle('active', t.onclick.toString().includes(name)));
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.getElementById('sec-' + name).classList.add('active');
    if(name === 'decks') renderDashboard();
    if(name === 'words') renderWordList();
}

function closeModal() { document.getElementById('modal-wrap').innerHTML = ''; }

// --- 단어 관리 섹션 렌더링 (디자인 개편) ---
function renderWordList() {
    const cont = document.getElementById('word-list-container');
    const q = document.getElementById('word-search').value.toLowerCase();
    let words = state.words.filter(w => w.deckId === state.curDeckId);
    
    if(q) words = words.filter(w => w.front.toLowerCase().includes(q) || w.back.toLowerCase().includes(q));

    if (words.length === 0) {
        cont.innerHTML = '<p style="text-align:center; color:#ccc; padding:40px; font-size:14px;">단어를 추가해 주세요.</p>';
        return;
    }

    cont.innerHTML = words.map(w => `
        <div class="word-card">
            <div style="flex:1;">
                <div style="display:flex; align-items:center; gap:8px;">
                    <b style="font-size:16px;">${w.front}</b>
                    <button class="tts-btn-cute" onclick="speak('${w.front.replace(/'/g, "\\'")}')">
                        <i class="ti ti-volume"></i>
                    </button>
                </div>
                <div style="font-size:14px; color:var(--primary); margin-top:3px; font-weight:500;">${w.back}</div>
            </div>
            <button onclick="deleteWord(${w.id})" style="background:none; border:none; color:var(--danger); cursor:pointer; padding:5px;">
                <i class="ti ti-trash" style="font-size:18px;"></i>
            </button>
        </div>
    `).join('');
}

function deleteWord(id) {
    if(confirm('이 단어를 삭제하시겠습니까?')) {
        state.words = state.words.filter(w => w.id !== id);
        saveData();
        renderWordList();
        renderDashboard();
    }
}

// --- 대시보드 & 박스 (기존 애니메이션 유지) ---
function renderDashboard() {
    const deckCont = document.getElementById('deck-pill-container');
    const boxArea = document.getElementById('box-area');
    const boxGrid = document.getElementById('box-grid-container');
    deckCont.innerHTML = state.decks.map(d => `<div class="deck-pill ${d.id === state.curDeckId ? 'active' : ''}" onclick="selectDeck('${d.id}')"><div class="deck-icon-circle">${d.icon || '📚'}</div><div class="deck-name-text">${d.name}</div><div style="position:absolute; right:8px; display:none;" class="deck-opt-dot" onclick="openDeckEditMenu(event, '${d.id}')">...</div></div>`).join('') + `<div class="circle-btn" style="width:40px; height:40px; background:#eee; color:#666;" onclick="openAddDeckModal()"><i class="ti ti-plus"></i></div>`;
    
    // 호버 시 ... 노출 스타일링
    document.querySelectorAll('.deck-pill').forEach(p => {
        p.onmouseenter = () => { if(p.querySelector('.deck-opt-dot')) p.querySelector('.deck-opt-dot').style.display='block'; }
        p.onmouseleave = () => { if(p.querySelector('.deck-opt-dot')) p.querySelector('.deck-opt-dot').style.display='none'; }
    });

    if (state.curDeckId) {
        boxArea.style.display = 'block';
        const words = state.words.filter(w => w.deckId === state.curDeckId);
        const boxCount = Math.ceil(words.length / state.boxSize);
        boxGrid.innerHTML = '';
        for(let i=0; i < boxCount; i++) {
            const hist = state.history[`${state.curDeckId}_${i}`] || {completed: false, date: '-'};
            const badge = checkReviewNeeded(hist.date) ? `<div class="review-badge">🔥 복습</div>` : '';
            boxGrid.innerHTML += `<div class="box-card ${hist.completed ? 'completed' : ''}" onclick="openStudyOptions(${i})">${badge}<b>Box ${i+1}</b><br><small style="color:#888">${i*state.boxSize+1}~${Math.min((i+1)*state.boxSize, words.length)}</small></div>`;
        }
    }
}

function selectDeck(id) { state.curDeckId = id; saveData(); renderDashboard(); }
function updateBoxSize() { state.boxSize = parseInt(document.getElementById('box-size-select').value); renderDashboard(); }

// --- 기타 단어장 관리 모달 ---
function openAddDeckModal() {
    document.getElementById('modal-wrap').innerHTML = `<div class="modal-ov" onclick="closeModal()"><div class="modal" onclick="event.stopPropagation()"><h3>새 단어장</h3><input type="text" id="new-deck-name" placeholder="이름"><div class="icon-picker">${iconList.map(i=>`<div class="icon-chip" onclick="selectIcon(this, '${i}')">${i}</div>`).join('')}</div><input type="hidden" id="new-deck-icon" value="📚"><select id="new-deck-lang"><option>영어</option><option>스페인어</option><option>독일어</option><option>일본어</option><option>한국어</option></select><div class="btn-group"><button class="btn-m btn-g" onclick="closeModal()">취소</button><button class="btn-m btn-p" onclick="saveNewDeck()">생성</button></div></div></div>`;
}
function selectIcon(el, icon) { document.querySelectorAll('.icon-chip').forEach(c=>c.classList.remove('selected')); el.classList.add('selected'); document.getElementById('new-deck-icon').value = icon; }
function saveNewDeck() { const name = document.getElementById('new-deck-name').value.trim(); if(!name) return; const id = 'd'+Date.now(); state.decks.push({id, name, icon:document.getElementById('new-deck-icon').value, lang:document.getElementById('new-deck-lang').value}); state.curDeckId = id; saveData(); closeModal(); renderDashboard(); }

// [단어 추가/엑셀 기능 등 기존 기능 보존]
function openAddChoiceModal() { document.getElementById('modal-wrap').innerHTML = `<div class="modal-ov" onclick="closeModal()"><div class="modal" onclick="event.stopPropagation()"><h3>추가 방식</h3><button class="btn-m btn-g" style="width:100%; margin-bottom:10px; text-align:left;" onclick="openManualInput()">직접 입력</button><button class="btn-m btn-g" style="width:100%; text-align:left;" onclick="openExcelInput()">엑셀 업로드</button></div></div>`; }
function openManualInput() { document.getElementById('modal-wrap').innerHTML = `<div class="modal-ov" onclick="closeModal()"><div class="modal" onclick="event.stopPropagation()"><h3>직접 입력</h3><br><input type="text" id="m-f" placeholder="단어"><input type="text" id="m-b" placeholder="뜻"><input type="text" id="m-e" placeholder="예문"><input type="text" id="m-em" placeholder="예문 뜻"><button class="btn-p" onclick="saveM()">저장</button></div></div>`; }
function saveM() { const f=document.getElementById('m-f').value.trim(), b=document.getElementById('m-b').value.trim(); if(!f||!b) return; state.words.push({id:Date.now(), deckId:state.curDeckId, front:f, back:b, example:document.getElementById('m-e').value, exMeaning:document.getElementById('m-em').value, wrong:0}); saveData(); closeModal(); renderWordList(); renderDashboard(); }
function openExcelInput() { document.getElementById('modal-wrap').innerHTML = `<div class="modal-ov" onclick="closeModal()"><div class="modal" onclick="event.stopPropagation()"><h3>엑셀 업로드</h3><br><div style="border:2px dashed #ddd; padding:30px; text-align:center; border-radius:15px; cursor:pointer;" onclick="document.getElementById('xl-in').click()">A, B, C, D열 순서 선택<input type="file" id="xl-in" hidden accept=".xlsx" onchange="processExcel(this)"></div></div></div>`; }
function processExcel(input) { const reader=new FileReader(); reader.onload=(e)=>{ const wb=XLSX.read(e.target.result,{type:'binary'}); const data=XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]],{header:1}); data.slice(1).forEach(r=>{ if(r[0]&&r[1]) state.words.push({id:Date.now()+Math.random(), deckId:state.curDeckId, front:String(r[0]), back:String(r[1]), example:String(r[2]||''), exMeaning:String(r[3]||''), wrong:0}); }); saveData(); closeModal(); renderWordList(); renderDashboard(); }; reader.readAsBinaryString(input.files[0]); }
function downloadExcel() { const deck=state.decks.find(d=>d.id===state.curDeckId); const words=state.words.filter(w=>w.deckId===state.curDeckId); if(!words.length) return alert('단어가 없습니다.'); const data=[["단어","뜻","예문","예문 뜻"]]; words.forEach(w=>data.push([w.front,w.back,w.example,w.exMeaning])); const ws=XLSX.utils.aoa_to_sheet(data); const wb=XLSX.utils.book_new(); XLSX.utils.book_append_sheet(wb,ws,"Sheet1"); XLSX.writeFile(wb,`${deck.name}.xlsx`); }

// 학습 흐름 제어
function checkReviewNeeded(dateStr) { if(!dateStr||dateStr==='-') return false; const diff=Math.floor((new Date()-new Date(dateStr))/(1000*60*60*24)); return [1,3,7,14,30].includes(diff)||diff>30; }
function openStudyOptions(boxIdx) { state.curBoxIdx=boxIdx; document.getElementById('modal-wrap').innerHTML=`<div class="modal-ov" onclick="closeModal()"><div class="modal" onclick="event.stopPropagation()"><h3>Box ${boxIdx+1} 학습</h3><div class="btn-group" style="flex-direction:column;"><button class="btn-m btn-g" style="text-align:left;" onclick="startStudy('seq')">순서대로</button><button class="btn-m btn-g" style="text-align:left;" onclick="startStudy('rand')">랜덤</button><button class="btn-m btn-g" style="text-align:left;" onclick="startStudy('wrong')">오답만</button></div></div></div>`; }
function startStudy(mode) { const words=state.words.filter(w=>w.deckId===state.curDeckId).slice(state.curBoxIdx*state.boxSize,(state.curBoxIdx+1)*state.boxSize); if(mode==='rand') state.studyWords=[...words].sort(()=>Math.random()-0.5); else if(mode==='wrong') state.studyWords=words.filter(w=>w.wrong>0); else state.studyWords=words; if(!state.studyWords.length) return alert('단어가 없습니다.'); state.studyIdx=0; state.studyFlipped=false; closeModal(); document.getElementById('tab-study-active').style.display='block'; showTab('study'); renderStudyUI(); }
function renderStudyUI() { const cont=document.getElementById('study-ui'); const word=state.studyWords[state.studyIdx]; if(!word) { finishStudy(); return; } const prog=Math.round((state.studyIdx/state.studyWords.length)*100); cont.innerHTML=`<div style="display:flex; justify-content:space-between; margin-bottom:10px; font-size:12px;"><b>Box ${state.curBoxIdx+1}</b> <span>${state.studyIdx+1} / ${state.studyWords.length}</span></div><div class="prog-bar"><div class="prog-fill" style="width:${prog}%"></div></div><div class="card-flip ${state.studyFlipped?'flipped':''}" onclick="flipCard()"><div class="card-inner"><div class="card-face"><button class="tts-trigger" style="position:absolute; top:15px; right:15px;" onclick="event.stopPropagation(); speak('${word.front}')"><i class="ti ti-volume"></i></button><div style="font-size:32px; font-weight:bold;">${word.front}</div>${word.example?`<div style="background:#f0f0f0; padding:10px; border-radius:10px; margin-top:15px; font-style:italic;">"${word.example}" <button class="tts-trigger" style="width:24px; height:24px; font-size:12px; display:inline-flex;" onclick="event.stopPropagation(); speak('${word.example}')"><i class="ti ti-volume"></i></button></div>`:''}</div><div class="card-face card-back"><div style="font-size:26px; color:var(--primary); font-weight:bold;">${word.back}</div><div style="margin-top:15px; color:#777;">${word.exMeaning||''}</div></div></div></div><div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;"><button class="btn-m btn-g" style="background:#fee; color:#c33;" onclick="mark(false)">몰라요 (←)</button><button class="btn-m btn-p" style="background:#efe; color:#383;" onclick="mark(true)">알아요 (→)</button></div>`; }
function flipCard() { state.studyFlipped=!state.studyFlipped; renderStudyUI(); }
function mark(c) { if(!c) { const w=state.words.find(x=>x.id===state.studyWords[state.studyIdx].id); if(w) w.wrong=(w.wrong||0)+1; } state.studyIdx++; state.studyFlipped=false; saveData(); renderStudyUI(); }
function finishStudy() { const key=`${state.curDeckId}_${state.curBoxIdx}`; state.history[key]={completed:true, date:new Date().toLocaleDateString()}; saveData(); document.getElementById('study-ui').innerHTML='<div style="text-align:center; padding:50px;"><h2>학습 완료!</h2><button class="btn-p" style="width:200px;" onclick="showTab(\'decks\')">목록으로</button></div>'; }

// 키보드 핸들러
window.addEventListener('keydown', (e) => {
    if(state.activeTab !== 'study' || document.querySelector('.modal-ov')) return;
    if(e.code === 'Space') { e.preventDefault(); flipCard(); }
    if(e.code === 'ArrowRight') mark(true);
    if(e.code === 'ArrowLeft') mark(false);
});

renderDashboard();
</script>
</body>
</html>
