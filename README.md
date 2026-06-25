<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, maximum-scale=1.0, touch-action: manipulation">
  <title>Pesawat Adit - Game 3D</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      touch-action: manipulation;
      -webkit-touch-callout: none;
      -webkit-user-select: none;
      user-select: none;
      background-color: #1a2b4a;
    }
    #info {
      position: absolute;
      top: 20px;
      left: 20px;
      color: white;
      background: rgba(0,0,0,0.7);
      padding: 10px 20px;
      border-radius: 30px;
      font-weight: bold;
      font-size: 18px;
      letter-spacing: 2px;
      backdrop-filter: blur(5px);
      border: 1px solid rgba(255,255,255,0.3);
      z-index: 10;
    }
    #score {
      position: absolute;
      top: 20px;
      right: 20px;
      color: #ffd700;
      background: rgba(0,0,0,0.7);
      padding: 10px 25px;
      border-radius: 30px;
      font-weight: bold;
      font-size: 22px;
      backdrop-filter: blur(5px);
      border: 1px solid rgba(255,215,0,0.5);
      z-index: 10;
      text-shadow: 0 0 10px rgba(255,215,0,0.5);
    }
    #controls {
      position: absolute;
      bottom: 30px;
      left: 0;
      right: 0;
      display: flex;
      justify-content: center;
      gap: 25px;
      z-index: 20;
      pointer-events: none;
    }
    .control-btn {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      background: rgba(255,255,255,0.15);
      backdrop-filter: blur(10px);
      border: 2px solid rgba(255,255,255,0.4);
      color: white;
      font-size: 32px;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: auto;
      cursor: pointer;
      transition: all 0.2s;
      -webkit-tap-highlight-color: transparent;
      box-shadow: 0 4px 15px rgba(0,0,0,0.3);
      text-shadow: 0 0 10px rgba(255,255,255,0.5);
    }
    .control-btn:active {
      background: rgba(255,255,255,0.4);
      transform: scale(0.9);
      border-color: #ffd700;
    }
    #gameover {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(0,0,0,0.85);
      backdrop-filter: blur(15px);
      color: white;
      padding: 30px 40px;
      border-radius: 25px;
      text-align: center;
      display: none;
      z-index: 30;
      border: 1px solid rgba(255,255,255,0.3);
      box-shadow: 0 10px 40px rgba(0,0,0,0.5);
    }
    #gameover h2 {
      font-size: 36px;
      margin: 0 0 15px;
      color: #ff4757;
      text-shadow: 0 0 20px rgba(255,71,87,0.7);
    }
    #gameover button {
      margin-top: 20px;
      padding: 15px 40px;
      font-size: 20px;
      font-weight: bold;
      background: #ffd700;
      color: #1a2b4a;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      letter-spacing: 1px;
      transition: 0.3s;
      box-shadow: 0 4px 15px rgba(255,215,0,0.4);
    }
    #gameover button:active {
      transform: scale(0.95);
      background: #ffed4a;
    }
    @media (max-width: 600px) {
      .control-btn {
        width: 60px;
        height: 60px;
        font-size: 28px;
      }
      #score {
        font-size: 18px;
        padding: 8px 20px;
      }
      #info {
        font-size: 14px;
        padding: 8px 15px;
      }
    }
  </style>
</head>
<body>
  <div id="info">✈️ PESAWAT ADIT</div>
  <div id="score">⭐ <span id="scoreValue">0</span></div>
  
  <div id="controls">
    <div class="control-btn" id="leftBtn">◀</div>
    <div class="control-btn" id="rightBtn">▶</div>
  </div>

  <div id="gameover">
    <h2>💥 GAME OVER</h2>
    <p>Pesawat Adit Menabrak!</p>
    <p>Skor: <span id="finalScore">0</span></p>
    <button id="restartBtn">MAIN LAGI</button>
  </div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.157.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.157.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
    
    // --- Setup Scene, Camera, Renderer ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x1a2b4a);
    
    // Tambahkan bintang-bintang
    const starsGeometry = new THREE.BufferGeometry();
    const starsCount = 800;
    const starsPositions = new Float32Array(starsCount * 3);
    for (let i = 0; i < starsCount * 3; i += 3) {
      starsPositions[i] = (Math.random() - 0.5) * 200;
      starsPositions[i+1] = (Math.random() - 0.5) * 80 + 10;
      starsPositions[i+2] = (Math.random() - 0.5) * 100 - 20;
    }
    starsGeometry.setAttribute('position', new THREE.BufferAttribute(starsPositions, 3));
    const starsMaterial = new THREE.PointsMaterial({color: 0xffffff, size: 0.25});
    const stars = new THREE.Points(starsGeometry, starsMaterial);
    scene.add(stars);
    
    // Kabut untuk efek kedalaman
    scene.fog = new THREE.Fog(0x1a2b4a, 20, 80);
    
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.5, 200);
    camera.position.set(0, 8, 15);
    camera.lookAt(0, 0, 0);
    
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Batasi untuk performa HP
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);
    
    // --- Pencahayaan ---
    const ambientLight = new THREE.AmbientLight(0x404066);
    scene.add(ambientLight);
    
    const sunLight = new THREE.DirectionalLight(0xffeedd, 1.5);
    sunLight.position.set(20, 30, 10);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 512;
    sunLight.shadow.mapSize.height = 512;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 80;
    sunLight.shadow.camera.left = -25;
    sunLight.shadow.camera.right = 25;
    sunLight.shadow.camera.top = 25;
    sunLight.shadow.camera.bottom = -25;
    scene.add(sunLight);
    
    const fillLight = new THREE.DirectionalLight(0x4488ff, 0.6);
    fillLight.position.set(-10, 5, -5);
    scene.add(fillLight);
    
    // --- Tanah / Pulau-pulau ---
    const groundGeometry = new THREE.CircleGeometry(30, 32);
    const groundMaterial = new THREE.MeshStandardMaterial({ 
      color: 0x2d5a27, 
      roughness: 0.8,
      metalness: 0.1
    });
    const ground = new THREE.Mesh(groundGeometry, groundMaterial);
    ground.rotation.x = -Math.PI / 2;
    ground.position.y = -5;
    ground.receiveShadow = true;
    scene.add(ground);
    
    // Beberapa pulau kecil
    for (let i = 0; i < 5; i++) {
      const islandGeo = new THREE.CircleGeometry(Math.random() * 4 + 2, 16);
      const islandMat = new THREE.MeshStandardMaterial({ color: 0x3a7a33, roughness: 0.7 });
      const island = new THREE.Mesh(islandGeo, islandMat);
      island.rotation.x = -Math.PI / 2;
      island.position.set((Math.random() - 0.5) * 40, -4.8, (Math.random() - 0.5) * 30 - 10);
      island.receiveShadow = true;
      scene.add(island);
    }
    
    // Air di bawah
    const waterGeometry = new THREE.PlaneGeometry(60, 60);
    const waterMaterial = new THREE.MeshStandardMaterial({ 
      color: 0x1a4d8c, 
      roughness: 0.4, 
      metalness: 0.6,
      transparent: true,
      opacity: 0.8
    });
    const water = new THREE.Mesh(waterGeometry, waterMaterial);
    water.rotation.x = -Math.PI / 2;
    water.position.y = -4.5;
    water.receiveShadow = true;
    scene.add(water);
    
    // --- MEMBUAT PESAWAT ADIT (Model 3D dari primitive shapes) ---
    const planeGroup = new THREE.Group();
    
    // Badan pesawat
    const bodyGeo = new THREE.CylinderGeometry(0.4, 0.5, 2.5, 8);
    const bodyMat = new THREE.MeshStandardMaterial({ color: 0x4a90d9, roughness: 0.3, metalness: 0.7 });
    const body = new THREE.Mesh(bodyGeo, bodyMat);
    body.rotation.x = Math.PI / 2;
    body.castShadow = true;
    body.receiveShadow = true;
    planeGroup.add(body);
    
    // Hidung pesawat
    const noseGeo = new THREE.ConeGeometry(0.45, 0.8, 8);
    const noseMat = new THREE.MeshStandardMaterial({ color: 0xff4757, roughness: 0.3, metalness: 0.5 });
    const nose = new THREE.Mesh(noseGeo, noseMat);
    nose.rotation.x = Math.PI / 2;
    nose.position.z = 1.6;
    nose.castShadow = true;
    planeGroup.add(nose);
    
    // Ekor
    const tailGeo = new THREE.ConeGeometry(0.35, 0.7, 8);
    const tailMat = new THREE.MeshStandardMaterial({ color: 0x2c3e50, roughness: 0.3, metalness: 0.6 });
    const tail = new THREE.Mesh(tailGeo, tailMat);
    tail.rotation.x = -Math.PI / 2;
    tail.position.z = -1.5;
    tail.castShadow = true;
    planeGroup.add(tail);
    
    // Sayap utama
    const wingGeo = new THREE.BoxGeometry(2.5, 0.1, 0.8);
    const wingMat = new THREE.MeshStandardMaterial({ color: 0xe74c3c, roughness: 0.3, metalness: 0.5 });
    const wings = new THREE.Mesh(wingGeo, wingMat);
    wings.position.set(0, -0.1, -0.1);
    wings.castShadow = true;
    wings.receiveShadow = true;
    planeGroup.add(wings);
    
    // Sirip ekor horizontal
    const hStabGeo = new THREE.BoxGeometry(1.2, 0.08, 0.5);
    const hStab = new THREE.Mesh(hStabGeo, wingMat);
    hStab.position.set(0, -0.1, -1.3);
    hStab.castShadow = true;
    planeGroup.add(hStab);
    
    // Sirip ekor vertikal
    const vStabGeo = new THREE.BoxGeometry(0.1, 0.7, 0.6);
    const vStab = new THREE.Mesh(vStabGeo, new THREE.MeshStandardMaterial({ color: 0x2c3e50, roughness: 0.3, metalness: 0.6 }));
    vStab.position.set(0, 0.4, -1.3);
    vStab.castShadow = true;
    planeGroup.add(vStab);
    
    // Kokpit
    const cockpitGeo = new THREE.SphereGeometry(0.35, 16, 16);
    const cockpitMat = new THREE.MeshStandardMaterial({ color: 0x87ceeb, roughness: 0.1, metalness: 0.3, transparent: true, opacity: 0.8 });
    const cockpit = new THREE.Mesh(cockpitGeo, cockpitMat);
    cockpit.position.set(0, 0.25, 0.7);
    cockpit.scale.set(0.8, 0.5, 0.8);
    cockpit.castShadow = true;
    planeGroup.add(cockpit);
    
    // Tulisan "ADIT" di badan
    const canvas = document.createElement('canvas');
    canvas.width = 256;
    canvas.height = 64;
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 36px Arial';
    ctx.textAlign = 'center';
    ctx.fillText('ADIT', 128, 42);
    ctx.strokeStyle = '#000000';
    ctx.lineWidth = 2;
    ctx.strokeText('ADIT', 128, 42);
    
    const textTexture = new THREE.CanvasTexture(canvas);
    const textMat = new THREE.MeshStandardMaterial({ map: textTexture, roughness: 0.5, metalness: 0.3, transparent: true });
    const textGeo = new THREE.PlaneGeometry(1.2, 0.3);
    const textMesh = new THREE.Mesh(textGeo, textMat);
    textMesh.position.set(0, 0.5, 0);
    textMesh.rotation.y = Math.PI;
    planeGroup.add(textMesh);
    
    // Baling-baling
    const propellerGroup = new THREE.Group();
    const propGeo = new THREE.BoxGeometry(0.15, 0.8, 0.05);
    const propMat = new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.2, metalness: 0.8 });
    const prop1 = new THREE.Mesh(propGeo, propMat);
    const prop2 = new THREE.Mesh(propGeo, propMat);
    prop2.rotation.z = Math.PI / 2;
    propellerGroup.add(prop1);
    propellerGroup.add(prop2);
    propellerGroup.position.set(0, 0, 2.1);
    propellerGroup.castShadow = true;
    planeGroup.add(propellerGroup);
    
    planeGroup.position.set(0, 1, 0);
    scene.add(planeGroup);
    
    // --- Rintangan (Kotak terbang) ---
    const obstacles = [];
    const obstacleColors = [0xff6b6b, 0xffa502, 0xff6348, 0xe74c3c, 0xf39c12];
    
    function createObstacle() {
      const size = Math.random() * 0.6 + 0.4;
      const geo = Math.random() > 0.5 ? 
        new THREE.BoxGeometry(size, size, size) : 
        new THREE.ConeGeometry(size/1.5, size*1.2, 6);
      const mat = new THREE.MeshStandardMaterial({ 
        color: obstacleColors[Math.floor(Math.random() * obstacleColors.length)],
        roughness: 0.4,
        metalness: 0.3
      });
      const obstacle = new THREE.Mesh(geo, mat);
      obstacle.castShadow = true;
      obstacle.receiveShadow = true;
      
      obstacle.position.x = (Math.random() - 0.5) * 14;
      obstacle.position.y = Math.random() * 6 + 1;
      obstacle.position.z = -25;
      
      obstacle.userData = {
        speed: Math.random() * 0.15 + 0.08,
        rotSpeed: (Math.random() - 0.5) * 0.06
      };
      
      scene.add(obstacle);
      obstacles.push(obstacle);
    }
    
    // --- Koin / Bintang untuk dikumpulkan ---
    const coins = [];
    const coinGeo = new THREE.OctahedronGeometry(0.35);
    
    function createCoin() {
      const coinMat = new THREE.MeshStandardMaterial({ 
        color: 0xffd700, 
        roughness: 0.2, 
        metalness: 0.8,
        emissive: 0xffd700,
        emissiveIntensity: 0.3
      });
      const coin = new THREE.Mesh(coinGeo, coinMat);
      coin.castShadow = true;
      
      coin.position.x = (Math.random() - 0.5) * 13;
      coin.position.y = Math.random() * 5 + 1.5;
      coin.position.z = -25;
      
      coin.userData = {
        speed: 0.1
      };
      
      scene.add(coin);
      coins.push(coin);
    }
    
    // --- Game State ---
    let score = 0;
    let gameActive = true;
    let moveLeft = false;
    let moveRight = false;
    const planeSpeed = 0.18;
    const boundaryX = 6.5;
    
    // --- Kontrol Sentuh & Keyboard ---
    function setupControls() {
      const leftBtn = document.getElementById('leftBtn');
      const rightBtn = document.getElementById('rightBtn');
      
      // Touch events
      leftBtn.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        moveLeft = true;
      });
      leftBtn.addEventListener('pointerup', (e) => {
        e.preventDefault();
        moveLeft = false;
      });
      leftBtn.addEventListener('pointerleave', (e) => {
        moveLeft = false;
      });
      
      rightBtn.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        moveRight = true;
      });
      rightBtn.addEventListener('pointerup', (e) => {
        e.preventDefault();
        moveRight = false;
      });
      rightBtn.addEventListener('pointerleave', (e) => {
        moveRight = false;
      });
      
      // Keyboard (untuk testing di desktop)
      window.addEventListener('keydown', (e) => {
        if (e.key === 'ArrowLeft' || e.key === 'a') moveLeft = true;
        if (e.key === 'ArrowRight' || e.key === 'd') moveRight = true;
      });
      window.addEventListener('keyup', (e) => {
        if (e.key === 'ArrowLeft' || e.key === 'a') moveLeft = false;
        if (e.key === 'ArrowRight' || e.key === 'd') moveRight = false;
      });
      
      // Restart button
      document.getElementById('restartBtn').addEventListener('click', restartGame);
      document.getElementById('restartBtn').addEventListener('pointerdown', (e) => {
        e.stopPropagation();
      });
    }
    
    // --- Update Skor ---
    function updateScoreDisplay() {
      document.getElementById('scoreValue').textContent = score;
    }
    
    // --- Game Over ---
    function gameOver() {
      gameActive = false;
      document.getElementById('finalScore').textContent = score;
      document.getElementById('gameover').style.display = 'block';
    }
    
    // --- Restart Game ---
    function restartGame() {
      // Hapus semua rintangan
      obstacles.forEach(obs => scene.remove(obs));
      obstacles.length = 0;
      
      // Hapus semua koin
      coins.forEach(coin => scene.remove(coin));
      coins.length = 0;
      
      // Reset posisi pesawat
      planeGroup.position.set(0, 1, 0);
      planeGroup.rotation.set(0, 0, 0);
      
      // Reset score
      score = 0;
      updateScoreDisplay();
      
      // Sembunyikan game over
      document.getElementById('gameover').style.display = 'none';
      
      // Aktifkan game
      gameActive = true;
      moveLeft = false;
      moveRight = false;
    }
    
    // --- Collision Detection ---
    function checkCollision(obj1, obj2, radius1 = 0.8, radius2 = 0.7) {
      const dist = obj1.position.distanceTo(obj2.position);
      return dist < (radius1 + radius2);
    }
    
    // --- Spawn Timer ---
    let obstacleSpawnCounter = 0;
    let coinSpawnCounter = 0;
    
    // --- Animation Loop ---
    function animate() {
      requestAnimationFrame(animate);
      
      if (gameActive) {
        // Gerakan pesawat
        if (moveLeft) {
          planeGroup.position.x -= planeSpeed;
        }
        if (moveRight) {
          planeGroup.position.x += planeSpeed;
        }
        
        // Batasi gerakan
        planeGroup.position.x = Math.max(-boundaryX, Math.min(boundaryX, planeGroup.position.x));
        
        // Rotasi pesawat saat berbelok (efek visual)
        if (moveLeft) {
          planeGroup.rotation.z = Math.min(planeGroup.rotation.z + 0.08, 0.4);
          planeGroup.rotation.y = Math.max(planeGroup.rotation.y - 0.04, -0.3);
        } else if (moveRight) {
          planeGroup.rotation.z = Math.max(planeGroup.rotation.z - 0.08, -0.4);
          planeGroup.rotation.y = Math.min(planeGroup.rotation.y + 0.04, 0.3);
        } else {
          planeGroup.rotation.z *= 0.9;
          planeGroup.rotation.y *= 0.9;
        }
        
        // Animasi baling-baling
        propellerGroup.rotation.z += 0.5;
        
        // Spawn rintangan
        obstacleSpawnCounter++;
        if (obstacleSpawnCounter > 40) {
          obstacleSpawnCounter = 0;
          if (Math.random() < 0.7) {
            createObstacle();
          }
        }
        
        // Spawn koin
        coinSpawnCounter++;
        if (coinSpawnCounter > 50) {
          coinSpawnCounter = 0;
          if (Math.random() < 0.6) {
            createCoin();
          }
        }
        
        // Gerakkan rintangan dan cek tabrakan
        for (let i = obstacles.length - 1; i >= 0; i--) {
          const obs = obstacles[i];
          obs.position.z += obs.userData.speed;
          obs.rotation.x += obs.userData.rotSpeed;
          obs.rotation.y += obs.userData.rotSpeed * 0.7;
          
          // Cek tabrakan dengan pesawat
          if (checkCollision(planeGroup, obs, 1.0, 0.7)) {
            gameOver();
          }
          
          // Hapus jika sudah lewat
          if (obs.position.z > 10) {
            scene.remove(obs);
            obstacles.splice(i, 1);
          }
        }
        
        // Gerakkan koin dan cek pengambilan
        for (let i = coins.length - 1; i >= 0; i--) {
          const coin = coins[i];
          coin.position.z += coin.userData.speed;
          coin.rotation.y += 0.06;
          coin.rotation.x += 0.04;
          
          // Cek tabrakan dengan pesawat
          if (checkCollision(planeGroup, coin, 1.0, 0.6)) {
            scene.remove(coin);
            coins.splice(i, 1);
            score += 10;
            updateScoreDisplay();
          }
          // Hapus jika lewat
          else if (coin.position.z > 10) {
            scene.remove(coin);
            coins.splice(i, 1);
          }
        }
        
        // Gerakkan bintang (background)
        stars.rotation.y += 0.0002;
        
        // Update posisi kamera mengikuti pesawat dengan sedikit lag
        const targetCamX = planeGroup.position.x * 0.5;
        const targetCamY = 8 + Math.abs(planeGroup.position.x) * 0.1;
        camera.position.x += (targetCamX - camera.position.x) * 0.05;
        camera.position.y += (targetCamY - camera.position.y) * 0.05;
        camera.lookAt(planeGroup.position.x * 0.3, planeGroup.position.y, planeGroup.position.z + 2);
      }
      
      renderer.render(scene, camera);
    }
    
    // --- Handle Resize ---
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
    
    // --- Start Game ---
    setupControls();
    updateScoreDisplay();
    animate();
    
    console.log('✈️ Game Pesawat Adit siap dimainkan!');
    console.log('Gunakan tombol kiri/kanan di layar atau arrow keys');
  </script>
</body>
</html>
