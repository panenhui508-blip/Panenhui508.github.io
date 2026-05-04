<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>原神性爱格斗 - 荧 VS 钟离</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700&display=swap');
        
        :root {
            --morandi-bg: #2C2529;
            --morandi-accent: #A38F8C;
            --morandi-pink: #C8A2B8;
            --morandi-gold: #D4B38A;
            --text-light: #F0E9E4;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Noto Sans SC', system-ui, -apple-system, sans-serif;
            background: linear-gradient(180deg, #1F1A1E 0%, #2C2529 100%);
            color: var(--text-light);
            min-height: 100vh;
            padding: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }
        
        .game-container {
            width: 100%;
            max-width: 420px;
            margin: 0 auto;
            background: rgba(30, 25, 30, 0.95);
            border-radius: 24px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6),
                        inset 0 2px 0 rgba(255,255,255,0.08);
            overflow: hidden;
            border: 2px solid #3F363A;
        }
        
        header {
            background: linear-gradient(90deg, #3F363A, #5A4A4F);
            padding: 16px 20px;
            text-align: center;
            border-bottom: 3px solid var(--morandi-gold);
        }
        
        header h1 {
            font-size: 22px;
            font-weight: 700;
            letter-spacing: 2px;
            color: #F0E9E4;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }
        
        .vs {
            display: inline-block;
            background: #C8A2B8;
            color: #1F1A1E;
            font-size: 14px;
            padding: 2px 14px;
            border-radius: 20px;
            margin: 4px 0;
            font-weight: 700;
        }
        
        .battle-header {
            display: flex;
            justify-content: space-between;
            padding: 14px 16px;
            background: #251F24;
        }
        
        .player-side, .enemy-side {
            flex: 1;
            text-align: center;
        }
        
        .player-side { text-align: left; }
        .enemy-side { text-align: right; }
        
        .character-name {
            font-size: 17px;
            font-weight: 600;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        
        .player-name::before {
            content: "🌟";
        }
        
        .enemy-name::after {
            content: "🪨";
        }
        
        .bar-container {
            height: 14px;
            background: #3F363A;
            border-radius: 9999px;
            overflow: hidden;
            position: relative;
            margin-bottom: 8px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.5);
        }
        
        .bar {
            height: 100%;
            transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
        }
        
        .hp-bar {
            background: linear-gradient(90deg, #7EBB7E, #A3D9A3);
        }
        
        .pleasure-bar {
            background: linear-gradient(90deg, #C8A2B8, #E8B8D4);
        }
        
        .pleasure-bar.warning {
            animation: pulse 1.2s infinite;
        }
        
        .bar-label {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 10px;
            font-weight: 700;
            color: #1F1A1E;
            text-shadow: 0 1px 2px rgba(255,255,255,0.6);
            z-index: 2;
            width: 100%;
            text-align: center;
        }
        
        .stats-row {
            display: flex;
            justify-content: space-between;
            font-size: 12px;
            font-weight: 500;
            color: #D4B38A;
        }
        
        .log-container {
            height: 220px;
            background: #1F1A1E;
            margin: 8px 16px;
            border-radius: 16px;
            padding: 14px;
            overflow-y: auto;
            box-shadow: inset 0 4px 12px rgba(0,0,0,0.4);
            font-size: 14px;
            line-height: 1.5;
            border: 1px solid #3F363A;
        }
        
        .log-entry {
            margin-bottom: 12px;
            padding-bottom: 12px;
            border-bottom: 1px dashed rgba(200, 162, 184, 0.3);
        }
        
        .log-entry:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        
        .skill-name {
            color: #D4B38A;
            font-weight: 600;
        }
        
        .skills-panel {
            padding: 16px;
            background: #251F24;
        }
        
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
        }
        
        .skill-btn {
            background: #3F363A;
            border: 2px solid #A38F8C;
            border-radius: 14px;
            padding: 10px 8px;
            text-align: center;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            min-height: 92px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }
        
        .skill-btn:hover:not(:disabled) {
            transform: translateY(-3px);
            border-color: #C8A2B8;
            box-shadow: 0 8px 16px rgba(200, 162, 184, 0.3);
        }
        
        .skill-btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
            filter: grayscale(0.6);
        }
        
        .skill-name {
            font-size: 13px;
            font-weight: 700;
            line-height: 1.2;
        }
        
        .skill-desc {
            font-size: 11px;
            opacity: 0.85;
            line-height: 1.3;
        }
        
        .skill-cost {
            font-size: 12px;
            color: #D4B38A;
            font-weight: 600;
        }
        
        .cooldown-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(31, 26, 30, 0.85);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 15px;
            font-weight: 700;
            color: #F0E9E4;
            z-index: 10;
            backdrop-filter: blur(2px);
        }
        
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(15, 12, 18, 0.92);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        
        .modal-content {
            background: #2C2529;
            width: 92%;
            max-width: 380px;
            border-radius: 24px;
            padding: 24px;
            text-align: center;
            box-shadow: 0 25px 50px rgba(0,0,0,0.5);
            border: 3px solid #D4B38A;
        }
        
        .modal-title {
            font-size: 26px;
            margin-bottom: 12px;
            color: #C8A2B8;
        }
        
        .modal-result {
            font-size: 18px;
            margin: 16px 0;
            padding: 12px;
            background: rgba(200, 162, 184, 0.15);
            border-radius: 12px;
        }
        
        button.restart {
            background: linear-gradient(90deg, #C8A2B8, #D4B38A);
            color: #1F1A1E;
            border: none;
            padding: 14px 32px;
            font-size: 18px;
            font-weight: 700;
            border-radius: 9999px;
            margin-top: 20px;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(200, 162, 184, 0.4);
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }
        
        .turn-indicator {
            position: absolute;
            top: 10px;
            right: 16px;
            font-size: 12px;
            padding: 2px 10px;
            background: #C8A2B8;
            color: #1F1A1E;
            border-radius: 9999px;
            font-weight: 700;
        }
    </style>
</head>
<body>
    <div class="game-container">
        <!-- 头部 -->
        <header>
            <h1>性爱格斗</h1>
            <div class="vs">荧 VS 钟离</div>
            <p style="font-size:13px;opacity:0.8;margin-top:4px;">谁先高潮，谁就输</p>
        </header>

        <!-- 战斗状态栏 -->
        <div class="battle-header" style="position:relative;">
            <!-- 荧 -->
            <div class="player-side">
                <div class="character-name player-name">荧</div>
                <div class="bar-container">
                    <div id="player-hp-bar" class="bar hp-bar" style="width:100%"></div>
                    <div class="bar-label" id="player-hp-text">100 / 100 体力</div>
                </div>
                <div class="bar-container">
                    <div id="player-pleasure-bar" class="bar pleasure-bar" style="width:0%"></div>
                    <div class="bar-label" id="player-pleasure-text">0 / 100 快感</div>
                </div>
                <div class="stats-row">
                    <span>体力</span>
                    <span id="player-hp-num">100</span>
                </div>
            </div>

            <!-- 分隔 -->
            <div style="width:2px;background:#3F363A;align-self:center;height:70px;margin:0 8px;"></div>

            <!-- 钟离 -->
            <div class="enemy-side">
                <div class="character-name enemy-name">钟离</div>
                <div class="bar-container">
                    <div id="enemy-hp-bar" class="bar hp-bar" style="width:100%"></div>
                    <div class="bar-label" id="enemy-hp-text">100 / 100 体力</div>
                </div>
                <div class="bar-container">
                    <div id="enemy-pleasure-bar" class="bar pleasure-bar" style="width:0%"></div>
                    <div class="bar-label" id="enemy-pleasure-text">0 / 100 快感</div>
                </div>
                <div class="stats-row">
                    <span id="enemy-hp-num">100</span>
                    <span>体力</span>
                </div>
            </div>

            <div id="turn-count" class="turn-indicator">第 <span id="turn-num">1</span> 回合</div>
        </div>

        <!-- 战斗日志 -->
        <div id="log" class="log-container">
            <div class="log-entry" style="color:#D4B38A;font-style:italic;text-align:center;">
                荧与钟离在璃月港的隐秘温泉中相遇。<br>
                古老的契约化作最原始的较量……<br>
                谁先达到极乐，谁就输掉这场性爱格斗！
            </div>
        </div>

        <!-- 技能区 -->
        <div class="skills-panel">
            <div style="text-align:center;margin-bottom:12px;font-size:13px;color:#D4B38A;font-weight:500;">你的回合 - 选择技能</div>
            <div id="skills-grid" class="skills-grid"></div>
        </div>
    </div>

    <!-- 结束模态框 -->
    <div id="end-modal" class="modal">
        <div class="modal-content">
            <h2 id="modal-title" class="modal-title"></h2>
            <div id="modal-result" class="modal-result"></div>
            <div id="modal-story" style="font-size:15px;line-height:1.6;margin:18px 0;text-align:left;background:rgba(31,26,30,0.6);padding:16px;border-radius:12px;"></div>
            
            <div style="margin:20px 0 10px;font-size:13px;color:#A38F8C;">
                回合数：<strong id="modal-turns"></strong><br>
                荧最终：体力 <strong id="modal-player-hp"></strong> / 快感 <strong id="modal-player-pleasure"></strong><br>
                钟离最终：体力 <strong id="modal-enemy-hp"></strong> / 快感 <strong id="modal-enemy-pleasure"></strong>
            </div>
            
            <button onclick="restartGame()" class="restart">再来一局</button>
        </div>
    </div>

    <script>
        // ====================== 游戏数据 ======================
        let playerHp = 100;
        let playerPleasure = 0;
        let enemyHp = 100;
        let enemyPleasure = 0;
        let turnCount = 1;
        let gameOver = false;

        // 玩家技能 (荧)
        let playerSkills = [
            {
                id: 0,
                name: "唇舌缠绵",
                type: "attack",
                hpCost: 10,
                oppPleasure: 18,
                selfPleasure: 5,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "荧温柔地吻上钟离的双唇，舌尖灵活地缠绕纠缠着他的，钟离的呼吸微微加快了节奏。",
                    "荧轻咬他的下唇，热情地吸吮，双手环抱他的腰肢，让两人贴得更近。",
                    "在暧昧的温泉雾气中，两人舌头交织，荧主动索取更多，湿润的水声回荡开来。",
                    "荧的嘴唇覆上钟离的颈侧，深吻让他身体一颤，古朴的岩元素气息混着她的甜香。"
                ]
            },
            {
                id: 1,
                name: "玉手探秘",
                type: "attack",
                hpCost: 14,
                oppPleasure: 24,
                selfPleasure: 8,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "荧的玉手滑入钟离衣襟，轻轻包裹住那坚硬滚烫的部位，上下缓慢套弄。",
                    "她的手指灵巧地游走，探索钟离最敏感的脉络，让他发出低沉的闷哼。",
                    "荧跪坐在钟离身前，用柔软掌心研磨，感受他渐渐变粗的反应。",
                    "钟离的身体在荧的指技下微微颤抖，她故意用指尖轻轻刮过顶端。"
                ]
            },
            {
                id: 2,
                name: "玉腿紧夹",
                type: "attack",
                hpCost: 19,
                oppPleasure: 31,
                selfPleasure: 13,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "荧用修长玉腿紧紧夹住钟离的腰，臀部前后猛烈磨蹭，带来强烈摩擦快感。",
                    "她跨坐在他身上，双腿用力锁紧，湿热私处紧贴着他的硬挺来回滑动。",
                    "荧的腿部力量让钟离感受到极致紧致，体内快感如岩浆般涌动。",
                    "两人肢体完全交缠，荧的腿夹得更紧，钟离忍不住低吼出声。"
                ]
            },
            {
                id: 3,
                name: "深渊骑乘",
                type: "attack",
                hpCost: 26,
                oppPleasure: 45,
                selfPleasure: 18,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "荧猛地坐下来，将钟离完全吞入体内，上下激烈地骑乘起来。",
                    "她双手按住钟离胸口，腰肢如水蛇般狂野扭动，发出令人脸红的撞击声。",
                    "荧的体内紧致湿热，钟离被完全包裹，每一次下沉都带来极致快感。",
                    "温泉水花四溅，荧骑乘得越来越快，钟离的双手不由自主抓住她的腰。"
                ]
            },
            {
                id: 4,
                name: "星辰极欲",
                type: "ult",
                hpCost: 38,
                oppPleasure: 68,
                selfPleasure: 22,
                maxCd: 4,
                currentCd: 0,
                flavors: [
                    "荧眼中闪过星辰光芒，身体绽放出元素之力，将钟离完全压在身下疯狂抽动。",
                    "星光与岩元素交织，荧进入极欲状态，每一次撞击都直达灵魂深处。",
                    "钟离被荧的极乐冲击包围，体内快感如天星坠落般爆发。",
                    "荧大喊着释放出全部欲望，钟离的身体在星光中剧烈颤抖。"
                ]
            },
            {
                id: 5,
                name: "调息静心",
                type: "recover",
                hpCost: 0,
                hpHeal: 32,
                pleasureReduce: 26,
                maxCd: 3,
                currentCd: 0,
                flavors: [
                    "荧深呼吸，闭眼调息，元素之力流转全身，疲惫与快感迅速消退。",
                    "她轻轻按压自己胸口，温泉热气帮助她恢复体力，快感也被压制下去。",
                    "荧进入短暂的冥想状态，身体重新充满活力，脸上的潮红渐渐淡去。"
                ]
            }
        ];

        // 钟离技能
        let enemySkills = [
            {
                id: 0,
                name: "契约呢喃",
                type: "attack",
                hpCost: 9,
                oppPleasure: 19,
                selfPleasure: 4,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "钟离用低沉磁性的声音在荧耳边低语古老契约，描述如何用岩元素包裹她的敏感之处。",
                    "他轻抚荧的腰肢，呢喃着古老的取悦之语，让她身体瞬间发软。",
                    "钟离的契约之语如岩浆般滚烫，荧的私处不由自主地湿润收缩。",
                    "「这份契约……由我来履行。」钟离低语的同时，手指已探入她体内。"
                ]
            },
            {
                id: 1,
                name: "岩指挑逗",
                type: "attack",
                hpCost: 13,
                oppPleasure: 25,
                selfPleasure: 7,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "钟离修长的手指带着岩元素之力，精准挑逗荧最敏感的部位。",
                    "他的指尖如岩柱般坚硬却又温柔，缓慢深入，旋转按压。",
                    "荧的身体在岩指的刺激下剧烈颤抖，钟离的动作从容而致命。",
                    "「感受这岩之律动吧。」钟离低声说着，指尖速度突然加快。"
                ]
            },
            {
                id: 2,
                name: "古岩紧抱",
                type: "attack",
                hpCost: 18,
                oppPleasure: 32,
                selfPleasure: 11,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "钟离用强壮手臂将荧紧紧抱在怀里，下身猛烈撞击，岩元素让每一下都坚硬无比。",
                    "他把荧压在岩石上，从背后进入，古岩之力让撞击充满力量。",
                    "两人身体完全贴合，钟离的古岩紧抱让荧感受到无法逃脱的极致快感。",
                    "钟离低吼着抱紧她，每一次深入都像岩柱贯穿大地。"
                ]
            },
            {
                id: 3,
                name: "帝君猛贯",
                type: "attack",
                hpCost: 25,
                oppPleasure: 44,
                selfPleasure: 15,
                maxCd: 0,
                currentCd: 0,
                flavors: [
                    "钟离如帝君般威严地挺身猛贯，巨大的尺寸一次次顶到荧最深处。",
                    "他抓住荧的腰，疯狂抽插，每一下都带着古老岩王的力量。",
                    "荧被帝君猛贯冲击得连连尖叫，钟离的表情依然从容优雅。",
                    "温泉水被撞得四处飞溅，钟离的每一次贯穿都让荧灵魂颤抖。"
                ]
            },
            {
                id: 4,
                name: "天动万象·岩王恩宠",
                type: "ult",
                hpCost: 37,
                oppPleasure: 65,
                selfPleasure: 20,
                maxCd: 4,
                currentCd: 0,
                flavors: [
                    "钟离眼中浮现岩王之瞳，天动之力灌注全身，将荧完全征服于极乐之中。",
                    "整个温泉空间仿佛都在震动，岩元素与荧的身体融为一体。",
                    "「这是岩王对旅者的恩宠。」钟离低语着，猛烈地释放出全部欲望。",
                    "天动万象爆发，荧被岩王极致的冲击带入无法自拔的高潮边缘。"
                ]
            },
            {
                id: 5,
                name: "岩脉调养",
                type: "recover",
                hpCost: 0,
                hpHeal: 35,
                pleasureReduce: 28,
                maxCd: 2,
                currentCd: 0,
                flavors: [
                    "钟离闭眼进入岩脉冥想，古岩之力流转全身，疲惫与快感迅速平复。",
                    "他深吸一口气，体内岩元素循环，体力恢复的同时快感也被压制。",
                    "钟离的身体重新变得坚硬稳固，脸上从容的笑容再次浮现。"
                ]
            }
        ];

        // 玩家技能CD数组
        let playerCds = [0, 0, 0, 0, 0, 0];
        let enemyCds = [0, 0, 0, 0, 0, 0];

        // ====================== 工具函数 ======================
        function randomFlavor(flavors) {
            return flavors[Math.floor(Math.random() * flavors.length)];
        }

        function addLog(html) {
            const logEl = document.getElementById('log');
            const entry = document.createElement('div');
            entry.className = 'log-entry';
            entry.innerHTML = html;
            logEl.appendChild(entry);
            logEl.scrollTop = logEl.scrollHeight;
            
            // 最多保留12条
            if (logEl.children.length > 13) {
                logEl.removeChild(logEl.children[1]);
            }
        }

        function updateBars() {
            // 玩家
            const pHpPercent = Math.max(0, playerHp);
            document.getElementById('player-hp-bar').style.width = pHpPercent + '%';
            document.getElementById('player-hp-text').innerHTML = `${Math.floor(playerHp)} / 100 <span style="font-size:10px;">体力</span>`;
            document.getElementById('player-hp-num').textContent = Math.floor(playerHp);
            
            const pPleasurePercent = Math.min(100, playerPleasure);
            const pBar = document.getElementById('player-pleasure-bar');
            pBar.style.width = pPleasurePercent + '%';
            document.getElementById('player-pleasure-text').innerHTML = `${Math.floor(playerPleasure)} / 100 <span style="font-size:10px;">快感</span>`;
            if (pPleasurePercent >= 80) {
                pBar.classList.add('warning');
            } else {
                pBar.classList.remove('warning');
            }
            
            // 钟离
            const eHpPercent = Math.max(0, enemyHp);
            document.getElementById('enemy-hp-bar').style.width = eHpPercent + '%';
            document.getElementById('enemy-hp-text').innerHTML = `${Math.floor(enemyHp)} / 100 <span style="font-size:10px;">体力</span>`;
            document.getElementById('enemy-hp-num').textContent = Math.floor(enemyHp);
            
            const ePleasurePercent = Math.min(100, enemyPleasure);
            const eBar = document.getElementById('enemy-pleasure-bar');
            eBar.style.width = ePleasurePercent + '%';
            document.getElementById('enemy-pleasure-text').innerHTML = `${Math.floor(enemyPleasure)} / 100 <span style="font-size:10px;">快感</span>`;
            if (ePleasurePercent >= 80) {
                eBar.classList.add('warning');
            } else {
                eBar.classList.remove('warning');
            }
            
            document.getElementById('turn-num').textContent = turnCount;
        }

        function checkWin() {
            if (gameOver) return true;
            
            if (playerPleasure >= 100 || playerHp <= 0) {
                gameOver = true;
                showEndModal(false); // 玩家输
                return true;
            }
            if (enemyPleasure >= 100 || enemyHp <= 0) {
                gameOver = true;
                showEndModal(true); // 玩家赢
                return true;
            }
            return false;
        }

        // ====================== 玩家行动 ======================
        function usePlayerSkill(skillIndex) {
            if (gameOver) return;
            
            const skill = playerSkills[skillIndex];
            const cdArray = playerCds;
            
            if (cdArray[skillIndex] > 0) return;
            if (playerHp < skill.hpCost) return;
            
            // 执行技能
            const flavor = randomFlavor(skill.flavors);
            
            let logHTML = `<span class="skill-name">荧 使用了「${skill.name}」！</span><br>${flavor}`;
            
            // 扣体力
            playerHp = Math.max(0, playerHp - skill.hpCost);
            
            if (skill.type === "recover") {
                playerHp = Math.min(100, playerHp + skill.hpHeal);
                playerPleasure = Math.max(0, playerPleasure - skill.pleasureReduce);
                logHTML += `<br><span style="color:#7EBB7E">体力恢复 +${skill.hpHeal}，快感降低 ${skill.pleasureReduce}</span>`;
            } else {
                // 攻击
                enemyPleasure = Math.min(100, enemyPleasure + skill.oppPleasure);
                playerPleasure = Math.min(100, playerPleasure + skill.selfPleasure);
                logHTML += `<br><span style="color:#C8A2B8">钟离快感 +${skill.oppPleasure}　荧快感 +${skill.selfPleasure}</span>`;
            }
            
            addLog(logHTML);
            
            // 设置CD
            if (skill.maxCd > 0) {
                cdArray[skillIndex] = skill.maxCd;
            }
            
            updateBars();
            
            if (checkWin()) return;
            
            // 敌人回合
            setTimeout(enemyTurn, 1100);
        }

        // ====================== 敌人AI ======================
        function enemyTurn() {
            if (gameOver) return;
            
            // 先减少CD
            enemyCds = enemyCds.map(cd => Math.max(0, cd - 1));
            playerCds = playerCds.map(cd => Math.max(0, cd - 1));
            
            // AI决策
            let chosenSkillIndex = -1;
            
            // 优先级：快感极高 → 恢复
            if (enemyPleasure >= 80) {
                // 找恢复技能
                for (let i = 0; i < enemySkills.length; i++) {
                    if (enemySkills[i].type === "recover" && enemyCds[i] === 0) {
                        chosenSkillIndex = i;
                        break;
                    }
                }
            }
            
            // 快感接近100 → 尝试终结（高伤技能）
            if (chosenSkillIndex === -1 && enemyPleasure >= 88) {
                let highDamageCandidates = [];
                for (let i = 0; i < enemySkills.length; i++) {
                    if (enemySkills[i].type !== "recover" && enemyCds[i] === 0 && 
                        enemyHp >= enemySkills[i].hpCost) {
                        highDamageCandidates.push(i);
                    }
                }
                if (highDamageCandidates.length > 0) {
                    chosenSkillIndex = highDamageCandidates[Math.floor(Math.random() * highDamageCandidates.length)];
                }
            }
            
            // 玩家快感较高且能放大招 → 放大招
            if (chosenSkillIndex === -1 && playerPleasure >= 65) {
                for (let i = 0; i < enemySkills.length; i++) {
                    if (enemySkills[i].type === "ult" && enemyCds[i] === 0 && 
                        enemyHp >= enemySkills[i].hpCost) {
                        chosenSkillIndex = i;
                        break;
                    }
                }
            }
            
            // 默认随机攻击
            if (chosenSkillIndex === -1) {
                let availableAttacks = [];
                for (let i = 0; i < enemySkills.length; i++) {
                    if (enemySkills[i].type !== "recover" && enemyCds[i] === 0 && 
                        enemyHp >= enemySkills[i].hpCost) {
                        availableAttacks.push(i);
                    }
                }
                if (availableAttacks.length > 0) {
                    chosenSkillIndex = availableAttacks[Math.floor(Math.random() * availableAttacks.length)];
                } else {
                    // 实在没招就恢复
                    for (let i = 0; i < enemySkills.length; i++) {
                        if (enemySkills[i].type === "recover" && enemyCds[i] === 0) {
                            chosenSkillIndex = i;
                            break;
                        }
                    }
                }
            }
            
            // 如果还没选到，强制选第一个可用
            if (chosenSkillIndex === -1) {
                for (let i = 0; i < enemySkills.length; i++) {
                    if (enemyCds[i] === 0 && enemyHp >= enemySkills[i].hpCost) {
                        chosenSkillIndex = i;
                        break;
                    }
                }
            }
            
            // 执行
            const skill = enemySkills[chosenSkillIndex];
            const flavor = randomFlavor(skill.flavors);
            
            let logHTML = `<span style="color:#D4B38A">钟离 使用了「${skill.name}」！</span><br>${flavor}`;
            
            enemyHp = Math.max(0, enemyHp - skill.hpCost);
            
            if (skill.type === "recover") {
                enemyHp = Math.min(100, enemyHp + skill.hpHeal);
                enemyPleasure = Math.max(0, enemyPleasure - skill.pleasureReduce);
                logHTML += `<br><span style="color:#7EBB7E">钟离体力恢复 +${skill.hpHeal}，快感降低 ${skill.pleasureReduce}</span>`;
            } else {
                playerPleasure = Math.min(100, playerPleasure + skill.oppPleasure);
                enemyPleasure = Math.min(100, enemyPleasure + skill.selfPleasure);
                logHTML += `<br><span style="color:#C8A2B8">荧快感 +${skill.oppPleasure}　钟离快感 +${skill.selfPleasure}</span>`;
            }
            
            // 设置CD
            if (skill.maxCd > 0) {
                enemyCds[chosenSkillIndex] = skill.maxCd;
            }
            
            addLog(logHTML);
            updateBars();
            
            turnCount++;
            document.getElementById('turn-num').textContent = turnCount;
            
            checkWin();
        }

        // ====================== 渲染技能按钮 ======================
        function renderSkills() {
            const grid = document.getElementById('skills-grid');
            grid.innerHTML = '';
            
            playerSkills.forEach((skill, index) => {
                const btn = document.createElement('div');
                btn.className = 'skill-btn';
                btn.onclick = () => usePlayerSkill(index);
                
                let html = `
                    <div>
                        <div class="skill-name">${skill.name}</div>
                        <div class="skill-desc">
                            ${skill.type === "recover" 
                                ? `回血 +${skill.hpHeal} 降快感 -${skill.pleasureReduce}` 
                                : `对钟离快感 +${skill.oppPleasure} 自身 +${skill.selfPleasure}`}
                        </div>
                    </div>
                    <div class="skill-cost">
                        ${skill.hpCost > 0 ? `消耗体力 ${skill.hpCost}` : '无消耗'}
                    </div>
                `;
                
                // CD
                if (playerCds[index] > 0) {
                    html += `<div class="cooldown-overlay">${playerCds[index]}回合</div>`;
                    btn.style.pointerEvents = 'none';
                } else if (playerHp < skill.hpCost) {
                    btn.style.opacity = '0.4';
                    btn.style.pointerEvents = 'none';
                }
                
                btn.innerHTML = html;
                grid.appendChild(btn);
            });
        }

        // ====================== 结束画面 ======================
        function showEndModal(playerWin) {
            const modal = document.getElementById('end-modal');
            const titleEl = document.getElementById('modal-title');
            const resultEl = document.getElementById('modal-result');
            const storyEl = document.getElementById('modal-story');
            const turnsEl = document.getElementById('modal-turns');
            const pHpEl = document.getElementById('modal-player-hp');
            const pPleasureEl = document.getElementById('modal-player-pleasure');
            const eHpEl = document.getElementById('modal-enemy-hp');
            const ePleasureEl = document.getElementById('modal-enemy-pleasure');
            
            turnsEl.textContent = turnCount;
            pHpEl.textContent = Math.floor(playerHp);
            pPleasureEl.textContent = Math.floor(playerPleasure);
            eHpEl.textContent = Math.floor(enemyHp);
            ePleasureEl.textContent = Math.floor(enemyPleasure);
            
            if (playerWin) {
                titleEl.textContent = "🎉 你赢了！";
                titleEl.style.color = "#A3D9A3";
                resultEl.innerHTML = `<strong>钟离先达到了高潮！</strong>`;
                
                const winStories = [
                    "钟离的身体猛然一颤，岩元素之力在极乐中崩散。他低吼着喷射出滚烫的欲望，彻底输给了荧的热情。",
                    "古老的岩王帝君终于无法维持从容，腰部疯狂抽动，在荧体内爆发。温泉中弥漫着浓郁的气息……",
                    "钟离紧紧抱住荧，身体痉挛着达到了顶峰。契约被打破，他第一次在旅者面前露出完全失控的表情。"
                ];
                storyEl.innerHTML = winStories[Math.floor(Math.random() * winStories.length)];
            } else {
                titleEl.textContent = "😣 你输了……";
                titleEl.style.color = "#E8B8D4";
                resultEl.innerHTML = `<strong>荧先达到了高潮！</strong>`;
                
                const loseStories = [
                    "荧再也忍不住，身体剧烈痉挛，高潮的浪潮将她彻底淹没。她尖叫着喷出爱液，瘫软在钟离怀中。",
                    "星辰之力在快感中崩解，荧的腿部不停颤抖，最终在钟离的猛烈冲击下达到了无法抑制的极乐。",
                    "旅者输给了璃月岩王。钟离温柔地抱住高潮后的荧，轻吻她的额头：「这份契约……我接受了。」"
                ];
                storyEl.innerHTML = loseStories[Math.floor(Math.random() * loseStories.length)];
            }
            
            modal.style.display = 'flex';
        }

        function restartGame() {
            // 重置所有状态
            playerHp = 100;
            playerPleasure = 0;
            enemyHp = 100;
            enemyPleasure = 0;
            turnCount = 1;
            gameOver = false;
            
            playerCds = [0, 0, 0, 0, 0, 0];
            enemyCds = [0, 0, 0, 0, 0, 0];
            
            document.getElementById('log').innerHTML = `
                <div class="log-entry" style="color:#D4B38A;font-style:italic;text-align:center;">
                    荧与钟离在璃月港的隐秘温泉中相遇。<br>
                    古老的契约化作最原始的较量……<br>
                    谁先达到极乐，谁就输掉这场性爱格斗！
                </div>`;
            
            document.getElementById('end-modal').style.display = 'none';
            updateBars();
            renderSkills();
            
            addLog('<span style="color:#7EBB7E">新的一局开始了！</span>');
        }

        // ====================== 初始化 ======================
        function initGame() {
            updateBars();
            renderSkills();
            
            // 每1.5秒刷新一次技能按钮（处理CD）
            setInterval(() => {
                if (!gameOver) {
                    renderSkills();
                }
            }, 1500);
            
            console.log('%c原神性爱格斗 - 荧 VS 钟离 已启动 ✅', 'color:#C8A2B8;font-weight:bold');
        }
        
        window.onload = initGame;
    </script>
</body>
</html>
