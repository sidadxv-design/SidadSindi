html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Party Game - Multiplayer</title>
    <script src="https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script>
    <style>
        * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
        
        body {
            font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            color: white;
            margin: 0;
            padding: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background: rgba(255, 255, 255, 0.05);
            width: 100%;
            max-width: 450px;
            padding: 30px 20px;
            border-radius: 24px;
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid rgba(255,255,255,0.1);
            box-shadow: 0 25px 50px rgba(0,0,0,0.5);
        }

        h1, h2, h3 { text-align: center; margin-top: 0; }
        h1 { color: #00d2ff; font-size: 32px; margin-bottom: 30px; text-shadow: 0 0 15px rgba(0, 210, 255, 0.4); }

        input {
            width: 100%;
            height: 55px;
            padding: 15px;
            border-radius: 16px;
            border: 2px solid rgba(255,255,255,0.2);
            font-size: 17px;
            margin-bottom: 15px;
            background: rgba(0,0,0,0.2);
            color: white;
            outline: none;
            transition: 0.3s;
        }

        input:focus { border-color: #00d2ff; background: rgba(0,0,0,0.4); }
        input::placeholder { color: rgba(255,255,255,0.5); }

        button {
            width: 100%;
            height: 55px;
            border-radius: 16px;
            border: none;
            font-weight: bold;
            font-size: 18px;
            cursor: pointer;
            margin-bottom: 15px;
            transition: transform 0.1s, opacity 0.2s;
            color: white;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        button:active { transform: scale(0.97); }
        button:disabled { opacity: 0.5; cursor: not-allowed; }

        .btn-host { background: linear-gradient(135deg, #8e2de2, #4a00e0); }
        .btn-join { background: linear-gradient(135deg, #11998e, #38ef7d); }
        .btn-send { background: linear-gradient(135deg, #f12711, #f5af19); }

        .screen { display: none; animation: fadeIn 0.4s ease; }
        .screen.active { display: block; }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        /* دیزاینا لیستا یاریزانان و بەرسڤان */
        .box-list {
            background: rgba(0,0,0,0.3);
            border-radius: 16px;
            padding: 15px;
            margin-bottom: 20px;
            max-height: 250px;
            overflow-y: auto;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .item-row {
            padding: 12px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            font-size: 16px;
        }
        .item-row:last-child { border-bottom: none; }

        .room-code-display {
            background: rgba(0, 210, 255, 0.1);
            color: #00d2ff;
            font-size: 36px;
            font-weight: 900;
            text-align: center;
            padding: 15px;
            border-radius: 16px;
            letter-spacing: 5px;
            margin-bottom: 20px;
            border: 1px dashed #00d2ff;
        }

        .status-msg { text-align: center; color: #f5af19; margin-bottom: 15px; font-size: 14px; }
        
        .answer-card {
            background: rgba(255,255,255,0.1);
            padding: 15px;
            border-radius: 12px;
            margin-bottom: 10px;
            border-left: 4px solid #38ef7d;
        }
        .answer-name { font-size: 13px; color: #38ef7d; margin-bottom: 5px; }
        .answer-text { font-size: 18px; font-weight: bold; }

    </style>
</head>
<body>

<div class="container">

    <div id="screen-home" class="screen active">
        <h1>🎮 یارییا نهێنی</h1>
        <input type="text" id="player-name" placeholder="ناڤێ خۆ بنڤیسە..." autocomplete="off">
        
        <div style="margin-top: 30px;">
            <button class="btn-host" onclick="createRoom()">👑 ژوورێ دروست بکە (هۆست)</button>
            <div style="text-align: center; margin: 15px 0; color: rgba(255,255,255,0.5);">یان</div>
            <input type="number" id="room-code-input" placeholder="کۆدێ ژوورێ (نموونە: 1234)">
            <button class="btn-join" onclick="joinRoom()">بەشداربە 🚀</button>
        </div>
        <p id="home-error" style="color: #ff4757; text-align: center; display: none;"></p>
    </div>

    <div id="screen-host" class="screen">
        <h2 style="color: #8e2de2;">👑 تۆ هۆستی</h2>
        <p style="text-align: center; margin-bottom: 5px;">ئەڤە کۆدێ یاریێ یە، بدە هەڤالێن خۆ:</p>
        <div id="host-room-code" class="room-code-display">----</div>
        
        <h3>یاریزانێن ئامادە (<span id="player-count">0</span>)</h3>
        <div id="host-players-list" class="box-list">
            <div class="item-row" style="text-align: center; opacity: 0.5;">ل هیڤییا یاریزانان...</div>
        </div>

        <input type="text" id="host-question" placeholder="پسیارەکێ بنڤیسە بۆ هەمییان..." autocomplete="off">
        <button class="btn-send" onclick="sendQuestion()">پسیارێ فرێبکە 📤</button>
    </div>

    <div id="screen-host-answers" class="screen">
        <h2 style="color: #f5af19;">پسیار: <span id="display-question" style="color:white;"></span></h2>
        <p style="text-align: center; color: #aaa;">بەرسڤ بتنێ بۆ تە دهێن...</p>
        
        <div id="answers-list" class="box-list" style="max-height: 400px;">
            <div class="item-row" style="text-align: center; opacity: 0.5;">ل هیڤییا بەرسڤێن یاریزانان...</div>
        </div>

        <button class="btn-host" onclick="newRound()">پسیارەکا دی بپرسە 🔄</button>
    </div>

    <div id="screen-player-waiting" class="screen">
        <h2>ل هیڤییا هۆستی ⏳</h2>
        <p class="status-msg">گرێدایە ب ژوورێ ڤە، ل هیڤییا هۆستی بە دا پسیارێ فرێبکەت...</p>
        <div style="text-align: center; margin-top: 30px;">
            <div style="display:inline-block; width:40px; height:40px; border:4px solid rgba(255,255,255,0.3); border-top-color:#38ef7d; border-radius:50%; animation: spin 1s linear infinite;"></div>
        </div>
    </div>

    <div id="screen-player-answer" class="screen">
        <h3 style="color: #38ef7d;">پسیارا هۆستی:</h3>
        <h2 id="player-received-question" style="margin-bottom: 30px; line-height: 1.4;"></h2>
        
        <input type="text" id="player-answer-input" placeholder="بەرسڤا خۆ لێرە بنڤیسە..." autocomplete="off">
        <button class="btn-send" onclick="sendAnswer()">بەرسڤێ فرێبکە 🚀</button>
    </div>

    <div id="screen-player-done" class="screen">
        <h2 style="color: #00d2ff;">بەرسڤ چوو! ✅</h2>
        <p class="status-msg">سەحکە شاشەیا هۆستی... ل هیڤییا پسیارەکا دی بە.</p>
    </div>

</div>

<style>
    @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
</style>

<script>
    // گۆڕاوێن سەرەکی
    let peer = null;
    let connections = []; // هۆست ڤی بکاردهینیت بۆ کۆمکرنا یاریزانان
    let hostConnection = null; // یاریزان ڤی بکاردهینیت بۆ گرێدان ب هۆستی
    let myName = "";
    let roomID = "";

    function showScreen(screenId) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(screenId).classList.add('active');
    }

    function showError(msg) {
        const err = document.getElementById('home-error');
        err.innerText = msg;
        err.style.display = 'block';
        setTimeout(() => err.style.display = 'none', 3000);
    }

    // ==========================================
    // بەشێ هۆست (HOST LOGIC)
    // ==========================================
    function createRoom() {
        myName = document.getElementById('player-name').value.trim();
        if(!myName) return showError("هیڤیە ناڤێ خۆ بنڤیسە!");

        // دروستکرنا کۆدەکێ ٤ ژمارەیی بۆ سانهی
        roomID = Math.floor(1000 + Math.random() * 9000).toString();
        
        // دروستکرنا سێرڤەرێ کەسی (Peer)
        peer = new Peer('partygame-' + roomID);

        peer.on('open', function(id) {
            document.getElementById('host-room-code').innerText = roomID;
            showScreen('screen-host');
        });

        peer.on('error', function(err) {
            alert("کێشەیەک دروست بوو د دروستکرنا ژوورێ دا. جارەکا دی هەولبدە.");
        });

        // دەمێ یاریزانەک دێتە ژوور
        peer.on('connection', function(conn) {
            connections.push(conn);
            
            conn.on('data', function(data) {
                if(data.type === 'join') {
                    // یاریزان دێتە د لیستی دا
                    conn.playerName = data.name;
                    updateHostPlayerList();
                } 
                else if(data.type === 'answer') {
                    // یاریزان بەرسڤێ فرێدکەت
                    displayAnswerOnHost(data.name, data.text);
                }
            });

            conn.on('close', function() {
                connections = connections.filter(c => c !== conn);
                updateHostPlayerList();
            });
        });
    }

    function updateHostPlayerList() {
        const list = document.getElementById('host-players-list');
        document.getElementById('player-count').innerText = connections.length;
        
        if(connections.length === 0) {
            list.innerHTML = '<div class="item-row" style="text-align: center; opacity: 0.5;">ل هیڤییا یاریزانان...</div>';
            return;
        }

        list.innerHTML = connections.map(c => `
            <div class="item-row">👤 ${c.playerName || 'یاریزانەک'}</div>
        `).join('');
    }

    function sendQuestion() {
        const qInput = document.getElementById('host-question');
        const question = qInput.value.trim();
        if(!question) return alert("هیڤیە پسیارەکێ بنڤیسە!");
        if(connections.length === 0) return alert("چ یاریزان ل ژوورێ نینن!");

        // فرێکرنا پسیارێ بۆ هەمی یاریزانان
        connections.forEach(conn => {
            conn.send({ type: 'question', text: question });
        });

        // گۆهڕینا شاشەیا هۆستی بۆ چاڤەڕێکرنا بەرسڤان
        document.getElementById('display-question').innerText = question;
        document.getElementById('answers-list').innerHTML = ''; // پاقژکرنا بەرسڤێن کەڤن
        showScreen('screen-host-answers');
        qInput.value = '';
    }

    function displayAnswerOnHost(playerName, answerText) {
        const list = document.getElementById('answers-list');
        if(list.innerHTML.includes("ل هیڤییا بەرسڤێن")) list.innerHTML = ''; // لادانا تێکستێ چاڤەڕێکرنێ

        list.innerHTML += `
            <div class="answer-card" style="animation: fadeIn 0.3s ease;">
                <div class="answer-name">ژ لایێ: ${playerName}</div>
                <div class="answer-text">${answerText}</div>
            </div>
        `;
    }

    function newRound() {
        // هۆست دزڤریتەڤە شاشەیا پسیارکرنێ
        showScreen('screen-host');
        // ئاگەهدارکرنا یاریزانان کو پسیار خلاس بوو
        connections.forEach(conn => {
            conn.send({ type: 'reset' });
        });
    }

    // ==========================================
    // بەشێ یاریزان (PLAYER LOGIC)
    // ==========================================
    function joinRoom() {
        myName = document.getElementById('player-name').value.trim();
        let code = document.getElementById('room-code-input').value.trim();
        
        if(!myName) return showError("هیڤیە ناڤێ خۆ بنڤیسە!");
        if(!code) return showError("کۆدێ ژوورێ بنڤیسە!");

        // دەستپێکرنا Peer بێی ئایدی تایبەت (چونکو ئەڤە یاریزانە)
        peer = new Peer();

        peer.on('open', function() {
            // گرێدان ب هۆستی ڤە
            hostConnection = peer.connect('partygame-' + code);

            hostConnection.on('open', function() {
                // سەرکەڤتییانە چووە ژوور
                hostConnection.send({ type: 'join', name: myName });
                showScreen('screen-player-waiting');
            });

            hostConnection.on('data', function(data) {
                if(data.type === 'question') {
                    // پسیار ژ هۆستی هات
                    document.getElementById('player-received-question').innerText = data.text;
                    document.getElementById('player-answer-input').value = '';
                    showScreen('screen-player-answer');
                }
                else if(data.type === 'reset') {
                    // هۆستی یاری نویکرەڤە بۆ پسیارەکا دی
                    showScreen('screen-player-waiting');
                }
            });

            hostConnection.on('close', function() {
                alert("پەیوەندی دگەل هۆستی پچڕا (هۆست دەرکەوت).");
                location.reload();
            });
        });

        peer.on('error', function(err) {
            showError("کۆد خەلەتە یان هۆست نەهاتیە دیتن!");
        });
    }

    function sendAnswer() {
        const ansInput = document.getElementById('player-answer-input');
        const answer = ansInput.value.trim();
        if(!answer) return alert("هیڤیە بەرسڤێ بنڤیسە!");

        // فرێکرنا بەرسڤێ تەنها بۆ هۆستی
        hostConnection.send({ type: 'answer', text: answer, name: myName });
        
        // گۆهڕینا شاشەی بۆ چاڤەڕێکرنێ
        showScreen('screen-player-done');
    }

</script>

</body>
</html>
