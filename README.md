<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>過河謎題邏輯動畫演示 (含回溯推演)</title>
    <style>
        body {
            font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        h1 {
            color: #2c3e50;
            text-align: center;
            margin-bottom: 30px;
        }
        .puzzle-container {
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            margin-bottom: 40px;
            padding: 25px;
            width: 100%;
            max-width: 900px;
            transition: all 0.3s ease;
        }
        .puzzle-title {
            font-size: 1.5em;
            color: #2980b9;
            margin-top: 0;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .scene {
            display: flex;
            justify-content: space-between;
            align-items: stretch;
            height: 180px;
            background-color: #e0f2f1;
            border-radius: 8px;
            overflow: hidden;
            position: relative;
            margin-bottom: 20px;
            border: 2px solid #b2dfdb;
            transition: border-color 0.3s;
        }
        .bank {
            width: 32%;
            background-color: #a5d6a7;
            padding: 15px;
            box-sizing: border-box;
            font-size: 26px;
            line-height: 1.4;
            display: flex;
            align-content: flex-start;
            flex-wrap: wrap;
            border-right: 4px solid #81c784;
            letter-spacing: 2px;
        }
        .bank.right {
            border-right: none;
            border-left: 4px solid #81c784;
        }
        .river {
            flex-grow: 1;
            position: relative;
            background: linear-gradient(180deg, #bbdefb 0%, #90caf9 100%);
        }
        .boat {
            position: absolute;
            bottom: 20px;
            width: 100px;
            min-height: 40px;
            background-color: #8d6e63;
            border-radius: 5px 5px 20px 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 24px;
            color: white;
            transition: left 0.8s ease-in-out;
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
            padding: 5px;
            border: 3px solid #5d4037;
        }
        /* 控制面板 */
        .controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
            border: 1px solid #dee2e6;
        }
        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 10px 15px;
            font-size: 15px;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s, transform 0.1s;
            font-weight: bold;
            margin: 0 5px;
        }
        .btn:hover:not(:disabled) {
            background-color: #0056b3;
            transform: scale(1.05);
        }
        .btn:disabled {
            background-color: #cccccc;
            cursor: not-allowed;
            transform: none;
        }
        .btn-play {
            background-color: #28a745;
        }
        .btn-play:hover:not(:disabled) {
            background-color: #218838;
        }
        .btn-play.playing {
            background-color: #dc3545;
        }
        .btn-play.playing:hover:not(:disabled) {
            background-color: #c82333;
        }
        .log-box {
            flex-grow: 1;
            margin: 0 15px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            padding: 8px;
            border-radius: 6px;
            transition: all 0.3s;
        }
        .step-counter {
            font-size: 14px;
            color: #666;
            margin-bottom: 5px;
        }
        
        /* 狀態樣式 */
        .status-normal { color: #2980b9; background-color: transparent; }
        .status-error { color: #c62828; background-color: #ffebee; border: 1px solid #ef5350; }
        .status-backtrack { color: #d35400; background-color: #fcf3cf; border: 1px solid #f1c40f; }

        @keyframes shake {
            0% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            50% { transform: translateX(5px); }
            75% { transform: translateX(-5px); }
            100% { transform: translateX(0); }
        }
        .shake-animation { animation: shake 0.4s ease-in-out; }
    </style>
</head>
<body>

    <h1>🧠 過河謎題：邏輯回溯與自動播放</h1>

    <div class="puzzle-container" id="p1-container">
        <h2 class="puzzle-title">第一題：8人過河 (含錯誤嘗試回溯)</h2>
        <div class="scene" id="p1-scene">
            <div class="bank" id="p1-left"></div>
            <div class="river">
                <div class="boat" id="p1-boat"></div>
            </div>
            <div class="bank right" id="p1-right"></div>
        </div>
        <div class="controls">
            <div>
                <button class="btn btn-play" id="p1-play" onclick="togglePlay(1)">▶️ 自動播放</button>
            </div>
            <button class="btn" id="p1-prev" onclick="changeStep(1, -1)">⬅️</button>
            <div style="text-align: center; flex-grow:1;">
                <div class="step-counter" id="p1-counter">進度: 0 / 21</div>
                <div class="log-box status-normal" id="p1-log"></div>
            </div>
            <button class="btn" id="p1-next" onclick="changeStep(1, 1)">➡️</button>
        </div>
    </div>

    <div class="puzzle-container" id="p2-container">
        <h2 class="puzzle-title">第二題：20人史詩過河 (含錯誤嘗試回溯)</h2>
        <div class="scene" id="p2-scene">
            <div class="bank" id="p2-left" style="font-size: 18px;"></div>
            <div class="river">
                <div class="boat" id="p2-boat" style="width: 120px; font-size: 18px;"></div>
            </div>
            <div class="bank right" id="p2-right" style="font-size: 18px;"></div>
        </div>
        <div class="controls">
            <div>
                <button class="btn btn-play" id="p2-play" onclick="togglePlay(2)">▶️ 自動播放</button>
            </div>
            <button class="btn" id="p2-prev" onclick="changeStep(2, -1)">⬅️</button>
            <div style="text-align: center; flex-grow:1;">
                <div class="step-counter" id="p2-counter">進度: 0 / 29</div>
                <div class="log-box status-normal" id="p2-log"></div>
            </div>
            <button class="btn" id="p2-next" onclick="changeStep(2, 1)">➡️</button>
        </div>
    </div>

    <script>
        // --- 狀態資料庫 (包含嘗試、錯誤與回溯) ---
        // isError: 觸發危險條件, isBacktrack: 撤銷上一步
        
        const p1_data = [
            { L:"👨👩👦👦👧👧🧑‍🔧🐕", B:"", R:"", pos:"left", log:"初始狀態：準備過河" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨👦", R:"👦", pos:"right", log:"[正確] 爸爸優先帶兒子1過河" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨", R:"👦", pos:"left", log:"[正確] 爸爸單獨回來" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨👦", R:"👦👦", pos:"right", log:"[正確] 爸爸帶兒子2過河" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨", R:"👦👦", pos:"left", log:"[正確] 爸爸單獨回來" },
            // 插入錯誤嘗試 A：僕人太早帶狗
            { L:"👩👧👧", B:"🧑‍🔧🐕", R:"👦👦", pos:"right", log:"[嘗試] 換僕人帶狗過河？" },
            { L:"👩👧👧", B:"", R:"👦👦🧑‍🔧🐕", pos:"right", log:"[錯誤] ❌ 狗在右岸不能放，兒子不會開船，船卡死了！", isError: true },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨", R:"👦👦", pos:"left", log:"[回溯] 🔙 撤銷，右岸必須先有大人接應", isBacktrack: true },
            // 恢復正確路徑
            { L:"👧👧🧑‍🔧🐕", B:"👨👩", R:"👦👦", pos:"right", log:"[正確] 爸爸與媽媽過河" },
            { L:"👧👧🧑‍🔧🐕", B:"👩", R:"👨👦👦", pos:"left", log:"[正確] 媽媽單獨回來" },
            { L:"👩👧👧", B:"🧑‍🔧🐕", R:"👨👦👦", pos:"right", log:"[正確] 僕人帶狗過河 (右岸爸爸接應)" },
            { L:"👩👧👧", B:"👨", R:"👦👦🧑‍🔧🐕", pos:"left", log:"[正確] 爸爸回來交接" },
            { L:"👧👧", B:"👨👩", R:"👦👦🧑‍🔧🐕", pos:"right", log:"[正確] 爸媽再次過河" },
            { L:"👧👧", B:"👩", R:"👨👦👦🧑‍🔧🐕", pos:"left", log:"[正確] 媽媽回來，準備接女兒" },
            // 插入錯誤嘗試 B：媽媽接送女兒的死胡同
            { L:"👧", B:"👩👧", R:"👨👦👦🧑‍🔧🐕", pos:"right", log:"[嘗試] 媽媽帶女兒1過河？" },
            { L:"👧", B:"👩", R:"👨👧👦👦🧑‍🔧🐕", pos:"left", log:"[嘗試] 媽媽單獨回去接女兒2？" },
            { L:"👧", B:"", R:"👨👧👦👦🧑‍🔧🐕", pos:"left", log:"[錯誤] ❌ 媽媽一走，右岸爸爸會打女兒！", isError: true },
            { L:"👧", B:"👩👧", R:"👨👦👦🧑‍🔧🐕", pos:"right", log:"[回溯] 🔙 媽媽必須留在右岸保護女兒1", isBacktrack: true },
            // 恢復正確路徑 (神機動)
            { L:"👧", B:"🧑‍🔧🐕", R:"👨👩👧👦👦", pos:"left", log:"[神機動] 換僕人帶狗回來接人！" },
            { L:"🐕", B:"🧑‍🔧👧", R:"👨👩👧👦👦", pos:"right", log:"[正確] 僕人帶女兒2過河 (狗單獨非常安全)" },
            { L:"🐕", B:"🧑‍🔧", R:"👨👩👧👧👦👦", pos:"left", log:"[正確] 僕人單獨回來接狗" },
            { L:"", B:"🧑‍🔧🐕", R:"👨👩👧👧👦👦", pos:"right", log:"🎉 僕人帶狗過河，全員通關！" }
        ];

        const p2_data = [
            { L:"👨👩👴👵👦👦👦👦👧👧👧👧🧑‍🔧🧑‍✈️🐕🐶👮🦹👩‍🍼👶", B:"", R:"", pos:"left", log:"初始狀態：20人史詩級大遷徙" },
            // 錯誤嘗試 A：父母先走
            { L:"👩👴👵👦👦👧👧👧👧🧑‍🔧🧑‍✈️🐕🐶👮🦹👩‍🍼👶", B:"👨👦👦", R:"", pos:"right", log:"[嘗試] 爸爸帶兒子們先過河？" },
            { L:"👩👴👵👦👦👧👧👧👧🧑‍🔧🧑‍✈️🐕🐶👮🦹👩‍🍼👶", B:"", R:"👨👦👦", pos:"right", log:"[錯誤] ❌ 左岸沒爸爸，媽媽會打留下的兒子！", isError: true },
            { L:"👨👩👴👵👦👦👦👦👧👧👧👧🧑‍🔧🧑‍✈️🐕🐶👮🦹👩‍🍼👶", B:"", R:"", pos:"left", log:"[回溯] 🔙 改變策略，啟用 V2 當專屬擺渡人", isBacktrack: true },
            // 正確路徑：轉移小孩
            { L:"👨👩👴👵👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👦👦👦👦", R:"", pos:"right", log:"[正確] V2分批將 4個兒子 運至右岸 (簡化顯示)" }, // 合併顯示以節省步數，邏輯等同
            { L:"👨👩👴👵👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦", pos:"left", log:"[正確] V2回來" },
            { L:"👨👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👧👧👧👧", R:"👦👦👦👦", pos:"right", log:"[正確] V2分批將 4個女兒 運至右岸 (簡化顯示)" },
            { L:"👨👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來 (孩子全數轉移安全)" },
            // 錯誤嘗試 B：爸爸落單
            { L:"👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👨", R:"👦👦👦👦👧👧👧👧", pos:"right", log:"[嘗試] V2帶爸爸過河？" },
            { L:"👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"", R:"👨👦👦👦👦👧👧👧👧", pos:"right", log:"[錯誤] ❌ 右岸爸爸遇到女兒，媽媽不在會打人！", isError: true },
            { L:"👨👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦👧👧👧👧", pos:"left", log:"[回溯] 🔙 父母必須同時落地互相牽制！", isBacktrack: true },
            // 正確路徑：轉移長輩
            { L:"👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👨👩", R:"👦👦👦👦👧👧👧👧", pos:"right", log:"[正確] V2帶 父母 同時過河" },
            { L:"👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來" },
            { L:"🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👴👵", R:"👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"[正確] V2帶 爺奶 同時過河" },
            { L:"🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來 (大家庭轉移完畢)" },
            // 錯誤嘗試 C：保護者離開
            { L:"🧑‍🔧🐕🐶👩‍🍼👶", B:"👮🦹", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"[嘗試] 警察親自帶小偷過河？" },
            { L:"🧑‍🔧🐕🐶👩‍🍼👶", B:"👮", R:"🦹👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[嘗試] 警察開船回來接人？" },
            { L:"🧑‍🔧🐕🐶👩‍🍼👶", B:"", R:"🦹👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[錯誤] ❌ 警察一離開，小偷在右岸大開殺戒！", isError: true },
            { L:"🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[回溯] 🔙 保護者過河後必須留下盯人！", isBacktrack: true },
            // 正確路徑：轉移危險源
            { L:"🧑‍🔧🐕🐶👮🦹", B:"🧑‍✈️👩‍🍼👶", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"[正確] V2帶 保姆與嬰兒 過河" },
            { L:"🧑‍🔧🐕🐶👮🦹", B:"🧑‍✈️", R:"👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來" },
            { L:"🧑‍🔧🐕🐶", B:"🧑‍✈️👮🦹", R:"👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"[正確] V2帶 警察與小偷 過河" },
            { L:"🧑‍🔧🐕🐶", B:"🧑‍✈️", R:"👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來 (左岸只剩僕人1與兩隻狗)" },
            { L:"🐶", B:"🧑‍✈️🧑‍🔧🐕", R:"👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"[正確] V2帶 僕人1與狗1 過河 (一狗獨處安全)" },
            { L:"🐶", B:"🧑‍✈️", R:"🧑‍🔧🐕👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"[正確] V2回來接最後一隻狗" },
            { L:"", B:"🧑‍✈️🐶", R:"🧑‍🔧🐕👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"🎉 V2帶 狗2 過河！20人完美通關！" }
        ];

        let p1_current = 0;
        let p2_current = 0;
        let playIntervalP1 = null;
        let playIntervalP2 = null;

        function renderStep(puzId) {
            let state, currentStep, totalSteps, boatMaxRight;
            
            if (puzId === 1) {
                state = p1_data[p1_current];
                currentStep = p1_current;
                totalSteps = p1_data.length - 1;
                boatMaxRight = "calc(100% - 110px)";
            } else {
                state = p2_data[p2_current];
                currentStep = p2_current;
                totalSteps = p2_data.length - 1;
                boatMaxRight = "calc(100% - 130px)";
            }

            // 更新畫面元素
            document.getElementById(`p${puzId}-left`).innerText = state.L;
            document.getElementById(`p${puzId}-right`).innerText = state.R;
            document.getElementById(`p${puzId}-boat`).innerText = state.B;
            document.getElementById(`p${puzId}-counter`).innerText = `進度: ${currentStep} / ${totalSteps}`;
            
            // 設定Log區塊樣式與動畫
            const logBox = document.getElementById(`p${puzId}-log`);
            const sceneBox = document.getElementById(`p${puzId}-scene`);
            logBox.innerText = state.log;
            
            logBox.className = "log-box"; // reset
            sceneBox.classList.remove("shake-animation");

            // 強制重繪以觸發動畫
            void sceneBox.offsetWidth;

            if (state.isError) {
                logBox.classList.add("status-error");
                sceneBox.classList.add("shake-animation");
                sceneBox.style.borderColor = "#ef5350";
            } else if (state.isBacktrack) {
                logBox.classList.add("status-backtrack");
                sceneBox.style.borderColor = "#ffca28";
            } else {
                logBox.classList.add("status-normal");
                sceneBox.style.borderColor = "#b2dfdb";
            }

            // 移動船隻
            const boatEl = document.getElementById(`p${puzId}-boat`);
            if (state.pos === "left") {
                boatEl.style.left = "10px";
            } else {
                boatEl.style.left = boatMaxRight;
            }

            // 按鈕狀態控制
            document.getElementById(`p${puzId}-prev`).disabled = (currentStep === 0);
            
            const nextBtn = document.getElementById(`p${puzId}-next`);
            nextBtn.disabled = (currentStep === totalSteps);
            
            // 自動播放到達終點時停止
            if (currentStep === totalSteps && puzId === 1 && playIntervalP1) togglePlay(1);
            if (currentStep === totalSteps && puzId === 2 && playIntervalP2) togglePlay(2);
        }

        function changeStep(puzId, direction) {
            if (puzId === 1) {
                p1_current += direction;
                renderStep(1);
            } else {
                p2_current += direction;
                renderStep(2);
            }
        }

        function togglePlay(puzId) {
            const playBtn = document.getElementById(`p${puzId}-play`);
            const isPlaying = puzId === 1 ? playIntervalP1 !== null : playIntervalP2 !== null;

            if (isPlaying) {
                // 停止播放
                if (puzId === 1) { clearInterval(playIntervalP1); playIntervalP1 = null; }
                else { clearInterval(playIntervalP2); playIntervalP2 = null; }
                playBtn.innerText = "▶️ 自動播放";
                playBtn.classList.remove("playing");
            } else {
                // 如果已經在最後一步，重置回起點
                if (puzId === 1 && p1_current === p1_data.length - 1) p1_current = 0;
                if (puzId === 2 && p2_current === p2_data.length - 1) p2_current = 0;
                
                renderStep(puzId);
                
                // 開始播放
                playBtn.innerText = "⏸️ 暫停";
                playBtn.classList.add("playing");
                
                const timer = setInterval(() => {
                    let currentStep = puzId === 1 ? p1_current : p2_current;
                    let totalSteps = puzId === 1 ? p1_data.length - 1 : p2_data.length - 1;
                    
                    if (currentStep < totalSteps) {
                        changeStep(puzId, 1);
                    }
                }, 1800); // 1.8秒切換一步，留時間看文字

                if (puzId === 1) playIntervalP1 = timer;
                else playIntervalP2 = timer;
            }
        }

        // 初始化
        window.onload = () => {
            renderStep(1);
            renderStep(2);
        };
    </script>
</body>
</html>
