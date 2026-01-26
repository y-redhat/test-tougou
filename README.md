<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>"wall" school darks - 統合システム</title>
    <style>
        /* カスタムプロパティ */
        :root {
            --primary: #121212;
            --secondary: #1a1a1a;
            --accent: #8a2be2;
            --accent2: #00d4ff;
            --text: #e0e0e0;
            --text-dim: #888;
            --glow: 0 0 15px rgba(138, 43, 226, 0.5);
            --glow2: 0 0 15px rgba(0, 212, 255, 0.3);
            --gradient: linear-gradient(135deg, var(--accent), var(--accent2));
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: var(--primary);
            color: var(--text);
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            height: 100vh;
            width: 100vw;
            overflow: hidden;
            position: fixed;
            top: 0;
            left: 0;
        }
        
        /* スタート画面 */
        #startScreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: var(--primary);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            transition: opacity 0.5s ease-out;
        }
        
        #startScreen.hidden {
            opacity: 0;
            pointer-events: none;
        }
        
        .portal-logo {
            text-align: center;
            margin-bottom: 40px;
        }
        
        .logo-text {
            font-size: 4rem;
            font-weight: 300;
            letter-spacing: 10px;
            margin-bottom: 10px;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: var(--glow2);
        }
        
        .logo-tagline {
            color: var(--text-dim);
            font-size: 0.9rem;
            letter-spacing: 2px;
        }
        
        /* メイン検索ボックス */
        .main-search {
            width: 90%;
            max-width: 700px;
            margin: 0 auto;
            position: relative;
        }
        
        .search-box {
            width: 100%;
            padding: 20px 30px;
            font-size: 1.2rem;
            background: var(--secondary);
            border: 2px solid transparent;
            border-radius: 30px;
            color: var(--text);
            outline: none;
            transition: all 0.3s;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }
        
        .search-box:focus {
            border-color: var(--accent);
            box-shadow: var(--glow), 0 5px 20px rgba(0,0,0,0.2);
        }
        
        .search-button {
            position: absolute;
            right: 10px;
            top: 50%;
            transform: translateY(-50%);
            background: var(--gradient);
            border: none;
            color: white;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 500;
            transition: transform 0.2s;
            font-size: 1rem;
        }
        
        .search-button:hover:not(:disabled) {
            transform: translateY(-50%) scale(1.05);
        }
        
        .search-button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        
        /* クイックリンク */
        .quick-links {
            display: flex;
            gap: 15px;
            margin-top: 30px;
            flex-wrap: wrap;
            justify-content: center;
        }
        
        .quick-link {
            background: var(--secondary);
            border: 1px solid transparent;
            color: var(--text);
            padding: 12px 20px;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.2s;
            font-size: 0.9rem;
        }
        
        .quick-link:hover {
            background: rgba(138, 43, 226, 0.1);
            border-color: var(--accent);
        }
        
        /* メイン画面 - 全画面 */
        #mainScreen {
            width: 100vw;
            height: 100vh;
            display: none;
            flex-direction: column;
            overflow: hidden;
            background: var(--primary);
        }
        
        #mainScreen.active {
            display: flex;
        }
        
        /* コンパクトヘッダー */
        .compact-header {
            background: var(--secondary);
            padding: 10px 20px;
            display: flex;
            align-items: center;
            gap: 15px;
            border-bottom: 1px solid #2a2a2a;
            height: 60px;
            flex-shrink: 0;
        }
        
        .compact-logo {
            color: var(--accent);
            font-weight: 500;
            font-size: 1.1rem;
            white-space: nowrap;
        }
        
        .compact-search {
            flex: 1;
            display: flex;
            gap: 10px;
        }
        
        .compact-url-input {
            flex: 1;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid #3a3a3a;
            color: var(--text);
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            outline: none;
        }
        
        .compact-url-input:focus {
            border-color: var(--accent);
        }
        
        .compact-controls {
            display: flex;
            gap: 8px;
        }
        
        .compact-btn {
            background: transparent;
            border: 1px solid #3a3a3a;
            color: var(--text);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
        }
        
        .compact-btn:hover:not(:disabled) {
            background: rgba(255, 255, 255, 0.05);
            border-color: var(--accent);
        }
        
        .compact-btn:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }
        
        /* メインコンテンツエリア */
        .main-content-area {
            flex: 1;
            overflow: hidden;
            display: flex;
            position: relative;
        }
        
        /* ブラウザフレーム */
        .browser-frame {
            width: 100%;
            height: 100%;
            border: none;
            background: white;
        }
        
        /* Render起動ボタン */
        .render-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--gradient);
            border: none;
            color: white;
            padding: 12px 24px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 500;
            z-index: 100;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: all 0.3s;
            font-size: 0.9rem;
        }
        
        .render-button:hover:not(:disabled) {
            transform: scale(1.05);
            box-shadow: var(--glow);
        }
        
        .render-button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        
        .render-button.running {
            background: linear-gradient(135deg, #00ff00, #00cc00);
            animation: pulse 2s infinite;
        }
        
        .render-button.cooldown {
            background: linear-gradient(135deg, #ff416c, #ff4b2b);
        }
        
        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(0, 255, 0, 0.4); }
            70% { box-shadow: 0 0 0 10px rgba(0, 255, 0, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 255, 0, 0); }
        }
        
        /* 設定ボタン */
        .settings-button {
            position: fixed;
            bottom: 20px;
            left: 20px;
            width: 50px;
            height: 50px;
            background: var(--gradient);
            border: none;
            border-radius: 50%;
            color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            z-index: 100;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: all 0.3s;
        }
        
        .settings-button:hover {
            transform: scale(1.1);
        }
        
        /* 設定パネル */
        .settings-panel {
            position: fixed;
            top: 0;
            left: -400px;
            width: 400px;
            height: 100vh;
            background: var(--secondary);
            padding: 30px;
            transition: left 0.3s ease;
            z-index: 999;
            overflow-y: auto;
            box-shadow: 5px 0 30px rgba(0,0,0,0.5);
        }
        
        .settings-panel.active {
            left: 0;
        }
        
        .settings-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }
        
        .settings-title {
            font-size: 1.5rem;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .close-settings {
            background: transparent;
            border: none;
            color: var(--text);
            font-size: 1.5rem;
            cursor: pointer;
            padding: 5px;
        }
        
        .settings-group {
            margin-bottom: 25px;
            background: rgba(0,0,0,0.2);
            padding: 20px;
            border-radius: 10px;
        }
        
        .settings-group h3 {
            margin-bottom: 15px;
            color: var(--accent);
        }
        
        .setting-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }
        
        .setting-item:last-child {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }
        
        .setting-label {
            flex: 1;
            font-size: 0.95rem;
        }
        
        .setting-description {
            font-size: 0.85rem;
            color: var(--text-dim);
            margin-top: 5px;
        }
        
        .toggle-switch {
            position: relative;
            width: 50px;
            height: 26px;
        }
        
        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        
        .toggle-slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(255,255,255,0.1);
            transition: .4s;
            border-radius: 34px;
        }
        
        .toggle-slider:before {
            position: absolute;
            content: "";
            height: 18px;
            width: 18px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }
        
        input:checked + .toggle-slider {
            background: var(--gradient);
        }
        
        input:checked + .toggle-slider:before {
            transform: translateX(24px);
        }
        
        /* 再現ビュー */
        .replay-view {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: white;
            z-index: 2000;
            display: none;
            flex-direction: column;
        }
        
        .replay-view.active {
            display: flex;
        }
        
        .replay-header {
            background: var(--secondary);
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #2a2a2a;
            height: 60px;
            flex-shrink: 0;
        }
        
        .replay-frame {
            flex: 1;
            border: none;
        }
        
        /* ステータス表示 */
        .status-indicator {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(0,0,0,0.7);
            padding: 10px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            z-index: 100;
            display: none;
        }
        
        .status-indicator.active {
            display: block;
        }
        
        .status-indicator.success {
            background: rgba(0, 255, 0, 0.2);
            border: 1px solid rgba(0, 255, 0, 0.3);
        }
        
        .status-indicator.error {
            background: rgba(255, 0, 0, 0.2);
            border: 1px solid rgba(255, 0, 0, 0.3);
        }
        
        /* クールダウン表示 */
        .cooldown-timer {
            position: fixed;
            bottom: 80px;
            right: 20px;
            background: rgba(0,0,0,0.8);
            padding: 8px 15px;
            border-radius: 15px;
            font-size: 0.8rem;
            z-index: 99;
            display: none;
        }
        
        .cooldown-timer.active {
            display: block;
        }
        
        /* グリッチエフェクト */
        .glitch {
            position: relative;
            animation: glitch 5s infinite;
        }
        
        @keyframes glitch {
            97% { transform: translate(0); }
            98% { transform: translate(-1px, 0); }
            99% { transform: translate(1px, 1px); }
        }
        
        /* レスポンシブ */
        @media (max-width: 768px) {
            .logo-text {
                font-size: 2.5rem;
                letter-spacing: 5px;
            }
            
            .main-search {
                width: 95%;
                padding: 0 10px;
            }
            
            .search-box {
                padding: 15px 20px;
                font-size: 1rem;
            }
            
            .search-button {
                padding: 12px 20px;
                font-size: 0.9rem;
            }
            
            .settings-panel {
                width: 100%;
                left: -100%;
            }
            
            .quick-links {
                gap: 8px;
            }
            
            .quick-link {
                padding: 8px 12px;
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>
    <!-- スタート画面 -->
    <div id="startScreen">
        <div class="portal-logo glitch">
            <div class="logo-text">wall browser</div>
            <div class="logo-tagline">freedom • censorship evasion  "wall"  Vr 4.0</div>
            <div class="logo-tagline">Render対応 全画面システム</div>
        </div>
        
        <div class="main-search">
            <input type="text" class="search-box" id="mainSearch" placeholder="Search or enter website URL..." autocomplete="off">
            <button class="search-button" onclick="startBrowse()">Enter</button>
        </div>
        
        <div class="quick-links">
            <div class="quick-link" onclick="quickAccess('https://www.google.com')">Google</div>
            <div class="quick-link" onclick="quickAccess('https://www.youtube.com')">YouTube</div>
            <div class="quick-link" onclick="quickAccess('https://github.com')">GitHub</div>
            <div class="quick-link" onclick="quickAccess('https://example.com')">Example</div>
            <div class="quick-link" onclick="quickAccess('https://news.ycombinator.com')">HN</div>
        </div>
    </div>
    
    <!-- メイン画面 -->
    <div id="mainScreen">
        <!-- コンパクトヘッダー -->
        <div class="compact-header">
            <div class="compact-logo">wall</div>
            
            <div class="compact-search">
                <input type="text" class="compact-url-input" id="urlInput" placeholder="Search or enter URL...">
                <button class="compact-btn" onclick="browserBack()" id="backBtn">←</button>
                <button class="compact-btn" onclick="browserForward()" id="forwardBtn">→</button>
                <button class="compact-btn" onclick="browserRefresh()" id="refreshBtn">↻</button>
                <button class="compact-btn" onclick="browserHome()" id="homeBtn">⌂</button>
            </div>
            
            <div class="compact-controls">
                <button class="compact-btn" onclick="toggleReplay()" id="replayBtn" title="再現モード" disabled>
                    <i class="fas fa-redo"></i>
                </button>
            </div>
        </div>
        
        <!-- メインコンテンツエリア -->
        <div class="main-content-area">
            <iframe class="browser-frame" id="browserFrame" 
                    sandbox="allow-scripts allow-forms allow-same-origin allow-popups allow-popups-to-escape-sandbox">
            </iframe>
        </div>
    </div>
    
    <!-- Render起動ボタン -->
    <button class="render-button" id="renderButton" onclick="wakeRenderServer()" disabled>
        🔄 Render起動
    </button>
    
    <!-- 設定ボタン -->
    <button class="settings-button" onclick="toggleSettings()">
        ⚙️
    </button>
    
    <!-- 設定パネル -->
    <div class="settings-panel" id="settingsPanel">
        <div class="settings-header">
            <h2 class="settings-title">システム設定</h2>
            <button class="close-settings" onclick="toggleSettings()">✕</button>
        </div>
        
        <!-- クロール設定 -->
        <div class="settings-group">
            <h3>クロール機能</h3>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>クロール機能を有効化</strong>
                    <div class="setting-description">ページクロールと再現機能</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="enableCrawler" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>自動クロール</strong>
                    <div class="setting-description">ページ読み込み時に自動クロール</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="autoCrawl">
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>HTML抽出</strong>
                    <div class="setting-description">HTML構造を抽出</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="extractHtml" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>CSS抽出</strong>
                    <div class="setting-description">スタイルシートを抽出</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="extractCss" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>JavaScript抽出</strong>
                    <div class="setting-description">スクリプトを抽出</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="extractJs" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
        </div>
        
        <!-- Render設定 -->
        <div class="settings-group">
            <h3>Renderサーバー設定</h3>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>RenderサーバーURL</strong>
                    <div class="setting-description">動的クロール用サーバー</div>
                </div>
                <input type="text" id="renderUrl" value="https://wall-crawler-server.onrender.com" 
                       style="background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.1); color:var(--text); padding:8px; border-radius:5px; width:200px;">
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>クールダウン時間</strong>
                    <div class="setting-description">連続クリック防止 (秒)</div>
                </div>
                <select id="cooldownTime" style="background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.1); color:var(--text); padding:8px; border-radius:5px;">
                    <option value="5">5秒</option>
                    <option value="10" selected>10秒</option>
                    <option value="15">15秒</option>
                    <option value="30">30秒</option>
                </select>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>自動起動</strong>
                    <div class="setting-description">システム起動時にRenderを起動</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="autoStartRender">
                    <span class="toggle-slider"></span>
                </div>
            </div>
        </div>
        
        <!-- 表示設定 -->
        <div class="settings-group">
            <h3>表示設定</h3>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>全画面表示</strong>
                    <div class="setting-description">ブラウザを全画面で表示</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="fullscreenMode" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>ダークモード</strong>
                    <div class="setting-description">インターフェースをダークに</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="darkMode" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
            
            <div class="setting-item">
                <div class="setting-label">
                    <strong>アニメーション</strong>
                    <div class="setting-description">視覚効果を有効化</div>
                </div>
                <div class="toggle-switch">
                    <input type="checkbox" id="animations" checked>
                    <span class="toggle-slider"></span>
                </div>
            </div>
        </div>
        
        <button class="search-button" onclick="saveSettings()" style="width:100%; margin-top:20px;">
            設定を保存
        </button>
    </div>
    
    <!-- 再現ビュー -->
    <div class="replay-view" id="replayView">
        <div class="replay-header">
            <div style="color:var(--accent); font-weight:500;">再現モード - クロールされたコンテンツ</div>
            <button class="compact-btn" onclick="toggleReplay()">×</button>
        </div>
        <iframe class="replay-frame" id="replayFrame"></iframe>
    </div>
    
    <!-- ステータス表示 -->
    <div class="status-indicator" id="statusIndicator"></div>
    
    <!-- クールダウン表示 -->
    <div class="cooldown-timer" id="cooldownTimer">
        次の起動まで: <span id="cooldownCount">10</span>秒
    </div>

    <script>
        // ==================== 定数と変数 ====================
        const CORS_PROXIES = [
            'https://api.allorigins.win/get?url=',
            'https://corsproxy.io/?',
            'https://api.codetabs.com/v1/proxy?quest='
        ];
        
        let currentUrl = 'https://www.google.com';
        let crawledData = {
            html: '',
            css: [],
            js: [],
            images: [],
            baseUrl: '',
            timestamp: null
        };
        let isCrawlerEnabled = true;
        let renderServerUrl = 'https://wall-crawler-server.onrender.com';
        let lastRenderRequest = 0;
        let renderCooldown = 10; // 秒
        let isRenderActive = false;
        let cooldownInterval = null;
        
        // ==================== 初期化関数 ====================
        function init() {
            // 設定の読み込み
            loadSettings();
            
            // イベントリスナーの設定
            document.getElementById('mainSearch').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') startBrowse();
            });
            
            document.getElementById('urlInput').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') navigateFromBrowser();
            });
            
            // iframe読み込み時の処理
            const browserFrame = document.getElementById('browserFrame');
            browserFrame.addEventListener('load', () => {
                updateBrowserControls();
                
                try {
                    const url = browserFrame.contentWindow.location.href;
                    document.getElementById('urlInput').value = url;
                    currentUrl = url;
                    
                    // 自動クロール設定チェック
                    if (isCrawlerEnabled && document.getElementById('autoCrawl').checked) {
                        setTimeout(() => {
                            crawlCurrentPage();
                        }, 2000);
                    }
                } catch(e) {
                    // クロスオリジン制限
                }
            });
            
            // 初期URLの設定
            loadUrl('https://www.google.com');
            
            // 自動Render起動設定チェック
            if (document.getElementById('autoStartRender').checked) {
                setTimeout(() => {
                    wakeRenderServer();
                }, 3000);
            }
            
            // Renderボタンの状態更新
            updateRenderButton();
        }
        
        function loadSettings() {
            const saved = localStorage.getItem('wallSystemSettings');
            if (saved) {
                try {
                    const settings = JSON.parse(saved);
                    
                    // 各設定を適用
                    Object.keys(settings).forEach(key => {
                        const element = document.getElementById(key);
                        if (element) {
                            if (element.type === 'checkbox') {
                                element.checked = settings[key];
                            } else if (element.type === 'text' || element.type === 'select-one') {
                                element.value = settings[key];
                            }
                        }
                    });
                    
                    // クロール機能の状態を設定
                    isCrawlerEnabled = settings.enableCrawler !== false;
                    
                    // Render設定
                    renderServerUrl = settings.renderUrl || 'https://wall-crawler-server.onrender.com';
                    renderCooldown = parseInt(settings.cooldownTime) || 10;
                    
                } catch(e) {
                    console.log('設定の読み込みに失敗しました');
                }
            }
        }
        
        function saveSettings() {
            const settings = {
                enableCrawler: document.getElementById('enableCrawler').checked,
                autoCrawl: document.getElementById('autoCrawl').checked,
                extractHtml: document.getElementById('extractHtml').checked,
                extractCss: document.getElementById('extractCss').checked,
                extractJs: document.getElementById('extractJs').checked,
                renderUrl: document.getElementById('renderUrl').value,
                cooldownTime: document.getElementById('cooldownTime').value,
                autoStartRender: document.getElementById('autoStartRender').checked,
                fullscreenMode: document.getElementById('fullscreenMode').checked,
                darkMode: document.getElementById('darkMode').checked,
                animations: document.getElementById('animations').checked
            };
            
            localStorage.setItem('wallSystemSettings', JSON.stringify(settings));
            
            // 設定の反映
            isCrawlerEnabled = settings.enableCrawler;
            renderServerUrl = settings.renderUrl;
            renderCooldown = parseInt(settings.cooldownTime);
            
            showStatus('設定を保存しました', 'success');
            setTimeout(() => {
                toggleSettings();
            }, 1000);
        }
        
        // ==================== ブラウザ機能 ====================
        function startBrowse() {
            const input = document.getElementById('mainSearch').value.trim();
            navigateTo(input);
        }
        
        function quickAccess(url) {
            document.getElementById('mainSearch').value = url;
            navigateTo(url);
        }
        
        function navigateTo(input) {
            let url;
            
            if (!input) {
                url = 'https://www.google.com';
            } else if (input.includes('.') && !input.includes(' ')) {
                url = input.startsWith('http') ? input : 'https://' + input;
            } else {
                url = `https://www.google.com/search?q=${encodeURIComponent(input)}`;
            }
            
            // スタート画面を非表示
            document.getElementById('startScreen').classList.add('hidden');
            
            // メイン画面を表示
            setTimeout(() => {
                document.getElementById('mainScreen').classList.add('active');
                loadUrl(url);
            }, 500);
        }
        
        function loadUrl(url) {
            document.getElementById('browserFrame').src = url;
            document.getElementById('urlInput').value = url;
            currentUrl = url;
        }
        
        function navigateFromBrowser() {
            const input = document.getElementById('urlInput').value.trim();
            let url;
            
            if (input.includes('.') && !input.includes(' ')) {
                url = input.startsWith('http') ? input : 'https://' + input;
            } else {
                url = `https://www.google.com/search?q=${encodeURIComponent(input)}`;
            }
            
            loadUrl(url);
        }
        
        function updateBrowserControls() {
            const backBtn = document.getElementById('backBtn');
            const forwardBtn = document.getElementById('forwardBtn');
            const replayBtn = document.getElementById('replayBtn');
            
            try {
                const iframe = document.getElementById('browserFrame');
                backBtn.disabled = !iframe.contentWindow.history.length || iframe.contentWindow.history.length <= 1;
                forwardBtn.disabled = true; // 簡易実装
            } catch(e) {
                backBtn.disabled = true;
                forwardBtn.disabled = true;
            }
            
            // 再現ボタンの状態
            replayBtn.disabled = !crawledData.html || !isCrawlerEnabled;
        }
        
        function browserBack() {
            try {
                document.getElementById('browserFrame').contentWindow.history.back();
            } catch(e) {
                console.log('戻る操作に失敗しました');
            }
        }
        
        function browserForward() {
            try {
                document.getElementById('browserFrame').contentWindow.history.forward();
            } catch(e) {
                console.log('進む操作に失敗しました');
            }
        }
        
        function browserRefresh() {
            document.getElementById('browserFrame').contentWindow.location.reload();
        }
        
        function browserHome() {
            loadUrl('https://www.google.com');
        }
        
        // ==================== Renderサーバー機能 ====================
        async function wakeRenderServer() {
            const now = Date.now();
            const timeSinceLastRequest = (now - lastRenderRequest) / 1000;
            
            // クールダウンチェック
            if (timeSinceLastRequest < renderCooldown) {
                const remaining = Math.ceil(renderCooldown - timeSinceLastRequest);
                showStatus(`クールダウン中です (${remaining}秒後)`, 'error');
                return;
            }
            
            // ボタンの状態を更新
            const renderButton = document.getElementById('renderButton');
            renderButton.classList.add('running');
            renderButton.disabled = true;
            renderButton.textContent = '起動中...';
            
            // クールダウンタイマー開始
            startCooldownTimer();
            
            try {
                // Renderサーバーにリクエスト送信
                const response = await fetch(renderServerUrl, {
                    method: 'GET',
                    headers: {
                        'Accept': 'application/json'
                    },
                    mode: 'cors'
                });
                
                if (response.ok) {
                    isRenderActive = true;
                    lastRenderRequest = Date.now();
                    
                    // クロール機能を有効化
                    if (isCrawlerEnabled) {
                        showStatus('Renderサーバーが起動しました', 'success');
                        
                        // 現在のページをクロール
                        setTimeout(() => {
                            crawlCurrentPage();
                        }, 1000);
                    } else {
                        showStatus('Renderサーバーが起動しました（クロール機能は無効です）', 'success');
                    }
                } else {
                    throw new Error(`サーバーエラー: ${response.status}`);
                }
                
            } catch (error) {
                console.error('Render起動エラー:', error);
                showStatus(`Render起動失敗: ${error.message}`, 'error');
                isRenderActive = false;
            } finally {
                // ボタンの状態を元に戻す
                setTimeout(() => {
                    renderButton.classList.remove('running');
                    updateRenderButton();
                }, 2000);
            }
        }
        
        function updateRenderButton() {
            const renderButton = document.getElementById('renderButton');
            const now = Date.now();
            const timeSinceLastRequest = (now - lastRenderRequest) / 1000;
            
            // クールダウン中かチェック
            if (timeSinceLastRequest < renderCooldown) {
                renderButton.classList.add('cooldown');
                renderButton.disabled = true;
                const remaining = Math.ceil(renderCooldown - timeSinceLastRequest);
                renderButton.textContent = `クールダウン (${remaining}s)`;
            } else {
                renderButton.classList.remove('cooldown');
                renderButton.disabled = false;
                renderButton.textContent = isRenderActive ? '🔄 再起動' : '🔌 Render起動';
            }
            
            // クロール機能が無効ならRenderボタンも無効
            if (!isCrawlerEnabled) {
                renderButton.disabled = true;
                renderButton.textContent = 'クロール無効';
            }
        }
        
        function startCooldownTimer() {
            let remaining = renderCooldown;
            const cooldownTimer = document.getElementById('cooldownTimer');
            const countElement = document.getElementById('cooldownCount');
            
            cooldownTimer.classList.add('active');
            
            if (cooldownInterval) {
                clearInterval(cooldownInterval);
            }
            
            cooldownInterval = setInterval(() => {
                remaining--;
                countElement.textContent = remaining;
                
                if (remaining <= 0) {
                    clearInterval(cooldownInterval);
                    cooldownTimer.classList.remove('active');
                    updateRenderButton();
                }
            }, 1000);
        }
        
        // ==================== クロール機能 ====================
        async function crawlCurrentPage() {
            if (!isCrawlerEnabled) {
                showStatus('クロール機能が無効です', 'error');
                return;
            }
            
            if (!isRenderActive) {
                showStatus('Renderサーバーが起動していません', 'error');
                return;
            }
            
            const url = currentUrl;
            if (!url) {
                showStatus('URLが設定されていません', 'error');
                return;
            }
            
            showStatus('クロールを開始しています...');
            
            try {
                // 動的クロールの実行
                await performDynamicCrawl(url);
                
                // 再現ボタンを有効化
                document.getElementById('replayBtn').disabled = false;
                
                showStatus('クロールが完了しました！', 'success');
                
            } catch (error) {
                console.error('クロールエラー:', error);
                showStatus(`クロール失敗: ${error.message}`, 'error');
                
                // 静的クロールにフォールバック
                setTimeout(() => {
                    performStaticCrawl(url);
                }, 1000);
            }
        }
        
        async function performDynamicCrawl(url) {
            try {
                const apiUrl = `${renderServerUrl}/api/crawl`;
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        url: url,
                        enableJs: document.getElementById('extractJs').checked,
                        extractMedia: true
                    })
                });
                
                if (!response.ok) {
                    throw new Error(`APIエラー: ${response.status}`);
                }
                
                const data = await response.json();
                
                // データの保存
                crawledData = {
                    html: data.html || '',
                    css: data.css || [],
                    js: data.js || [],
                    images: data.images || [],
                    baseUrl: url,
                    timestamp: new Date()
                };
                
                return true;
                
            } catch (error) {
                throw new Error(`動的クロール失敗: ${error.message}`);
            }
        }
        
        async function performStaticCrawl(url) {
            const proxyUrl = CORS_PROXIES[Math.floor(Math.random() * CORS_PROXIES.length)];
            
            try {
                const fullUrl = proxyUrl + encodeURIComponent(url);
                const response = await fetch(fullUrl, {
                    headers: {
                        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
                    }
                });
                
                if (!response.ok) {
                    throw new Error(`HTTPエラー: ${response.status}`);
                }
                
                const data = await response.json();
                const htmlContent = data.contents;
                
                // コンテンツの解析
                const parser = new DOMParser();
                const doc = parser.parseFromString(htmlContent, 'text/html');
                const baseUrl = new URL(url);
                
                // HTMLの抽出
                crawledData.html = doc.documentElement.outerHTML;
                crawledData.baseUrl = url;
                crawledData.timestamp = new Date();
                
                // CSSの抽出
                if (document.getElementById('extractCss').checked) {
                    crawledData.css = [];
                    doc.querySelectorAll('link[rel="stylesheet"]').forEach(link => {
                        const href = link.href;
                        if (href) {
                            const fullUrl = href.startsWith('http') ? href : new URL(href, baseUrl).href;
                            crawledData.css.push(fullUrl);
                        }
                    });
                }
                
                // JavaScriptの抽出
                if (document.getElementById('extractJs').checked) {
                    crawledData.js = [];
                    doc.querySelectorAll('script[src]').forEach(script => {
                        const src = script.src;
                        if (src) {
                            const fullUrl = src.startsWith('http') ? src : new URL(src, baseUrl).href;
                            crawledData.js.push(fullUrl);
                        }
                    });
                }
                
                // 再現ボタンを有効化
                document.getElementById('replayBtn').disabled = false;
                
                showStatus('静的クロールが完了しました', 'success');
                
            } catch (error) {
                console.error('静的クロールエラー:', error);
                showStatus(`静的クロールも失敗: ${error.message}`, 'error');
            }
        }
        
        // ==================== 再現機能 ====================
        function toggleReplay() {
            if (!crawledData.html) {
                showStatus('まずページをクロールしてください', 'error');
                return;
            }
            
            const replayView = document.getElementById('replayView');
            replayView.classList.toggle('active');
            
            if (replayView.classList.contains('active')) {
                recreateWebsite();
            }
        }
        
        function recreateWebsite() {
            // 再現用のHTMLを作成
            const recreatedHtml = createRecreatedHtml();
            
            // iframeに読み込ませるためのBlob URLを作成
            const blob = new Blob([recreatedHtml], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            
            // 再現フレームに設定
            document.getElementById('replayFrame').src = url;
        }
        
        function createRecreatedHtml() {
            let html = `<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>再現: ${crawledData.baseUrl}</title>
    <style>
        body { 
            font-family: Arial, sans-serif; 
            margin: 0;
            padding: 0;
            background: #f5f5f5;
        }
        .replay-notice {
            background: linear-gradient(135deg, #8a2be2, #00d4ff);
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 0.9rem;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 10000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }
        .replay-notice a {
            color: white;
            text-decoration: underline;
        }
    </style>`;
            
            // 元のCSSファイルをリンク
            if (crawledData.css.length > 0) {
                html += '\n    <!-- 元のCSSファイル -->';
                crawledData.css.forEach(cssUrl => {
                    html += `\n    <link rel="stylesheet" href="${cssUrl}">`;
                });
            }
            
            html += '\n</head>\n<body>';
            
            // 通知バー
            html += `
                <div class="replay-notice">
                    🌀 これはクロールされたウェブサイトの再現版です | 
                    元サイト: <a href="${crawledData.baseUrl}" target="_blank">${crawledData.baseUrl}</a> | 
                    クロール日時: ${crawledData.timestamp.toLocaleString('ja-JP')}
                </div>
            `;
            
            // 元のHTMLコンテンツ
            html += crawledData.html;
            
            // 元のJavaScriptファイルを読み込み
            if (crawledData.js.length > 0) {
                html += '\n    <!-- 元のJavaScriptファイル -->';
                crawledData.js.forEach(jsUrl => {
                    html += `\n    <script src="${jsUrl}"><\/script>`;
                });
            }
            
            html += '\n</body>\n</html>';
            
            return html;
        }
        
        // ==================== UI機能 ====================
        function toggleSettings() {
            document.getElementById('settingsPanel').classList.toggle('active');
        }
        
        function showStatus(message, type = 'info') {
            const statusIndicator = document.getElementById('statusIndicator');
            statusIndicator.textContent = message;
            statusIndicator.className = 'status-indicator active';
            
            if (type === 'success') {
                statusIndicator.classList.add('success');
            } else if (type === 'error') {
                statusIndicator.classList.add('error');
            }
            
            // 3秒後に非表示
            setTimeout(() => {
                statusIndicator.classList.remove('active', 'success', 'error');
            }, 3000);
        }
        
        // ==================== 初期化実行 ====================
        window.onload = init;
        
        // Renderボタンの状態を定期的に更新
        setInterval(() => {
            updateRenderButton();
        }, 1000);
    </script>
</body>
</html>
