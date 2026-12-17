---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://emily20061011.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://emily20061011.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/emily20061011/20261217
📝 **HackMD 筆記**：https://hackmd.io/@Liyiting/SkEi0WbbXg
:::

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/17 14:48:20

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】驗收「當我開啟網頁，應該看到小鎮、電玩店招牌和主角」沒有通過：實際看到
【目前的程式】（index.html）
'''
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>角色闖關測驗</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<!-- 老師已寫好：載入本機的 p5.js 與你的 sketch.js（不用改這個檔案） -->
<script src="lib/p5.min.js"></script>
<script src="sketch.js"></script>
</body>
</html>

'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 15:01:24

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個書店，進入之後，可以有簡單的加減乘除數學題
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂，多邊形方塊與圓形屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子，帶著一隻貓一隻豬一隻狗一隻河馬一隻長頸鹿，背著粉紅色背包；遊戲在 game/index.html，樹ˇ學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪，主角就會走到哪，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮：電玩店與書店</title>
  <style>
    /* 讓整個網頁全螢幕且不出現捲軸 */
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    html, body { width: 100%; height: 100%; overflow: hidden; background: #1a1a2e; font-family: "Noto Sans TC", system-ui, sans-serif; }

    /* 3D 畫布容器 */
    #scene-container { position: fixed; inset: 0; width: 100%; height: 100%; }

    /* 進出門時的黑幕轉場 */
    #fade-overlay {
      position: fixed; inset: 0; background: #000; opacity: 0; pointer-events: none;
      transition: opacity 0.35s ease; z-index: 20;
    }
    #fade-overlay.active { opacity: 1; pointer-events: auto; }

    /* 內嵌遊戲 / 書店的桌機全螢幕 iframe */
    #app-iframe {
      position: fixed; inset: 0; width: 100%; height: 100%; border: none;
      display: none; z-index: 30; background: #111;
    }
    #app-iframe.open { display: block; }

    /* 關閉按鈕（方便從書店或遊戲隨時返回小鎮） */
    #close-app-btn {
      position: fixed; top: 16px; right: 16px; z-index: 40;
      display: none; padding: 10px 16px; border: none; border-radius: 999px;
      background: rgba(20, 20, 35, 0.88); color: #fff; font-size: 15px; font-weight: bold;
      cursor: pointer; box-shadow: 0 4px 14px rgba(0,0,0,0.4);
    }
    #close-app-btn.visible { display: block; }

    /* 過關橫幅：畫面上方中央 */
    #clear-banner {
      position: fixed; top: 24px; left: 50%; transform: translateX(-50%) translateY(-120px);
      z-index: 25; padding: 14px 28px; border-radius: 16px;
      background: linear-gradient(135deg, #ff2a85, #7b2cbf); color: #fff;
      font-size: 20px; font-weight: 800; letter-spacing: 1px;
      box-shadow: 0 8px 24px rgba(255, 42, 133, 0.45);
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none; white-space: nowrap;
    }
    #clear-banner.show { transform: translateX(-50%) translateY(0); }

    /* 提示文字：桌機在下方中央 */
    #prompt-text {
      position: fixed; bottom: 28px; left: 50%; transform: translateX(-50%);
      z-index: 15; padding: 10px 22px; border-radius: 999px;
      background: rgba(15, 15, 28, 0.82); color: #fff; font-size: 16px; font-weight: 600;
      border: 1px solid rgba(255,255,255,0.2); backdrop-filter: blur(6px);
      display: none; pointer-events: none; white-space: nowrap;
    }

    /* 手機虛擬控制區（預設隱藏，觸控裝置或小螢幕顯示） */
    #mobile-controls { display: none; position: fixed; inset: 0; pointer-events: none; z-index: 18; }
    .dpad {
      position: fixed; left: 22px; bottom: 22px;
      width: 144px; height: 144px; pointer-events: auto;
      display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(3, 1fr); gap: 6px;
    }
    .pad-btn {
      border: 1px solid rgba(255,255,255,0.3); border-radius: 12px;
      background: rgba(25, 25, 45, 0.72); color: #fff; font-size: 20px; font-weight: bold;
      display: flex; align-items: center; justify-content: center; touch-action: none;
    }
    .pad-btn:active { background: rgba(255, 42, 133, 0.85); transform: scale(0.95); }
    #btn-e {
      position: fixed; right: 26px; bottom: 34px;
      width: 74px; height: 74px; border-radius: 50%; pointer-events: auto;
      border: 2px solid #ff70b8; background: rgba(255, 42, 133, 0.85);
      color: #fff; font-size: 24px; font-weight: 900;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 6px 18px rgba(255, 42, 133, 0.45); touch-action: none;
    }

    /* 偵測為觸控螢幕或窄螢幕時，改為手機版面 */
    @media (hover: none) and (pointer: coarse), (max-width: 768px) {
      #mobile-controls { display: block; }
      #prompt-text { top: 20px; bottom: auto; font-size: 15px; }
    }
  </style>
</head>
<body>
  <div id="scene-container"></div>
  <div id="fade-overlay"></div>
  <div id="clear-banner"></div>
  <div id="prompt-text"></div>

  <iframe id="app-iframe" title="小鎮商店畫面"></iframe>
  <button id="close-app-btn" type="button">✕ 回到小鎮</button>

  <!-- 手機版左下方向鍵 + 右下圓形 E 鍵 -->
  <div id="mobile-controls">
    <div class="dpad">
      <div></div>
      <button class="pad-btn" id="btn-up" type="button">↑</button>
      <div></div>
      <button class="pad-btn" id="btn-left" type="button">←</button>
      <div></div>
      <button class="pad-btn" id="btn-right" type="button">→</button>
      <div></div>
      <button class="pad-btn" id="btn-down" type="button">↓</button>
      <div></div>
    </div>
    <button id="btn-e" type="button">E</button>
  </div>

  <script type="module">
    import * as THREE from './lib/three.module.js';

    // ==================== 1. 基本場景、相機與渲染器 ====================
    const container = document.getElementById('scene-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x9bd6ff); // 天空藍
    scene.fog = new THREE.Fog(0x9bd6ff, 35, 85); // 遠景薄霧增加立體感

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 150);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與方向光（影子）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfff5e4, 1.1);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(1024, 1024);
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 80;
    const d = 26;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // ==================== 2. 40x40 草地與十字道路 ====================
    const TOWN_HALF = 20; // 40x40 地圖範圍為 [-20, 20]
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x67c258, roughness: 0.9 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 十字道路（寬度各 5 公尺，略高於草地 0.02 避免 z-fighting）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x454954, roughness: 0.85 });
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5, 0.04, 40), roadMat);
    roadNS.position.set(0, 0.02, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.04, 5), roadMat);
    roadEW.position.set(0, 0.02, 0);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
    for (let z = -18; z <= 18; z += 4) {
      if (Math.abs(z) < 3) continue;
      const dash = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.05, 1.6), lineMat);
      dash.position.set(0, 0.025, z);
      scene.add(dash);
    }
    for (let x = -18; x <= 18; x += 4) {
      if (Math.abs(x) < 3) continue;
      const dash = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.05, 0.18), lineMat);
      dash.position.set(x, 0.025, 0);
      scene.add(dash);
    }

    // ==================== 3. 製作招牌紋理（CanvasTexture） ====================
    function makeSignTexture(mainText, subText, bgColor, textColor, borderColor) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillStyle = textColor;
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 18;
      ctx.font = 'bold 54px "Noto Sans TC", sans-serif';
      ctx.fillText(mainText, canvas.width / 2, 58);

      ctx.shadowBlur = 6;
      ctx.font = 'bold 30px "Noto Sans TC", sans-serif';
      ctx.fillText(subText, canvas.width / 2, 120);

      const tex = new THREE.CanvasTexture(canvas);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    // ==================== 4. 4 棟房子（含深紫色電玩店與書店） ====================
    const colliders = [];
    let arcadeDoor = null;
    let arcadeDoorPivot = null;
    let arcadeDoorPos = new THREE.Vector3();
    let bookshopDoorPos = new THREE.Vector3();

    function addColliderFromBox(cx, cz, w, d) {
      colliders.push({
        minX: cx - w / 2,
        maxX: cx + w / 2,
        minZ: cz - d / 2,
        maxZ: cz + d / 2,
      });
    }

    // 【1】電玩店：深紫色大房子（左上象限，門朝 +Z 道路）
    {
      const cx = -9, cz = -9, w = 7.5, h = 4.2, d = 6.5;
      const group = new THREE.Group();
      group.position.set(cx, 0, cz);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: 0x3a1366, roughness: 0.6 })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(5.6, 2.6, 4),
        new THREE.MeshStandardMaterial({ color: 0x240b42, roughness: 0.7 })
      );
      roof.position.y = h + 1.3;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 屋頂招牌：霓虹粉紅字「GAME 電玩店」
      const signTex = makeSignTexture('GAME 電玩店', 'ARCADE', '#17052b', '#ff4fd8', '#ff4fd8');
      const sign = new THREE.Mesh(
        new THREE.BoxGeometry(5.2, 1.5, 0.25),
        new THREE.MeshStandardMaterial({
          map: signTex,
          emissive: 0xffffff,
          emissiveMap: signTex,
          emissiveIntensity: 0.45,
        })
      );
      sign.position.set(0, h + 0.9, d / 2 - 0.3);
      group.add(sign);

      // 會繞著門邊轉動的門（樞紐放在門框左側）
      const doorW = 1.5, doorH = 2.4;
      arcadeDoorPivot = new THREE.Group();
      arcadeDoorPivot.position.set(-doorW / 2, 0, d / 2 + 0.04);

      arcadeDoor = new THREE.Mesh(
        new THREE.BoxGeometry(doorW, doorH, 0.16),
        new THREE.MeshStandardMaterial({ color: 0xff2a85, metalness: 0.2, roughness: 0.4 })
      );
      arcadeDoor.position.set(doorW / 2, doorH / 2, 0);
      arcadeDoor.castShadow = true;
      arcadeDoorPivot.add(arcadeDoor);
      group.add(arcadeDoorPivot);

      scene.add(group);
      addColliderFromBox(cx, cz, w, d);
      arcadeDoorPos.set(cx, 0, cz + d / 2 + 0.9);
    }

    // 【2】書店：暖木色房子（右上象限，多邊形方塊＋圓形屋頂，內含加減乘除數學題）
    {
      const cx = 9, cz = -8.5, w = 6.5, h = 3.6, d = 5.8;
      const group = new THREE.Group();
      group.position.set(cx, 0, cz);

      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(4.2, 4.4, h, 6),
        new THREE.MeshStandardMaterial({ color: 0xc98a4b, roughness: 0.75 })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(4.5, 24, 14, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: 0x2e7d5b, roughness: 0.65 })
      );
      roof.position.y = h;
      group.add(roof);

      const signTex = makeSignTexture('小鎮書店', 'MATH & BOOKS', '#26382f', '#ffe58f', '#95de64');
      const sign = new THREE.Mesh(
        new THREE.BoxGeometry(4.4, 1.2, 0.2),
        new THREE.MeshStandardMaterial({ map: signTex })
      );
      sign.position.set(0, h + 1.1, 3.2);
      group.add(sign);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.4, 2.2, 0.16),
        new THREE.MeshStandardMaterial({ color: 0x5c3317 })
      );
      door.position.set(0, 1.1, 3.72);
      group.add(door);

      scene.add(group);
      addColliderFromBox(cx, cz, w, d);
      bookshopDoorPos.set(cx, 0, cz + 3.72 + 1.0);
    }

    // 【3】黃色小屋（左下象限，四角錐屋頂）
    {
      const cx = -9.5, cz = 9, w = 5.4, h = 3.2, d = 5.4;
      const group = new THREE.Group();
      group.position.set(cx, 0, cz);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: 0xf4c44e, roughness: 0.75 })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(4.3, 2.2, 4),
        new THREE.MeshStandardMaterial({ color: 0xd9534f, roughness: 0.7 })
      );
      roof.position.y = h + 1.1;
      roof.rotation.y = Math.PI / 4;
      group.add(roof);

      scene.add(group);
      addColliderFromBox(cx, cz, w, d);
    }

    // 【4】藍色小屋（右下象限，多邊形方塊＋圓形屋頂）
    {
      const cx = 9.5, cz = 9, w = 5.6, h = 3.2, d = 5.6;
      const group = new THREE.Group();
      group.position.set(cx, 0, cz);

      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(3.4, 3.5, h, 8),
        new THREE.MeshStandardMaterial({ color: 0x5b9bd5, roughness: 0.75 })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.SphereGeometry(3.6, 20, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: 0x8e6bbf, roughness: 0.7 })
      );
      roof.position.y = h;
      group.add(roof);

      scene.add(group);
      addColliderFromBox(cx, cz, w, d);
    }

    // ==================== 5. 8 棵樹 ====================
    const treePositions = [
      [-16, -15], [-4, -15], [4, -15], [16, -15],
      [-16, 15],  [-4, 15],  [4, 15],  [16, 15],
    ];
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x7b4f2b, roughness: 0.9 });
    const leafMat = new THREE.MeshStandardMaterial({ color: 0x2e8b57, roughness: 0.8 });

    treePositions.forEach(([tx, tz]) => {
      const tree = new THREE.Group();
      tree.position.set(tx, 0, tz);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.36, 1.5, 8), trunkMat);
      trunk.position.y = 0.75;
      trunk.castShadow = true;
      tree.add(trunk);

      const crown = new THREE.Mesh(new THREE.ConeGeometry(1.45, 2.8, 8), leafMat);
      crown.position.y = 2.6;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addColliderFromBox(tx, tz, 1.1, 1.1);
    });

    // ==================== 6. 主角（方塊身體、球形頭、圓柱手腳、紅帽、粉紅背包） ====================
    const player = new THREE.Group();
    player.position.set(0, 0, 10);
    scene.add(player);

    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.8, 0.95, 0.5),
      new THREE.MeshStandardMaterial({ color: 0x3a86ff })
    );
    bodyMesh.position.y = 1.25;
    bodyMesh.castShadow = true;
    player.add(bodyMesh);

    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 20, 20),
      new THREE.MeshStandardMaterial({ color: 0xffddb8 })
    );
    headMesh.position.y = 2.12;
    headMesh.castShadow = true;
    player.add(headMesh);

    // 紅色帽子
    const hatMesh = new THREE.Mesh(
      new THREE.ConeGeometry(0.48, 0.45, 20),
      new THREE.MeshStandardMaterial({ color: 0xe63946 })
    );
    hatMesh.position.set(0, 2.55, 0);
    hatMesh.castShadow = true;
    player.add(hatMesh);

    // 粉紅色背包（主角面向 +Z，背包在 -Z 背後）
    const backpackMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.62, 0.68, 0.28),
      new THREE.MeshStandardMaterial({ color: 0xff70a6 })
    );
    backpackMesh.position.set(0, 1.3, -0.38);
    backpackMesh.castShadow = true;
    player.add(backpackMesh);

    // 左右手臂
    const limbMat = new THREE.MeshStandardMaterial({ color: 0xffddb8 });
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.55, 1.65, 0);
    const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, 0.75, 12), limbMat);
    leftArm.position.y = -0.35;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.55, 1.65, 0);
    const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, 0.75, 12), limbMat);
    rightArm.position.y = -0.35;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    // 左右腿
    const legMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42 });
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.78, 0);
    const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.78, 12), legMat);
    leftLeg.position.y = -0.39;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.78, 0);
    const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.78, 12), legMat);
    rightLeg.position.y = -0.39;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    // ==================== 7. 五隻可愛動物夥伴（貓、豬、狗、河馬、長頸鹿） ====================
    const pets = [];

    // 共用 helper：加入一隻跟隨動物到場景與 pets 陣列
    function registerPet(group, startOffset, followOffset, speed = 5.4, tailMesh = null) {
      group.position.copy(player.position).add(startOffset);
      scene.add(group);
      pets.push({ group, followOffset, speed, tailMesh });
    }

    // (1) 小貓（橘色）
    {
      const cat = new THREE.Group();
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.35, 0.65),
        new THREE.MeshStandardMaterial({ color: 0xf4a261 })
      );
      body.position.y = 0.25; body.castShadow = true; cat.add(body);
      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.26, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xf4a261 })
      );
      head.position.set(0, 0.52, 0.28); cat.add(head);
      const earGeo = new THREE.ConeGeometry(0.09, 0.18, 6);
      const earMat = new THREE.MeshStandardMaterial({ color: 0xe76f51 });
      const earL = new THREE.Mesh(earGeo, earMat); earL.position.set(-0.14, 0.75, 0.28);
      const earR = earL.clone(); earR.position.x = 0.14;
      cat.add(earL, earR);
      const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 0.55, 8), earMat);
      tail.position.set(0, 0.45, -0.42); tail.rotation.x = -0.6; cat.add(tail);
      registerPet(cat, new THREE.Vector3(1.1, 0, 0.6), new THREE.Vector3(1.0, 0, -0.7), 5.6, tail);
    }

    // (2) 小豬（粉紅色＋圓鼻子）
    {
      const pig = new THREE.Group();
      const pink = new THREE.MeshStandardMaterial({ color: 0xffa6c9 });
      const darkPink = new THREE.MeshStandardMaterial({ color: 0xff6fa5 });
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.48, 0.78), pink);
      body.position.y = 0.36; body.castShadow = true; pig.add(body);
      const head = new THREE.Mesh(new THREE.SphereGeometry(0.32, 16, 16), pink);
      head.position.set(0, 0.52, 0.42); pig.add(head);
      const snout = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.16, 12), darkPink);
      snout.rotation.x = Math.PI / 2; snout.position.set(0, 0.48, 0.74); pig.add(snout);
      const earGeo = new THREE.ConeGeometry(0.1, 0.18, 6);
      const earL = new THREE.Mesh(earGeo, darkPink); earL.position.set(-0.18, 0.78, 0.4);
      const earR = earL.clone(); earR.position.x = 0.18;
      pig.add(earL, earR);
      registerPet(pig, new THREE.Vector3(-1.2, 0, 0.8), new THREE.Vector3(-1.1, 0, -0.9), 5.0);
    }

    // (3) 小狗（棕色＋垂耳朵＋搖尾巴）
    {
      const dog = new THREE.Group();
      const brown = new THREE.MeshStandardMaterial({ color: 0xb5651d });
      const cream = new THREE.MeshStandardMaterial({ color: 0xe6ccb2 });
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.42, 0.76), brown);
      body.position.y = 0.34; body.castShadow = true; dog.add(body);
      const head = new THREE.Mesh(new THREE.SphereGeometry(0.28, 16, 16), brown);
      head.position.set(0, 0.62, 0.36); dog.add(head);
      const muzzle = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.16, 0.2), cream);
      muzzle.position.set(0, 0.55, 0.6); dog.add(muzzle);
      const earGeo = new THREE.BoxGeometry(0.12, 0.28, 0.14);
      const earL = new THREE.Mesh(earGeo, brown); earL.position.set(-0.26, 0.56, 0.34); earL.rotation.z = 0.25;
      const earR = new THREE.Mesh(earGeo, brown); earR.position.set(0.26, 0.56, 0.34); earR.rotation.z = -0.25;
      dog.add(earL, earR);
      const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 0.48, 8), cream);
      tail.position.set(0, 0.52, -0.45); tail.rotation.x = -0.8; dog.add(tail);
      registerPet(dog, new THREE.Vector3(1.6, 0, 1.8), new THREE.Vector3(1.5, 0, -1.8), 5.5, tail);
    }

    // (4) 小河馬（藍灰色＋圓胖身體＋大嘴巴）
    {
      const hippo = new THREE.Group();
      const grayBlue = new THREE.MeshStandardMaterial({ color: 0x7d8ca3 });
      const lightGray = new THREE.MeshStandardMaterial({ color: 0xa5b4cb });
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.86, 0.66, 1.05), grayBlue);
      body.position.y = 0.46; body.castShadow = true; hippo.add(body);
      const head = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.46, 0.54), grayBlue);
      head.position.set(0, 0.62, 0.64); hippo.add(head);
      const snout = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.28, 0.36), lightGray);
      snout.position.set(0, 0.52, 0.94); hippo.add(snout);
      const earGeo = new THREE.SphereGeometry(0.09, 10, 10);
      const earL = new THREE.Mesh(earGeo, grayBlue); earL.position.set(-0.22, 0.88, 0.52);
      const earR = earL.clone(); earR.position.x = 0.22;
      hippo.add(earL, earR);
      registerPet(hippo, new THREE.Vector3(-1.8, 0, 2.0), new THREE.Vector3(-1.6, 0, -2.2), 4.6);
    }

    // (5) 小長頸鹿（黃色＋棕色斑點＋長脖子＋小角）
    {
      const giraffe = new THREE.Group();
      const yellow = new THREE.MeshStandardMaterial({ color: 0xf4c430 });
      const spot = new THREE.MeshStandardMaterial({ color: 0x8b4513 });
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.58, 0.55, 0.92), yellow);
      body.position.y = 0.62; body.castShadow = true; giraffe.add(body);
      // 四條長腿
      const legGeo = new THREE.CylinderGeometry(0.08, 0.08, 0.52, 8);
      [[-0.2, 0.26, 0.32], [0.2, 0.26, 0.32], [-0.2, 0.26, -0.32], [0.2, 0.26, -0.32]].forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(legGeo, yellow); leg.position.set(lx, ly, lz); leg.castShadow = true; giraffe.add(leg);
      });
      // 長脖子
      const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.18, 1.35, 10), yellow);
      neck.position.set(0, 1.48, 0.32); neck.rotation.x = 0.12; neck.castShadow = true; giraffe.add(neck);
      // 頭
      const head = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.28, 0.46), yellow);
      head.position.set(0, 2.16, 0.46); giraffe.add(head);
      // 兩支棕色小角
      const hornGeo = new THREE.CylinderGeometry(0.03, 0.04, 0.22, 6);
      const hornL = new THREE.Mesh(hornGeo, spot); hornL.position.set(-0.09, 2.38, 0.38);
      const hornR = hornL.clone(); hornR.position.x = 0.09;
      giraffe.add(hornL, hornR);
      // 身體斑點
      const dot1 = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 0.16), spot);
      dot1.position.set(0.24, 0.68, 0.1);
      const dot2 = dot1.clone(); dot2.position.set(-0.24, 0.58, -0.18);
      giraffe.add(dot1, dot2);
      registerPet(giraffe, new THREE.Vector3(0.2, 0, 2.8), new THREE.Vector3(0.0, 0, -2.9), 4.9);
    }

    // ==================== 8. 移動、碰撞與狀態管理 ====================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null;
    let doorOpenProgress = 0;
    let isDoorOpening = false;
    let isEnteringBuilding = false;
    let isExitingArcade = false;
    let exitTimer = 0;
    let activeShop = null;

    const promptEl = document.getElementById('prompt-text');
    const fadeEl = document.getElementById('fade-overlay');
    const iframeEl = document.getElementById('app-iframe');
    const closeBtnEl = document.getElementById('close-app-btn');
    const bannerEl = document.getElementById('clear-banner');

    function showBanner(text) {
      bannerEl.textContent = text;
      bannerEl.classList.add('show');
      setTimeout(() => bannerEl.classList.remove('show'), 3600);
    }

    function canMoveTo(x, z) {
      const margin = 0.55;
      if (x < -TOWN_HALF + margin || x > TOWN_HALF - margin || z < -TOWN_HALF + margin || z > TOWN_HALF - margin) {
        return false;
      }
      for (const box of colliders) {
        if (x > box.minX - margin && x < box.maxX + margin && z > box.minZ - margin && z < box.maxZ + margin) {
          return false;
        }
      }
      return true;
    }

    function movePlayerToward(dx, dz, speed, dt) {
      const len = Math.hypot(dx, dz);
      if (len < 0.001) return false;
      const step = Math.min(len, speed * dt);
      const nx = (dx / len) * step;
      const nz = (dz / len) * step;

      let moved = false;
      if (canMoveTo(player.position.x + nx, player.position.z)) {
        player.position.x += nx;
        moved = true;
      }
      if (canMoveTo(player.position.x, player.position.z + nz)) {
        player.position.z += nz;
        moved = true;
      }

      const targetAngle = Math.atan2(dx, dz);
      let diff = targetAngle - player.rotation.y;
      while (diff > Math.PI) diff -= Math.PI * 2;
      while (diff < -Math.PI) diff += Math.PI * 2;
      player.rotation.y += diff * Math.min(1, dt * 12);

      return moved;
    }

    function triggerInteract() {
      if (isEnteringBuilding || isExitingArcade || activeShop) return;

      const distArcade = player.position.distanceTo(arcadeDoorPos);
      const distBook = player.position.distanceTo(bookshopDoorPos);

      if (distArcade <= 2.0) {
        enterShop('arcade', 'game/index.html');
      } else if (distBook <= 2.0) {
        enterShop('bookshop', 'math/index.html');
      }
    }

    function enterShop(shopType, url) {
      isEnteringBuilding = true;
      clickTarget = null;
      activeShop = shopType;

      if (shopType === 'arcade') isDoorOpening = true;

      setTimeout(() => {
        fadeEl.classList.add('active');
        const targetDoor = shopType === 'arcade' ? arcadeDoorPos : bookshopDoorPos;
        const walkInInterval = setInterval(() => {
          player.position.lerp(new THREE.Vector3(targetDoor.x, 0, targetDoor.z - 1.2), 0.25);
        }, 30);

        setTimeout(() => {
          clearInterval(walkInInterval);
          iframeEl.src = url;
          iframeEl.classList.add('open');
          closeBtnEl.classList.add('visible');
          promptEl.style.display = 'none';
          isEnteringBuilding = false;

          iframeEl.onload = () => {
            try { iframeEl.contentWindow.focus(); } catch (_) {}
          };
          setTimeout(() => {
            try { iframeEl.contentWindow.focus(); } catch (_) {}
            fadeEl.classList.remove('active');
          }, 250);
        }, 420);
      }, shopType === 'arcade' ? 350 : 120);
    }

    function closeShop() {
      if (!activeShop) return;
      iframeEl.classList.remove('open');
      iframeEl.src = 'about:blank';
      closeBtnEl.classList.remove('visible');
      fadeEl.classList.remove('active');
      activeShop = null;
    }

    closeBtnEl.addEventListener('click', closeShop);

    // 監聽 p5.js 遊戲通關訊息：{ type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      const score = data.score ?? 0;
      closeShop();

      player.position.set(arcadeDoorPos.x, 0, arcadeDoorPos.z + 0.6);
      player.rotation.y = 0;
      isExitingArcade = true;
      exitTimer = 1.3;
      isDoorOpening = true;

      showBanner(`闖關完成！得分 ${score} / 3`);

      setTimeout(() => { isDoorOpening = false; }, 1800);
    });

    // ==================== 9. 鍵盤、滑鼠與手機按鈕事件 ====================
    window.addEventListener('keydown', (e) => {
      if (activeShop) return;
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') { keys.up = true; clickTarget = null; }
      if (k === 'arrowdown' || k === 's') { keys.down = true; clickTarget = null; }
      if (k === 'arrowleft' || k === 'a') { keys.left = true; clickTarget = null; }
      if (k === 'arrowright' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e') triggerInteract();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.up = false;
      if (k === 'arrowdown' || k === 's') keys.down = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (activeShop || isEnteringBuilding || isExitingArcade) return;
      if (e.pointerType === 'touch') return;

      const rect = renderer.domElement.getBoundingClientRect();
      pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
      pointer.y = -((e.clientY - rect.height) / rect.height) * 2 + 1;

      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) {
        const pt = hits[0].point;
        if (canMoveTo(pt.x, pt.z)) clickTarget = new THREE.Vector3(pt.x, 0, pt.z);
      }
    });

    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      if (!btn) return;
      const press = (ev) => { ev.preventDefault(); keys[keyName] = true; clickTarget = null; };
      const release = (ev) => { ev.preventDefault(); keys[keyName] = false; };
      btn.addEventListener('pointerdown', press);
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointerleave', release);
      btn.addEventListener('pointercancel', release);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');
    document.getElementById('btn-e').addEventListener('pointerdown', (ev) => {
      ev.preventDefault();
      triggerInteract();
    });

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // ==================== 10. 主動畫迴圈 ====================
    const clock = new THREE.Clock();
    let walkPhase = 0;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.getElapsedTime();

      let isMoving = false;
      const speed = 6.2;

      if (isExitingArcade) {
        exitTimer -= dt;
        player.position.z += 4.2 * dt;
        const jumpArc = Math.max(0, Math.sin((1 - Math.max(0, exitTimer / 1.3)) * Math.PI));
        player.position.y = jumpArc * 0.9;
        leftArmPivot.rotation.x = -2.4;
        rightArmPivot.rotation.x = -2.4;
        isMoving = true;
        if (exitTimer <= 0) {
          isExitingArcade = false;
          player.position.y = 0;
          leftArmPivot.rotation.x = 0;
          rightArmPivot.rotation.x = 0;
        }
      } else if (!isEnteringBuilding && !activeShop) {
        let ix = 0, iz = 0;
        if (keys.up) iz -= 1;
        if (keys.down) iz += 1;
        if (keys.left) ix -= 1;
        if (keys.right) ix += 1;

        if (ix !== 0 || iz !== 0) {
          isMoving = movePlayerToward(ix, iz, speed, dt);
        } else if (clickTarget) {
          const dx = clickTarget.x - player.position.x;
          const dz = clickTarget.z - player.position.z;
          if (Math.hypot(dx, dz) < 0.25) clickTarget = null;
          else isMoving = movePlayerToward(dx, dz, speed, dt);
        }
      }

      // 走路時手腳擺動
      if (isMoving && !isExitingArcade) {
        walkPhase += dt * 11;
        const swing = Math.sin(walkPhase) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (!isExitingArcade) {
        leftArmPivot.rotation.x *= 0.8;
        rightArmPivot.rotation.x *= 0.8;
        leftLegPivot.rotation.x *= 0.8;
        rightLegPivot.rotation.x *= 0.8;
      }

      // 五隻動物夥伴排隊跟隨主角
      pets.forEach((pet, idx) => {
        const target = player.position.clone().add(pet.followOffset);
        const toTarget = target.sub(pet.group.position);
        const dist = toTarget.length();
        if (dist > 0.35) {
          pet.group.position.addScaledVector(toTarget.normalize(), Math.min(dist, pet.speed * dt));
          pet.group.rotation.y = Math.atan2(toTarget.x, toTarget.z);
          // 走路時微微上下跳動
          pet.group.position.y = Math.abs(Math.sin(elapsed * 8 + idx)) * 0.08;
        } else {
          pet.group.position.y = 0;
        }
        if (pet.tailMesh) {
          pet.tailMesh.rotation.z = Math.sin(elapsed * 7 + idx) * 0.25;
        }
      });

      // 電玩店門轉開/關上動畫
      if (arcadeDoorPivot) {
        const goal = isDoorOpening ? 1 : 0;
        doorOpenProgress += (goal - doorOpenProgress) * Math.min(1, dt * 7);
        arcadeDoorPivot.rotation.y = -doorOpenProgress * (Math.PI * 0.6);
      }

      // 門口 2 公尺內提示文字
      if (!activeShop && !isEnteringBuilding) {
        if (player.position.distanceTo(arcadeDoorPos) <= 2.0) {
          promptEl.textContent = '按 E 開門（進入 GAME 電玩店）';
          promptEl.style.display = 'block';
        } else if (player.position.distanceTo(bookshopDoorPos) <= 2.0) {
          promptEl.textContent = '按 E 開門（進入小鎮書店・數學挑戰）';
          promptEl.style.display = 'block';
        } else {
          promptEl.style.display = 'none';
        }
      }

      // 相機在主角後上方跟隨
      const desiredCamPos = player.position.clone().add(new THREE.Vector3(0, 6.2, 8.5));
      camera.position.lerp(desiredCamPos, Math.min(1, dt * 6));
      camera.lookAt(player.position.x, player.position.y + 1.4, player.position.z - 1.0);

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:20）

- [x] 有詢問 AI 的筆記紀錄（2 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
