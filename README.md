<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>"wall" school darks - 統合クローラー & 再現システム</title>
    <style>
        /* カスタムプロパティ - 紫とシアンのダークウェブ風 */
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
            min-height: 100vh;
            display: flex;
            flex-direction: column;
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
            margin-bottom: 60px;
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
            width: 100%;
            max-width: 600px;
            margin: 0 auto;
            position: relative;
        }
        
        .search-box {
            width: 100%;
            padding: 18px 30px;
            font-size: 1.1rem;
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
            padding: 12px 24px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 500;
            transition: transform 0.2s;
        }
        
        .search-button:hover {
            transform: translateY(-50%) scale(1.05);
        }
        
        /* クイックリンク */
        .quick-links {
            display: flex;
            gap: 20px;
            margin-top: 40px;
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
        
        /* メイン画面 */
        #mainScreen {
            width: 100%;
            height: 100vh;
            display: none;
            flex-direction: column;
            overflow: hidden;
        }
        
        #mainScreen.active {
            display: flex;
        }
        
        /* メインヘッダー */
        .main-header {
            background: var(--secondary);
            padding: 12px 20px;
            display: flex;
            align-items: center;
            gap: 15px;
            border-bottom: 1px solid #2a2a2a;
        }
        
        .main-logo {
            color: var(--accent);
            font-weight: 500;
            font-size: 1.2rem;
        }
        
        .main-search-bar {
            flex: 1;
            display: flex;
            gap: 10px;
        }
        
        .url-input {
            flex: 1;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid #3a3a3a;
            color: var(--text);
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            outline: none;
        }
        
        .url-input:focus {
            border-color: var(--accent);
        }
        
        .control-buttons {
            display: flex;
            gap: 8px;
        }
        
        .control-btn {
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
        
        .control-btn:hover {
            background: rgba(255, 255, 255, 0.05);
            border-color: var(--accent);
        }
        
        /* タブバー */
        .tab-bar {
            background: var(--secondary);
            padding: 10px 20px;
            display: flex;
            gap: 10px;
            border-bottom: 1px solid #2a2a2a;
        }
        
        .tab {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid #3a3a3a;
            color: var(--text);
            padding: 8px 15px;
            border-radius: 15px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.2s;
        }
        
        .tab:hover {
            background: rgba(138, 43, 226, 0.1);
        }
        
        .tab.active {
            background: var(--gradient);
            color: white;
            border-color: transparent;
        }
        
        /* メインコンテンツ */
        .main-content {
            flex: 1;
            display: flex;
            overflow: hidden;
        }
        
        /* 通常ブラウザビュー */
        .browser-view {
            flex: 1;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            border-right: 1px solid #2a2a2a;
        }
        
        .browser-frame {
            flex: 1;
            border: none;
            background: white;
        }
        
        /* クローラービュー */
        .crawler-view {
            width: 400px;
            background: var(--secondary);
            display: flex;
            flex-direction: column;
            padding: 20px;
            overflow-y: auto;
        }
        
        .crawler-view.collapsed {
            width: 50px;
            padding: 20px 0;
        }
        
        .crawler-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .crawler-title {
            color: var(--accent);
            font-size: 1.1rem;
        }
        
        .toggle-crawler {
            background: transparent;
            border: none;
            color: var(--text);
            cursor: pointer;
            padding: 5px;
        }
        
        /* クロール設定 */
        .crawl-settings {
            margin-bottom: 20px;
            padding: 15px;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
        }
        
        .settings-group {
            margin-bottom: 15px;
        }
        
        .setting-item {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .setting-item label {
            margin-left: 8px;
            font-size: 0.9rem;
        }
        
        .setting-item input[type="checkbox"] {
            width: 18px;
            height: 18px;
            accent-color: var(--accent);
        }
        
        /* クロール結果 */
        .crawl-results {
            flex: 1;
            overflow-y: auto;
        }
        
        .result-section {
            margin-bottom: 25px;
            padding: 15px;
            background: rgba(255,255,255,0.03);
            border-radius: 10px;
        }
        
        .result-title {
            color: var(--accent2);
            margin-bottom: 10px;
            font-size: 1rem;
        }
        
        .result-list {
            list-style: none;
        }
        
        .result-item {
            padding: 8px;
            margin-bottom: 5px;
            background: rgba(255,255,255,0.05);
            border-radius: 5px;
            font-size: 0.85rem;
            word-break: break-all;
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
        }
        
        .replay-frame {
            flex: 1;
            border: none;
        }
        
        /* ボタン */
        .primary-btn {
            background: var(--gradient);
            border: none;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 500;
            margin: 10px 0;
            transition: all 0.3s;
        }
        
        .primary-btn:hover {
            box-shadow: var(--glow);
        }
        
        /* ローダー */
        .loader {
            display: none;
            text-align: center;
            padding: 20px;
        }
        
        .loader.active {
            display: block;
        }
        
        .spinner {
            width: 40px;
            height: 40px;
            border: 3px solid rgba(255,255,255,0.1);
            border-top-color: var(--accent);
            border-radius: 50%;
            margin: 0 auto 15px;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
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
                padding: 0 20px;
            }
            
            .crawler-view {
                position: fixed;
                top: 0;
                right: 0;
                height: 100vh;
                z-index: 1001;
            }
        }
    </style>
</head>
<body>
    <!-- スタート画面 -->
    <div id="startScreen">
        <div class="portal-logo glitch">
            <div class="logo-text">wall browser</div>
            <div class="logo-tagline">freedom • censorship evasion  "wall"  Vr 3.0</div>
            <div class="logo-tagline">統合クローラー & ウェブ再現システム</div>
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
        </div>
    </div>
    
    <!-- メイン画面 -->
    <div id="mainScreen">
        <!-- メインヘッダー -->
        <div class="main-header">
            <div class="main-logo">"wall" school darks</div>
            
            <div class="main-search-bar">
                <input type="text" class="url-input" id="urlInput" placeholder="Search or enter URL...">
                <button class="control-btn" onclick="browserBack()">←</button>
                <button class="control-btn" onclick="browserForward()">→</button>
                <button class="control-btn" onclick="browserRefresh()">↻</button>
                <button class="control-btn" onclick="browserHome()">⌂</button>
            </div>
            
            <div class="control-buttons">
                <button class="control-btn" onclick="toggleCrawler()" title="クローラー">
                    <i class="fas fa-spider"></i>
                </button>
                <button class="control-btn" onclick="crawlCurrentPage()" title="現在のページをクロール">
                    <i class="fas fa-download"></i>
                </button>
                <button class="control-btn" onclick="toggleReplay()" title="再現モード">
                    <i class="fas fa-redo"></i>
                </button>
            </div>
        </div>
        
        <!-- タブバー -->
        <div class="tab-bar">
            <div class="tab active" onclick="switchTab('browser')">ブラウザ</div>
            <div class="tab" onclick="switchTab('replay')">再現</div>
            <div class="tab" onclick="switchTab('crawler')">クローラー</div>
        </div>
        
        <!-- メインコンテンツ -->
        <div class="main-content">
            <!-- 通常ブラウザビュー -->
            <div class="browser-view" id="browserView">
                <iframe class="browser-frame" id="browserFrame" 
                        sandbox="allow-scripts allow-forms allow-same-origin allow-popups">
                </iframe>
            </div>
            
            <!-- クローラービュー -->
            <div class="crawler-view" id="crawlerView">
                <div class="crawler-header">
                    <div class="crawler-title">クローラー設定</div>
                    <button class="toggle-crawler" onclick="toggleCrawler()">×</button>
                </div>
                
                <div class="crawl-settings">
                    <div class="settings-group">
                        <h4>クロールタイプ</h4>
                        <div class="setting-item">
                            <input type="radio" id="staticCrawl" name="crawlType" value="static" checked>
                            <label for="staticCrawl">静的クロール</label>
                        </div>
                        <div class="setting-item">
                            <input type="radio" id="dynamicCrawl" name="crawlType" value="dynamic">
                            <label for="dynamicCrawl">動的クロール</label>
                        </div>
                    </div>
                    
                    <div class="settings-group">
                        <h4>抽出オプション</h4>
                        <div class="setting-item">
                            <input type="checkbox" id="extractHtml" checked>
                            <label for="extractHtml">HTMLを抽出</label>
                        </div>
                        <div class="setting-item">
                            <input type="checkbox" id="extractCss" checked>
                            <label for="extractCss">CSSを抽出</label>
                        </div>
                        <div class="setting-item">
                            <input type="checkbox" id="extractJs" checked>
                            <label for="extractJs">JavaScriptを抽出</label>
                        </div>
                        <div class="setting-item">
                            <input type="checkbox" id="extractImages" checked>
                            <label for="extractImages">画像を抽出</label>
                        </div>
                    </div>
                </div>
                
                <button class="primary-btn" onclick="crawlCurrentPage()" id="crawlBtn">
                    現在のページをクロール
                </button>
                
                <div class="loader" id="crawlLoader">
                    <div class="spinner"></div>
                    <p>クロール中...</p>
                </div>
                
                <div class="crawl-results" id="crawlResults">
                    <!-- クロール結果がここに表示されます -->
                </div>
            </div>
        </div>
    </div>
    
    <!-- 再現ビュー -->
    <div class="replay-view" id="replayView">
        <div class="replay-header">
            <div>再現モード - クロールされたコンテンツ</div>
            <button class="control-btn" onclick="toggleReplay()">×</button>
        </div>
        <iframe class="replay-frame" id="replayFrame"></iframe>
    </div>

    <script>
        // ==================== 定数 ====================
        const CORS_PROXIES = [
            'https://api.allorigins.win/get?url=',
            'https://corsproxy.io/?',
            'https://api.codetabs.com/v1/proxy?quest='
        ];
        
        // ==================== グローバル変数 ====================
        let currentUrl = 'https://www.google.com';
        let crawledData = {
            html: '',
            css: [],
            js: [],
            images: [],
            baseUrl: '',
            timestamp: null
        };
        let isCrawlerVisible = true;
        let currentTab = 'browser';
        
        // ==================== 初期化関数 ====================
        function init() {
            // イベントリスナーの設定
            document.getElementById('mainSearch').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') startBrowse();
            });
            
            document.getElementById('urlInput').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') navigateFromBrowser();
            });
            
            // iframe読み込み時の処理
            document.getElementById('browserFrame').addEventListener('load', () => {
                try {
                    const url = document.getElementById('browserFrame').contentWindow.location.href;
                    document.getElementById('urlInput').value = url;
                    currentUrl = url;
                    disableMonitoring();
                } catch(e) {
                    // クロスオリジン制限
                }
            });
            
            // 初期URLの設定
            loadUrl('https://www.google.com');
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
        
        function switchTab(tabName) {
            currentTab = tabName;
            
            // タブの見た目更新
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });
            event.target.classList.add('active');
            
            // タブ内容の切り替え
            switch(tabName) {
                case 'browser':
                    document.getElementById('browserView').style.display = 'flex';
                    document.getElementById('crawlerView').style.display = 'none';
                    break;
                case 'replay':
                    if (crawledData.html) {
                        toggleReplay();
                    } else {
                        alert('まずページをクロールしてください');
                    }
                    break;
                case 'crawler':
                    document.getElementById('browserView').style.display = 'flex';
                    document.getElementById('crawlerView').style.display = 'flex';
                    isCrawlerVisible = true;
                    break;
            }
        }
        
        function disableMonitoring() {
            try {
                const iframeDoc = document.getElementById('browserFrame').contentDocument;
                const scripts = iframeDoc.querySelectorAll('script');
                
                scripts.forEach(script => {
                    const src = script.src || '';
                    if (src.includes('securly') || src.includes('content') || 
                        src.includes('blocked')) {
                        script.remove();
                    }
                });
            } catch(e) {
                // クロスオリジン制限
            }
        }
        
        // ==================== クローラー機能 ====================
        function toggleCrawler() {
            isCrawlerVisible = !isCrawlerVisible;
            const crawlerView = document.getElementById('crawlerView');
            
            if (isCrawlerVisible) {
                crawlerView.classList.remove('collapsed');
            } else {
                crawlerView.classList.add('collapsed');
            }
        }
        
        async function crawlCurrentPage() {
            const url = currentUrl;
            if (!url) {
                alert('URLが設定されていません');
                return;
            }
            
            // ローダー表示
            showCrawlLoader(true);
            
            try {
                // クロールの実行
                await performCrawl(url);
                
                // 結果を表示
                displayCrawlResults();
                
                alert('クロールが完了しました！再現タブで確認できます。');
            } catch (error) {
                console.error('クロールエラー:', error);
                alert(`クロールに失敗しました: ${error.message}`);
            } finally {
                showCrawlLoader(false);
            }
        }
        
        async function performCrawl(url) {
            const crawlType = document.querySelector('input[name="crawlType"]:checked').value;
            const proxyUrl = CORS_PROXIES[Math.floor(Math.random() * CORS_PROXIES.length)];
            
            try {
                // ページの取得
                const fullUrl = proxyUrl + encodeURIComponent(url);
                const response = await fetch(fullUrl, {
                    headers: {
                        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
                    }
                });
                
                if (!response.ok) {
                    throw new Error(`HTTPエラー: ${response.status}`);
                }
                
                // レスポンスの処理
                let htmlContent;
                const data = await response.json();
                htmlContent = data.contents;
                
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
                    
                    // styleタグの内容も取得
                    doc.querySelectorAll('style').forEach(style => {
                        if (style.textContent.trim()) {
                            crawledData.css.push(`data:text/css;base64,${btoa(style.textContent)}`);
                        }
                    });
                }
                
                // JavaScriptの抽出
                if (document.getElementById('extractJs').checked) {
                    crawledData.js = [];
                    doc.querySelectorAll('script').forEach(script => {
                        const src = script.src;
                        if (src) {
                            const fullUrl = src.startsWith('http') ? src : new URL(src, baseUrl).href;
                            crawledData.js.push(fullUrl);
                        } else if (script.textContent.trim()) {
                            // インラインスクリプト
                            crawledData.js.push(`data:text/javascript;base64,${btoa(script.textContent)}`);
                        }
                    });
                }
                
                // 画像の抽出
                if (document.getElementById('extractImages').checked) {
                    crawledData.images = [];
                    doc.querySelectorAll('img').forEach(img => {
                        const src = img.src;
                        if (src) {
                            const fullUrl = src.startsWith('http') ? src : new URL(src, baseUrl).href;
                            crawledData.images.push(fullUrl);
                        }
                    });
                }
                
                return true;
                
            } catch (error) {
                throw new Error(`クロール失敗: ${error.message}`);
            }
        }
        
        function showCrawlLoader(show) {
            document.getElementById('crawlLoader').classList.toggle('active', show);
            document.getElementById('crawlBtn').disabled = show;
        }
        
        function displayCrawlResults() {
            const resultsDiv = document.getElementById('crawlResults');
            const totalItems = crawledData.css.length + crawledData.js.length + crawledData.images.length;
            
            resultsDiv.innerHTML = `
                <div class="result-section">
                    <div class="result-title">📄 HTML コンテンツ</div>
                    <div class="result-item">
                        取得済み (${crawledData.html.length} 文字)
                    </div>
                </div>
                
                <div class="result-section">
                    <div class="result-title">🎨 CSS ファイル (${crawledData.css.length})</div>
                    <ul class="result-list">
                        ${crawledData.css.map(url => `
                            <li class="result-item">${url.substring(0, 80)}${url.length > 80 ? '...' : ''}</li>
                        `).join('')}
                    </ul>
                </div>
                
                <div class="result-section">
                    <div class="result-title">⚡ JavaScript ファイル (${crawledData.js.length})</div>
                    <ul class="result-list">
                        ${crawledData.js.map(url => `
                            <li class="result-item">${url.substring(0, 80)}${url.length > 80 ? '...' : ''}</li>
                        `).join('')}
                    </ul>
                </div>
                
                <div class="result-section">
                    <div class="result-title">🖼️ 画像ファイル (${crawledData.images.length})</div>
                    <ul class="result-list">
                        ${crawledData.images.slice(0, 5).map(url => `
                            <li class="result-item">${url.substring(0, 80)}${url.length > 80 ? '...' : ''}</li>
                        `).join('')}
                        ${crawledData.images.length > 5 ? 
                            `<li class="result-item">... 他 ${crawledData.images.length - 5} 件</li>` : ''}
                    </ul>
                </div>
                
                <button class="primary-btn" onclick="recreateWebsite()">
                    🌐 ウェブサイトを再現
                </button>
            `;
        }
        
        // ==================== ウェブサイト再現機能 ====================
        function toggleReplay() {
            const replayView = document.getElementById('replayView');
            replayView.classList.toggle('active');
            
            if (replayView.classList.contains('active')) {
                recreateWebsite();
            }
        }
        
        function recreateWebsite() {
            if (!crawledData.html) {
                alert('まずページをクロールしてください');
                return;
            }
            
            // 再現用のHTMLを作成
            const recreatedHtml = createRecreatedHtml();
            
            // iframeに読み込ませるためのBlob URLを作成
            const blob = new Blob([recreatedHtml], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            
            // 再現フレームに設定
            document.getElementById('replayFrame').src = url;
            
            // 再現ビューを表示
            document.getElementById('replayView').classList.add('active');
        }
        
        function createRecreatedHtml() {
            // 基本のHTML構造
            let html = `<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>再現: ${crawledData.baseUrl}</title>
    <style>
        /* 再現ページ用の基本スタイル */
        body { 
            font-family: Arial, sans-serif; 
            margin: 0;
            padding: 20px;
            background: #f5f5f5;
        }
        .replay-header {
            background: linear-gradient(135deg, #8a2be2, #00d4ff);
            color: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        .replay-info {
            background: white;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .warning {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            padding: 15px;
            border-radius: 5px;
            margin: 20px 0;
        }
        .resources-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        .resource-item {
            background: white;
            padding: 15px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .resource-type {
            display: inline-block;
            padding: 3px 8px;
            background: #8a2be2;
            color: white;
            border-radius: 3px;
            font-size: 0.8rem;
            margin-right: 10px;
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
            
            // ヘッダー情報
            html += `
                <div class="replay-header">
                    <h1>📁 クロールされたウェブサイトの再現</h1>
                    <p><strong>元URL:</strong> <a href="${crawledData.baseUrl}" target="_blank">${crawledData.baseUrl}</a></p>
                    <p><strong>クロール日時:</strong> ${crawledData.timestamp.toLocaleString('ja-JP')}</p>
                </div>
                
                <div class="warning">
                    <strong>⚠ 注意:</strong> これはクロールされたコンテンツの再現版です。元のサイトとは異なる動作をする可能性があります。
                </div>
                
                <div class="replay-info">
                    <h3>📊 抽出されたリソース</h3>
                    <div class="resources-list">
                        <div class="resource-item">
                            <span class="resource-type">CSS</span> ${crawledData.css.length} ファイル
                        </div>
                        <div class="resource-item">
                            <span class="resource-type">JS</span> ${crawledData.js.length} ファイル
                        </div>
                        <div class="resource-item">
                            <span class="resource-type">画像</span> ${crawledData.images.length} ファイル
                        </div>
                    </div>
                </div>
                
                <hr>
            `;
            
            // 元のHTMLコンテンツ
            html += '\n    <!-- 元のHTMLコンテンツ -->\n';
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
        
        // ==================== 初期化実行 ====================
        window.onload = init;
    </script>
</body>
</html>
