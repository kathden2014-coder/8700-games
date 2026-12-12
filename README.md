# 8700-games
The game have a lot of game for waiting you for playing, choose any game, and start your fun game.
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>8700 百款小遊戲 (100 Games)</title>
  <style>
    * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; user-select: none; }
    body { margin: 0; background-color: #f4f6f9; color: #333; transition: background 0.5s; }
    header { background: #1e272e; color: #fff; text-align: center; padding: 30px 15px; }
    header h1 { margin: 0; font-size: 2rem; cursor: pointer; }
    header p { color: #d2dae2; margin: 8px 0 20px; }
    .controls { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; max-width: 800px; margin: 0 auto; }
    input[type="text"] { padding: 10px 15px; border-radius: 20px; border: none; width: 250px; font-size: 1rem; user-select: text; }
    .random-btn { background: #ff4757; color: #fff; border: none; padding: 10px 20px; border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 1rem; }
    .categories { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin: 20px auto; max-width: 1050px; padding: 0 15px; }
    .cat-btn { background: #fff; border: 1px solid #ddd; padding: 6px 14px; border-radius: 15px; cursor: pointer; font-size: 0.85rem; }
    .cat-btn.active { background: #4f46e5; color: #fff; border-color: #4f46e5; }
    #lobby { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 15px; max-width: 1200px; margin: 20px auto 60px; padding: 0 20px; }
    .card { background: #fff; border-radius: 14px; padding: 16px; text-align: center; box-shadow: 0 4px 10px rgba(0,0,0,0.05); transition: 0.2s; cursor: pointer; display: flex; flex-direction: column; justify-content: space-between; border: 2px solid transparent; }
    .card:hover { transform: translateY(-4px); border-color: #4f46e5; }
    .card .icon { font-size: 2.4rem; margin-bottom: 6px; }
    .card .tag { display: inline-block; background: #eef2ff; color: #4f46e5; font-size: 0.75rem; padding: 2px 8px; border-radius: 8px; margin-bottom: 6px; font-weight: bold; }
    .card h3 { margin: 4px 0; font-size: 1rem; }
    #play-view { display: none; justify-content: center; align-items: center; padding: 25px 15px; }
    .box { background: #fff; width: 100%; max-width: 500px; padding: 28px; border-radius: 20px; box-shadow: 0 8px 25px rgba(0,0,0,0.08); text-align: center; position: relative; }
    .back-btn { position: absolute; top: 18px; left: 18px; background: #eee; border: none; padding: 8px 14px; border-radius: 8px; cursor: pointer; font-weight: bold; color: #333; font-size: 0.9rem; }
    .icon-lg { font-size: 3.2rem; margin-top: 25px; }
    #game-area { margin-top: 18px; min-height: 230px; display: flex; flex-direction: column; justify-content: center; align-items: center; }
    .btn { background: #4f46e5; color: #fff; border: none; padding: 12px 24px; font-size: 1rem; border-radius: 12px; cursor: pointer; font-weight: bold; margin: 6px; }
    .big-circle { width: 160px; height: 160px; border-radius: 50%; background: #ff4757; color: #fff; font-size: 1.3rem; font-weight: bold; border: none; cursor: pointer; box-shadow: 0 8px 0 #c0392b; }
    .big-circle:active { transform: translateY(5px); box-shadow: 0 3px 0 #c0392b; }
    .bar { width: 100%; height: 34px; background: #e0e0e0; border-radius: 17px; position: relative; overflow: hidden; border: 2px solid #333; margin: 20px 0; }
    .zone { position: absolute; left: 42%; width: 16%; height: 100%; background: #2ed573; }
    .cursor { position: absolute; left: 0%; width: 4%; height: 100%; background: #ff4757; }
    .grid-5 { display: grid; grid-template-columns: repeat(5, 48px); gap: 8px; margin: 12px auto; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 75px); gap: 10px; margin: 12px auto; }
    .grid-4 { display: grid; grid-template-columns: repeat(4, 60px); gap: 8px; margin: 12px auto; }
    .cell { width: 48px; height: 48px; border-radius: 8px; cursor: pointer; }
    .mole-hole { width: 75px; height: 75px; background: #dfe4ea; border-radius: 14px; font-size: 2rem; display: flex; align-items: center; justify-content: center; cursor: pointer; }
    .mem-card { width: 60px; height: 60px; background: #4f46e5; color: #fff; border-radius: 10px; font-size: 1.6rem; display: flex; align-items: center; justify-content: center; cursor: pointer; }
    .mem-card.open { background: #f1f2f6; color: #333; border: 2px solid #4f46e5; }
    canvas { background: #1e272e; border-radius: 12px; max-width: 100%; touch-action: none; }
  </style>
</head>
<body>

  <header>
    <h1 id="mainTitle">🕹️ 8700 百款小遊戲</h1>
    <p id="game-count">載入中...</p>
    <div class="controls" id="lobby-controls">
      <input type="text" id="searchInput" placeholder="搜尋 100 款遊戲..." oninput="renderGames()">
      <button class="random-btn" onclick="playRandom()">🎲 隨機抽一款玩</button>
    </div>
  </header>

  <div id="lobby-view">
    <div class="categories" id="categoryBar">
      <button class="cat-btn active" onclick="filterCat('全部', this)">全部 (100)</button>
      <button class="cat-btn" onclick="filterCat('手速點擊', this)">⚡ 手速點擊</button>
      <button class="cat-btn" onclick="filterCat('抓準時機', this)">🎯 抓準時機</button>
      <button class="cat-btn" onclick="filterCat('閃避生存', this)">🛸 閃避生存</button>
      <button class="cat-btn" onclick="filterCat('眼力錯覺', this)">🧠 眼力錯覺</button>
      <button class="cat-btn" onclick="filterCat('物理平衡', this)">⚖️ 物理平衡</button>
      <button class="cat-btn" onclick="filterCat('台灣美食', this)">🍜 台灣美食</button>
      <button class="cat-btn" onclick="filterCat('坑爹整人', this)">😈 坑爹整人</button>
      <button class="cat-btn" onclick="filterCat('運氣隨機', this)">🎲 運氣隨機</button>
      <button class="cat-btn" onclick="filterCat('益智解謎', this)">🧩 益智解謎</button>
      <button class="cat-btn" onclick="filterCat('街機動作', this)">⚔️ 街機動作</button>
    </div>
    <div id="lobby"></div>
  </div>

  <div id="play-view">
    <div class="box">
      <button class="back-btn" onclick="backToLobby()">← 回百款大廳</button>
      <div class="icon-lg" id="g-icon">🎮</div>
      <span class="tag" id="g-cat">分類</span>
      <h2 id="g-title" style="margin:8px 0 5px;">遊戲載入中</h2>
      <div id="game-area"></div>
    </div>
  </div>

  <script>
    // 10 大分類 × 10 款 = 100 款遊戲，精準對應 20 種不同玩法引擎！
    const rawCategories = [
      { cat: "手速點擊", icon: "⚡", items: [
        ["搶演唱會門票", "click"], ["瘋狂搖珍珠奶茶", "shake"], ["打地鼠(老闆視察版)", "mole"], ["捏泡泡紙減壓", "pop"], ["狂按電梯關門鍵", "click"],
        ["幫手機手搖充電", "hold"], ["快手削鉛筆", "click"], ["極限拔河大賽", "tug"], ["蚊子拍拍樂", "mole"], ["氣球吹爆挑戰", "balloon"]
      ]},
      { cat: "抓準時機", icon: "🎯", items: [
        ["土耳其冰淇淋搶奪戰", "react"], ["捷運關門最後衝刺", "timing"], ["完美煎荷包蛋", "hold"], ["截圖抓拍眨眼瞬間", "timing"], ["高鐵站準點停車", "hold"],
        ["切水果完美對半", "timing"], ["倒醬油不滴出來", "hold"], ["烤肉翻面大師", "timing"], ["打水漂之王", "timing"], ["夜市套圈圈", "timing"]
      ]},
      { cat: "閃避生存", icon: "🛸", items: [
        ["隕石閃避生存", "dodge"], ["公車急煞站穩挑戰", "balance"], ["躲避下雨天濺水花", "react"], ["公司摸魚防老闆抓包", "react"], ["騎機車閃避三寶", "dodge"],
        ["期末考躲老師視線", "hold"], ["夜市人潮穿梭", "dodge"], ["接住掉落的手機", "catch"], ["躲避鴿子空襲", "dodge"], ["颱風天逆風撐傘", "balance"]
      ]},
      { cat: "眼力錯覺", icon: "🧠", items: [
        ["像素級找不同", "eye"], ["瞬間記憶珍珠數量", "flash"], ["64格色弱大考驗", "eye"], ["誰偷吃了布丁", "rps"], ["真假滑鼠游標", "pop"],
        ["倒著念文字測驗", "math"], ["動態視力測數字", "flash"], ["左右手反應辨位", "react"], ["盲測拉直線長度", "hold"], ["盲測10秒鐘", "blind10"]
      ]},
      { cat: "物理平衡", icon: "⚖️", items: [
        ["摩天大樓疊疊樂", "timing"], ["端火鍋走獨木橋", "balance"], ["行李箱塞爆大師", "pop"], ["夜市撈金魚紙網", "hold"], ["推硬幣過懸崖", "hold"],
        ["吸管插飲料封口膜", "timing"], ["冰淇淋挖球高塔", "catch"], ["走鋼索的貓咪", "balance"], ["彈珠台高分彈射", "luck"], ["保齡球全倒挑戰", "timing"]
      ]},
      { cat: "台灣美食", icon: "🍜", items: [
        ["大腸包小腸組裝工", "seq"], ["翻滾吧雞蛋糕", "mole"], ["完美控肉飯肥瘦比", "timing"], ["超商結帳員模擬器", "math"], ["幫魯肉飯淋滷汁", "hold"],
        ["臭豆腐炸酥度控制", "blind10"], ["芒果冰堆山大賽", "catch"], ["咖啡拉花大師", "seq"], ["夾娃娃機保夾測試", "timing"], ["自助餐夾菜算錢", "math"]
      ]},
      { cat: "坑爹整人", icon: "😈", items: [
        ["不要按那個紅按鈕", "dontpress"], ["會逃跑的確定按鈕", "troll"], ["反向操作迷宮", "reverse"], ["假裝當機的進度條", "click"], ["彈簧音量調整條", "troll"],
        ["密碼設定地獄", "seq"], ["關不掉的早起鬧鐘", "math"], ["永遠插反的USB", "luck"], ["尋找真跳過廣告X", "eye"], ["30秒耐心大考驗", "blind10"]
      ]},
      { cat: "運氣隨機", icon: "🎲", items: [
        ["水槍俄羅斯輪盤", "roulette"], ["抽鬼牌心理戰", "luck"], ["發財刮刮樂模擬器", "pop"], ["海盜桶插劍挑戰", "roulette"], ["猜拳五連勝之王", "rps"],
        ["神秘扭蛋機轉轉樂", "luck"], ["123木頭人紅綠燈", "react"], ["今晚吃什麼大轉盤", "luck"], ["骰子吹牛比大小", "rps"], ["拆炸彈剪電線", "luck"]
      ]},
      { cat: "益智解謎", icon: "🧩", items: [
        ["2048數字合成快算", "math"], ["一筆畫順序點擊", "seq"], ["停車場數字推理", "guess"], ["成語數字快算王", "math"], ["30秒心算大挑戰", "math"],
        ["左右腦邏輯快問", "reverse"], ["順序記憶亮燈考驗", "seq"], ["井字對決心理戰", "rps"], ["記憶翻牌配對", "memory"], ["1A2B密碼鎖推理", "guess"]
      ]},
      { cat: "街機動作", icon: "⚔️", items: [
        ["社畜跳過加班單", "jump"], ["經典接球反彈樂", "catch"], ["極速閃避貪食蛇", "dodge"], ["小鳥穿水管挑戰", "jump"], ["太空侵略者打靶", "mole"],
        ["水果忍者切切樂", "pop"], ["極限反應對決", "react"], ["忍者飛鏢射靶心", "timing"], ["高爾夫力道推桿", "hold"], ["池塘接魚大作戰", "catch"]
      ]}
    ];

    const gamesList = [];
    let idCounter = 1;
    rawCategories.forEach(g => g.items.forEach(([title, type]) => {
      gamesList.push({ id: idCounter++, title, cat: g.cat, type, icon: g.icon });
    }));
    gamesList.push(
      { id: 101, title: "【隱藏關】會逃跑的魔王按鈕", cat: "隱藏", type: "troll", icon: "👁️", secret: true },
      { id: 102, title: "【極限隱藏】0.01秒神之領域", cat: "隱藏", type: "timing", icon: "👑", secret: true }
    );

    let currentCat = '全部', secretUnlocked = false, titleClicks = 0, activeTimer = null, activeAnim = null;

    document.getElementById('mainTitle').onclick = () => {
      if (++titleClicks === 7 && !secretUnlocked) {
        secretUnlocked = true;
        alert('🔓 警告！隱藏版關卡已解鎖！');
        document.body.style.backgroundColor = '#1e1e2f';

