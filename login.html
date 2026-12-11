<!DOCTYPE html>
<html lang="ja"><head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ステージ設営表クリエイター（吹奏楽プロ版）</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fabric.js for Canvas manipulation -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/fabric.js/5.3.1/fabric.min.js" crossorigin="anonymous"></script>
    <!-- jsPDF for Multi-page PDF export -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js" crossorigin="anonymous"></script>
    <style>
        body {
            font-family: 'Inter', 'Hiragino Kaku Gothic ProN', 'Meiryo', sans-serif;
            background-color: #f3f4f6;
        }
        .canvas-container {
            box-shadow: none;
            margin: 0;
            touch-action: none;
        }

        /* 印刷用のスタイル（A4横サイズでセットリスト全曲を一括印刷） */
        @media print {
            @page {
                size: A4 landscape;
                margin: 0;
            }
            body.batch-printing {
                background-color: white !important;
                margin: 0 !important;
                padding: 0 !important;
                height: auto !important;
                overflow: visible !important;
            }
            body.batch-printing > *:not(#batch-print-area) {
                display: none !important;
            }
            #batch-print-area {
                display: none;
            }
            body.batch-printing #batch-print-area {
                display: block !important;
                position: static !important;
                width: 100% !important;
                margin: 0 !important;
                padding: 0 !important;
            }
            .batch-print-page {
                width: 297mm !important;
                height: 209.5mm !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: hidden !important;
                page-break-after: always !important;
                break-after: page !important;
                display: flex !important;
                align-items: center !important;
                justify-content: center !important;
            }
            .batch-print-page:last-child {
                page-break-after: auto !important;
                break-after: auto !important;
            }
            .batch-print-page img {
                width: 100% !important;
                height: 100% !important;
                object-fit: contain !important;
                display: block !important;
            }

            /* 通常印刷（単一ページ）用のフォールバック */
            body:not(.batch-printing) {
                background-color: white !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: visible !important;
            }
            body:not(.batch-printing) * {
                visibility: hidden;
            }
            body:not(.batch-printing) #print-area, body:not(.batch-printing) #print-area * {
                visibility: visible;
            }
            body:not(.batch-printing) #print-area {
                position: fixed !important;
                left: 0 !important;
                top: 0 !important;
                width: 1122px !important;
                height: 793px !important;
                box-shadow: none !important;
                margin: 0 !important;
            }
            body:not(.batch-printing) #left-info-wrapper {
                width: 320px !important;
                height: 793px !important;
                border-right: none !important;
            }
            body:not(.batch-printing) #left-info {
                transform: scale(1) !important;
            }
            body:not(.batch-printing) #stage-area {
                width: 802px !important;
                height: 793px !important;
                background-image: none !important;
            }
            .no-print {
                display: none !important;
            }
        }

        /* 画面表示用グリッド */
        .stage-grid-bg {
            background-size: 20px 20px;
            background-image:
                linear-gradient(to right, #f1f5f9 1px, transparent 1px),
                linear-gradient(to bottom, #f1f5f9 1px, transparent 1px);
        }

        /* 画面表示時のA4用紙コンテナ */
        .print-container {
            width: 1122px;
            height: 793px;
            margin: 0 auto;
        }

        /* スプレッドシート風テーブルのスタイル */
        .sheet-table th, .sheet-table td {
            border: 1px solid #cbd5e1;
            padding: 0;
        }
        .sheet-input {
            width: 100%;
            height: 100%;
            padding: 6px 8px;
            outline: none;
            background: transparent;
        }
        .sheet-input:focus {
            background-color: #eff6ff;
            box-shadow: inset 0 0 0 2px #2563eb;
        }
    </style>
</head>
<body class="h-screen flex flex-col overflow-hidden text-gray-800">

    <!-- Header -->
    <header class="bg-white border-b border-gray-300 px-3 py-2 md:px-4 md:py-2.5 flex flex-wrap justify-between items-center gap-2 no-print shrink-0 z-20 shadow-sm">
        <div class="flex items-center gap-2">
            <h1 class="text-base md:text-lg font-bold text-gray-900 tracking-tight">
                🎺 ステージ設営表クリエイター
            </h1>
            <span class="hidden xl:inline-block text-xs bg-gray-100 text-gray-600 px-2 py-0.5 rounded border border-gray-200">吹奏楽モノクロ版</span>
            <span id="autosave-indicator" class="hidden text-xs font-medium ml-2 transition-colors"></span>
        </div>

        <!-- アクションボタン群 -->
        <div class="flex flex-wrap items-center gap-1.5 md:gap-2">
            <!-- 表示倍率コントロール -->
            <div class="flex items-center bg-gray-100 rounded p-0.5 border border-gray-200 text-xs">
                <button id="btn-zoom-fit" onclick="fitToScreen()" class="px-2 py-1 rounded font-medium hover:bg-white transition bg-white text-blue-600 shadow-sm" title="画面幅に合わせて全体表示">
                    🔍 全体
                </button>
                <button id="btn-zoom-75" onclick="setViewScale(0.75)" class="hidden sm:inline-block px-2 py-1 rounded font-medium text-gray-700 hover:bg-white transition">
                    75%
                </button>
                <button id="btn-zoom-100" onclick="setViewScale(1.0)" class="px-2 py-1 rounded font-medium text-gray-700 hover:bg-white transition">
                    100%
                </button>
            </div>

            <!-- アンドゥ・リドゥ -->
            <div class="flex items-center bg-gray-100 rounded p-0.5 border border-gray-200">
                <button id="btn-undo" onclick="undo()" class="px-2 py-1 rounded text-xs md:text-sm font-medium text-gray-700 hover:bg-white disabled:opacity-40 disabled:hover:bg-transparent transition" title="元に戻す (Ctrl+Z)">
                    ↩ 戻す
                </button>
                <div class="w-[1px] h-4 bg-gray-300 mx-0.5"></div>
                <button id="btn-redo" onclick="redo()" disabled class="px-2 py-1 rounded text-xs md:text-sm font-medium text-gray-700 hover:bg-white disabled:opacity-40 disabled:hover:bg-transparent transition" title="やり直す (Ctrl+Y)">
                    ↪ 進む
                </button>
            </div>

            <!-- スプレッドシート名簿ボタン -->
            <button onclick="openRosterModal()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm flex items-center gap-1 transition">
                <span>📊 スプシ名簿</span>
            </button>
            
            <button onclick="openShareModal()" class="bg-orange-500 hover:bg-orange-600 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition" title="他の人とリアルタイムで編集を共有">
                🤝 共有
            </button>

            <button id="btn-history-drawer" onclick="openHistoryDrawer()" class="bg-slate-700 hover:bg-slate-800 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition flex items-center gap-1" title="編集ログと過去のバージョン履歴">
                <span>🕒 履歴・ログ</span>
            </button>

            <!-- Googleログイン状態表示エリア -->
            <div id="auth-area" class="flex items-center">
                <button id="btn-google-login" onclick="loginWithGoogle()" class="bg-white hover:bg-gray-50 text-gray-800 border border-gray-300 px-2.5 py-1.5 rounded text-xs md:text-sm font-bold shadow-sm flex items-center gap-1.5 transition" title="Googleアカウントでログイン">
                    <span class="text-blue-600 font-extrabold">G</span>
                    <span>ログイン</span>
                </button>
                <div id="user-profile-badge" class="hidden items-center gap-1.5 bg-gray-100 border border-gray-300 rounded-full pl-1 pr-2 py-0.5 text-xs">
                    <img id="user-avatar" src="https://placehold.co/24x24/3b82f6/ffffff?text=U" onerror="this.src='https://placehold.co/24x24/3b82f6/ffffff?text=U'" alt="avatar" class="w-5 h-5 rounded-full object-cover">
                    <span id="user-display-name" class="font-bold text-gray-700 max-w-[90px] truncate">ユーザー</span>
                    <button onclick="logoutGoogle()" class="text-gray-400 hover:text-red-600 ml-0.5 font-bold" title="ログアウト">×</button>
                </div>
            </div>

            <!-- 出力・クリア -->
            <button id="btn-batch-print" onclick="printAllSheet()" class="bg-blue-600 hover:bg-blue-700 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition" title="現在のイベントの全曲を一括印刷">
                🖨️ イベント印刷 (A4)
            </button>
            <button id="btn-save-pdf" onclick="saveAllAsPDF()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition" title="現在のイベントの全曲を1つのPDFに一括保存">
                📄 イベントPDF
            </button>
            <button id="btn-save-image" onclick="saveImage()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition" title="現在のページをPNG画像で保存">
                🖼️ 画像保存
            </button>
            <button onclick="confirmClearCanvas()" class="bg-red-500 hover:bg-red-600 text-white px-2.5 py-1.5 rounded text-xs md:text-sm font-medium shadow-sm transition">
                クリア
            </button>
        </div>
    </header>

    <!-- Main Content -->
    <div class="flex flex-col-reverse md:flex-row flex-1 overflow-hidden">

        <!-- Sidebar Palette -->
        <aside class="w-full md:w-80 bg-white border-t md:border-t-0 md:border-r border-gray-200 flex flex-col no-print h-[46vh] md:h-full shrink-0 z-10 shadow-[0_-4px_6px_-1px_rgba(0,0,0,0.08)] md:shadow-none">

            <!-- タブナビゲーション -->
            <div class="grid grid-cols-4 border-b border-gray-200 bg-gray-50 text-[11px] font-bold shrink-0">
                <button id="tab-btn-add" onclick="switchSidebarTab('add')" class="py-2.5 text-center border-b-2 transition border-blue-600 text-blue-600 bg-white">
                    ➕ 配置
                </button>
                <button id="tab-btn-edit" onclick="switchSidebarTab('edit')" class="py-2.5 text-center border-b-2 hover:text-gray-700 transition border-transparent text-gray-500">
                    ✏️ 編集
                </button>
                <button id="tab-btn-setlist" onclick="switchSidebarTab('setlist')" class="py-2.5 text-center border-b-2 hover:text-gray-700 transition border-transparent text-gray-500">
                    🎵 曲順
                </button>
                <button id="tab-btn-data" onclick="switchSidebarTab('data')" class="py-2.5 text-center border-b-2 border-transparent text-gray-500 hover:text-gray-700 transition">
                    📁 保存
                </button>
            </div>

            <!-- タブコンテンツ領域 -->
            <div class="flex-1 overflow-y-auto p-3.5 space-y-5">

                <!-- 【タブ1】配置・追加 -->
                <div id="tab-panel-add" class="space-y-4">
                    <!-- 編成モード切り替え -->
                    <div class="flex bg-gray-200 p-1 rounded-lg text-xs font-bold">
                        <button id="mode-btn-concert" onclick="setPlotMode('concert')" class="flex-1 bg-white text-blue-700 shadow-sm py-1.5 rounded transition">🎺 吹奏楽（通常）</button>
                        <button id="mode-btn-ensemble" onclick="setPlotMode('ensemble')" class="flex-1 text-gray-500 hover:text-gray-700 py-1.5 rounded transition">🎻 アンサンブル</button>
                    </div>

                    <!-- アンサンブル専用：半円一括配置 -->
                    <div id="panel-ensemble" class="bg-amber-50/70 p-3 rounded-lg border border-amber-200 space-y-2.5 hidden">
                        <div class="font-bold text-amber-900 text-xs flex items-center justify-between">
                            <span>🎻 アンサンブル半円配置</span>
                            <span class="text-[10px] font-normal text-amber-700">3〜10重奏・囲み配置</span>
                        </div>
                        <div class="grid grid-cols-2 gap-2 text-xs">
                            <div id="ens-count-wrapper">
                                <label class="block text-gray-700 mb-1">編成人数</label>
                                <select id="ens-count" class="w-full border border-gray-300 rounded p-1.5 bg-white">
                                    <option value="3">三重奏 (3名)</option>
                                    <option value="4">四重奏 (4名)</option>
                                    <option value="5" selected>五重奏 (5名)</option>
                                    <option value="6">六重奏 (6名)</option>
                                    <option value="7">七重奏 (7名)</option>
                                    <option value="8">八重奏 (8名)</option>
                                    <option value="9">九重奏 (9名)</option>
                                    <option value="10">十重奏 (10名)</option>
                                </select>
                            </div>
                            <!-- ドラム選択時の左右人数指定 -->
                            <div id="ens-drum-count-wrapper" class="hidden grid grid-cols-2 gap-1">
                                <div>
                                    <label class="block text-gray-700 mb-1">左側</label>
                                    <select id="ens-left-count" class="w-full border border-gray-300 rounded p-1.5 bg-white px-1">
                                        <option value="1">1名</option>
                                        <option value="2" selected>2名</option>
                                        <option value="3">3名</option>
                                        <option value="4">4名</option>
                                        <option value="5">5名</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-gray-700 mb-1">右側</label>
                                    <select id="ens-right-count" class="w-full border border-gray-300 rounded p-1.5 bg-white px-1">
                                        <option value="1">1名</option>
                                        <option value="2" selected>2名</option>
                                        <option value="3">3名</option>
                                        <option value="4">4名</option>
                                        <option value="5">5名</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label class="block text-gray-700 mb-1">座席の種類</label>
                                <select id="ens-type" class="w-full border border-gray-300 rounded p-1.5 bg-white">
                                    <option value="chair">イス (実線四角)</option>
                                    <option value="stand">立ち (点線四角)</option>
                                    <option value="mixed">イス＋両端立ち</option>
                                </select>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center gap-x-3 gap-y-1 pt-0.5 text-xs">
                            <label class="flex items-center gap-1 cursor-pointer">
                                <input type="checkbox" id="ens-stand" checked class="rounded text-amber-600"> 譜面台あり
                            </label>
                            <label class="flex items-center gap-1 cursor-pointer">
                                <input type="checkbox" id="ens-name" checked class="rounded text-amber-600"> 名前あり
                            </label>
                            <label class="flex items-center gap-1 cursor-pointer">
                                <input type="checkbox" id="ens-drum" class="rounded text-amber-600" onchange="toggleEnsembleDrumUI()"> 中央にドラム
                            </label>
                        </div>
                        <button onclick="plotEnsemble()" class="w-full mt-1 bg-amber-600 hover:bg-amber-700 text-white py-2 rounded font-bold text-xs shadow-sm transition">
                            アンサンブル半円で配置（吹奏楽はリセット）
                        </button>
                    </div>

                    <!-- 自動配置（吹奏楽・扇状・平行プロット） -->
                    <div id="panel-concert" class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2.5">
                        <div class="font-bold text-gray-700 text-xs flex items-center justify-between">
                            <span>🎺 吹奏楽・列の一括配置</span>
                            <span class="text-[10px] font-normal text-gray-500">1〜3列扇形 / 4〜5列平行</span>
                        </div>
                        <div class="grid grid-cols-2 gap-2 text-xs">
                            <div>
                                <label class="block text-gray-600 mb-1">列の位置</label>
                                <select id="plot-row" class="w-full border border-gray-300 rounded p-1.5 bg-white">
                                    <option value="1">1列目 (最前列・扇形)</option>
                                    <option value="2">2列目 (扇形)</option>
                                    <option value="3">3列目 (扇形)</option>
                                    <option value="4">4列目 (客席平行)</option>
                                    <option value="5">5列目 (最後列・平行)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-gray-600 mb-1">座席数</label>
                                <input type="number" id="plot-count" value="6" min="1" max="30" class="w-full border border-gray-300 rounded p-1.5 bg-white">
                            </div>
                        </div>
                        <div class="text-xs">
                            <label class="block text-gray-600 mb-1">座席の種類</label>
                            <select id="plot-type" class="w-full border border-gray-300 rounded p-1.5 bg-white">
                                <option value="chair">イス (実線四角)</option>
                                <option value="stand">立ち (点線四角)</option>
                                <option value="piano">ピアノイス (幅広)</option>
                            </select>
                        </div>
                        <div class="flex items-center gap-4 pt-1 text-xs">
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="plot-stand" checked class="rounded text-blue-600"> 譜面台あり
                            </label>
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="plot-name" checked class="rounded text-blue-600"> 名前あり
                            </label>
                        </div>
                        <button onclick="plotRow()" class="w-full mt-1 bg-blue-600 hover:bg-blue-700 text-white py-2 rounded font-bold text-xs shadow-sm transition">
                            この条件で列を生成（アンサンブルはリセット）
                        </button>
                    </div>

                    <!-- 基本アイテム（単体） -->
                    <div>
                        <div class="font-bold text-gray-700 text-xs mb-2">基本アイテム（1つ追加・切替）</div>
                        <div class="grid grid-cols-3 gap-1.5 text-[11px]">
                            <button onclick="addSingleItem('chair')" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-6 h-4 border-[1.5px] border-black"></div>
                                <span>イス</span>
                            </button>
                            <button onclick="addSingleItem('stand')" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-6 h-4 border-[1.5px] border-black border-dashed"></div>
                                <span>立ち</span>
                            </button>
                            <button onclick="addSingleItem('piano')" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-8 h-4 border-[1.5px] border-black"></div>
                                <span>ピアノイス</span>
                            </button>
                            <button onclick="addSingleItem('musicStand')" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-4 h-4 border-[1.5px] border-black rounded-full"></div>
                                <span>譜面台のみ</span>
                            </button>
                            <button onclick="addSingleItem('mic')" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-5 h-5 border-[1.5px] border-black rounded-full flex items-center justify-center text-[8px] font-bold">MIC</div>
                                <span>ソロマイク</span>
                            </button>
                            <button onclick="addTextBox()" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-6 h-5 border-[1.5px] border-black border-dashed flex items-center justify-center text-[10px] font-bold">T</div>
                                <span>テキスト</span>
                            </button>
                            <button onclick="toggleConductor()" class="border border-gray-300 bg-white p-2 rounded hover:bg-gray-50 flex flex-col items-center justify-center gap-1.5 transition">
                                <div class="w-7 h-4 border-[1.5px] border-black flex items-center justify-center text-[8px] font-bold">指揮</div>
                                <span>指揮者 切替</span>
                            </button>
                        </div>
                    </div>

                    <!-- 〰️ 動線・描画ツール -->
                    <div class="mt-4 border-t border-gray-200 pt-4">
                        <div class="font-bold text-gray-700 text-xs mb-1.5">〰️ 動線・描画ツール</div>
                        <p class="text-[10px] text-gray-500 mb-2 leading-tight">転換経路など。モノクロ印刷で見やすい「破線」で描かれます。</p>
                        <div class="grid grid-cols-3 gap-1.5 text-[11px]">
                            <button id="btn-mode-select" onclick="setDrawMode('select')" class="border border-indigo-400 bg-indigo-50 text-indigo-700 p-2 rounded flex flex-col items-center justify-center gap-1.5 transition font-bold">
                                <span>🖱️ 選択</span>
                            </button>
                            <button id="btn-mode-arrow" onclick="setDrawMode('arrow')" class="border border-gray-300 bg-white text-gray-700 hover:bg-gray-50 p-2 rounded flex flex-col items-center justify-center gap-1.5 transition font-bold">
                                <span>↗️ 矢印</span>
                            </button>
                            <button id="btn-mode-pen" onclick="setDrawMode('pen')" class="border border-gray-300 bg-white text-gray-700 hover:bg-gray-50 p-2 rounded flex flex-col items-center justify-center gap-1.5 transition font-bold">
                                <span>✏️ ペン</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 【タブ2】編集・整列 -->
                <div id="tab-panel-edit" class="space-y-5 hidden">
                    <!-- 選択アイテムの編集 -->
                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200">
                        <div class="font-bold text-gray-700 text-xs mb-2">選択アイテムの設定変更</div>
                        <div id="edit-panel" class="space-y-3 text-xs opacity-40 pointer-events-none transition-opacity">
                            <div id="seat-specific-controls" class="space-y-2.5">
                                <div>
                                    <label class="block text-gray-600 mb-1">座席の種類</label>
                                    <select id="edit-type" class="w-full border border-gray-300 rounded p-1.5 bg-white" onchange="applyEdit('seatType')">
                                        <option value="chair">イス (実線)</option>
                                        <option value="stand">立ち (点線)</option>
                                        <option value="piano">ピアノイス (幅広)</option>
                                    </select>
                                </div>
                                <div class="flex items-center justify-between pt-1">
                                    <label class="flex items-center gap-1.5 cursor-pointer">
                                        <input type="checkbox" id="edit-name" onchange="applyEdit('hasName')"> 名前あり
                                    </label>
                                    <button onclick="addStandInFrontOfSelected()" class="bg-white hover:bg-gray-100 text-gray-700 border border-gray-300 px-2 py-1 rounded text-[11px] font-medium transition">
                                        ＋ 手前に譜面台
                                    </button>
                                </div>
                            </div>
                            <div class="flex gap-2 pt-2 border-t border-gray-200">
                                <button id="btn-edit-name" onclick="openNameEditModal()" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white py-2 rounded font-bold transition">
                                    ✏️ 名前/文字編集
                                </button>
                                <button onclick="deleteSelected()" class="flex-1 bg-red-100 hover:bg-red-200 text-red-700 py-2 rounded font-bold transition">
                                    🗑️ 削除
                                </button>
                            </div>
                        </div>
                        <p id="no-selection-hint" class="text-[11px] text-gray-500 mt-2">
                            ※図形をタップ（複数選択はドラッグ囲み）すると編集・整列ができます。
                        </p>
                    </div>

                    <!-- 整列ツール -->
                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2.5">
                        <div class="font-bold text-gray-700 text-xs flex items-center justify-between">
                            <span>整列・等間隔配置</span>
                            <span class="text-[10px] font-normal text-gray-500">複数選択時に有効</span>
                        </div>
                        <div id="align-panel" class="space-y-2 opacity-40 pointer-events-none transition-opacity">
                            <div class="grid grid-cols-3 gap-1.5 text-[11px]">
                                <button onclick="alignObjects('left')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">⬅️ 左揃え</button>
                                <button onclick="alignObjects('centerX')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">↔️ 左右中央</button>
                                <button onclick="alignObjects('right')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">➡️ 右揃え</button>
                                <button onclick="alignObjects('top')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">⬆️ 上揃え</button>
                                <button onclick="alignObjects('centerY')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">↕️ 上下中央</button>
                                <button onclick="alignObjects('bottom')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">⬇️ 下揃え</button>
                            </div>
                            <div class="grid grid-cols-2 gap-1.5 text-[11px] pt-1">
                                <button onclick="distributeObjects('horizontal')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">📏 横に等間隔</button>
                                <button onclick="distributeObjects('vertical')" class="bg-white border border-gray-300 hover:bg-gray-100 py-1.5 rounded font-medium">📐 縦に等間隔</button>
                            </div>
                        </div>
                    </div>

                    <!-- スマートガイド設定 -->
                    <div class="bg-white p-3 rounded-lg border border-gray-200 flex items-center justify-between text-xs">
                        <div>
                            <div class="font-bold text-gray-700">スマートガイド（赤線吸着）</div>
                            <div class="text-[10px] text-gray-500">移動時に他の座席と高さ・中心を揃えます</div>
                        </div>
                        <input type="checkbox" id="toggle-smart-guides" checked class="w-4 h-4 rounded text-blue-600">
                    </div>
                </div>

                <!-- 【タブ3】曲順・転換 -->
                <div id="tab-panel-setlist" class="space-y-4 hidden">
                    <!-- イベント管理 -->
                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2.5">
                        <div class="font-bold text-gray-700 text-xs flex items-center justify-between">
                            <span>イベント（第1部・第2部など）</span>
                            <button onclick="addNewEvent()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-2 py-1 rounded shadow-sm transition text-[10px] font-bold">＋ 新規イベント</button>
                        </div>
                        <div class="flex items-center gap-1.5">
                            <select id="event-selector" onchange="switchEvent(this.selectedIndex)" class="flex-1 border border-gray-300 rounded p-1.5 bg-white text-xs font-bold truncate">
                            </select>
                            <button onclick="editEventName()" title="イベント名を変更" class="bg-white border border-gray-300 hover:bg-gray-100 px-2 py-1.5 rounded text-xs transition">✏️</button>
                            <button onclick="deleteEvent()" title="イベントを削除" class="bg-white border border-gray-300 hover:bg-red-50 text-red-500 px-2 py-1.5 rounded text-xs transition">🗑️</button>
                        </div>
                    </div>

                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2.5">
                        <div class="font-bold text-gray-700 text-xs flex items-center justify-between">
                            <span>現在のイベントの曲順</span>
                            <button onclick="addNewSong()" class="bg-blue-600 hover:bg-blue-700 text-white px-2 py-1 rounded shadow-sm transition text-[10px] font-bold">＋ 新規曲</button>
                        </div>
                        <p class="text-[10px] text-gray-500 leading-tight">
                            複数の曲の配置を切り替えられます。<br>2曲目以降は、前曲との「イス・譜面台の増減」が左側の表に自動表示されます。
                        </p>
                        <ul id="setlist-ul" class="space-y-1.5 pt-1">
                            <!-- 曲目リストがJSから挿入されます -->
                        </ul>
                    </div>
                </div>

                <!-- 【タブ4】テンプレ・保存 -->
                <div id="tab-panel-data" class="hidden space-y-5">
                    <!-- 編成テンプレート -->
                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2">
                        <div class="font-bold text-gray-700 text-xs">よく使う編成テンプレート</div>
                        <p class="text-[11px] text-gray-500 mb-2">ワンクリックで吹奏楽・アンサンブルの標準配置を生成します。</p>

                        <button onclick="confirmApplyTemplate('ensemble_woodwind5')" class="w-full text-left bg-white hover:bg-amber-50 border border-amber-200 p-2.5 rounded transition">
                            <div class="font-bold text-xs text-amber-800">🎶 木管五重奏（5名・アンサンブル）</div>
                            <div class="text-[10px] text-gray-500 mt-0.5">Fl / Ob / Cl / Hr / Fg の半円配置（指揮者なし）</div>
                        </button>

                        <button onclick="confirmApplyTemplate('ensemble_brass8')" class="w-full text-left bg-white hover:bg-amber-50 border border-amber-200 p-2.5 rounded transition">
                            <div class="font-bold text-xs text-amber-800">🎺 金管八重奏（8名・アンサンブル）</div>
                            <div class="text-[10px] text-gray-500 mt-0.5">Tp2 / Hr2 / Tb2 / Euph / Tub の半円囲み配置</div>
                        </button>

                        <button onclick="confirmApplyTemplate('ensemble_quartet')" class="w-full text-left bg-white hover:bg-amber-50 border border-amber-200 p-2.5 rounded transition">
                            <div class="font-bold text-xs text-amber-800">🎷 四重奏（4名・サックス / クラリネット）</div>
                            <div class="text-[10px] text-gray-500 mt-0.5">4名の半円配置＋独立譜面台（指揮者なし）</div>
                        </button>

                        <button onclick="confirmApplyTemplate('concert_large')" class="w-full text-left bg-white hover:bg-blue-50 border border-gray-300 p-2.5 rounded transition">
                            <div class="font-bold text-xs text-blue-700">🏆 吹奏楽・大編成（約45名・5列）</div>
                            <div class="text-[10px] text-gray-500 mt-0.5">1〜3列扇形＋4〜5列平行＋独立譜面台</div>
                        </button>

                        <button onclick="confirmApplyTemplate('pops_medium')" class="w-full text-left bg-white hover:bg-blue-50 border border-gray-300 p-2.5 rounded transition">
                            <div class="font-bold text-xs text-emerald-700">🎼 吹奏楽・中編成（約33名・4列）</div>
                            <div class="text-[10px] text-gray-500 mt-0.5">4列配置＋ピアノイス・ソロマイク</div>
                        </button>
                    </div>

                    <!-- ファイル保存と読み込み -->
                    <div class="bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-2.5">
                        <div class="font-bold text-gray-700 text-xs">データのファイル保存・読込</div>
                        <p class="text-[11px] text-gray-500">現在の配置図と左側のメモをJSONファイルとして保存し、あとから再編集できます。</p>

                        <button onclick="exportProjectJSON()" class="w-full bg-gray-800 hover:bg-gray-900 text-white py-2 rounded text-xs font-bold shadow-sm transition flex items-center justify-center gap-1.5">
                            <span>💾 設営データを保存 (.json)</span>
                        </button>

                        <label class="w-full bg-white hover:bg-gray-100 text-gray-800 border border-gray-300 py-2 rounded text-xs font-bold shadow-sm transition flex items-center justify-center gap-1.5 cursor-pointer">
                            <span>📂 保存データを読み込む</span>
                            <input type="file" id="json-file-input" accept=".json" class="hidden" onchange="importProjectJSON(event)">
                        </label>
                    </div>
                </div>

            </div>
        </aside>

        <!-- Canvas Area -->
        <main class="flex-1 bg-gray-300 p-3 md:p-6 overflow-auto relative" id="drop-zone">

            <!-- A4用紙サイズを模したコンテナ -->
            <div id="print-area" class="print-container bg-white shadow-xl flex shrink-0">

                <!-- 左側の情報・メモエリアのラッパー -->
                <div id="left-info-wrapper" class="w-[320px] h-[793px] border-r border-gray-200 print:border-none overflow-hidden shrink-0 relative bg-white">
                    <div id="left-info" class="w-[320px] h-[793px] origin-top-left px-7 py-6 text-black leading-relaxed outline-none overflow-y-auto flex flex-col justify-between bg-white">
                        <div>
                            <!-- 曲名タイトル -->
                            <h2 id="sheet-title" contenteditable="true" class="font-bold text-[19px] text-black mb-3 outline-none rounded px-0.5 cursor-text select-text">曲名を入力</h2>

                            <!-- 転換時の増減表示 -->
                            <div id="transition-summary" class="hidden text-red-600 font-bold text-[14px] mb-3 leading-snug border-l-[3px] border-red-500 pl-2 bg-red-50 py-1.5 pr-2 rounded-r">
                                <!-- 増減テキスト -->
                            </div>

                            <!-- 自動集計エリア -->
                            <div id="auto-row-summary" class="space-y-2.5 text-[14px] text-black mb-4">
                                <p class="text-gray-400 text-xs">座席を配置すると自動で集計されます</p>
                            </div>

                            <!-- 備考・行動表 -->
                            <div id="left-notes" contenteditable="true" class="text-[14px] text-black leading-[1.7] outline-none cursor-text select-text min-h-[140px] whitespace-pre-wrap">イス：
譜面台：</div>
                        </div>

                        <!-- 凡例 -->
                        <div id="left-legend" class="pt-3 text-[13px] text-black shrink-0 space-y-2.5">
                            <div class="flex items-center gap-3">
                                <div class="w-7 flex justify-center shrink-0">
                                    <div class="w-5 h-5 border-[2px] border-black rounded-full"></div>
                                </div>
                                <span>＝　譜面台</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <div class="w-7 flex justify-center shrink-0">
                                    <div class="w-7 h-4 border-[2px] border-black bg-white"></div>
                                </div>
                                <span>＝　イス</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <div class="w-7 flex justify-center shrink-0">
                                    <div class="w-7 h-4 border-[2px] border-black border-dashed bg-white"></div>
                                </div>
                                <span>＝　立ち</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <div class="w-7 flex justify-center shrink-0">
                                    <div class="w-8 h-4 border-[2px] border-black bg-white"></div>
                                </div>
                                <span>＝　ピアノイス</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 右側のステージ配置図 (Canvas) -->
                <div id="stage-area" class="flex-1 relative bg-white overflow-hidden stage-grid-bg">
                    <canvas id="stage-canvas" width="802" height="793"></canvas>
                </div>
            </div>

            <!-- 操作ヒント -->
            <div id="hint-expanded" class="hidden lg:flex fixed bottom-3 right-4 bg-white/95 p-2.5 rounded shadow border border-gray-200 no-print z-10 items-center gap-3">
                <div class="text-[11px] text-gray-600 pointer-events-none">
                    💡 <b>操作ヒント:</b> 左側の文章は直接クリックで編集可能 / 図形ダブルクリックで名前変更 / Ctrl+Zで元に戻す
                </div>
                <button onclick="toggleHint()" class="text-gray-400 hover:text-gray-700 p-0.5 rounded transition" title="最小化する">
                    ✖
                </button>
            </div>
            <!-- 最小化されたヒント -->
            <button id="hint-collapsed" onclick="toggleHint()" class="hidden fixed bottom-3 right-4 bg-white shadow border border-gray-200 w-9 h-9 rounded-full items-center justify-center text-sm no-print z-10 hover:bg-gray-50 transition" title="操作ヒントを表示">
                💡
            </button>
        </main>
    </div>

    <!-- ========================================== -->
    <!-- カスタムモーダル群 -->
    <!-- ========================================== -->

    <!-- 1. スプレッドシート名簿モーダル -->
    <div id="roster-modal" class="fixed inset-0 bg-black/50 hidden items-center justify-center z-50 p-2 md:p-6 no-print">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-4xl max-h-[90vh] flex flex-col overflow-hidden">
            <div class="px-4 py-3 bg-emerald-700 text-white flex justify-between items-center shrink-0">
                <div class="flex items-center gap-2">
                    <span class="text-lg">📊</span>
                    <h2 class="font-bold text-base md:text-lg">スプレッドシート名簿エディタ</h2>
                </div>
                <button onclick="closeRosterModal()" class="text-white/80 hover:text-white text-2xl leading-none px-2">×</button>
            </div>

            <div class="p-3 bg-emerald-50 border-b border-emerald-200 text-xs text-emerald-900 flex flex-col md:flex-row md:items-center justify-between gap-2 shrink-0">
                <div>
                    <p class="font-bold">💡 ExcelやGoogleスプレッドシートから直接コピペできます！</p>
                    <p class="text-[11px] text-emerald-700 mt-0.5">
                        下の表の「名前」セルを選択して <kbd class="bg-white px-1 border rounded">Ctrl+V</kbd> すると、縦一列の名簿が一括で流し込まれます。
                    </p>
                </div>
                <div class="flex flex-wrap gap-1.5 shrink-0">
                    <button onclick="addRosterRow()" class="bg-white hover:bg-emerald-100 text-emerald-800 border border-emerald-300 px-2.5 py-1.5 rounded font-bold transition">
                        ＋ 行を追加
                    </button>
                    <button onclick="copyRosterToClipboard()" class="bg-white hover:bg-emerald-100 text-emerald-800 border border-emerald-300 px-2.5 py-1.5 rounded font-bold transition">
                        📋 表をコピー (スプシ用)
                    </button>
                </div>
            </div>

            <div class="flex-1 overflow-auto p-3 bg-gray-100 select-text">
                <table class="w-full bg-white border-collapse sheet-table text-xs md:text-sm">
                    <thead class="bg-gray-200 text-gray-700 sticky top-0 z-10">
                        <tr>
                            <th class="w-12 py-2 text-center font-bold">順</th>
                            <th class="w-24 py-2 text-center font-bold">配置列(目安)</th>
                            <th class="py-2 px-2 text-left font-bold">名前（ペースト起点）</th>
                            <th class="w-32 py-2 text-center font-bold">座席種類</th>
                            <th class="w-20 py-2 text-center font-bold">譜面台</th>
                            <th class="w-20 py-2 text-center font-bold">行操作</th>
                        </tr>
                    </thead>
                    <tbody id="roster-tbody">
                    </tbody>
                </table>
            </div>

            <div class="px-4 py-3 bg-gray-50 border-t border-gray-200 flex flex-wrap justify-between items-center gap-2 shrink-0">
                <div class="text-xs text-gray-500">
                    ※キャンバス上の座席数より行が多い場合は、自動で新しい座席が追加されます。
                </div>
                <div class="flex gap-2">
                    <button onclick="closeRosterModal()" class="px-4 py-2 rounded border border-gray-300 bg-white hover:bg-gray-100 text-xs md:text-sm font-medium">
                        キャンセル
                    </button>
                    <button onclick="applyRosterToCanvas()" class="px-5 py-2 rounded bg-emerald-600 hover:bg-emerald-700 text-white text-xs md:text-sm font-bold shadow">
                        ✅ 配置図に一括反映する
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 2. 名前・テキスト入力モーダル -->
    <div id="prompt-modal" class="fixed inset-0 bg-black/50 hidden items-center justify-center z-[60] p-4 no-print">
        <div class="bg-white rounded-xl shadow-xl w-full max-w-sm p-5 space-y-4">
            <h3 id="prompt-title" class="font-bold text-base text-gray-800">名前を入力</h3>
            <input type="text" id="prompt-input" class="w-full border border-gray-300 rounded-lg p-2.5 text-sm outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200" placeholder="例: 山田">
            <div class="flex justify-end gap-2">
                <button onclick="closePromptModal()" class="px-4 py-2 rounded border border-gray-300 text-xs font-bold text-gray-600 hover:bg-gray-50">キャンセル</button>
                <button id="prompt-ok-btn" class="px-4 py-2 rounded bg-blue-600 text-white text-xs font-bold hover:bg-blue-700">決定</button>
            </div>
        </div>
    </div>

    <!-- 3. 確認ダイアログモーダル -->
    <div id="confirm-modal" class="fixed inset-0 bg-black/50 hidden items-center justify-center z-[60] p-4 no-print">
        <div class="bg-white rounded-xl shadow-xl w-full max-w-sm p-5 space-y-4">
            <h3 id="confirm-title" class="font-bold text-base text-gray-800">確認</h3>
            <p id="confirm-message" class="text-sm text-gray-600 leading-relaxed whitespace-pre-line"></p>
            <div class="flex justify-end gap-2">
                <button id="confirm-cancel-btn" class="px-4 py-2 rounded border border-gray-300 text-xs font-bold text-gray-600 hover:bg-gray-50">キャンセル</button>
                <button id="confirm-ok-btn" class="px-4 py-2 rounded bg-red-600 text-white text-xs font-bold hover:bg-red-700">実行する</button>
            </div>
        </div>
    </div>

    <!-- 4. トースト通知 -->
    <div id="toast-container" class="fixed top-16 right-4 z-[70] flex flex-col gap-2 pointer-events-none no-print"></div>

    <!-- 5. 一括印刷用コンテナ -->
    <div id="batch-print-area" class="hidden"></div>

    <!-- 6. 共有モーダル -->
    <div id="share-modal" class="fixed inset-0 bg-black/50 hidden items-center justify-center z-[55] p-4 no-print">
        <div class="bg-white rounded-xl shadow-xl w-full max-w-sm p-5 space-y-4">
            <h3 class="font-bold text-base text-gray-800">🤝 リアルタイム共有（Googleログイン必須）</h3>
            <p class="text-[13px] text-gray-600 leading-relaxed">
                Googleアカウントでログインした状態で合言葉を入力すると、誰がどこを編集したかのログ記録や、過去バージョンへの復元が使えるようになります。
            </p>
            <div id="share-auth-status" class="text-xs p-2.5 rounded-lg bg-gray-50 border border-gray-200 text-gray-700">
                ログイン状態を確認中...
            </div>
            <div id="share-error-box" class="hidden text-xs p-2.5 rounded-lg bg-red-50 border border-red-200 text-red-700 leading-relaxed"></div>
            <div>
                <label class="block text-xs font-bold text-gray-700 mb-1">合言葉 (半角英数字)</label>
                <input type="text" id="share-room-input" class="w-full border border-gray-300 rounded-lg p-2.5 text-sm outline-none focus:border-orange-500 focus:ring-2 focus:ring-orange-200" placeholder="例: band2026">
            </div>
            <div class="flex justify-end gap-2 pt-2">
                <button onclick="closeShareModal()" class="px-4 py-2 rounded border border-gray-300 text-xs font-bold text-gray-600 hover:bg-gray-50">キャンセル</button>
                <button id="btn-leave-room" onclick="leaveShareRoom()" class="hidden px-4 py-2 rounded bg-red-500 text-white text-xs font-bold hover:bg-red-700">退室する</button>
                <button id="btn-join-room" onclick="joinShareRoom()" class="px-4 py-2 rounded bg-orange-500 text-white text-xs font-bold hover:bg-orange-600">Googleログインして入室</button>
            </div>
        </div>
    </div>

    <!-- 7. Google Workspace風 バージョン履歴・編集ログ ドロワー -->
    <div id="history-drawer-modal" class="fixed inset-0 bg-black/40 hidden justify-end z-[58] no-print">
        <div class="bg-white w-full max-w-md h-full shadow-2xl flex flex-col overflow-hidden">
            <!-- ドロワーヘッダー -->
            <div class="px-4 py-3 bg-slate-800 text-white flex justify-between items-center shrink-0">
                <div class="flex items-center gap-2">
                    <span class="text-base">🕒</span>
                    <h3 class="font-bold text-sm md:text-base">変更履歴・編集ログ</h3>
                </div>
                <button onclick="closeHistoryDrawer()" class="text-white/80 hover:text-white text-2xl leading-none px-1">×</button>
            </div>

            <!-- タブ切り替え -->
            <div class="grid grid-cols-2 border-b border-gray-200 bg-gray-50 text-xs font-bold shrink-0">
                <button id="drawer-tab-logs" onclick="switchHistoryDrawerTab('logs')" class="py-2.5 text-center border-b-2 border-blue-600 text-blue-600 bg-white transition">
                    📜 編集ログ（誰がどこを）
                </button>
                <button id="drawer-tab-versions" onclick="switchHistoryDrawerTab('versions')" class="py-2.5 text-center border-b-2 border-transparent text-gray-500 hover:text-gray-700 transition">
                    ⏪ 過去バージョン復元
                </button>
            </div>

            <!-- 共有未接続時の案内バナー -->
            <div id="history-not-sharing-notice" class="p-4 bg-amber-50 border-b border-amber-200 text-xs text-amber-900 space-y-2">
                <p class="font-bold">⚠️ 共有ルームに未入室です</p>
                <p class="leading-relaxed">Googleアカウントでログインし、上の「🤝 共有」から部屋に入ると、メンバー全員の編集ログとバージョン履歴が自動で記録されます。</p>
                <button onclick="closeHistoryDrawer(); openShareModal();" class="bg-orange-500 hover:bg-orange-600 text-white px-3 py-1.5 rounded font-bold text-xs shadow-sm transition">
                    🤝 共有ルームを開く
                </button>
            </div>

            <!-- パネル1: 編集ログ一覧 -->
            <div id="drawer-panel-logs" class="flex-1 overflow-y-auto p-3 space-y-2 bg-gray-50">
                <div id="activity-log-list" class="space-y-2">
                    <p class="text-xs text-gray-400 text-center py-8">編集ログはまだありません</p>
                </div>
            </div>

            <!-- パネル2: バージョン履歴一覧 -->
            <div id="drawer-panel-versions" class="hidden flex-1 flex-col overflow-hidden bg-gray-50">
                <div class="p-3 bg-white border-b border-gray-200 flex items-center justify-between gap-2 shrink-0">
                    <span class="text-[11px] text-gray-600">編集の節目ごとに自動保存されます</span>
                    <button onclick="promptSaveNamedVersion()" class="bg-blue-600 hover:bg-blue-700 text-white px-2.5 py-1.5 rounded text-xs font-bold shadow-sm shrink-0 transition">
                        ＋ 現在の版を保存
                    </button>
                </div>
                <div id="version-history-list" class="flex-1 overflow-y-auto p-3 space-y-2.5">
                    <p class="text-xs text-gray-400 text-center py-8">保存されたバージョンはまだありません</p>
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- アプリケーション メインスクリプト -->
    <!-- ========================================== -->
    <script>
        // グローバル変数を window プロパティとして安全に初期化
        window.canvas = null;
        window.currentSelectedObject = null;
        window.rosterData = [];

        const BASE_LEFT_WIDTH = 320;
        const CANVAS_WIDTH = 802;
        const CANVAS_HEIGHT = 793;
        const BASE_PRINT_WIDTH = BASE_LEFT_WIDTH + CANVAS_WIDTH; // 1122

        window.currentViewScale = 1.0;
        window.isAutoFitMode = true;
        let addOffsetCounter = 0;

        window.historyStack = [];
        window.historyIndex = -1;
        window.isRestoringHistory = false;
        const MAX_HISTORY = 30;

        window.events = [];
        window.currentEventIndex = 0;
        window.setlist = [];
        window.currentSongIndex = 0;
        window.isSwitchingSong = false;

        let autoSaveTimeout = null;
        let isAutoSaveEnabled = false;
        let guideLines = [];

        const CUSTOM_PROPS = [
            'isSeat', 'seatData', 'isMusicStand', 'isCustomItem',
            'itemLabel', 'isConductor',
            'excludeFromExport', 'rowIdx', 'isEnsemble', 'isAudienceArea', 'isTextBox', 'isRouteLine'
        ];

        // ==========================================
        // 初期化処理
        // ==========================================
        window.onload = function () {
            if (typeof fabric === 'undefined') {
                showToast('描画ライブラリ(Fabric.js)の読み込みに失敗しました。ネットワーク接続を確認してください。', 'error');
                return;
            }

            window.canvas = new fabric.Canvas('stage-canvas', {
                width: CANVAS_WIDTH,
                height: CANVAS_HEIGHT,
                backgroundColor: '#ffffff',
                preserveObjectStacking: true,
                selection: true
            });

            window.canvas.on('selection:created', handleSelectionChange);
            window.canvas.on('selection:updated', handleSelectionChange);
            window.canvas.on('selection:cleared', handleSelectionChange);
            window.canvas.on('object:moving', handleSmartGuides);

            window.canvas.on('object:modified', function (e) {
                clearGuideLines();
                saveHistory();
                updateAutoSummary();
                if (e && e.target) {
                    logEdit('配置・サイズ変更', `${getObjectReadableName(e.target)} を移動/変形`);
                }
            });

            window.canvas.on('mouse:up', function () {
                clearGuideLines();
            });

            window.canvas.on('path:created', function(opt) {
                if (currentDrawMode === 'pen' && opt && opt.path) {
                    opt.path.set({
                        stroke: '#333333',
                        strokeDashArray: [6, 4],
                        isRouteLine: true
                    });
                    saveHistory();
                    logEdit('動線描画', 'ペンで動線を描画');
                }
            });

            window.canvas.on('mouse:down', handleArrowMouseDown);
            window.canvas.on('mouse:move', handleArrowMouseMove);
            window.canvas.on('mouse:up', handleArrowMouseUp);

            addAudienceArea();
            addConductor();
            window.canvas.renderAll();

            initSetlist();
            fitToScreen();
            
            window.addEventListener('resize', () => {
                if (window.isAutoFitMode) fitToScreen();
            });

            saveHistory();
            updateAutoSummary();

            document.getElementById('sheet-title').addEventListener('input', function() {
                syncCurrentSong();
                renderSetlistUI();
                triggerAutoSave();
            });
            document.getElementById('sheet-title').addEventListener('blur', function() {
                logEdit('曲名変更', `曲名を「${this.innerText.trim() || '無題'}」に編集`);
            });
            document.getElementById('left-notes').addEventListener('input', function() {
                syncCurrentSong();
                triggerAutoSave();
            });
            document.getElementById('left-notes').addEventListener('blur', function() {
                logEdit('メモ編集', '左側の備考・行動表を編集');
            });

            document.addEventListener('keydown', function (e) {
                if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'p') {
                    e.preventDefault();
                    printAllSheet();
                    return;
                }
                const activeEl = document.activeElement;
                const isEditingText = activeEl && (
                    activeEl.tagName === 'INPUT' || activeEl.tagName === 'TEXTAREA' ||
                    activeEl.tagName === 'SELECT' || activeEl.isContentEditable
                );
                if (isEditingText) return;

                if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z') {
                    e.preventDefault();
                    if (e.shiftKey) redo(); else undo();
                } else if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'y') {
                    e.preventDefault();
                    redo();
                } else if (e.key === 'Delete' || e.key === 'Backspace') {
                    if (window.canvas && window.canvas.getActiveObject()) {
                        e.preventDefault();
                        deleteSelected();
                    }
                }
            });

            let prePrintScale = 1.0;
            let isPrinting = false;
            
            window.addEventListener('beforeprint', function () {
                if (isPrinting) return;
                isPrinting = true;
                prePrintScale = window.currentViewScale;
                applyScaleToWorkspace(1.0);
            });

            window.addEventListener('afterprint', function () {
                isPrinting = false;
                const batchArea = document.getElementById('batch-print-area');
                if (batchArea) batchArea.innerHTML = '';
                document.body.classList.remove('batch-printing');
                
                if (window.isAutoFitMode) {
                    fitToScreen();
                } else {
                    applyScaleToWorkspace(prePrintScale);
                }
            });

            window.addEventListener('storage', function (e) {
                if (e.key === 'stage_plot_autosave' && isAutoSaveEnabled) {
                    showToast('⚠️ 他のタブでデータが更新されました。内容が競合する可能性があります', 'error');
                }
            });

            checkAutoSaveOnLoad();
        };

        // ==========================================
        // 表示倍率コントロール
        // ==========================================
        function updateZoomButtonStyles(activeMode) {
            const btnFit = document.getElementById('btn-zoom-fit');
            const btn75 = document.getElementById('btn-zoom-75');
            const btn100 = document.getElementById('btn-zoom-100');
            const activeCls = ['bg-white', 'text-blue-600', 'shadow-sm'];
            const inactiveCls = ['text-gray-700'];

            [btnFit, btn75, btn100].forEach(btn => {
                if (!btn) return;
                btn.classList.remove(...activeCls);
                btn.classList.add(...inactiveCls);
            });

            const target = activeMode === 'fit' ? btnFit : (activeMode === 0.75 ? btn75 : btn100);
            if (target) {
                target.classList.remove(...inactiveCls);
                target.classList.add(...activeCls);
            }
        }

        function applyScaleToWorkspace(scale) {
            window.currentViewScale = scale;
            const printArea = document.getElementById('print-area');
            const leftWrapper = document.getElementById('left-info-wrapper');
            const leftInfo = document.getElementById('left-info');
            const stageArea = document.getElementById('stage-area');

            if (printArea) {
                printArea.style.width = `${Math.round(BASE_PRINT_WIDTH * scale)}px`;
                printArea.style.height = `${Math.round(CANVAS_HEIGHT * scale)}px`;
            }
            if (leftWrapper) {
                leftWrapper.style.width = `${Math.round(BASE_LEFT_WIDTH * scale)}px`;
                leftWrapper.style.height = `${Math.round(CANVAS_HEIGHT * scale)}px`;
            }
            if (leftInfo) leftInfo.style.transform = `scale(${scale})`;
            
            if (stageArea) {
                stageArea.style.width = `${Math.round(CANVAS_WIDTH * scale)}px`;
                stageArea.style.height = `${Math.round(CANVAS_HEIGHT * scale)}px`;
                stageArea.style.backgroundSize = `${20 * scale}px ${20 * scale}px`;
            }
            if (window.canvas) {
                window.canvas.setZoom(scale);
                window.canvas.setDimensions({
                    width: Math.round(CANVAS_WIDTH * scale),
                    height: Math.round(CANVAS_HEIGHT * scale)
                });
                window.canvas.renderAll();
            }
        }

        function setViewScale(scale) {
            window.isAutoFitMode = false;
            applyScaleToWorkspace(scale);
            updateZoomButtonStyles(scale);
        }

        function fitToScreen() {
            window.isAutoFitMode = true;
            const dropZone = document.getElementById('drop-zone');
            if (!dropZone) return;

            const style = window.getComputedStyle(dropZone);
            const padX = parseFloat(style.paddingLeft) + parseFloat(style.paddingRight);
            const padY = parseFloat(style.paddingTop) + parseFloat(style.paddingBottom);
            const availW = Math.max(280, dropZone.clientWidth - padX);
            const availH = Math.max(280, dropZone.clientHeight - padY);

            const scaleW = availW / BASE_PRINT_WIDTH;
            const scaleH = availH / CANVAS_HEIGHT;
            const scale = Math.min(1.0, Math.max(0.25, Math.min(scaleW, scaleH)));

            applyScaleToWorkspace(scale);
            updateZoomButtonStyles('fit');
        }

        function switchSidebarTab(tabName) {
            const tabs = ['add', 'edit', 'setlist', 'data'];
            tabs.forEach(t => {
                const btn = document.getElementById(`tab-btn-${t}`);
                const panel = document.getElementById(`tab-panel-${t}`);
                if (btn) {
                    if (t === tabName) {
                        btn.classList.add('border-blue-600', 'text-blue-600', 'bg-white');
                        btn.classList.remove('border-transparent', 'text-gray-500');
                    } else {
                        btn.classList.remove('border-blue-600', 'text-blue-600', 'bg-white');
                        btn.classList.add('border-transparent', 'text-gray-500');
                    }
                }
                if (panel) {
                    if (t === tabName) {
                        panel.classList.remove('hidden');
                    } else {
                        panel.classList.add('hidden');
                    }
                }
            });
        }

        function setPlotMode(mode) {
            const btnConcert = document.getElementById('mode-btn-concert');
            const btnEnsemble = document.getElementById('mode-btn-ensemble');
            const panelConcert = document.getElementById('panel-concert');
            const panelEnsemble = document.getElementById('panel-ensemble');
            
            if (mode === 'concert') {
                btnConcert.className = 'flex-1 bg-white text-blue-700 shadow-sm py-1.5 rounded transition';
                btnEnsemble.className = 'flex-1 text-gray-500 hover:text-gray-700 py-1.5 rounded transition';
                panelConcert.classList.remove('hidden');
                panelEnsemble.classList.add('hidden');
            } else {
                btnConcert.className = 'flex-1 text-gray-500 hover:text-gray-700 py-1.5 rounded transition';
                btnEnsemble.className = 'flex-1 bg-white text-amber-700 shadow-sm py-1.5 rounded transition';
                panelConcert.classList.add('hidden');
                panelEnsemble.classList.remove('hidden');
            }
        }

        function toggleEnsembleDrumUI() {
            const isDrum = document.getElementById('ens-drum').checked;
            const countWrapper = document.getElementById('ens-count-wrapper');
            const drumCountWrapper = document.getElementById('ens-drum-count-wrapper');
            if (isDrum) {
                countWrapper.classList.add('hidden');
                drumCountWrapper.classList.remove('hidden');
            } else {
                countWrapper.classList.remove('hidden');
                drumCountWrapper.classList.add('hidden');
            }
        }

        // ==========================================
        // スマートガイド
        // ==========================================
        function clearGuideLines() {
            if (!window.canvas || guideLines.length === 0) return;
            guideLines.forEach(line => window.canvas.remove(line));
            guideLines = [];
            window.canvas.renderAll();
        }

        function handleSmartGuides(e) {
            const toggle = document.getElementById('toggle-smart-guides');
            if (!toggle || !toggle.checked) return;

            const active = e.target;
            if (!active || active.type === 'activeSelection') return;

            clearGuideLines();

            const snapTolerance = 6;
            const objects = window.canvas.getObjects().filter(o => o !== active && !o.excludeFromExport);
            let snappedX = null;
            let snappedY = null;

            for (const obj of objects) {
                if (snappedX === null && Math.abs(obj.left - active.left) < snapTolerance) {
                    active.set('left', obj.left);
                    snappedX = obj.left;
                }
                if (snappedY === null && Math.abs(obj.top - active.top) < snapTolerance) {
                    active.set('top', obj.top);
                    snappedY = obj.top;
                }
                if (snappedX !== null && snappedY !== null) break;
            }

            if (snappedX !== null) {
                const vLine = new fabric.Line([snappedX, 0, snappedX, CANVAS_HEIGHT], {
                    stroke: '#ef4444',
                    strokeWidth: 1,
                    strokeDashArray: [4, 4],
                    selectable: false,
                    evented: false,
                    excludeFromExport: true
                });
                guideLines.push(vLine);
                window.canvas.add(vLine);
            }
            if (snappedY !== null) {
                const hLine = new fabric.Line([0, snappedY, CANVAS_WIDTH, snappedY], {
                    stroke: '#ef4444',
                    strokeWidth: 1,
                    strokeDashArray: [4, 4],
                    selectable: false,
                    evented: false,
                    excludeFromExport: true
                });
                guideLines.push(hLine);
                window.canvas.add(hLine);
            }
        }

        // ==========================================
        // 座席・譜面台オブジェクト生成
        // ==========================================
        function createSeatGroup(data) {
            const seatType = data.seatType || 'chair';
            const isPiano = seatType === 'piano';
            const isStand = seatType === 'stand';
            const width = isPiano ? 74 : 54;
            const height = 36;

            const rect = new fabric.Rect({
                width: width,
                height: height,
                fill: '#ffffff',
                stroke: '#000000',
                strokeWidth: 2,
                strokeDashArray: isStand ? [4, 3] : null,
                originX: 'center',
                originY: 'center'
            });

            const items = [rect];

            if (data.hasName) {
                const label = (data.nameText !== undefined && data.nameText !== '') ? String(data.nameText) : '名前';
                const fontSize = label.length >= 6 ? 10 : (label.length >= 5 ? 11 : 12);
                const text = new fabric.Text(label, {
                    fontSize: fontSize,
                    fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif',
                    fill: '#000000',
                    originX: 'center',
                    originY: 'center',
                    textAlign: 'center',
                    lineHeight: 1.05
                });
                items.push(text);
            }

            const group = new fabric.Group(items, {
                left: data.x ?? CANVAS_WIDTH / 2,
                top: data.y ?? CANVAS_HEIGHT / 2,
                angle: data.angle || 0,
                originX: 'center',
                originY: 'center',
                cornerColor: '#2563eb',
                cornerSize: 8,
                transparentCorners: false
            });

            group.isSeat = true;
            if (data.rowIdx !== null && data.rowIdx !== undefined) group.rowIdx = data.rowIdx;
            if (data.isEnsemble) group.isEnsemble = true;
            
            group.seatData = {
                seatType: seatType,
                hasName: !!data.hasName,
                nameText: data.nameText || ''
            };
            return group;
        }

        function updateSeatAppearance(group, skipReSelect = false) {
            const newGroup = createSeatGroup({
                seatType: group.seatData.seatType,
                hasName: group.seatData.hasName,
                nameText: group.seatData.nameText,
                x: group.left,
                y: group.top,
                angle: group.angle || 0,
                rowIdx: group.rowIdx,
                isEnsemble: group.isEnsemble
            });

            const wasActive = window.canvas.getActiveObject() === group;
            window.canvas.remove(group);
            window.canvas.add(newGroup);
            if (wasActive && !skipReSelect) {
                window.canvas.setActiveObject(newGroup);
                window.currentSelectedObject = newGroup;
            }
            return newGroup;
        }

        function createMusicStandObject(x, y, rowIdx = null) {
            const stand = new fabric.Circle({
                radius: 13,
                fill: '#ffffff',
                stroke: '#000000',
                strokeWidth: 2,
                left: x,
                top: y,
                originX: 'center',
                originY: 'center',
                cornerColor: '#2563eb',
                cornerSize: 7,
                transparentCorners: false
            });
            stand.isMusicStand = true;
            if (rowIdx !== null && rowIdx !== undefined) stand.rowIdx = rowIdx;
            return stand;
        }

        function createDrumSetObject(x, y) {
            const rect = new fabric.Rect({
                width: 74,
                height: 44,
                fill: '#ffffff',
                stroke: '#000000',
                strokeWidth: 2,
                originX: 'center',
                originY: 'center'
            });
            const text = new fabric.Text('Drums', {
                fontSize: 13,
                fontWeight: 'bold',
                fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif',
                fill: '#000000',
                originX: 'center',
                originY: 'center'
            });
            const group = new fabric.Group([rect, text], {
                left: x,
                top: y,
                originX: 'center',
                originY: 'center',
                cornerColor: '#2563eb',
                cornerSize: 8,
                transparentCorners: false
            });
            group.isCustomItem = true;
            group.itemLabel = 'Drums';
            group.isEnsemble = true;
            return group;
        }

        // ==========================================
        // 吹奏楽・列の一括配置
        // ==========================================
        function computeNonOverlappingArcPositions(rowIdx, count, seatType) {
            const cx = CANVAS_WIDTH / 2;
            const seatW = seatType === 'piano' ? 74 : 54;
            const seatH = 36;
            const standDy = 38;

            if (rowIdx >= 4) {
                const baseY = rowIdx === 4 ? 195 : 95;
                const maxLineWidth = CANVAS_WIDTH - 96;
                const minGapX = seatW + 14;
                const positions = [];

                if (count === 1) {
                    positions.push({ x: cx, y: baseY, standDx: 0, standDy });
                    return positions;
                }

                if ((count - 1) * minGapX <= maxLineWidth) {
                    const idealStep = Math.min(82, maxLineWidth / (count - 1));
                    const step = Math.max(minGapX, idealStep);
                    const startX = cx - ((count - 1) * step) / 2;
                    for (let i = 0; i < count; i++) {
                        positions.push({ x: Math.round(startX + i * step), y: baseY, standDx: 0, standDy });
                    }
                } else {
                    const frontCount = Math.ceil(count / 2);
                    const backCount = count - frontCount;
                    const frontStep = Math.max(minGapX, Math.min(78, maxLineWidth / Math.max(1, frontCount - 1)));
                    const backStep = Math.max(minGapX, Math.min(78, maxLineWidth / Math.max(1, backCount - 1)));

                    for (let i = 0; i < frontCount; i++) {
                        positions.push({ x: Math.round(cx - ((frontCount - 1) * frontStep) / 2 + i * frontStep), y: baseY + 18, standDx: 0, standDy: 34 });
                    }
                    for (let i = 0; i < backCount; i++) {
                        positions.push({ x: Math.round(cx - ((backCount - 1) * backStep) / 2 + i * backStep), y: baseY - 26, standDx: 0, standDy: 34 });
                    }
                }
                return positions;
            }

            const rowConfigs = {
                1: { apexY: 525, rx: 325, ry: 215, maxHalfDeg: 52 },
                2: { apexY: 415, rx: 350, ry: 255, maxHalfDeg: 54 },
                3: { apexY: 305, rx: 365, ry: 295, maxHalfDeg: 56 }
            };
            const cfg = rowConfigs[rowIdx] || rowConfigs[1];
            const arcCenterY = cfg.apexY + cfg.ry;

            if (count === 1) return [{ x: cx, y: cfg.apexY, standDx: 0, standDy }];

            const minClearX = seatW + 10;
            const minClearY = seatH + 12;

            function buildSingleArc(n, rx, ry, maxDeg) {
                const maxRad = (maxDeg * Math.PI) / 180;
                let reqStep = 0.08;
                while (reqStep < (maxRad * 2) / Math.max(1, n - 1)) {
                    const p0x = cx + rx * Math.cos(-Math.PI / 2);
                    const p0y = arcCenterY + ry * Math.sin(-Math.PI / 2);
                    const p1x = cx + rx * Math.cos(-Math.PI / 2 + reqStep);
                    const p1y = arcCenterY + ry * Math.sin(-Math.PI / 2 + reqStep);
                    if (Math.abs(p1x - p0x) >= minClearX || Math.abs(p1y - p0y) >= minClearY) break;
                    reqStep += 0.005;
                }

                const desiredHalfDeg = Math.min(maxDeg, Math.max(20, (n - 1) * 6.5));
                const desiredHalfRad = (desiredHalfDeg * Math.PI) / 180;
                const minNeededHalfRad = (reqStep * (n - 1)) / 2;

                if (minNeededHalfRad > maxRad) return null;

                const halfRad = Math.max(desiredHalfRad, minNeededHalfRad);
                const step = (halfRad * 2) / (n - 1);
                const res = [];
                for (let i = 0; i < n; i++) {
                    const theta = -Math.PI / 2 - halfRad + i * step;
                    res.push({
                        x: Math.round(cx + rx * Math.cos(theta)),
                        y: Math.round(arcCenterY + ry * Math.sin(theta)),
                        standDx: 0,
                        standDy
                    });
                }
                return res;
            }

            const singleArc = buildSingleArc(count, cfg.rx, cfg.ry, cfg.maxHalfDeg);
            if (singleArc) return singleArc;

            const frontCount = Math.ceil(count / 2);
            const backCount = count - frontCount;
            const frontArc = buildSingleArc(frontCount, cfg.rx - 10, cfg.ry - 22, cfg.maxHalfDeg) || [];
            const backArc = buildSingleArc(backCount, cfg.rx + 8, cfg.ry + 24, cfg.maxHalfDeg) || [];
            return [...frontArc, ...backArc];
        }

        function plotRow() {
            const rowIdx = parseInt(document.getElementById('plot-row').value, 10);
            const count = parseInt(document.getElementById('plot-count').value, 10);
            const seatType = document.getElementById('plot-type').value;
            const hasStand = document.getElementById('plot-stand').checked;
            const hasName = document.getElementById('plot-name').checked;

            if (isNaN(count) || count < 1) {
                showToast('座席数は1以上を指定してください', 'error');
                return;
            }

            const ensObjs = window.canvas.getObjects().filter(o => o.isEnsemble);
            if (ensObjs.length > 0) {
                window.canvas.discardActiveObject();
                ensObjs.forEach(o => window.canvas.remove(o));
            }

            const existingRowObjs = window.canvas.getObjects().filter(o => o.rowIdx === rowIdx && !o.isEnsemble);
            const isOverwrite = existingRowObjs.length > 0;
            if (isOverwrite) {
                window.canvas.discardActiveObject();
                existingRowObjs.forEach(o => window.canvas.remove(o));
            }

            if (ensObjs.length > 0) showToast('既存のアンサンブル配置をリセットしました（Ctrl+Zで戻せます）', 'info');

            const positions = computeNonOverlappingArcPositions(rowIdx, count, seatType);
            positions.forEach(pos => {
                const seat = createSeatGroup({
                    seatType: seatType,
                    hasName: hasName,
                    nameText: hasName ? '名前' : '',
                    x: pos.x,
                    y: pos.y,
                    angle: 0,
                    rowIdx: rowIdx
                });
                window.canvas.add(seat);
                if (hasStand) {
                    window.canvas.add(createMusicStandObject(pos.x + pos.standDx, pos.y + pos.standDy, rowIdx));
                }
            });

            window.canvas.renderAll();
            saveHistory();
            updateAutoSummary();

            const actionLabel = isOverwrite ? '上書き更新' : '配置';
            const styleLabel = rowIdx >= 4 ? '客席平行で' : '扇形で';
            showToast(`${rowIdx}列目に${count}席を${styleLabel}${actionLabel}しました`, 'success');
            logEdit('列の一括配置', `${rowIdx}列目に${count}席を${actionLabel}`);
        }

        // ==========================================
        // アンサンブル一括配置
        // ==========================================
        function computeEnsembleSemicirclePositions(count) {
            const cx = CANVAS_WIDTH / 2;
            const cy = 485;
            const rx = count <= 4 ? 210 : (count <= 6 ? 255 : 295);
            const ry = count <= 4 ? 175 : (count <= 6 ? 215 : 245);
            const halfDeg = count <= 3 ? 46 : (count <= 5 ? 60 : (count <= 7 ? 70 : 78));
            const halfRad = (halfDeg * Math.PI) / 180;
            const standDy = 38;

            const positions = [];
            if (count === 1) return [{ x: cx, y: cy - ry, standDx: 0, standDy }];

            const step = (halfRad * 2) / (count - 1);
            for (let i = 0; i < count; i++) {
                const angle = -Math.PI / 2 - halfRad + i * step;
                positions.push({
                    x: Math.round(cx + rx * Math.cos(angle)),
                    y: Math.round(cy + ry * Math.sin(angle)),
                    standDx: 0, standDy: standDy
                });
            }
            return positions;
        }

        function computeDrumEnsemblePositions(leftCount, rightCount) {
            const cx = CANVAS_WIDTH / 2;
            const cy = 485;
            const maxCount = Math.max(leftCount, rightCount);
            
            const rx = maxCount <= 2 ? 230 : (maxCount <= 3 ? 270 : 310);
            const ry = maxCount <= 2 ? 180 : (maxCount <= 3 ? 220 : 250);
            
            const drumY = cy - ry - 10;
            const positions = { left: [], right: [], drum: { x: cx, y: drumY } };
            const standDy = 38;
            const drumHalfAngle = (22 * Math.PI) / 180; 

            if (leftCount > 0) {
                const leftMaxDeg = leftCount <= 2 ? 40 : 65;
                const leftMaxRad = (leftMaxDeg * Math.PI) / 180;
                const step = leftCount === 1 ? 0 : leftMaxRad / (leftCount - 1);
                for (let i = 0; i < leftCount; i++) {
                    const angle = -Math.PI / 2 - drumHalfAngle - (i * step);
                    positions.left.push({
                        x: Math.round(cx + rx * Math.cos(angle)),
                        y: Math.round(cy + ry * Math.sin(angle)),
                        standDx: 0, standDy
                    });
                }
            }

            if (rightCount > 0) {
                const rightMaxDeg = rightCount <= 2 ? 40 : 65;
                const rightMaxRad = (rightMaxDeg * Math.PI) / 180;
                const step = rightCount === 1 ? 0 : rightMaxRad / (rightCount - 1);
                for (let i = 0; i < rightCount; i++) {
                    const angle = -Math.PI / 2 + drumHalfAngle + (i * step);
                    positions.right.push({
                        x: Math.round(cx + rx * Math.cos(angle)),
                        y: Math.round(cy + ry * Math.sin(angle)),
                        standDx: 0, standDy
                    });
                }
            }
            return positions;
        }

        function plotEnsemble(customOptions = null) {
            const typeMode = customOptions ? customOptions.typeMode : document.getElementById('ens-type').value;
            const hasStand = customOptions ? customOptions.hasStand : document.getElementById('ens-stand').checked;
            const hasName = customOptions ? customOptions.hasName : document.getElementById('ens-name').checked;
            const hasDrum = customOptions && customOptions.hasDrum !== undefined ? customOptions.hasDrum : (document.getElementById('ens-drum') ? document.getElementById('ens-drum').checked : false);
            const hideCond = (customOptions && customOptions.hideCond !== undefined) ? customOptions.hideCond : true;
            
            const concertObjs = window.canvas.getObjects().filter(o => !o.isEnsemble && o.rowIdx !== undefined && o.rowIdx !== null);
            if (concertObjs.length > 0) {
                window.canvas.discardActiveObject();
                concertObjs.forEach(o => window.canvas.remove(o));
            }

            const existingEns = window.canvas.getObjects().filter(o => o.isEnsemble);
            if (existingEns.length > 0) {
                window.canvas.discardActiveObject();
                existingEns.forEach(o => window.canvas.remove(o));
            }
            
            if (concertObjs.length > 0) showToast('既存の吹奏楽配置をリセットしました（Ctrl+Zで戻せます）', 'info');

            if (hideCond) {
                const cond = window.canvas.getObjects().find(o => o.isConductor);
                if (cond) window.canvas.remove(cond);
            }

            if (hasDrum && !customOptions) {
                const leftCount = parseInt(document.getElementById('ens-left-count').value, 10);
                const rightCount = parseInt(document.getElementById('ens-right-count').value, 10);
                
                const positionsData = computeDrumEnsemblePositions(leftCount, rightCount);
                window.canvas.add(createDrumSetObject(positionsData.drum.x, positionsData.drum.y));
                
                const renderSide = (posArray, count) => {
                    posArray.forEach((pos, idx) => {
                        let seatType = 'chair';
                        if (typeMode === 'stand') seatType = 'stand';
                        else if (typeMode === 'mixed') seatType = idx === count - 1 ? 'stand' : 'chair';

                        const seat = createSeatGroup({
                            seatType: seatType, hasName: hasName, nameText: hasName ? '名前' : '',
                            x: pos.x, y: pos.y, angle: 0, isEnsemble: true
                        });
                        window.canvas.add(seat);
                        if (hasStand) {
                            const standObj = createMusicStandObject(pos.x + pos.standDx, pos.y + pos.standDy);
                            standObj.isEnsemble = true;
                            window.canvas.add(standObj);
                        }
                    });
                };
                
                renderSide(positionsData.left, leftCount);
                renderSide(positionsData.right, rightCount);
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast(`ドラム中央配置を生成しました`, 'success');
                logEdit('アンサンブル配置', `ドラム中央配置（左${leftCount}名・右${rightCount}名）を生成`);

            } else {
                const count = customOptions ? customOptions.count : parseInt(document.getElementById('ens-count').value, 10);
                const customNames = customOptions && customOptions.names ? customOptions.names : [];
                const customTypes = customOptions && customOptions.types ? customOptions.types : [];

                if (isNaN(count) || count < 1) {
                    showToast('編成人数は1名以上を指定してください', 'error');
                    return;
                }

                const positions = computeEnsembleSemicirclePositions(count);

                positions.forEach((pos, idx) => {
                    let seatType = 'chair';
                    if (customTypes[idx]) seatType = customTypes[idx];
                    else if (typeMode === 'stand') seatType = 'stand';
                    else if (typeMode === 'mixed') seatType = (idx === 0 || idx === count - 1) ? 'stand' : 'chair';

                    const nameText = customNames[idx] !== undefined ? customNames[idx] : (hasName ? '名前' : '');
                    const seat = createSeatGroup({
                        seatType: seatType, hasName: hasName || Boolean(customNames[idx]), nameText: nameText,
                        x: pos.x, y: pos.y, angle: 0, isEnsemble: true
                    });
                    window.canvas.add(seat);

                    if (hasStand) {
                        const standObj = createMusicStandObject(pos.x + pos.standDx, pos.y + pos.standDy);
                        standObj.isEnsemble = true;
                        window.canvas.add(standObj);
                    }
                });

                if (hasDrum) {
                    const cy = 485;
                    const ry = count <= 4 ? 175 : (count <= 6 ? 215 : 245);
                    const drumY = count % 2 === 0 ? cy - ry - 25 : cy - ry - 60;
                    window.canvas.add(createDrumSetObject(CANVAS_WIDTH / 2, drumY));
                }

                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast(`アンサンブル（${count}名）の配置を生成しました`, 'success');
                logEdit('アンサンブル配置', `アンサンブル（${count}名）を半円配置`);
            }
        }

        // ==========================================
        // 単体アイテム追加
        // ==========================================
        function addAudienceArea() {
            if (window.canvas.getObjects().find(o => o.isAudienceArea)) return;
            const rect = new fabric.Rect({
                width: CANVAS_WIDTH, height: 36, fill: '#b0b0b0', originX: 'center', originY: 'center'
            });
            const text = new fabric.Text('客　席', {
                fontSize: 16, fontWeight: 'bold', fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif',
                fill: '#000000', originX: 'center', originY: 'center'
            });
            const group = new fabric.Group([rect, text], {
                left: CANVAS_WIDTH / 2, top: CANVAS_HEIGHT - 18, originX: 'center', originY: 'center',
                selectable: false, evented: false
            });
            group.isAudienceArea = true;
            window.canvas.add(group);
            window.canvas.sendToBack(group);
        }

        function addConductor() {
            const rect = new fabric.Rect({
                width: 66, height: 36, fill: '#ffffff', stroke: '#000000', strokeWidth: 2,
                originX: 'center', originY: 'center'
            });
            const text = new fabric.Text('指揮者', {
                fontSize: 13, fontWeight: 'bold', fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif',
                fill: '#000000', originX: 'center', originY: 'center'
            });
            const group = new fabric.Group([rect, text], {
                left: CANVAS_WIDTH / 2, top: 695, originX: 'center', originY: 'center',
                cornerColor: '#2563eb', cornerSize: 8, transparentCorners: false
            });
            group.isConductor = true;
            group.isCustomItem = true;
            group.itemLabel = '指揮者';
            window.canvas.add(group);
            return group;
        }

        function toggleConductor() {
            const existing = window.canvas.getObjects().find(o => o.isConductor);
            if (existing) {
                if (window.canvas.getActiveObject() === existing) window.canvas.discardActiveObject();
                window.canvas.remove(existing);
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast('指揮者を非表示にしました', 'info');
                logEdit('指揮者切替', '指揮者を非表示に変更');
            } else {
                addConductor();
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast('指揮者を表示しました', 'success');
                logEdit('指揮者切替', '指揮者を表示');
            }
        }

        function createCustomCircleItem(label, radius = 22, fontSize = 10) {
            const offset = (addOffsetCounter++ % 6) * 18;
            const circle = new fabric.Circle({
                radius: radius, fill: '#ffffff', stroke: '#000000', strokeWidth: 2,
                originX: 'center', originY: 'center'
            });
            const text = new fabric.Text(label, {
                fontSize: fontSize, fontWeight: 'bold', fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif',
                fill: '#000000', originX: 'center', originY: 'center', textAlign: 'center', lineHeight: 1.05
            });
            const group = new fabric.Group([circle, text], {
                left: CANVAS_WIDTH / 2 + 120 + offset, top: 630 + offset, originX: 'center', originY: 'center',
                cornerColor: '#2563eb', cornerSize: 8, transparentCorners: false
            });
            group.isCustomItem = true;
            group.itemLabel = label;
            return group;
        }

        function addSingleItem(type) {
            const offset = (addOffsetCounter++ % 6) * 18;
            const x = CANVAS_WIDTH / 2 + offset;
            const y = 460 + offset;
            let obj = null;

            if (type === 'chair' || type === 'stand' || type === 'piano') {
                obj = createSeatGroup({ seatType: type, hasName: true, nameText: type === 'piano' ? 'ピアノ' : '名前', x: x, y: y });
            } else if (type === 'musicStand') {
                obj = createMusicStandObject(x, y);
            } else if (type === 'mic') {
                obj = createCustomCircleItem('ソロ\nマイク', 24, 10);
            }

            if (obj) {
                window.canvas.add(obj);
                window.canvas.setActiveObject(obj);
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                const typeNames = { chair: 'イス', stand: '立ち', piano: 'ピアノイス', musicStand: '譜面台', mic: 'ソロマイク' };
                logEdit('アイテム追加', `「${typeNames[type] || type}」を追加`);
            }
        }

        function addTextBox() {
            const offset = (addOffsetCounter++ % 6) * 18;
            const text = new fabric.Text('テキスト', {
                left: CANVAS_WIDTH / 2 + offset, top: CANVAS_HEIGHT / 2 + offset, fontSize: 14,
                fontFamily: 'Hiragino Kaku Gothic ProN, Meiryo, sans-serif', fill: '#000000',
                originX: 'center', originY: 'center', cornerColor: '#2563eb', cornerSize: 8, transparentCorners: false
            });
            text.isTextBox = true;
            window.canvas.add(text);
            window.canvas.setActiveObject(text);
            window.canvas.renderAll();
            saveHistory();
            updateAutoSummary();
            logEdit('テキスト追加', 'テキストボックスを追加');
        }

        // ==========================================
        // 選択アイテムの編集処理
        // ==========================================
        function handleSelectionChange() {
            const activeObjs = window.canvas ? window.canvas.getActiveObjects() : [];
            const editPanel = document.getElementById('edit-panel');
            const seatControls = document.getElementById('seat-specific-controls');
            const btnEditName = document.getElementById('btn-edit-name');
            const alignPanel = document.getElementById('align-panel');
            const hint = document.getElementById('no-selection-hint');

            if (activeObjs.length === 0) {
                window.currentSelectedObject = null;
                editPanel.classList.add('opacity-40', 'pointer-events-none');
                alignPanel.classList.add('opacity-40', 'pointer-events-none');
                hint.classList.remove('hidden');
            } else if (activeObjs.length === 1) {
                window.currentSelectedObject = activeObjs[0];
                editPanel.classList.remove('opacity-40', 'pointer-events-none');
                alignPanel.classList.add('opacity-40', 'pointer-events-none');
                hint.classList.add('hidden');

                if (window.currentSelectedObject.isSeat) {
                    seatControls.classList.remove('hidden');
                    btnEditName.classList.remove('hidden');
                    
                    if (!window.currentSelectedObject.seatData) {
                        window.currentSelectedObject.seatData = { seatType: 'chair', hasName: false, nameText: '' };
                    }
                    
                    document.getElementById('edit-type').value = window.currentSelectedObject.seatData.seatType || 'chair';
                    document.getElementById('edit-name').checked = !!window.currentSelectedObject.seatData.hasName;
                } else if (window.currentSelectedObject.isCustomItem || window.currentSelectedObject.isTextBox) {
                    seatControls.classList.add('hidden');
                    btnEditName.classList.remove('hidden');
                } else if (window.currentSelectedObject.isRouteLine) {
                    seatControls.classList.add('hidden');
                    btnEditName.classList.add('hidden');
                } else {
                    seatControls.classList.add('hidden');
                    btnEditName.classList.add('hidden');
                }
            } else {
                window.currentSelectedObject = null;
                editPanel.classList.remove('opacity-40', 'pointer-events-none');
                alignPanel.classList.remove('opacity-40', 'pointer-events-none');
                hint.classList.add('hidden');

                const hasSeat = activeObjs.some(o => o.isSeat);
                const hasTextEdit = activeObjs.some(o => o.isSeat || o.isCustomItem || o.isTextBox);

                if (hasSeat) {
                    seatControls.classList.remove('hidden');
                    const firstSeat = activeObjs.find(o => o.isSeat);
                    if (!firstSeat.seatData) {
                        firstSeat.seatData = { seatType: 'chair', hasName: false, nameText: '' };
                    }
                    document.getElementById('edit-type').value = firstSeat.seatData.seatType || 'chair';
                    document.getElementById('edit-name').checked = !!firstSeat.seatData.hasName;
                } else {
                    seatControls.classList.add('hidden');
                }

                if (hasTextEdit && activeObjs.length === 1) {
                    btnEditName.classList.remove('hidden');
                } else {
                    btnEditName.classList.add('hidden');
                }
            }
        }

        function applyEdit(prop) {
            const activeObjs = window.canvas.getActiveObjects();
            if (!activeObjs || activeObjs.length === 0) return;

            const newType = document.getElementById('edit-type').value;
            const hasName = document.getElementById('edit-name').checked;
            const newSelected = [];
            let changed = false;

            window.canvas.discardActiveObject();

            activeObjs.forEach(obj => {
                if (obj.isSeat) {
                    if (!obj.seatData) obj.seatData = { seatType: 'chair', hasName: false, nameText: '' };
                    if (!prop || prop === 'seatType') obj.seatData.seatType = newType;
                    if (!prop || prop === 'hasName') {
                        obj.seatData.hasName = hasName;
                        if (hasName && !obj.seatData.nameText) obj.seatData.nameText = '名前';
                    }
                    const newSeat = updateSeatAppearance(obj, true);
                    newSelected.push(newSeat);
                    changed = true;
                } else {
                    newSelected.push(obj);
                }
            });

            if (changed) {
                if (newSelected.length === 1) {
                    window.canvas.setActiveObject(newSelected[0]);
                    window.currentSelectedObject = newSelected[0];
                } else if (newSelected.length > 1) {
                    const sel = new fabric.ActiveSelection(newSelected, { canvas: window.canvas });
                    window.canvas.setActiveObject(sel);
                    window.currentSelectedObject = null;
                }
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                const typeLabelMap = { chair: 'イス', stand: '立ち', piano: 'ピアノイス' };
                if (prop === 'seatType') {
                    logEdit('座席種類変更', `${newSelected.length}席の種類を「${typeLabelMap[newType] || newType}」に変更`);
                } else if (prop === 'hasName') {
                    logEdit('名前表示切替', `${newSelected.length}席の名前表示を「${hasName ? 'あり' : 'なし'}」に変更`);
                }
            } else {
                if (activeObjs.length === 1) window.canvas.setActiveObject(activeObjs[0]);
                else {
                    const sel = new fabric.ActiveSelection(activeObjs, { canvas: window.canvas });
                    window.canvas.setActiveObject(sel);
                }
            }
        }

        function addStandInFrontOfSelected() {
            const activeObjs = window.canvas.getActiveObjects();
            if (!activeObjs || activeObjs.length === 0) return;

            window.canvas.discardActiveObject();
            let addedCount = 0;
            activeObjs.forEach(obj => {
                if (obj.isSeat) {
                    const standObj = createMusicStandObject(obj.left, obj.top + 38, obj.rowIdx);
                    if (obj.isEnsemble) standObj.isEnsemble = true;
                    window.canvas.add(standObj);
                    addedCount++;
                }
            });
            
            if (activeObjs.length === 1) window.canvas.setActiveObject(activeObjs[0]);
            else {
                const sel = new fabric.ActiveSelection(activeObjs, { canvas: window.canvas });
                window.canvas.setActiveObject(sel);
            }
            
            if (addedCount > 0) {
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast(`選択した${addedCount}席の手前に譜面台を追加しました`, 'success');
                logEdit('譜面台追加', `選択した${addedCount}席の手前に譜面台を追加`);
            }
        }

        function deleteSelected() {
            const activeObjects = window.canvas.getActiveObjects();
            if (activeObjects.length) {
                const targetDesc = activeObjects.length === 1
                    ? getObjectReadableName(activeObjects[0])
                    : `${activeObjects.length}個のアイテム`;
                window.canvas.discardActiveObject();
                activeObjects.forEach(function (object) {
                    if (!object.isAudienceArea) window.canvas.remove(object);
                });
                window.canvas.renderAll();
                saveHistory();
                updateAutoSummary();
                showToast(`${activeObjects.length}個のアイテムを削除しました`, 'info');
                logEdit('アイテム削除', `${targetDesc} を削除`);
            }
        }

        function openNameEditModal() {
            const activeObjs = window.canvas.getActiveObjects();
            if (!activeObjs || activeObjs.length !== 1) return;
            const obj = activeObjs[0];
            
            let currentName = '';
            let title = '名前の編集';
            
            if (obj.isSeat) {
                if (!obj.seatData) obj.seatData = { seatType: 'chair', hasName: false, nameText: '' };
                currentName = obj.seatData.nameText;
            } else if (obj.isCustomItem) {
                currentName = obj.itemLabel || '';
                title = 'ラベルの編集';
            } else if (obj.isTextBox) {
                currentName = obj.text || '';
                title = 'テキストの編集';
            } else {
                return;
            }

            openPromptModal(title, currentName, function (newName) {
                if (newName !== null) {
                    if (obj.isSeat) {
                        obj.seatData.nameText = newName;
                        if (newName.trim() !== '') obj.seatData.hasName = true;
                        updateSeatAppearance(obj);
                    } else if (obj.isCustomItem) {
                        obj.itemLabel = newName;
                        const textObj = obj.getObjects().find(o => o.type === 'text');
                        if (textObj) textObj.set('text', newName);
                        window.canvas.renderAll();
                    } else if (obj.isTextBox) {
                        obj.set('text', newName);
                        window.canvas.renderAll();
                    }
                    saveHistory();
                    updateAutoSummary();
                    logEdit('名前・文字編集', `ラベルを「${newName || '(空欄)'}」に変更`);
                }
            });
        }

        function alignObjects(type) {
            const activeSelection = window.canvas.getActiveObject();
            if (!activeSelection || activeSelection.type !== 'activeSelection') return;
            const objects = activeSelection.getObjects();
            if (objects.length < 2) return;

            let minLeft = Infinity, maxLeft = -Infinity, minTop = Infinity, maxTop = -Infinity;
            let sumLeft = 0, sumTop = 0;
            objects.forEach(o => {
                minLeft = Math.min(minLeft, o.left);
                maxLeft = Math.max(maxLeft, o.left);
                minTop = Math.min(minTop, o.top);
                maxTop = Math.max(maxTop, o.top);
                sumLeft += o.left;
                sumTop += o.top;
            });
            const centerLeft = sumLeft / objects.length;
            const centerTop = sumTop / objects.length;

            objects.forEach(o => {
                if (type === 'left') o.set('left', minLeft);
                if (type === 'right') o.set('left', maxLeft);
                if (type === 'centerX') o.set('left', centerLeft);
                if (type === 'top') o.set('top', minTop);
                if (type === 'bottom') o.set('top', maxTop);
                if (type === 'centerY') o.set('top', centerTop);
            });
            activeSelection.addWithUpdate();
            window.canvas.renderAll();
            saveHistory();
            logEdit('整列', `${objects.length}個のアイテムを整列`);
        }

        function distributeObjects(type) {
            const activeSelection = window.canvas.getActiveObject();
            if (!activeSelection || activeSelection.type !== 'activeSelection') return;
            const objects = activeSelection.getObjects();
            if (objects.length < 3) return;

            if (type === 'horizontal') {
                objects.sort((a, b) => a.left - b.left);
                const first = objects[0].left;
                const last = objects[objects.length - 1].left;
                const step = (last - first) / (objects.length - 1);
                objects.forEach((o, i) => o.set('left', first + step * i));
            } else if (type === 'vertical') {
                objects.sort((a, b) => a.top - b.top);
                const first = objects[0].top;
                const last = objects[objects.length - 1].top;
                const step = (last - first) / (objects.length - 1);
                objects.forEach((o, i) => o.set('top', first + step * i));
            }
            activeSelection.addWithUpdate();
            window.canvas.renderAll();
            saveHistory();
            logEdit('等間隔配置', `${objects.length}個のアイテムを等間隔に配置`);
        }

        // ==========================================
        // 描画ツール（矢印・ペン）の制御
        // ==========================================
        let currentDrawMode = 'select';
        let isDrawingArrow = false;
        let arrowLine = null;
        let arrowHead = null;
        let arrowStartPoint = null;

        function setDrawMode(mode) {
            currentDrawMode = mode;
            if (!window.canvas) return;
            const btnSelect = document.getElementById('btn-mode-select');
            const btnArrow = document.getElementById('btn-mode-arrow');
            const btnPen = document.getElementById('btn-mode-pen');
            const activeCls = ['bg-indigo-50', 'border-indigo-400', 'text-indigo-700'];
            const inactiveCls = ['bg-white', 'border-gray-300', 'text-gray-700'];
            
            [btnSelect, btnArrow, btnPen].forEach(btn => {
                if(btn) { btn.classList.remove(...activeCls); btn.classList.add(...inactiveCls); }
            });

            if (mode === 'select') {
                btnSelect?.classList.add(...activeCls);
                btnSelect?.classList.remove(...inactiveCls);
                window.canvas.isDrawingMode = false;
                window.canvas.selection = true;
                window.canvas.forEachObject(o => { if (!o.isAudienceArea) o.selectable = true; });
                window.canvas.defaultCursor = 'default';
            } else if (mode === 'arrow') {
                btnArrow?.classList.add(...activeCls);
                btnArrow?.classList.remove(...inactiveCls);
                window.canvas.isDrawingMode = false;
                window.canvas.selection = false;
                window.canvas.discardActiveObject();
                window.canvas.forEachObject(o => o.selectable = false);
                window.canvas.defaultCursor = 'crosshair';
            } else if (mode === 'pen') {
                btnPen?.classList.add(...activeCls);
                btnPen?.classList.remove(...inactiveCls);
                window.canvas.isDrawingMode = true;
                if (window.canvas.freeDrawingBrush) {
                    window.canvas.freeDrawingBrush.color = '#333333';
                    window.canvas.freeDrawingBrush.width = 3;
                }
                window.canvas.selection = false;
                window.canvas.discardActiveObject();
                window.canvas.forEachObject(o => o.selectable = false);
            }
            window.canvas.requestRenderAll();
        }

        function handleArrowMouseDown(o) {
            if (currentDrawMode !== 'arrow') return;
            isDrawingArrow = true;
            const pointer = window.canvas.getPointer(o.e);
            arrowStartPoint = pointer;

            arrowLine = new fabric.Line([pointer.x, pointer.y, pointer.x, pointer.y], {
                strokeWidth: 3, fill: '#333333', stroke: '#333333', originX: 'center', originY: 'center',
                strokeDashArray: [6, 4], selectable: false, evented: false, isRouteLine: true
            });

            arrowHead = new fabric.Triangle({
                width: 14, height: 14, fill: '#333333', left: pointer.x, top: pointer.y,
                originX: 'center', originY: 'center', selectable: false, evented: false, isRouteLine: true, angle: 90
            });

            window.canvas.add(arrowLine, arrowHead);
        }

        function handleArrowMouseMove(o) {
            if (!isDrawingArrow || currentDrawMode !== 'arrow' || !arrowLine || !arrowHead) return;
            const pointer = window.canvas.getPointer(o.e);
            arrowLine.set({ x2: pointer.x, y2: pointer.y });
            arrowHead.set({ left: pointer.x, top: pointer.y });
            const dx = pointer.x - arrowStartPoint.x;
            const dy = pointer.y - arrowStartPoint.y;
            const angle = Math.atan2(dy, dx) * 180 / Math.PI;
            arrowHead.set({ angle: angle + 90 });
            window.canvas.requestRenderAll();
        }

        function handleArrowMouseUp(o) {
            if (currentDrawMode !== 'arrow' || !isDrawingArrow || !arrowLine || !arrowHead) return;
            isDrawingArrow = false;
            const dx = arrowLine.x2 - arrowLine.x1;
            const dy = arrowLine.y2 - arrowLine.y1;
            
            if (Math.sqrt(dx * dx + dy * dy) < 10) {
                window.canvas.remove(arrowLine, arrowHead);
            } else {
                const group = new fabric.Group([arrowLine, arrowHead], { selectable: true, isRouteLine: true });
                window.canvas.remove(arrowLine, arrowHead);
                window.canvas.add(group);
                window.canvas.setActiveObject(group);
                saveHistory();
                logEdit('動線描画', '矢印の動線を追加');
                setDrawMode('select');
            }
            arrowLine = null;
            arrowHead = null;
        }

        // ==========================================
        // 左側集計欄の自動連動
        // ==========================================
        function generateSummaryBlocksFromJSON(jsonObj) {
            const objects = (jsonObj && Array.isArray(jsonObj.objects))
                ? jsonObj.objects.filter(o => !o.excludeFromExport)
                : [];
            const seats = objects.filter(o => o.isSeat);
            const stands = objects.filter(o => o.isMusicStand);

            if (seats.length === 0 && stands.length === 0) {
                return [];
            }

            const rowNumbers = [5, 4, 3, 2, 1];
            const blocks = [];

            rowNumbers.forEach(r => {
                const rowSeats = seats.filter(s => s.rowIdx === r && !s.isEnsemble);
                const rowStands = stands.filter(st => st.rowIdx === r && !st.isEnsemble);
                if (rowSeats.length === 0 && rowStands.length === 0) return;

                const chairCnt = rowSeats.filter(s => (s.seatData?.seatType || 'chair') === 'chair').length;
                const standSeatCnt = rowSeats.filter(s => s.seatData?.seatType === 'stand').length;
                const pianoCnt = rowSeats.filter(s => s.seatData?.seatType === 'piano').length;

                const detailParts = [];
                if (chairCnt > 0) detailParts.push(`イス：${chairCnt}`);
                if (standSeatCnt > 0) detailParts.push(`立ち：${standSeatCnt}`);
                if (pianoCnt > 0) detailParts.push(`ピアノ：${pianoCnt}`);
                detailParts.push(`譜面台：${rowStands.length}`);

                blocks.push({
                    header: `${r}列：${rowSeats.length}名`,
                    detail: detailParts.join(' / '),
                    isTotal: false
                });
            });

            const ensSeats = seats.filter(s => s.isEnsemble);
            const ensStands = stands.filter(st => st.isEnsemble);
            if (ensSeats.length > 0 || ensStands.length > 0) {
                const chairCnt = ensSeats.filter(s => (s.seatData?.seatType || 'chair') === 'chair').length;
                const standSeatCnt = ensSeats.filter(s => s.seatData?.seatType === 'stand').length;
                const pianoCnt = ensSeats.filter(s => s.seatData?.seatType === 'piano').length;

                const detailParts = [];
                if (chairCnt > 0) detailParts.push(`イス：${chairCnt}`);
                if (standSeatCnt > 0) detailParts.push(`立ち：${standSeatCnt}`);
                if (pianoCnt > 0) detailParts.push(`ピアノ：${pianoCnt}`);
                detailParts.push(`譜面台：${ensStands.length}`);

                blocks.push({
                    header: `アンサンブル：${ensSeats.length}名`,
                    detail: detailParts.join(' / '),
                    isTotal: false
                });
            }

            const otherSeats = seats.filter(s => !rowNumbers.includes(s.rowIdx) && !s.isEnsemble);
            const otherStands = stands.filter(st => !rowNumbers.includes(st.rowIdx) && !st.isEnsemble);
            if (otherSeats.length > 0 || otherStands.length > 0) {
                const chairCnt = otherSeats.filter(s => (s.seatData?.seatType || 'chair') === 'chair').length;
                const standSeatCnt = otherSeats.filter(s => s.seatData?.seatType === 'stand').length;
                const pianoCnt = otherSeats.filter(s => s.seatData?.seatType === 'piano').length;

                const detailParts = [];
                if (chairCnt > 0) detailParts.push(`イス：${chairCnt}`);
                if (standSeatCnt > 0) detailParts.push(`立ち：${standSeatCnt}`);
                if (pianoCnt > 0) detailParts.push(`ピアノ：${pianoCnt}`);
                detailParts.push(`譜面台：${otherStands.length}`);

                blocks.push({
                    header: `その他・個別：${otherSeats.length}名`,
                    detail: detailParts.join(' / '),
                    isTotal: false
                });
            }

            const totalChairs = seats.filter(s => (s.seatData?.seatType || 'chair') === 'chair').length;
            const totalStandSeats = seats.filter(s => s.seatData?.seatType === 'stand').length;
            const totalPianos = seats.filter(s => s.seatData?.seatType === 'piano').length;
            const totalParts = [`イス計${totalChairs}`];
            if (totalStandSeats > 0) totalParts.push(`立ち計${totalStandSeats}`);
            if (totalPianos > 0) totalParts.push(`ピアノ計${totalPianos}`);
            totalParts.push(`譜面計${stands.length}`);

            blocks.push({
                header: `合計 ${seats.length}名（${totalParts.join('・')}）`,
                detail: '',
                isTotal: true
            });

            return blocks;
        }

        function updateAutoSummary() {
            const container = document.getElementById('auto-row-summary');
            if (!container || !window.canvas) return;

            const trDiv = document.getElementById('transition-summary');
            if (trDiv) {
                if (window.currentSongIndex > 0) {
                    trDiv.innerText = getTransitionString();
                    trDiv.classList.remove('hidden');
                } else {
                    trDiv.classList.add('hidden');
                }
            }

            const currentJSON = window.canvas.toJSON(CUSTOM_PROPS);
            const blocks = generateSummaryBlocksFromJSON(currentJSON);

            if (blocks.length === 0) {
                container.innerHTML = '<p class="text-gray-400 text-xs">座席を配置すると自動で集計されます</p>';
                return;
            }

            container.innerHTML = blocks.map(b => {
                if (b.isTotal) {
                    return `
                        <div class="pt-1 text-[13px] font-bold text-black">
                            ${escapeHtml(b.header)}
                        </div>
                    `;
                }
                return `
                    <div class="leading-snug">
                        <div class="font-bold text-black">${escapeHtml(b.header)}</div>
                        <div class="text-[13px] text-black">${escapeHtml(b.detail)}</div>
                    </div>
                `;
            }).join('');
        }

        // ==========================================
        // 曲順（セットリスト）と転換増減の管理
        // ==========================================
        let dragSrcEl = null;

        function renderEventUI() {
            const selector = document.getElementById('event-selector');
            if (!selector) return;
            selector.innerHTML = window.events.map((ev, idx) => `
                <option value="${idx}" ${idx === window.currentEventIndex ? 'selected' : ''}>
                    ${escapeHtml(ev.title)}
                </option>
            `).join('');
        }

        function switchEvent(idx) {
            if (idx === window.currentEventIndex || idx < 0 || idx >= window.events.length) return;
            syncCurrentSong();

            window.currentEventIndex = idx;
            window.setlist = window.events[window.currentEventIndex].setlist;
            window.currentSongIndex = -1;
            switchSong(window.events[window.currentEventIndex].currentSongIndex || 0);
            
            renderEventUI();
            triggerAutoSave();
        }

        function addNewEvent() {
            openPromptModal('新規イベントの追加', '新しいイベント', function (eventName) {
                if (!eventName || eventName.trim() === '') eventName = '無題のイベント';
                syncCurrentSong();

                window.canvas.clear();
                window.canvas.backgroundColor = '#ffffff';
                addAudienceArea();
                addConductor();
                window.canvas.renderAll();

                const newSong = { id: Date.now(), title: '曲名を入力', notes: 'イス：\n譜面台：', canvasJSON: window.canvas.toJSON(CUSTOM_PROPS) };
                const newEvent = { id: Date.now(), title: eventName, setlist: [newSong], currentSongIndex: 0 };

                window.events.push(newEvent);
                window.currentEventIndex = window.events.length - 1;
                window.setlist = window.events[window.currentEventIndex].setlist;
                window.currentSongIndex = -1;
                switchSong(0);
                
                renderEventUI();
                triggerAutoSave();
                showToast('新しいイベントを作成しました', 'success');
                logEdit('イベント追加', `新規イベント「${eventName}」を作成`);
            });
        }

        function editEventName() {
            const currentTitle = window.events[window.currentEventIndex].title;
            openPromptModal('イベント名の変更', currentTitle, function (newName) {
                if (newName && newName.trim() !== '') {
                    window.events[window.currentEventIndex].title = newName;
                    renderEventUI();
                    triggerAutoSave();
                    logEdit('イベント名変更', `イベント名を「${newName}」に変更`);
                }
            });
        }

        function deleteEvent() {
            if (window.events.length <= 1) { showToast('最後のイベントは削除できません', 'error'); return; }
            const deletedTitle = window.events[window.currentEventIndex].title;
            openConfirmModal('イベントの削除', `イベント「${deletedTitle}」を削除します。本当によろしいですか？`, function() {
                window.events.splice(window.currentEventIndex, 1);
                window.currentEventIndex = Math.max(0, window.currentEventIndex - 1);
                window.setlist = window.events[window.currentEventIndex].setlist;
                window.currentSongIndex = -1;
                switchSong(window.events[window.currentEventIndex].currentSongIndex || 0);
                
                renderEventUI();
                triggerAutoSave();
                showToast('イベントを削除しました', 'success');
                logEdit('イベント削除', `イベント「${deletedTitle}」を削除`);
            });
        }

        function handleDragStart(e) {
            dragSrcEl = this;
            e.dataTransfer.effectAllowed = 'move';
            e.dataTransfer.setData('text/html', this.innerHTML);
            this.classList.add('opacity-50');
        }

        function handleDragOver(e) {
            if (e.preventDefault) e.preventDefault();
            e.dataTransfer.dropEffect = 'move';
            return false;
        }

        function handleDragEnter(e) { this.classList.add('border-blue-400', 'bg-blue-100'); }
        function handleDragLeave(e) { this.classList.remove('border-blue-400', 'bg-blue-100'); }

        function handleDrop(e) {
            if (e.stopPropagation) e.stopPropagation();
            if (dragSrcEl !== this) {
                const srcIdx = parseInt(dragSrcEl.getAttribute('data-index'));
                const destIdx = parseInt(this.getAttribute('data-index'));
                syncCurrentSong();

                const movedItem = window.setlist.splice(srcIdx, 1)[0];
                window.setlist.splice(destIdx, 0, movedItem);

                if (window.currentSongIndex === srcIdx) window.currentSongIndex = destIdx;
                else if (srcIdx < window.currentSongIndex && destIdx >= window.currentSongIndex) window.currentSongIndex--;
                else if (srcIdx > window.currentSongIndex && destIdx <= window.currentSongIndex) window.currentSongIndex++;

                renderSetlistUI();
                updateAutoSummary();
                triggerAutoSave();
                logEdit('曲順変更', `「${movedItem.title || '無題'}」を${destIdx + 1}曲目に移動`);
            }
            return false;
        }

        function handleDragEnd(e) {
            this.classList.remove('opacity-50');
            document.querySelectorAll('#setlist-ul li').forEach(item => item.classList.remove('border-blue-400', 'bg-blue-100'));
        }
        
        function addDragEvents(item) {
            item.addEventListener('dragstart', handleDragStart, false);
            item.addEventListener('dragenter', handleDragEnter, false);
            item.addEventListener('dragover', handleDragOver, false);
            item.addEventListener('dragleave', handleDragLeave, false);
            item.addEventListener('drop', handleDrop, false);
            item.addEventListener('dragend', handleDragEnd, false);
        }

        function initSetlist() {
            const initialSong = {
                id: Date.now(),
                title: document.getElementById('sheet-title').innerText,
                notes: document.getElementById('left-notes').innerText,
                canvasJSON: window.canvas.toJSON(CUSTOM_PROPS)
            };
            window.events = [{ id: Date.now(), title: 'イベント1', setlist: [initialSong], currentSongIndex: 0 }];
            window.currentEventIndex = 0;
            window.setlist = window.events[0].setlist;
            window.currentSongIndex = 0;
            renderEventUI();
            renderSetlistUI();
        }

        function syncCurrentSong() {
            if (window.isSwitchingSong || window.setlist.length === 0 || window.currentSongIndex < 0) return;
            const song = window.setlist[window.currentSongIndex];
            if (!song) return;
            song.title = document.getElementById('sheet-title').innerText;
            song.notes = document.getElementById('left-notes').innerText;
            song.canvasJSON = window.canvas.toJSON(CUSTOM_PROPS);
            if (window.events[window.currentEventIndex]) window.events[window.currentEventIndex].currentSongIndex = window.currentSongIndex;
        }

        function renderSetlistUI() {
            const ul = document.getElementById('setlist-ul');
            if (!ul) return;
            ul.innerHTML = window.setlist.map((song, idx) => `
                <li draggable="true" data-index="${idx}" class="flex items-center justify-between p-2 rounded border ${idx === window.currentSongIndex ? 'border-blue-500 bg-blue-50' : 'border-gray-200 bg-white hover:bg-gray-50'} cursor-grab active:cursor-grabbing transition-colors group">
                    <div class="flex items-center gap-2 flex-1 overflow-hidden" onclick="switchSong(${idx})">
                        <span class="text-gray-400 group-hover:text-blue-500 text-lg leading-none shrink-0" title="ドラッグして並べ替え">≡</span>
                        <div class="text-xs font-bold ${idx === window.currentSongIndex ? 'text-blue-700' : 'text-gray-700'} truncate cursor-pointer">
                            ${idx + 1}. ${escapeHtml(song.title || '(無題)')}
                        </div>
                    </div>
                    <div class="flex gap-1.5 shrink-0 text-sm ml-2">
                        <button onclick="copySong(${idx})" title="この曲の配置を複製して追加" class="hover:text-blue-500 cursor-pointer">📄</button>
                        <button onclick="deleteSong(${idx})" title="削除" class="hover:text-red-500 ${window.setlist.length <= 1 ? 'opacity-30 cursor-default' : 'cursor-pointer'}">🗑️</button>
                    </div>
                </li>
            `).join('');
            document.querySelectorAll('#setlist-ul li').forEach(addDragEvents);
        }

        function switchSong(idx, onComplete) {
            if (idx === window.currentSongIndex || idx < 0 || idx >= window.setlist.length) {
                if (typeof onComplete === 'function') onComplete();
                return;
            }
            if (!window.isRemoteSyncing) syncCurrentSong();
            
            window.isSwitchingSong = true;
            window.currentSongIndex = idx;
            const song = window.setlist[idx];
            
            document.getElementById('sheet-title').innerText = song.title;
            document.getElementById('left-notes').innerText = song.notes;
            
            window.canvas.loadFromJSON(song.canvasJSON || {}, function() {
                window.canvas.setZoom(window.currentViewScale);
                setDrawMode('select');
                window.canvas.renderAll();
                window.isSwitchingSong = false;
                
                window.historyStack = [];
                window.historyIndex = -1;
                saveHistory();
                
                handleSelectionChange();
                updateAutoSummary();
                renderSetlistUI();

                if (!window.isRemoteSyncing) triggerAutoSave();
                if (typeof onComplete === 'function') onComplete();
            });
        }

        function addNewSong() {
            openPromptModal('新規曲の追加', '新しい曲', function (songTitle) {
                if (!songTitle || songTitle.trim() === '') songTitle = '無題の曲';
                syncCurrentSong();

                window.canvas.clear();
                window.canvas.backgroundColor = '#ffffff';
                addAudienceArea();
                addConductor();
                window.canvas.renderAll();

                const newSong = { id: Date.now(), title: songTitle, notes: 'イス：\n譜面台：', canvasJSON: window.canvas.toJSON(CUSTOM_PROPS) };
                window.setlist.push(newSong);
                window.currentSongIndex = window.setlist.length - 1;

                window.isSwitchingSong = true;
                document.getElementById('sheet-title').innerText = newSong.title;
                document.getElementById('left-notes').innerText = newSong.notes;
                window.isSwitchingSong = false;

                window.historyStack = [];
                window.historyIndex = -1;
                saveHistory();
                
                handleSelectionChange();
                updateAutoSummary();
                renderSetlistUI();
                triggerAutoSave();
                logEdit('新規曲追加', `曲「${songTitle}」を追加`);
            });
        }

        function copySong(idx) {
            syncCurrentSong();
            const src = window.setlist[idx];
            const newSong = JSON.parse(JSON.stringify(src));
            newSong.id = Date.now();
            newSong.title = src.title + ' (コピー)';
            window.setlist.splice(idx + 1, 0, newSong);
            switchSong(idx + 1);
            logEdit('曲の複製', `「${src.title || '無題'}」を複製`);
        }

        function deleteSong(idx) {
            if (window.setlist.length <= 1) { showToast('最後の曲は削除できません', 'error'); return; }
            const deletedSongTitle = window.setlist[idx]?.title || '無題';
            openConfirmModal('曲の削除', 'この曲のデータを削除します。よろしいですか？', function() {
                window.setlist.splice(idx, 1);
                if (window.currentSongIndex >= window.setlist.length) window.currentSongIndex = window.setlist.length - 1;
                else if (window.currentSongIndex > idx) window.currentSongIndex--;
                
                const loadIdx = window.currentSongIndex;
                window.currentSongIndex = -1;
                switchSong(loadIdx);
                triggerAutoSave();
                logEdit('曲の削除', `曲「${deletedSongTitle}」を削除`);
            });
        }

        function countItemsFromJSON(jsonObj) {
            let chairs = 0, stands = 0, pianos = 0, musicStands = 0;
            if (!jsonObj || !jsonObj.objects) return { chairs, stands, pianos, musicStands };
            jsonObj.objects.forEach(o => {
                if (o.isSeat) {
                    const type = o.seatData?.seatType || 'chair';
                    if (type === 'chair') chairs++;
                    else if (type === 'stand') stands++;
                    else if (type === 'piano') pianos++;
                } else if (o.isMusicStand) musicStands++;
            });
            return { chairs, stands, pianos, musicStands };
        }

        function countItemsFromCanvas() {
            let chairs = 0, stands = 0, pianos = 0, musicStands = 0;
            window.canvas.getObjects().forEach(o => {
                if (o.excludeFromExport) return;
                if (o.isSeat) {
                    const type = o.seatData?.seatType || 'chair';
                    if (type === 'chair') chairs++;
                    else if (type === 'stand') stands++;
                    else if (type === 'piano') pianos++;
                } else if (o.isMusicStand) musicStands++;
            });
            return { chairs, stands, pianos, musicStands };
        }

        function getTransitionStringForIndex(songIdx) {
            if (songIdx <= 0 || !window.setlist[songIdx] || !window.setlist[songIdx - 1]) return '';
            const prevCounts = countItemsFromJSON(window.setlist[songIdx - 1].canvasJSON);
            const currCounts = (songIdx === window.currentSongIndex && window.canvas)
                ? countItemsFromCanvas() : countItemsFromJSON(window.setlist[songIdx].canvasJSON);

            const diff = {
                chairs: currCounts.chairs - prevCounts.chairs, stands: currCounts.stands - prevCounts.stands,
                pianos: currCounts.pianos - prevCounts.pianos, musicStands: currCounts.musicStands - prevCounts.musicStands
            };

            const parts = [];
            if (diff.chairs !== 0) parts.push(`イス: ${diff.chairs > 0 ? '+' : ''}${diff.chairs}`);
            if (diff.stands !== 0) parts.push(`立ち: ${diff.stands > 0 ? '+' : ''}${diff.stands}`);
            if (diff.pianos !== 0) parts.push(`ピアノ: ${diff.pianos > 0 ? '+' : ''}${diff.pianos}`);
            if (diff.musicStands !== 0) parts.push(`譜面台: ${diff.musicStands > 0 ? '+' : ''}${diff.musicStands}`);

            if (parts.length === 0) return '【前曲から変更なし】';
            return `【転換】${parts.join(' / ')}`;
        }

        function getTransitionString() {
            return getTransitionStringForIndex(window.currentSongIndex);
        }

        // ==========================================
        // アンドゥ・リドゥ
        // ==========================================
        function updateHistoryButtons() {
            const btnUndo = document.getElementById('btn-undo');
            const btnRedo = document.getElementById('btn-redo');
            if (btnUndo) btnUndo.disabled = window.historyIndex <= 0;
            if (btnRedo) btnRedo.disabled = window.historyIndex >= window.historyStack.length - 1;
        }

        function saveHistory() {
            if (window.isRestoringHistory || !window.canvas) return;
            clearGuideLines();

            const activeObj = window.canvas.getActiveObject();
            let activeList = null;
            if (activeObj && activeObj.type === 'activeSelection') {
                activeList = window.canvas.getActiveObjects();
                window.canvas.discardActiveObject();
            }

            const snapshot = {
                canvasJSON: window.canvas.toJSON(CUSTOM_PROPS),
                title: document.getElementById('sheet-title')?.innerText || '',
                notes: document.getElementById('left-notes')?.innerText || ''
            };

            if (activeList && activeList.length > 1) {
                const sel = new fabric.ActiveSelection(activeList, { canvas: window.canvas });
                window.canvas.setActiveObject(sel);
            }

            if (window.historyIndex < window.historyStack.length - 1) window.historyStack = window.historyStack.slice(0, window.historyIndex + 1);
            window.historyStack.push(JSON.stringify(snapshot));
            if (window.historyStack.length > MAX_HISTORY) window.historyStack.shift(); else window.historyIndex++;
            
            updateHistoryButtons();
            triggerAutoSave();
        }

        function restoreHistoryAt(index) {
            if (index < 0 || index >= window.historyStack.length) return;
            window.isRestoringHistory = true;
            const snapshot = JSON.parse(window.historyStack[index]);

            const titleEl = document.getElementById('sheet-title');
            const notesEl = document.getElementById('left-notes');
            if (titleEl) titleEl.innerText = snapshot.title;
            if (notesEl) notesEl.innerText = snapshot.notes;

            window.canvas.loadFromJSON(snapshot.canvasJSON, function () {
                window.canvas.setZoom(window.currentViewScale);
                setDrawMode('select');
                window.canvas.renderAll();
                window.isRestoringHistory = false;
                window.historyIndex = index;
                handleSelectionChange();
                updateAutoSummary();
                updateHistoryButtons();
            });
        }

        function undo() {
            if (window.historyIndex > 0) { restoreHistoryAt(window.historyIndex - 1); showToast('1つ前の状態に戻しました', 'info'); }
        }

        function redo() {
            if (window.historyIndex < window.historyStack.length - 1) { restoreHistoryAt(window.historyIndex + 1); showToast('操作をやり直しました', 'info'); }
        }

        // ==========================================
        // スプレッドシート名簿エディタ
        // ==========================================
        function getSortedSeatsFromCanvas() {
            const seats = window.canvas.getObjects().filter(o => o.isSeat);
            return seats.sort((a, b) => {
                const rowA = a.isEnsemble ? 90 : (a.rowIdx || 99);
                const rowB = b.isEnsemble ? 90 : (b.rowIdx || 99);
                if (rowA !== rowB) return rowA - rowB;
                if (Math.abs(a.top - b.top) > 28) return b.top - a.top;
                return a.left - b.left;
            });
        }

        function openRosterModal() {
            const sortedSeats = getSortedSeatsFromCanvas();
            if (sortedSeats.length > 0) {
                window.rosterData = sortedSeats.map((s) => ({
                    row: s.rowIdx || (s.isEnsemble ? 'アンサンブル' : ''),
                    name: s.seatData?.nameText || '', seatType: s.seatData?.seatType || 'chair', hasStand: true, seatRef: s
                }));
            } else {
                window.rosterData = Array.from({ length: 8 }, (_, i) => ({
                    row: i < 4 ? 1 : 2, name: '', seatType: 'chair', hasStand: true, seatRef: null
                }));
            }
            renderRosterTable();
            const modal = document.getElementById('roster-modal');
            modal.classList.remove('hidden'); modal.classList.add('flex');
        }

        function closeRosterModal() {
            const modal = document.getElementById('roster-modal');
            modal.classList.add('hidden'); modal.classList.remove('flex');
        }

        function renderRosterTable() {
            const tbody = document.getElementById('roster-tbody');
            if (!tbody) return;
            tbody.innerHTML = window.rosterData.map((item, idx) => `
                <tr class="hover:bg-gray-50">
                    <td class="text-center text-gray-500 font-mono text-xs bg-gray-50">${idx + 1}</td>
                    <td><input type="text" value="${escapeHtml(String(item.row ?? ''))}" oninput="updateRosterCell(${idx}, 'row', this.value)" class="sheet-input text-center" placeholder="1〜5"></td>
                    <td><input type="text" value="${escapeHtml(item.name || '')}" oninput="updateRosterCell(${idx}, 'name', this.value)" onpaste="handleRosterPaste(event, ${idx})" class="sheet-input font-medium" placeholder="名前を入力または貼付"></td>
                    <td><select onchange="updateRosterCell(${idx}, 'seatType', this.value)" class="sheet-input bg-white"><option value="chair" ${item.seatType === 'chair' ? 'selected' : ''}>イス</option><option value="stand" ${item.seatType === 'stand' ? 'selected' : ''}>立ち</option><option value="piano" ${item.seatType === 'piano' ? 'selected' : ''}>ピアノイス</option></select></td>
                    <td class="text-center"><input type="checkbox" ${item.hasStand ? 'checked' : ''} onchange="updateRosterCell(${idx}, 'hasStand', this.checked)" class="w-4 h-4 rounded text-emerald-600 cursor-pointer"></td>
                    <td class="text-center"><button onclick="deleteRosterRow(${idx})" class="text-red-500 hover:text-red-700 text-xs font-bold px-2 py-1">削除</button></td>
                </tr>
            `).join('');
        }

        function updateRosterCell(idx, field, value) { if (window.rosterData[idx]) window.rosterData[idx][field] = value; }

        function addRosterRow() {
            const lastRow = window.rosterData.length > 0 ? window.rosterData[window.rosterData.length - 1].row : 1;
            window.rosterData.push({ row: lastRow, name: '', seatType: 'chair', hasStand: true, seatRef: null });
            renderRosterTable();
        }

        function deleteRosterRow(idx) { window.rosterData.splice(idx, 1); renderRosterTable(); }

        function handleRosterPaste(e, startIdx) {
            const text = (e.clipboardData || window.clipboardData).getData('text');
            if (!text || (!text.includes('\n') && !text.includes('\t'))) return;
            e.preventDefault();
            const lines = text.replace(/\r\n/g, '\n').split('\n').filter(line => line.trim() !== '');
            lines.forEach((line, offset) => {
                const cols = line.split('\t');
                const targetIdx = startIdx + offset;
                if (!window.rosterData[targetIdx]) window.rosterData[targetIdx] = { row: 1, name: '', seatType: 'chair', hasStand: true, seatRef: null };
                window.rosterData[targetIdx].name = (cols[0] || '').trim();
                if (cols[1] !== undefined) {
                    const t = cols[1].trim();
                    if (t.includes('立')) window.rosterData[targetIdx].seatType = 'stand';
                    else if (t.includes('ピアノ')) window.rosterData[targetIdx].seatType = 'piano';
                    else if (t.includes('イス') || t.includes('椅')) window.rosterData[targetIdx].seatType = 'chair';
                }
                if (cols[2] !== undefined) {
                    const s = cols[2].trim();
                    window.rosterData[targetIdx].hasStand = !(s === 'なし' || s === '無' || s === '0' || s.toLowerCase() === 'false');
                }
            });
            renderRosterTable();
            showToast(`${lines.length}行の名簿データを貼り付けました`, 'success');
        }

        function copyRosterToClipboard() {
            const typeMap = { chair: 'イス', stand: '立ち', piano: 'ピアノイス' };
            const tsv = window.rosterData.map(r => `${r.name || ''}\t${typeMap[r.seatType] || 'イス'}\t${r.hasStand ? 'あり' : 'なし'}`).join('\n');
            const ta = document.createElement('textarea');
            ta.value = tsv;
            document.body.appendChild(ta); ta.select(); document.execCommand('copy'); document.body.removeChild(ta);
            showToast('名簿データをクリップボードにコピーしました', 'success');
        }

        function applyRosterToCanvas() {
            const existingSeats = getSortedSeatsFromCanvas();
            window.rosterData.forEach((item, idx) => {
                const cleanName = (item.name || '').trim();
                const hasName = cleanName.length > 0;
                const parsedRow = parseInt(item.row, 10);
                const rowIdx = (!isNaN(parsedRow) && parsedRow >= 1 && parsedRow <= 5) ? parsedRow : null;

                if (existingSeats[idx]) {
                    const seat = existingSeats[idx];
                    seat.seatData.seatType = item.seatType || 'chair';
                    seat.seatData.hasName = hasName;
                    seat.seatData.nameText = cleanName;
                    if (rowIdx !== null) seat.rowIdx = rowIdx;
                    updateSeatAppearance(seat);
                } else {
                    const colOffset = (idx - existingSeats.length) % 8;
                    const rowOffset = Math.floor((idx - existingSeats.length) / 8);
                    const x = 140 + colOffset * 72; const y = 140 + rowOffset * 85;
                    const newSeat = createSeatGroup({ seatType: item.seatType || 'chair', hasName: hasName, nameText: cleanName, x: x, y: y, rowIdx: rowIdx || 1 });
                    window.canvas.add(newSeat);
                    if (item.hasStand) window.canvas.add(createMusicStandObject(x, y + 38, rowIdx || 1));
                }
            });
            window.canvas.renderAll(); saveHistory(); updateAutoSummary(); closeRosterModal();
            showToast('名簿の内容を配置図に反映しました', 'success');
            logEdit('名簿一括反映', `スプレッドシート名簿（${window.rosterData.length}行）を配置図に反映`);
        }

        // ==========================================
        // 編成テンプレート & JSON保存・読込
        // ==========================================
        function confirmApplyTemplate(templateKey) {
            openConfirmModal('テンプレートの適用', '現在の配置図はクリアされ、選択した編成テンプレートに置き換わります。よろしいですか？', function () { applyTemplate(templateKey); });
        }

        function applyTemplate(templateKey) {
            window.canvas.clear(); window.canvas.backgroundColor = '#ffffff';
            const titleEl = document.getElementById('sheet-title');
            const notesEl = document.getElementById('left-notes');
            addAudienceArea();

            if (templateKey === 'ensemble_woodwind5') {
                if (titleEl) titleEl.innerText = '木管五重奏';
                if (notesEl) notesEl.innerText = 'イス・譜面台セッティング\n指揮者なし（アンサンブル配置）';
                plotEnsemble({ count: 5, typeMode: 'chair', hasStand: true, hasName: true, hideCond: true, names: ['Fl', 'Ob', 'Cl', 'Hr', 'Fg'] });
                syncCurrentSong(); renderSetlistUI(); return;
            }
            if (templateKey === 'ensemble_brass8') {
                if (titleEl) titleEl.innerText = '金管八重奏';
                if (notesEl) notesEl.innerText = 'イス・譜面台セッティング\n指揮者なし（半円囲み配置）';
                plotEnsemble({ count: 8, typeMode: 'chair', hasStand: true, hasName: true, hideCond: true, names: ['1st Tp', '2nd Tp', '1st Hr', '2nd Hr', '1st Tb', '2nd Tb', 'Euph', 'Tub'] });
                syncCurrentSong(); renderSetlistUI(); return;
            }
            if (templateKey === 'ensemble_quartet') {
                if (titleEl) titleEl.innerText = '四重奏（アンサンブル）';
                if (notesEl) notesEl.innerText = 'イス・譜面台セッティング\n指揮者なし';
                plotEnsemble({ count: 4, typeMode: 'chair', hasStand: true, hasName: true, hideCond: true, names: ['1st', '2nd', '3rd', '4th'] });
                syncCurrentSong(); renderSetlistUI(); return;
            }

            addConductor();
            const rowsConfig = templateKey === 'concert_large'
                ? [ { rowIdx: 1, count: 8, seatType: 'chair' }, { rowIdx: 2, count: 10, seatType: 'chair' }, { rowIdx: 3, count: 11, seatType: 'chair' }, { rowIdx: 4, count: 8, seatType: 'stand' }, { rowIdx: 5, count: 8, seatType: 'stand' } ]
                : [ { rowIdx: 1, count: 7, seatType: 'chair' }, { rowIdx: 2, count: 9, seatType: 'chair' }, { rowIdx: 3, count: 9, seatType: 'chair' }, { rowIdx: 4, count: 8, seatType: 'chair' } ];

            if (titleEl) titleEl.innerText = templateKey === 'concert_large' ? '吹奏楽・大編成 設営表' : '吹奏楽・中編成 設営表';
            if (notesEl) notesEl.innerText = 'イス：\n譜面台：';

            rowsConfig.forEach(cfg => {
                const positions = computeNonOverlappingArcPositions(cfg.rowIdx, cfg.count, cfg.seatType);
                positions.forEach(pos => {
                    window.canvas.add(createSeatGroup({ seatType: cfg.seatType, hasName: true, nameText: '名前', x: pos.x, y: pos.y, rowIdx: cfg.rowIdx }));
                    window.canvas.add(createMusicStandObject(pos.x + pos.standDx, pos.y + pos.standDy, cfg.rowIdx));
                });
            });

            if (templateKey === 'pops_medium') {
                const mic = createCustomCircleItem('ソロ\nマイク', 24, 10);
                mic.set({ left: 615, top: 685 }); window.canvas.add(mic);
            }

            window.canvas.renderAll(); syncCurrentSong(); renderSetlistUI(); saveHistory(); updateAutoSummary();
            showToast('テンプレートを配置しました', 'success');
            logEdit('テンプレート適用', `編成テンプレート「${titleEl?.innerText || templateKey}」を適用`);
        }

        function exportProjectJSON() {
            clearGuideLines(); syncCurrentSong();
            const activeObj = window.canvas.getActiveObject();
            let activeList = null;
            if (activeObj && activeObj.type === 'activeSelection') {
                activeList = window.canvas.getActiveObjects(); window.canvas.discardActiveObject();
            }

            const payload = {
                version: 3, exportedAt: new Date().toISOString(), title: document.getElementById('sheet-title')?.innerText || '',
                events: window.events, currentEventIndex: window.currentEventIndex
            };

            if (activeList && activeList.length > 1) {
                const sel = new fabric.ActiveSelection(activeList, { canvas: window.canvas }); window.canvas.setActiveObject(sel);
            }

            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            
            const now = new Date();
            const timestamp = `${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}${String(now.getHours()).padStart(2, '0')}${String(now.getMinutes()).padStart(2, '0')}`;
            
            a.href = url; a.download = `ステ設ツールバックアップ${timestamp}.json`;
            document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
            showToast('設営データをJSONファイルで保存しました', 'success');
        }

        function importProjectJSON(event) {
            const file = event.target.files?.[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function (e) {
                try {
                    const data = JSON.parse(e.target.result);
                    if (data.version >= 3 && data.events) {
                        window.events = sanitizeEvents(data.events);
                        window.currentEventIndex = Math.min(Math.max(0, data.currentEventIndex || 0), window.events.length - 1);
                        window.setlist = window.events[window.currentEventIndex].setlist;
                        window.currentSongIndex = -1;
                        switchSong(window.events[window.currentEventIndex].currentSongIndex || 0);
                    } else if (data.version === 2 && data.setlist) {
                        window.events = sanitizeEvents([{ id: Date.now(), title: 'イベント1', setlist: data.setlist, currentSongIndex: data.currentSongIndex || 0 }]);
                        window.currentEventIndex = 0; window.setlist = window.events[0].setlist; window.currentSongIndex = -1; switchSong(window.events[0].currentSongIndex || 0);
                    } else if (data.canvasJSON) {
                        window.events = sanitizeEvents([{ id: Date.now(), title: 'イベント1', setlist: [{ id: Date.now(), title: data.title || '無題', notes: data.notes || '', canvasJSON: data.canvasJSON }], currentSongIndex: 0 }]);
                        window.currentEventIndex = 0; window.setlist = window.events[0].setlist; window.currentSongIndex = -1; switchSong(0);
                    } else throw new Error('Invalid JSON format');
                    
                    renderEventUI(); showToast('設営データを読み込みました', 'success');
                    logEdit('ファイル読込', `JSONファイル「${file.name}」を読み込み`);
                } catch (err) {
                    showToast('ファイルの読み込みに失敗しました', 'error');
                } finally {
                    event.target.value = '';
                }
            };
            reader.readAsText(file);
        }

        // ==========================================
        // 一括印刷・一括PDF保存
        // ==========================================
        function wrapCanvasText(ctx, text, x, y, maxWidth, lineHeight, maxY = Infinity) {
            const paragraphs = String(text || '').split('\n');
            let currY = y;
            for (let p = 0; p < paragraphs.length; p++) {
                if (currY > maxY) break;
                const para = paragraphs[p];
                if (para === '') { currY += lineHeight * 0.7; continue; }
                let line = '';
                for (let i = 0; i < para.length; i++) {
                    const testLine = line + para[i];
                    if (ctx.measureText(testLine).width > maxWidth && line !== '') {
                        if (currY > maxY) break;
                        ctx.fillText(line, x, currY); line = para[i]; currY += lineHeight;
                    } else line = testLine;
                }
                if (line !== '' && currY <= maxY) { ctx.fillText(line, x, currY); currY += lineHeight; }
            }
            return currY;
        }

        function renderSongToDataURL(songIdx, pixelRatio = 2, format = 'image/png', quality = 1.0) {
            return new Promise((resolve, reject) => {
                const song = window.setlist[songIdx];
                if (!song) { reject(new Error('Song not found')); return; }

                const offEl = document.createElement('canvas');
                const offCanvas = new fabric.StaticCanvas(offEl, { width: CANVAS_WIDTH, height: CANVAS_HEIGHT, backgroundColor: '#ffffff' });

                offCanvas.loadFromJSON(song.canvasJSON || { version: '5.3.0', objects: [] }, function () {
                    offCanvas.getObjects().forEach(o => { if (o.excludeFromExport) offCanvas.remove(o); });
                    offCanvas.renderAll();

                    const stageDataUrl = offCanvas.toDataURL({ format: 'png', multiplier: pixelRatio });

                    const outCanvas = document.createElement('canvas');
                    outCanvas.width = BASE_PRINT_WIDTH * pixelRatio;
                    outCanvas.height = CANVAS_HEIGHT * pixelRatio;
                    const ctx = outCanvas.getContext('2d');
                    ctx.scale(pixelRatio, pixelRatio);

                    ctx.fillStyle = '#ffffff';
                    ctx.fillRect(0, 0, BASE_PRINT_WIDTH, CANVAS_HEIGHT);

                    const fontFamily = '"Hiragino Kaku Gothic ProN", "Meiryo", "Inter", sans-serif';
                    ctx.fillStyle = '#000000'; ctx.textBaseline = 'top';

                    const rawTitle = song.title || '無題';
                    const displayTitle = window.setlist.length > 1 ? `${songIdx + 1}. ${rawTitle}` : rawTitle;
                    ctx.font = `bold 19px ${fontFamily}`;
                    let cursorY = wrapCanvasText(ctx, displayTitle, 28, 26, 264, 26) + 12;

                    const trText = getTransitionStringForIndex(songIdx);
                    if (trText) {
                        ctx.save(); ctx.fillStyle = '#f3f4f6'; ctx.fillRect(28, cursorY - 2, 264, 24);
                        ctx.fillStyle = '#000000'; ctx.fillRect(28, cursorY - 2, 3, 24);
                        ctx.font = `bold 13px ${fontFamily}`;
                        cursorY = wrapCanvasText(ctx, trText, 36, cursorY + 2, 252, 19) + 10;
                        ctx.restore();
                    }

                    const summaryBlocks = generateSummaryBlocksFromJSON(song.canvasJSON);
                    for (const block of summaryBlocks) {
                        if (cursorY > 610) break;
                        ctx.font = `bold 14px ${fontFamily}`;
                        cursorY = wrapCanvasText(ctx, block.header, 28, cursorY, 264, 19, 615);
                        if (block.detail && cursorY <= 610) {
                            ctx.font = `13px ${fontFamily}`;
                            cursorY = wrapCanvasText(ctx, block.detail, 28, cursorY, 264, 19, 615);
                        }
                        cursorY += 8;
                    }

                    cursorY += 6;
                    const notesText = song.notes || '';
                    if (cursorY <= 610) { ctx.font = `14px ${fontFamily}`; wrapCanvasText(ctx, notesText, 28, cursorY, 264, 22, 615); }

                    const legendItems = [
                        { type: 'circle', label: '＝　譜面台' }, { type: 'chair', label: '＝　イス' },
                        { type: 'stand', label: '＝　立ち' }, { type: 'piano', label: '＝　ピアノイス' }
                    ];
                    let legY = 635; ctx.font = `13px ${fontFamily}`;
                    legendItems.forEach(item => {
                        ctx.save(); ctx.strokeStyle = '#000000'; ctx.fillStyle = '#ffffff'; ctx.lineWidth = 2;
                        if (item.type === 'circle') { ctx.beginPath(); ctx.arc(42, legY + 8, 10, 0, Math.PI * 2); ctx.fill(); ctx.stroke(); }
                        else if (item.type === 'chair') ctx.strokeRect(28, legY, 28, 16);
                        else if (item.type === 'stand') { ctx.setLineDash([4, 3]); ctx.strokeRect(28, legY, 28, 16); }
                        else if (item.type === 'piano') ctx.strokeRect(26, legY, 32, 16);
                        ctx.restore(); ctx.fillStyle = '#000000'; ctx.fillText(item.label, 70, legY + 1); legY += 32;
                    });

                    const img = new Image();
                    img.onload = function () {
                        ctx.drawImage(img, BASE_LEFT_WIDTH, 0, CANVAS_WIDTH, CANVAS_HEIGHT);
                        ctx.save(); ctx.strokeStyle = '#cbd5e1'; ctx.lineWidth = 1.5; ctx.beginPath(); ctx.moveTo(BASE_LEFT_WIDTH, 0); ctx.lineTo(BASE_LEFT_WIDTH, CANVAS_HEIGHT); ctx.stroke(); ctx.restore();
                        offCanvas.dispose(); resolve(outCanvas.toDataURL(format, quality));
                    };
                    img.onerror = function (err) { offCanvas.dispose(); reject(err); };
                    img.src = stageDataUrl;
                });
            });
        }

        async function printAllSheet() {
            const btn = document.getElementById('btn-batch-print');
            const origText = btn ? btn.innerText : '';
            try {
                clearGuideLines(); window.canvas.discardActiveObject(); window.canvas.renderAll(); handleSelectionChange(); syncCurrentSong();
                if (btn) { btn.disabled = true; btn.innerText = '🖨️ 準備中...'; }
                document.body.classList.add('batch-printing');
                const batchArea = document.getElementById('batch-print-area');
                batchArea.innerHTML = '';

                for (let i = 0; i < window.setlist.length; i++) {
                    const dataUrl = await renderSongToDataURL(i, 2);
                    const pageDiv = document.createElement('div'); pageDiv.className = 'batch-print-page';
                    const pageImg = document.createElement('img'); pageImg.src = dataUrl;
                    pageDiv.appendChild(pageImg); batchArea.appendChild(pageDiv);
                }
                setTimeout(() => window.print(), 150);
            } catch (err) {
                console.error(err); document.body.classList.remove('batch-printing'); showToast('一括印刷の準備に失敗しました', 'error');
            } finally {
                if (btn) { btn.disabled = false; btn.innerText = origText || '🖨️ 一括印刷 (A4)'; }
            }
        }

        async function saveAllAsPDF() {
            const btn = document.getElementById('btn-save-pdf');
            const origText = btn ? btn.innerText : '';
            try {
                if (!window.jspdf || !window.jspdf.jsPDF) { showToast('PDF生成ライブラリの読み込み中です', 'error'); return; }
                clearGuideLines(); window.canvas.discardActiveObject(); window.canvas.renderAll(); handleSelectionChange(); syncCurrentSong();
                if (btn) { btn.disabled = true; btn.innerText = '📄 PDF作成中...'; }

                const { jsPDF } = window.jspdf;
                const pdf = new jsPDF({ orientation: 'landscape', unit: 'mm', format: 'a4', compress: true });

                for (let i = 0; i < window.setlist.length; i++) {
                    if (btn && window.setlist.length > 1) btn.innerText = `📄 作成中 (${i + 1}/${window.setlist.length})`;
                    const dataUrl = await renderSongToDataURL(i, 2, 'image/jpeg', 0.92);
                    if (i > 0) pdf.addPage('a4', 'landscape');
                    pdf.addImage(dataUrl, 'JPEG', 0, 0, 297, 210);
                }

                const currentEventTitle = window.events[window.currentEventIndex]?.title || '無題のイベント';
                const now = new Date(); const mm = now.getMonth() + 1; const dd = now.getDate();
                const safeTitle = currentEventTitle.replace(/[\\/:*?"<>|]/g, '_');
                pdf.save(`${mm}月${dd}日版${safeTitle}.pdf`);
                showToast(`全${window.setlist.length}曲のPDFを保存しました`, 'success');
            } catch (err) {
                console.error(err); showToast('PDFの保存に失敗しました', 'error');
            } finally {
                if (btn) { btn.disabled = false; btn.innerText = origText || '📄 PDF保存'; }
            }
        }

        function saveImage() {
            syncCurrentSong(); clearGuideLines(); window.canvas.discardActiveObject(); window.canvas.renderAll(); handleSelectionChange();
            renderSongToDataURL(window.currentSongIndex, 2).then(dataUrl => {
                const link = document.createElement('a');
                const currentEventTitle = window.events[window.currentEventIndex]?.title || '無題のイベント';
                const currentSongTitle = window.setlist[window.currentSongIndex]?.title || '無題の曲';
                const safeFileName = `${currentEventTitle}_${currentSongTitle}`.replace(/[\\/:*?"<>|]/g, '_');
                link.download = `${safeFileName}.png`;
                link.href = dataUrl;
                document.body.appendChild(link); link.click(); document.body.removeChild(link);
                showToast('PNG画像を保存しました', 'success');
            }).catch(err => { console.error(err); showToast('画像保存に失敗しました', 'error'); });
        }

        function confirmClearCanvas() {
            openConfirmModal('配置図のクリア', 'ステージ上の座席と譜面台をすべて削除して初期状態に戻しますか？', function () {
                window.canvas.clear(); window.canvas.backgroundColor = '#ffffff'; addAudienceArea(); addConductor();
                window.canvas.renderAll(); handleSelectionChange(); syncCurrentSong(); saveHistory(); updateAutoSummary();
                showToast('配置図をクリアしました', 'info');
                logEdit('配置図クリア', '現在の曲のステージ配置を初期化');
            });
        }

        // ==========================================
        // カスタムモーダル・トースト通知ヘルパー
        // ==========================================
        function escapeHtml(str) {
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#39;');
        }

        function openPromptModal(title, defaultValue, onOk) {
            const modal = document.getElementById('prompt-modal');
            const titleEl = document.getElementById('prompt-title');
            const inputEl = document.getElementById('prompt-input');
            const okBtn = document.getElementById('prompt-ok-btn');

            titleEl.innerText = title; inputEl.value = defaultValue || '';
            modal.classList.remove('hidden'); modal.classList.add('flex');

            setTimeout(() => { inputEl.focus(); inputEl.select(); }, 30);

            const confirmHandler = function () {
                const val = inputEl.value; closePromptModal(); if (onOk) onOk(val);
            };
            okBtn.onclick = confirmHandler;
            inputEl.onkeydown = function (e) {
                if (e.key === 'Enter') { e.preventDefault(); confirmHandler(); }
                else if (e.key === 'Escape') closePromptModal();
            };
        }

        function closePromptModal() {
            const modal = document.getElementById('prompt-modal');
            modal.classList.add('hidden'); modal.classList.remove('flex');
        }

        function openConfirmModal(title, message, onOk, onCancel) {
            const modal = document.getElementById('confirm-modal');
            document.getElementById('confirm-title').innerText = title;
            document.getElementById('confirm-message').innerText = message;
            const okBtn = document.getElementById('confirm-ok-btn');
            const cancelBtn = document.getElementById('confirm-cancel-btn');

            modal.classList.remove('hidden'); modal.classList.add('flex');
            okBtn.onclick = function () { closeConfirmModal(); if (onOk) onOk(); };
            if (cancelBtn) { cancelBtn.onclick = function () { closeConfirmModal(); if (onCancel) onCancel(); }; }
        }

        function closeConfirmModal() {
            const modal = document.getElementById('confirm-modal');
            modal.classList.add('hidden'); modal.classList.remove('flex');
        }

        function openShareModal() {
            const modal = document.getElementById('share-modal');
            const input = document.getElementById('share-room-input');
            const btnLeave = document.getElementById('btn-leave-room');
            const btnJoin = document.getElementById('btn-join-room');
            const errBox = document.getElementById('share-error-box');
            if (errBox) { errBox.classList.add('hidden'); errBox.innerHTML = ''; }
            
            if (window.isSharing) {
                input.value = window.roomId || ''; input.disabled = true;
                if (btnLeave) btnLeave.classList.remove('hidden');
                if (btnJoin) btnJoin.classList.add('hidden');
            } else {
                input.value = ''; input.disabled = false;
                if (btnLeave) btnLeave.classList.add('hidden');
                if (btnJoin) btnJoin.classList.remove('hidden');
            }
            modal.classList.remove('hidden'); modal.classList.add('flex');
        }

        function copyCurrentDomain() {
            const host = window.location.hostname;
            if (!host) {
                showToast('ドメイン名を取得できませんでした', 'error');
                return;
            }
            const ta = document.createElement('textarea');
            ta.value = host;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast(`ドメイン「${host}」をコピーしました！`, 'success');
        }

        function closeShareModal() {
            const modal = document.getElementById('share-modal');
            modal.classList.add('hidden'); modal.classList.remove('flex');
        }

        function joinShareRoom() {
            const roomId = document.getElementById('share-room-input').value.trim();
            if (!roomId || roomId === '.' || roomId === '..') { showToast('有効な合言葉を入力してください', 'error'); return; }
            if (typeof window.startSharing === 'function') {
                openConfirmModal('共有ルームへの入室', `Googleアカウントでログインし、部屋「${roomId}」に入室します。\n現在の作業データは自動退避され、他の人のデータが同期される場合があります。\nよろしいですか？`, function() {
                    triggerAutoSave(); backupLocalData('join'); window.startSharing(roomId);
                });
            } else {
                closeShareModal(); showToast('共有機能を読み込めませんでした。ネットワーク接続を確認してください。', 'error');
            }
        }
        
        function leaveShareRoom() {
            if (window.stopSharing) window.stopSharing();
            window.isSharing = false; window.roomId = null;
            window.roomLogs = []; window.roomVersions = [];
            const indicator = document.getElementById('autosave-indicator');
            if(indicator) { indicator.innerText = ''; indicator.className = 'hidden'; }
            updateHistoryDrawerVisibility();
            renderActivityLogsUI();
            renderVersionHistoryUI();
            closeShareModal(); showToast('部屋から退室し、共有を終了しました', 'info');
        }

        // ==========================================
        // 変更履歴・編集ログ ドロワー UI制御
        // ==========================================
        function getObjectReadableName(obj) {
            if (!obj) return 'アイテム';
            if (obj.type === 'activeSelection') {
                const objs = obj.getObjects();
                return `複数アイテム（${objs.length}個）`;
            }
            if (obj.isSeat) {
                const name = obj.seatData?.nameText ? `（${obj.seatData.nameText}）` : '';
                const typeMap = { chair: 'イス', stand: '立ち', piano: 'ピアノイス' };
                return `${typeMap[obj.seatData?.seatType] || '座席'}${name}`;
            }
            if (obj.isMusicStand) return '譜面台';
            if (obj.isConductor) return '指揮者';
            if (obj.isCustomItem) return obj.itemLabel ? obj.itemLabel.replace(/\n/g, ' ') : 'カスタム図形';
            if (obj.isTextBox) return `テキスト「${(obj.text || '').slice(0, 10)}」`;
            if (obj.isRouteLine) return '動線（矢印・線）';
            return '図形';
        }

        function logEdit(action, detail) {
            if (window.isRemoteSyncing || window.isRestoringHistory || window.isSwitchingSong) return;
            if (typeof window.recordActivityLog === 'function') {
                window.recordActivityLog(action, detail);
            }
        }

        function formatLogTime(ms) {
            if (!ms) return '';
            const d = new Date(ms);
            const mm = String(d.getMonth() + 1).padStart(2, '0');
            const dd = String(d.getDate()).padStart(2, '0');
            const hh = String(d.getHours()).padStart(2, '0');
            const min = String(d.getMinutes()).padStart(2, '0');
            return `${mm}/${dd} ${hh}:${min}`;
        }

        function updateHistoryDrawerVisibility() {
            const notice = document.getElementById('history-not-sharing-notice');
            if (!notice) return;
            if (window.isSharing) {
                notice.classList.add('hidden');
            } else {
                notice.classList.remove('hidden');
            }
        }

        function openHistoryDrawer() {
            updateHistoryDrawerVisibility();
            renderActivityLogsUI();
            renderVersionHistoryUI();
            const drawer = document.getElementById('history-drawer-modal');
            drawer.classList.remove('hidden');
            drawer.classList.add('flex');
        }

        function closeHistoryDrawer() {
            const drawer = document.getElementById('history-drawer-modal');
            drawer.classList.add('hidden');
            drawer.classList.remove('flex');
        }

        function switchHistoryDrawerTab(tab) {
            const btnLogs = document.getElementById('drawer-tab-logs');
            const btnVers = document.getElementById('drawer-tab-versions');
            const panelLogs = document.getElementById('drawer-panel-logs');
            const panelVers = document.getElementById('drawer-panel-versions');

            if (tab === 'logs') {
                btnLogs.className = 'py-2.5 text-center border-b-2 border-blue-600 text-blue-600 bg-white transition';
                btnVers.className = 'py-2.5 text-center border-b-2 border-transparent text-gray-500 hover:text-gray-700 transition';
                panelLogs.classList.remove('hidden');
                panelVers.classList.add('hidden');
                panelVers.classList.remove('flex');
            } else {
                btnLogs.className = 'py-2.5 text-center border-b-2 border-transparent text-gray-500 hover:text-gray-700 transition';
                btnVers.className = 'py-2.5 text-center border-b-2 border-blue-600 text-blue-600 bg-white transition';
                panelLogs.classList.add('hidden');
                panelVers.classList.remove('hidden');
                panelVers.classList.add('flex');
            }
        }

        function renderActivityLogsUI() {
            const container = document.getElementById('activity-log-list');
            if (!container) return;
            const logs = window.roomLogs || [];
            if (logs.length === 0) {
                container.innerHTML = '<p class="text-xs text-gray-400 text-center py-8">編集ログはまだありません</p>';
                return;
            }
            container.innerHTML = logs.map(item => `
                <div class="bg-white p-2.5 rounded-lg border border-gray-200 shadow-sm text-xs space-y-1">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-1.5 min-w-0">
                            <img src="${escapeHtml(item.userPhoto || 'https://placehold.co/24x24/3b82f6/ffffff?text=G')}" onerror="this.src='https://placehold.co/24x24/3b82f6/ffffff?text=G'" class="w-5 h-5 rounded-full shrink-0">
                            <span class="font-bold text-gray-800 truncate">${escapeHtml(item.userName || 'メンバー')}</span>
                        </div>
                        <span class="text-[10px] text-gray-400 shrink-0 font-mono">${formatLogTime(item.timestampMs)}</span>
                    </div>
                    ${item.location ? `<div class="text-[10px] text-indigo-600 font-medium truncate">📍 ${escapeHtml(item.location)}</div>` : ''}
                    <div class="text-gray-700 leading-snug">
                        <span class="inline-block bg-gray-100 text-gray-700 font-bold px-1.5 py-0.5 rounded text-[10px] mr-1">${escapeHtml(item.action || '編集')}</span>
                        <span>${escapeHtml(item.detail || '')}</span>
                    </div>
                </div>
            `).join('');
        }

        function renderVersionHistoryUI() {
            const container = document.getElementById('version-history-list');
            if (!container) return;
            const versions = window.roomVersions || [];
            if (versions.length === 0) {
                container.innerHTML = '<p class="text-xs text-gray-400 text-center py-8">保存されたバージョンはまだありません</p>';
                return;
            }
            container.innerHTML = versions.map((v, idx) => `
                <div class="bg-white p-3 rounded-lg border ${idx === 0 ? 'border-blue-300 bg-blue-50/30' : 'border-gray-200'} shadow-sm text-xs space-y-2">
                    <div class="flex items-center justify-between gap-2">
                        <div class="font-bold text-gray-900 flex items-center gap-1.5">
                            <span>🕒 ${formatLogTime(v.timestampMs)}</span>
                            ${idx === 0 ? '<span class="text-[10px] bg-blue-600 text-white px-1.5 py-0.2 rounded">最新</span>' : ''}
                            ${!v.isAuto ? '<span class="text-[10px] bg-emerald-600 text-white px-1.5 py-0.2 rounded">名前付き版</span>' : ''}
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 text-[11px] text-gray-600">
                        <img src="${escapeHtml(v.userPhoto || 'https://placehold.co/20x20/3b82f6/ffffff?text=G')}" onerror="this.src='https://placehold.co/20x20/3b82f6/ffffff?text=G'" class="w-4 h-4 rounded-full">
                        <span class="truncate">${escapeHtml(v.userName || 'メンバー')}</span>
                    </div>
                    <div class="text-gray-700 bg-gray-50 p-1.5 rounded border border-gray-100 text-[11px] leading-snug">
                        ${escapeHtml(v.summary || '自動保存')}
                    </div>
                    <div class="pt-0.5 flex justify-end">
                        <button onclick="restoreVersionById('${escapeHtml(v.id)}')" class="bg-white hover:bg-blue-50 text-blue-700 border border-blue-300 px-2.5 py-1 rounded text-[11px] font-bold transition">
                            ⏪ このバージョンに戻す
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function promptSaveNamedVersion() {
            if (!window.isSharing) {
                showToast('先に「🤝 共有」から部屋に入室してください', 'error');
                return;
            }
            openPromptModal('現在のバージョンに名前を付けて保存', '例: 第1部 配置確定版', function(name) {
                if (name && name.trim() !== '') {
                    if (typeof window.saveVersionSnapshot === 'function') {
                        window.saveVersionSnapshot(name.trim(), false);
                    }
                }
            });
        }

        function toggleHint() {
            const expanded = document.getElementById('hint-expanded');
            const collapsed = document.getElementById('hint-collapsed');
            if (expanded.classList.contains('lg:flex')) {
                expanded.classList.remove('lg:flex'); collapsed.classList.remove('hidden'); collapsed.classList.add('lg:flex');
            } else {
                expanded.classList.add('lg:flex'); collapsed.classList.add('hidden'); collapsed.classList.remove('lg:flex');
            }
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const colors = {
                success: 'bg-emerald-700 text-white border-emerald-800',
                error: 'bg-red-600 text-white border-red-700',
                info: 'bg-gray-800 text-white border-gray-900'
            };
            const toast = document.createElement('div');
            toast.className = `${colors[type] || colors.info} px-3.5 py-2 rounded-lg shadow-lg border text-xs font-medium transition-opacity duration-300 max-w-sm`;
            toast.innerText = message;
            container.appendChild(toast);
            setTimeout(() => { toast.style.opacity = '0'; setTimeout(() => { if (toast.parentNode) toast.parentNode.removeChild(toast); }, 300); }, 3500);
        }

        // ==========================================
        // 自動保存 (AutoSave) 機能
        // ==========================================
        function triggerAutoSave() {
            if (window.isRemoteSyncing) return;
            if (window.syncToCloud) window.syncToCloud();

            if (!isAutoSaveEnabled) return;
            clearTimeout(autoSaveTimeout);
            autoSaveTimeout = setTimeout(() => {
                syncCurrentSong();
                const payload = {
                    version: 3, savedAt: new Date().toISOString(), title: document.getElementById('sheet-title')?.innerText || '',
                    events: window.events, currentEventIndex: window.currentEventIndex
                };
                const indicator = document.getElementById('autosave-indicator');
                try {
                    localStorage.setItem('stage_plot_autosave', JSON.stringify(payload));
                    const now = new Date();
                    const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
                    if (indicator && !window.isSharing) {
                        indicator.innerText = `✓ 自動保存 ${timeStr}`; indicator.classList.remove('hidden', 'text-red-600'); indicator.classList.add('text-emerald-600');
                    }
                } catch (e) {
                    console.error("AutoSave failed", e);
                    if (indicator && !window.isSharing) { indicator.innerText = "⚠️ 保存失敗"; indicator.classList.remove('hidden', 'text-emerald-600'); indicator.classList.add('text-red-600'); }
                }
            }, 1000);
        }
        
        function backupLocalData(reason) {
            try {
                const timestamp = new Date().getTime();
                const data = localStorage.getItem('stage_plot_autosave');
                if (data) localStorage.setItem(`stage_plot_autosave_backup_${reason}_${timestamp}`, data);
                cleanupBackups();
            } catch(e) {}
        }
        
        function cleanupBackups() {
            try {
                const keys = [];
                for (let i = 0; i < localStorage.length; i++) {
                    const key = localStorage.key(i);
                    if (key && key.startsWith('stage_plot_autosave_backup_')) keys.push(key);
                }
                if (keys.length > 3) {
                    keys.sort();
                    const toRemove = keys.slice(0, keys.length - 3);
                    toRemove.forEach(k => localStorage.removeItem(k));
                }
            } catch(e) {}
        }
        
        function sanitizeEvents(rawEvents) {
            if (!Array.isArray(rawEvents) || rawEvents.length === 0) {
                return [{ id: Date.now(), title: '新規イベント', setlist: [ { id: Date.now(), title: '新規曲', notes: 'イス：\n譜面台：', canvasJSON: {} } ], currentSongIndex: 0 }];
            }
            rawEvents.forEach(ev => {
                if (!Array.isArray(ev.setlist) || ev.setlist.length === 0) {
                    ev.setlist = [ { id: Date.now(), title: '新規曲', notes: 'イス：\n譜面台：', canvasJSON: {} } ];
                }
            });
            return rawEvents;
        }

        function checkAutoSaveOnLoad() {
            try {
                const savedData = localStorage.getItem('stage_plot_autosave');
                if (savedData) {
                    const data = JSON.parse(savedData);
                    if (data && (data.events || data.setlist)) {
                        openConfirmModal('自動保存データの復元', '前回の作業データ（自動保存）が見つかりました。\n復元して続きから始めますか？\n（キャンセルすると初期状態から始まります。前回データはバックアップされます）', function() {
                            if (data.version >= 3 && data.events) {
                                window.events = sanitizeEvents(data.events);
                                window.currentEventIndex = Math.min(Math.max(0, data.currentEventIndex || 0), window.events.length - 1);
                                window.setlist = window.events[window.currentEventIndex].setlist;
                                window.currentSongIndex = -1; switchSong(window.events[window.currentEventIndex].currentSongIndex || 0);
                            } else if (data.version === 2 && data.setlist) {
                                window.events = sanitizeEvents([{ id: Date.now(), title: 'イベント1', setlist: data.setlist, currentSongIndex: data.currentSongIndex || 0 }]);
                                window.currentEventIndex = 0; window.setlist = window.events[0].setlist; window.currentSongIndex = -1; switchSong(window.events[0].currentSongIndex || 0);
                            }
                            renderEventUI(); showToast('自動保存データを復元しました', 'success'); isAutoSaveEnabled = true;
                        }, function() {
                            backupLocalData('skip_restore'); isAutoSaveEnabled = true; triggerAutoSave();
                        });
                        return;
                    }
                }
            } catch (e) { console.error("Failed to restore autosave", e); }
            isAutoSaveEnabled = true;
        }
    </script>

    <!-- ========================================== -->
    <!-- Firebase リアルタイム共有・Google認証・履歴ログモジュール -->
    <!-- ========================================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, initializeAuth, inMemoryPersistence, browserLocalPersistence, GoogleAuthProvider, signInWithPopup, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, addDoc, collection, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const firebaseConfig = {
            apiKey: "AIzaSyDzHWwCI_MDh5qJDPJY4YcYR6sGyKI7cME",
            authDomain: "stage-plot26.firebaseapp.com",
            projectId: "stage-plot26",
            storageBucket: "stage-plot26.firebasestorage.app",
            messagingSenderId: "818529840234",
            appId: "1:818529840234:web:dfed9f20b1e21ac8932e13"
        };

        let app = null, auth = null, db = null, googleProvider = null;
        try {
            if (firebaseConfig && Object.keys(firebaseConfig).length > 0 && firebaseConfig.apiKey) {
                app = initializeApp(firebaseConfig);
                try {
                    auth = getAuth(app);
                } catch (authInitErr) {
                    auth = initializeAuth(app, { persistence: [browserLocalPersistence, inMemoryPersistence] });
                }
                db = getFirestore(app);
                googleProvider = new GoogleAuthProvider();
                googleProvider.setCustomParameters({ prompt: 'select_account' });
            }
        } catch (initErr) {
            console.error("Firebase Init Error:", initErr);
        }

        const CLIENT_SESSION_ID = (typeof crypto !== 'undefined' && crypto.randomUUID)
            ? crypto.randomUUID()
            : `client_${Date.now()}_${Math.random().toString(36).slice(2)}`;

        let unsubscribeSnapshot = null;
        let unsubscribeLogs = null;
        let unsubscribeVersions = null;
        let cloudSyncTimer = null;
        let autoVersionTimer = null;
        let pendingVersionSummary = '';

        window.isSharing = false;
        window.isRemoteSyncing = false;
        window.roomId = null;
        window.currentUser = null;
        window.roomLogs = [];
        window.roomVersions = [];

        function safeEscape(str) {
            if (typeof window.escapeHtml === 'function') return window.escapeHtml(str);
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
        }

        function formatFirebaseAuthError(err) {
            const code = err?.code || '';
            if (code === 'auth/unauthorized-domain') {
                const currentHost = window.location.hostname || '(ローカル・プレビュー画面)';
                return `現在のドメイン「${currentHost}」がFirebaseで許可されていません。HTMLファイルをダウンロードしてFirebase HostingやGitHub Pages等に公開するか、Firebaseコンソールの「Authentication ＞ 設定 ＞ 承認済みドメイン」にドメインを追加してください。`;
            }
            if (code === 'auth/operation-not-supported-in-this-environment') {
                return 'プレビュー画面またはローカルファイル（file://）直開きではGoogleログインが制限されています。ファイルをダウンロードしてWebサーバー（Firebase Hosting / GitHub Pages等）に配置するとログインできます。';
            }
            if (code === 'auth/popup-blocked') {
                return 'ブラウザによってログインのポップアップ画面がブロックされました。アドレスバーのポップアップ許可を有効にして再度お試しください。';
            }
            if (code === 'auth/configuration-not-found') {
                return 'Firebaseコンソール側で「Google」ログインプロバイダがまだ有効になっていません。Authentication ＞ ログイン方法 からGoogleを有効にしてください。';
            }
            return `Googleログインに失敗しました (${code || err?.message || '不明なエラー'})`;
        }

        // 認証状態の監視
        if (auth) {
            onAuthStateChanged(auth, (user) => {
                window.currentUser = user;
                updateAuthUI(user);
            }, (err) => {
                console.error("onAuthStateChanged error:", err);
            });
        }

        function updateAuthUI(user) {
            const btnLogin = document.getElementById('btn-google-login');
            const badge = document.getElementById('user-profile-badge');
            const avatar = document.getElementById('user-avatar');
            const displayName = document.getElementById('user-display-name');
            const shareStatus = document.getElementById('share-auth-status');
            const btnJoin = document.getElementById('btn-join-room');

            if (user) {
                if (btnLogin) btnLogin.classList.add('hidden');
                if (badge) {
                    badge.classList.remove('hidden');
                    badge.classList.add('flex');
                }
                if (avatar) {
                    avatar.src = user.photoURL || 'https://placehold.co/24x24/3b82f6/ffffff?text=G';
                }
                if (displayName) {
                    displayName.innerText = user.displayName || user.email || 'ユーザー';
                }
                if (shareStatus) {
                    shareStatus.innerHTML = `<span class="text-emerald-700 font-bold">✅ ログイン中:</span> ${safeEscape(user.displayName || user.email || 'Googleアカウント')}`;
                }
                if (btnJoin && !window.isSharing) {
                    btnJoin.innerText = '部屋に入る';
                }
            } else {
                if (btnLogin) btnLogin.classList.remove('hidden');
                if (badge) {
                    badge.classList.add('hidden');
                    badge.classList.remove('flex');
                }
                if (shareStatus) {
                    shareStatus.innerHTML = `<span class="text-amber-700 font-bold">⚠️ 未ログイン:</span> 入室時にGoogleログイン画面が開きます`;
                }
                if (btnJoin && !window.isSharing) {
                    btnJoin.innerText = 'Googleログインして入室';
                }
            }
        }

        function renderAuthErrorBox(errBox, err) {
            if (!errBox) return;
            const code = err?.code || '';
            if (code === 'auth/unauthorized-domain') {
                const currentHost = window.location.hostname || '';
                if (currentHost) {
                    errBox.innerHTML = `
                        <div class="font-bold mb-1">⚠️ この画面のドメインがFirebaseで未許可です</div>
                        <p class="mb-2">Firebaseコンソールの <b>「Authentication ＞ 設定 ＞ 承認済みドメイン」</b> に以下のドメインを追加してください：</p>
                        <div class="flex items-center gap-1.5 bg-white p-1.5 rounded border border-red-300">
                            <code class="flex-1 text-[11px] font-mono text-gray-800 truncate select-all">${safeEscape(currentHost)}</code>
                            <button type="button" onclick="copyCurrentDomain()" class="bg-red-600 hover:bg-red-700 text-white px-2 py-1 rounded text-[11px] font-bold shrink-0">📋 コピー</button>
                        </div>
                    `;
                } else {
                    errBox.innerText = 'ローカルファイル（file://）直開きではGoogleログインできません。Firebase HostingやGitHub Pages等に公開して開いてください。';
                }
            } else {
                errBox.innerText = formatFirebaseAuthError(err);
            }
            errBox.classList.remove('hidden');
        }

        window.loginWithGoogle = async function() {
            if (!auth || !googleProvider) {
                if (typeof window.showToast === 'function') window.showToast('Firebaseの初期化に失敗しています', 'error');
                return null;
            }
            const errBox = document.getElementById('share-error-box');
            if (errBox) { errBox.classList.add('hidden'); errBox.innerHTML = ''; }

            try {
                const result = await signInWithPopup(auth, googleProvider);
                if (typeof window.showToast === 'function') {
                    window.showToast(`${result.user.displayName || 'Googleアカウント'} でログインしました`, 'success');
                }
                return result.user;
            } catch (err) {
                console.warn('Google Login notice:', err?.code || err?.message);
                if (err?.code !== 'auth/popup-closed-by-user' && err?.code !== 'auth/cancelled-popup-request') {
                    // モーダルが閉じている状態でヘッダーから押された場合も案内が見えるようモーダルを開く
                    const shareModal = document.getElementById('share-modal');
                    if (shareModal && shareModal.classList.contains('hidden') && typeof window.openShareModal === 'function') {
                        window.openShareModal();
                    }
                    renderAuthErrorBox(errBox, err);
                    if (typeof window.showToast === 'function') {
                        window.showToast(formatFirebaseAuthError(err), 'error');
                    }
                }
                return null;
            }
        };

        window.logoutGoogle = async function() {
            if (!auth) return;
            try {
                if (window.isSharing && typeof window.leaveShareRoom === 'function') {
                    window.leaveShareRoom();
                }
                await signOut(auth);
                if (typeof window.showToast === 'function') window.showToast('ログアウトしました', 'info');
            } catch (err) {
                console.error('Logout Error:', err);
            }
        };

        window.stopSharing = function() {
            if (unsubscribeSnapshot) { unsubscribeSnapshot(); unsubscribeSnapshot = null; }
            if (unsubscribeLogs) { unsubscribeLogs(); unsubscribeLogs = null; }
            if (unsubscribeVersions) { unsubscribeVersions(); unsubscribeVersions = null; }
            if (cloudSyncTimer) { clearTimeout(cloudSyncTimer); cloudSyncTimer = null; }
            if (autoVersionTimer) { clearTimeout(autoVersionTimer); autoVersionTimer = null; }
            window.isRemoteSyncing = false;
        };

        window.startSharing = async function(roomId) {
            if (!auth || !db) {
                if (typeof window.showToast === 'function') window.showToast("Firebaseの初期化が完了していません。", "error");
                return;
            }
            try {
                let user = auth.currentUser;
                if (!user) {
                    user = await window.loginWithGoogle();
                    if (!user) return;
                }

                if (typeof window.closeShareModal === 'function') window.closeShareModal();

                window.stopSharing();
                const safeRoomId = String(roomId).replace(/\//g, '_');
                const appId = typeof __app_id !== 'undefined' ? __app_id : 'stage-plot-app';
                const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'rooms', safeRoomId);
                
                window.isSharing = true;
                window.roomId = safeRoomId;
                
                const indicator = document.getElementById('autosave-indicator');
                if (indicator) {
                    indicator.innerText = `🤝 共有中: ${safeRoomId}`;
                    indicator.className = 'text-xs font-medium ml-2 text-orange-600';
                }
                if (typeof window.updateHistoryDrawerVisibility === 'function') {
                    window.updateHistoryDrawerVisibility();
                }
                if (typeof window.showToast === 'function') {
                    window.showToast(`部屋「${safeRoomId}」に接続しました！`, 'success');
                }

                let isFirstSnapshot = true;

                // 1. 部屋データのリアルタイム購読
                unsubscribeSnapshot = onSnapshot(docRef, (snapshot) => {
                    try {
                        if (!snapshot.exists()) {
                            if (isFirstSnapshot) {
                                isFirstSnapshot = false;
                                window.syncToCloud(true);
                                window.recordActivityLog('入室・ルーム作成', '新しい共有ルームを作成しました');
                                window.saveVersionSnapshot('ルーム作成時の初期状態', true);
                            }
                            return;
                        }
                        if (isFirstSnapshot) {
                            isFirstSnapshot = false;
                            window.recordActivityLog('入室', '共有ルームに参加しました');
                        }
                        const data = snapshot.data();
                        if (!data || data.updatedBy === CLIENT_SESSION_ID) return; 

                        window.isRemoteSyncing = true; 
                        
                        if (data.events && Array.isArray(data.events) && data.events.length > 0 && window.canvas) {
                            window.events = data.events;
                            
                            window.currentEventIndex = Math.min(window.currentEventIndex, window.events.length - 1);
                            if (!window.events[window.currentEventIndex].setlist) window.events[window.currentEventIndex].setlist = [];
                            window.setlist = window.events[window.currentEventIndex].setlist;
                            window.currentSongIndex = Math.min(window.currentSongIndex, Math.max(0, window.setlist.length - 1));
                            
                            if (window.setlist[window.currentSongIndex]) {
                                document.getElementById('sheet-title').innerText = window.setlist[window.currentSongIndex].title || '無題の曲';
                                document.getElementById('left-notes').innerText = window.setlist[window.currentSongIndex].notes || '';
                                
                                window.canvas.loadFromJSON(window.setlist[window.currentSongIndex].canvasJSON || {}, function() {
                                    window.canvas.setZoom(window.currentViewScale);
                                    window.canvas.renderAll();
                                    if (typeof window.updateAutoSummary === 'function') window.updateAutoSummary();
                                    if (typeof window.renderSetlistUI === 'function') window.renderSetlistUI();
                                    if (typeof window.renderEventUI === 'function') window.renderEventUI();
                                    window.isRemoteSyncing = false; 
                                });
                            } else {
                                window.isRemoteSyncing = false;
                            }
                        } else {
                            window.isRemoteSyncing = false;
                        }
                    } catch (err) {
                        console.error("Snapshot apply error:", err);
                        window.isRemoteSyncing = false;
                    }
                }, (err) => {
                    console.error("Snapshot error:", err);
                    window.isRemoteSyncing = false;
                    if (typeof window.showToast === 'function') {
                        window.showToast(`通信エラー (${err.code || 'Firestoreルールを確認してください'})`, "error");
                    }
                });

                // 2. 編集ログのリアルタイム購読
                const logsColRef = collection(db, 'artifacts', appId, 'public', 'data', 'room_logs');
                unsubscribeLogs = onSnapshot(logsColRef, (querySnap) => {
                    const items = [];
                    querySnap.forEach(d => {
                        const val = d.data();
                        if (val && val.roomId === safeRoomId) {
                            items.push({ id: d.id, ...val });
                        }
                    });
                    items.sort((a, b) => (b.timestampMs || 0) - (a.timestampMs || 0));
                    window.roomLogs = items.slice(0, 80);
                    if (typeof window.renderActivityLogsUI === 'function') window.renderActivityLogsUI();
                }, (err) => {
                    console.error("Logs snapshot error:", err);
                });

                // 3. バージョン履歴のリアルタイム購読
                const versionsColRef = collection(db, 'artifacts', appId, 'public', 'data', 'room_versions');
                unsubscribeVersions = onSnapshot(versionsColRef, (querySnap) => {
                    const items = [];
                    querySnap.forEach(d => {
                        const val = d.data();
                        if (val && val.roomId === safeRoomId) {
                            items.push({ id: d.id, ...val });
                        }
                    });
                    items.sort((a, b) => (b.timestampMs || 0) - (a.timestampMs || 0));
                    window.roomVersions = items.slice(0, 40);
                    if (typeof window.renderVersionHistoryUI === 'function') window.renderVersionHistoryUI();
                }, (err) => {
                    console.error("Versions snapshot error:", err);
                });

            } catch (e) {
                console.error("Share error:", e);
                window.isRemoteSyncing = false;
                if (typeof window.showToast === 'function') {
                    window.showToast("共有の開始に失敗しました。", "error");
                }
            }
        };

        // 操作ログの書き込み
        window.recordActivityLog = function(action, detail) {
            if (!window.isSharing || window.isRemoteSyncing || !auth?.currentUser || !db || !window.roomId) return;
            const user = auth.currentUser;
            const evList = window.events || [];
            const evIdx = window.currentEventIndex || 0;
            const sList = window.setlist || [];
            const sIdx = window.currentSongIndex || 0;

            const evTitle = evList[evIdx] ? evList[evIdx].title : '';
            const songTitle = sList[sIdx] ? sList[sIdx].title : '';
            const locationTag = evTitle ? `${evTitle} / ${sIdx + 1}. ${songTitle}` : '';

            const appId = typeof __app_id !== 'undefined' ? __app_id : 'stage-plot-app';
            const logsColRef = collection(db, 'artifacts', appId, 'public', 'data', 'room_logs');

            addDoc(logsColRef, {
                roomId: window.roomId,
                uid: user.uid,
                userName: user.displayName || user.email || 'メンバー',
                userPhoto: user.photoURL || '',
                location: locationTag,
                action: action,
                detail: detail,
                timestamp: new Date().toISOString(),
                timestampMs: Date.now()
            }).catch(err => console.error("Log write error:", err));

            // 編集が一段落したら（4秒後）自動でバージョン履歴にもスナップショットを残す
            pendingVersionSummary = `${action}: ${detail}`;
            clearTimeout(autoVersionTimer);
            autoVersionTimer = setTimeout(() => {
                window.saveVersionSnapshot(pendingVersionSummary, true);
            }, 4000);
        };

        // バージョン履歴（スナップショット）の保存
        window.saveVersionSnapshot = async function(summaryText = '自動保存バージョン', isAuto = false) {
            if (!window.isSharing || window.isRemoteSyncing || !auth?.currentUser || !db || !window.roomId) return;
            const user = auth.currentUser;
            if (typeof window.syncCurrentSong === 'function') window.syncCurrentSong();

            const serializedEvents = JSON.stringify(window.events || []);
            if (serializedEvents.length > 900000) {
                if (!isAuto && typeof window.showToast === 'function') {
                    window.showToast('データサイズが大きすぎるためバージョン保存をスキップしました', 'error');
                }
                return;
            }

            const appId = typeof __app_id !== 'undefined' ? __app_id : 'stage-plot-app';
            const versionsColRef = collection(db, 'artifacts', appId, 'public', 'data', 'room_versions');

            try {
                await addDoc(versionsColRef, {
                    roomId: window.roomId,
                    uid: user.uid,
                    userName: user.displayName || user.email || 'メンバー',
                    userPhoto: user.photoURL || '',
                    summary: summaryText,
                    isAuto: isAuto,
                    eventsJSON: serializedEvents,
                    timestamp: new Date().toISOString(),
                    timestampMs: Date.now()
                });
                if (!isAuto && typeof window.showToast === 'function') {
                    window.showToast(`バージョン「${summaryText}」を保存しました`, 'success');
                }
            } catch (err) {
                console.error("Version save error:", err);
                if (!isAuto && typeof window.showToast === 'function') {
                    window.showToast('バージョンの保存に失敗しました', 'error');
                }
            }
        };

        // 過去のバージョンへの復元
        window.restoreVersionById = function(versionId) {
            const target = (window.roomVersions || []).find(v => v.id === versionId);
            if (!target || !target.eventsJSON) return;

            const timeLabel = typeof window.formatLogTime === 'function' ? window.formatLogTime(target.timestampMs) : '';
            window.openConfirmModal(
                '過去のバージョンに復元',
                `${timeLabel}（${target.userName}）のバージョン「${target.summary}」に戻しますか？\n※復元前の現在の状態も履歴に自動バックアップされます。`,
                async function() {
                    try {
                        await window.saveVersionSnapshot('復元前の自動バックアップ', true);

                        const restoredEvents = JSON.parse(target.eventsJSON);
                        if (!Array.isArray(restoredEvents) || restoredEvents.length === 0) {
                            throw new Error('Invalid version data');
                        }

                        window.isRemoteSyncing = true;
                        window.events = typeof window.sanitizeEvents === 'function' ? window.sanitizeEvents(restoredEvents) : restoredEvents;
                        window.currentEventIndex = Math.min(window.currentEventIndex, window.events.length - 1);
                        window.setlist = window.events[window.currentEventIndex].setlist;
                        window.currentSongIndex = Math.min(window.currentSongIndex, Math.max(0, window.setlist.length - 1));

                        const song = window.setlist[window.currentSongIndex];
                        document.getElementById('sheet-title').innerText = song.title || '無題の曲';
                        document.getElementById('left-notes').innerText = song.notes || '';

                        window.canvas.loadFromJSON(song.canvasJSON || {}, function() {
                            window.canvas.setZoom(window.currentViewScale);
                            if (typeof window.setDrawMode === 'function') window.setDrawMode('select');
                            window.canvas.renderAll();
                            window.isRemoteSyncing = false;

                            window.historyStack = [];
                            window.historyIndex = -1;
                            if (typeof window.saveHistory === 'function') window.saveHistory();
                            if (typeof window.updateAutoSummary === 'function') window.updateAutoSummary();
                            if (typeof window.renderSetlistUI === 'function') window.renderSetlistUI();
                            if (typeof window.renderEventUI === 'function') window.renderEventUI();

                            window.syncToCloud(true);
                            window.recordActivityLog('バージョン復元', `${timeLabel}（${target.userName}）の版へ復元`);
                            if (typeof window.closeHistoryDrawer === 'function') window.closeHistoryDrawer();
                            if (typeof window.showToast === 'function') window.showToast('過去のバージョンに復元しました！', 'success');
                        });
                    } catch (err) {
                        console.error('Restore version error:', err);
                        window.isRemoteSyncing = false;
                        if (typeof window.showToast === 'function') window.showToast('バージョンの復元に失敗しました', 'error');
                    }
                }
            );
        };

        window.syncToCloud = function(immediate = false) {
            if (!window.isSharing || window.isRemoteSyncing || !auth?.currentUser || !db || !window.roomId) return;

            const executeUpload = () => {
                if (!window.isSharing || window.isRemoteSyncing || !auth?.currentUser) return;
                
                if (typeof window.syncCurrentSong === 'function') window.syncCurrentSong();

                const sanitizedEvents = JSON.parse(JSON.stringify(window.events || []));
                
                const payload = {
                    events: sanitizedEvents,
                    currentEventIndex: window.currentEventIndex || 0,
                    updatedBy: CLIENT_SESSION_ID,
                    updatedByName: auth.currentUser.displayName || auth.currentUser.email || 'メンバー',
                    updatedAt: new Date().toISOString()
                };
                
                const appId = typeof __app_id !== 'undefined' ? __app_id : 'stage-plot-app';
                const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'rooms', window.roomId);
                
                setDoc(docRef, payload).catch(e => {
                    console.error("Sync error:", e);
                    if (typeof window.showToast === 'function') {
                        window.showToast(`共有データの送信に失敗しました (${e.code || '通信エラー'})`, "error");
                    }
                });
            };

            clearTimeout(cloudSyncTimer);
            if (immediate) {
                executeUpload();
            } else {
                cloudSyncTimer = setTimeout(executeUpload, 1000);
            }
        };
    </script>

</body></html>
