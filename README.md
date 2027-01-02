<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>Golden Hour GP</title>
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#ff9d3b">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    body, html { width: 100%; height: 100%; overflow: hidden; background: #0b0710; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    #canvas-container { width: 100%; height: 100%; position: absolute; top: 0; left: 0; z-index: 1; }

    /* ================= CINEMATIC TITLE MENU ================= */
    #menu-overlay {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      z-index: 40; display: flex; flex-direction: column; justify-content: space-between;
      padding: clamp(20px, 4vw, 40px);
      background: radial-gradient(circle at 75% 40%, rgba(255, 120, 30, 0.12) 0%, rgba(10, 6, 16, 0.65) 60%, rgba(10, 6, 16, 0.92) 100%);
      pointer-events: auto; transition: opacity 0.6s cubic-bezier(0.16, 1, 0.3, 1), transform 0.6s ease;
    }
    #menu-overlay.hidden {
      opacity: 0; pointer-events: none; transform: scale(1.05);
    }
    .brand-box {
      display: flex; flex-direction: column; gap: 4px;
    }
    .badge-live {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 4px 12px; border-radius: 12px;
      background: rgba(255, 157, 59, 0.15); border: 1px solid rgba(255, 157, 59, 0.4);
      color: #ff9d3b; font-size: 11px; font-weight: 800; letter-spacing: 1.5px;
      text-transform: uppercase; width: fit-content;
    }
    .badge-dot { width: 6px; height: 6px; border-radius: 50%; background: #22c55e; box-shadow: 0 0 8px #22c55e; }
    .game-title {
      font-size: clamp(34px, 7vw, 68px); font-weight: 900; color: #fff;
      letter-spacing: -1px; text-transform: uppercase;
      line-height: 0.95; margin-top: 8px;
      text-shadow: 0 8px 30px rgba(0,0,0,0.8), 0 0 40px rgba(255, 157, 59, 0.35);
    }
    .game-title span { color: #ff9d3b; }
    .game-tagline {
      font-size: clamp(12px, 2vw, 15px); color: #d0c4de; font-weight: 500;
      letter-spacing: 1px; margin-top: 6px;
    }

    .menu-action-card {
      display: flex; flex-direction: column; gap: 14px;
      max-width: 380px; width: 100%;
      background: rgba(20, 14, 30, 0.7);
      backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 157, 59, 0.3); border-radius: 20px;
      padding: 20px; box-shadow: 0 16px 40px rgba(0,0,0,0.6);
    }
    .track-spec-row {
      display: flex; justify-content: space-between; font-size: 13px; color: #bcaecb;
    }
    .track-spec-val { font-weight: 800; color: #fff; }

    .btn-start-race {
      width: 100%; padding: 18px 24px; border-radius: 14px;
      background: linear-gradient(135deg, #ff9d3b 0%, #ff5e36 100%);
      border: none; color: #fff; font-size: 18px; font-weight: 900;
      letter-spacing: 1.5px; text-transform: uppercase;
      cursor: pointer; box-shadow: 0 8px 28px rgba(255, 94, 54, 0.45);
      display: flex; justify-content: center; align-items: center; gap: 10px;
      transition: transform 0.15s, box-shadow 0.15s;
    }
    .btn-start-race:active { transform: scale(0.96); box-shadow: 0 4px 14px rgba(255, 94, 54, 0.3); }

    /* ================= HUD ================= */
    #hud {
      position: absolute; top: 12px; left: 16px; right: 16px;
      display: flex; justify-content: space-between; align-items: flex-start;
      z-index: 10; pointer-events: none; opacity: 0; transition: opacity 0.4s;
    }
    #hud.active { opacity: 1; }

    .hud-card {
      background: rgba(18, 12, 28, 0.75);
      backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 157, 59, 0.25);
      border-radius: 12px; padding: 8px 14px; color: #fff;
      box-shadow: 0 8px 24px rgba(0,0,0,0.4);
    }
    .hud-label { font-size: 10px; font-weight: 700; text-transform: uppercase; color: #ff9d3b; letter-spacing: 1px; }
    .hud-value { font-size: 20px; font-weight: 900; font-family: monospace; }

    #pos-badge {
      background: linear-gradient(135deg, #ff9d3b, #ff5e36);
      color: #fff; padding: 6px 16px; border-radius: 20px;
      font-weight: 900; font-size: 22px; letter-spacing: 1px;
      box-shadow: 0 4px 16px rgba(255, 94, 54, 0.4);
      display: inline-block;
    }

    /* Radar */
    #radar-container {
      position: absolute; top: 12px; right: 16px;
      width: 112px; height: 112px;
      background: rgba(15, 10, 24, 0.85);
      border: 1px solid rgba(255, 157, 59, 0.35);
      border-radius: 16px; overflow: hidden;
      box-shadow: 0 8px 24px rgba(0,0,0,0.5);
      z-index: 10; pointer-events: none; opacity: 0; transition: opacity 0.4s;
    }
    #radar-container.active { opacity: 1; }
    #miniMapCanvas { width: 100%; height: 100%; }

    #countdown-overlay {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      display: none; flex-direction: column; justify-content: center; align-items: center;
      z-index: 25; pointer-events: none;
    }
    #countdown-text {
      font-size: 96px; font-weight: 900; color: #fff;
      text-shadow: 0 0 35px rgba(255, 157, 59, 0.8), 0 8px 20px rgba(0,0,0,0.8);
    }

    #alert-banner {
      position: absolute; top: 88px; left: 50%; transform: translateX(-50%);
      background: rgba(235, 30, 30, 0.88); color: #fff;
      padding: 6px 18px; border-radius: 20px; font-size: 13px; font-weight: 800;
      letter-spacing: 1.5px; z-index: 10; display: none; text-transform: uppercase;
      box-shadow: 0 0 20px rgba(235, 30, 30, 0.6);
    }

    /* ================= REALISTIC ERGONOMIC CONTROLS ================= */
    #touch-controls {
      position: absolute; bottom: 14px; left: 0; width: 100%;
      height: 126px; z-index: 15; display: none; justify-content: space-between;
      padding: 0 22px; pointer-events: none;
    }
    #touch-controls.active { display: flex; }
    .ctrl-group { display: flex; gap: 14px; pointer-events: auto; align-items: flex-end; }

    /* Steering Paddles */
    .btn-paddle {
      width: 68px; height: 68px; border-radius: 20px;
      background: rgba(24, 16, 36, 0.72);
      border: 1px solid rgba(255, 157, 59, 0.4);
      display: flex; justify-content: center; align-items: center;
      color: #ff9d3b; font-size: 26px; font-weight: 900;
      backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
      box-shadow: 0 8px 24px rgba(0,0,0,0.55);
      touch-action: none; transition: transform 0.1s;
    }
    .btn-paddle:active, .btn-paddle.pressed {
      background: rgba(255, 157, 59, 0.35);
      border-color: #ff9d3b; transform: scale(0.92); color: #fff;
    }

    /* Metal Racing Pedals */
    .pedal {
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.65), inset 0 1px 1px rgba(255,255,255,0.15);
      touch-action: none; transition: transform 0.1s; position: relative;
      overflow: hidden;
    }
    .pedal:active, .pedal.pressed { transform: scale(0.93) translateY(3px); }

    /* Brake Pedal (Wide & Heavy Metal) */
    .pedal-brake {
      width: 72px; height: 76px; border-radius: 16px;
      background: linear-gradient(180deg, #2b1d28 0%, #170f1a 100%);
      border: 2px solid rgba(239, 68, 68, 0.5);
    }
    .pedal-brake::after {
      content: ''; width: 42px; height: 4px; border-radius: 2px;
      background: #ef4444; box-shadow: 0 0 10px #ef4444; margin-top: 6px;
    }
    .pedal-brake.pressed {
      background: linear-gradient(180deg, #421c22 0%, #200a0e 100%);
      border-color: #ef4444; box-shadow: 0 0 25px rgba(239, 68, 68, 0.5);
    }

    /* Gas Pedal (Tall Ergonomic Accelerator) */
    .pedal-gas {
      width: 62px; height: 96px; border-radius: 18px;
      background: linear-gradient(180deg, #2a2228 0%, #15111c 100%);
      border: 2px solid rgba(255, 157, 59, 0.5);
    }
    .pedal-gas-lines {
      display: flex; flex-direction: column; gap: 5px; width: 28px;
    }
    .pedal-gas-line {
      height: 3px; background: rgba(255, 157, 59, 0.5); border-radius: 2px;
    }
    .pedal-gas.pressed {
      background: linear-gradient(180deg, #442a18 0%, #1f1207 100%);
      border-color: #ff9d3b; box-shadow: 0 0 25px rgba(255, 157, 59, 0.5);
    }
    .pedal-gas.pressed .pedal-gas-line { background: #ff9d3b; box-shadow: 0 0 6px #ff9d3b; }

    /* Results Modal */
    #podium-modal {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(11, 7, 16, 0.88);
      backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      z-index: 30; display: none; flex-direction: column;
      justify-content: center; align-items: center; padding: 24px;
    }
    .podium-card {
      background: #191224; border: 2px solid #ff9d3b; border-radius: 20px;
      padding: 24px 28px; width: 100%; max-width: 360px; text-align: center;
      box-shadow: 0 16px 40px rgba(0,0,0,0.8), 0 0 30px rgba(255, 157, 59, 0.3);
    }
    .podium-title { font-size: 28px; font-weight: 900; color: #ff9d3b; margin-bottom: 12px; }
    .podium-row { display: flex; justify-content: space-between; margin: 10px 0; font-size: 15px; color: #ddd; }
    .podium-val { font-weight: 900; color: #fff; font-family: monospace; }
    .action-btn {
      width: 100%; padding: 12px; margin-top: 14px; border-radius: 12px;
      border: none; font-size: 15px; font-weight: 800; text-transform: uppercase;
      cursor: pointer;
    }
    .btn-restart { background: linear-gradient(135deg, #ff9d3b, #ff5e36); color: #fff; }
    .btn-share { background: #221b30; border: 1px solid rgba(255, 157, 59, 0.4); color: #ff9d3b; margin-top: 8px; }
  </style>

  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
      }
    }
  </script>
</head>
<body>
  <div id="canvas-container"></div>

  <!-- AAA Cinematic Home Showcase Screen -->
  <div id="menu-overlay">
    <div class="brand-box">
      <div class="badge-live"><span class="badge-dot"></span> Season 1 Live</div>
      <div class="game-title">Golden Hour<span>.GP</span></div>
      <div class="game-tagline">Hypercar Championship Circuit</div>
    </div>

    <div class="menu-action-card">
      <div class="track-spec-row"><span>Circuit</span><span class="track-spec-val">Monza Sunset Loop</span></div>
      <div class="track-spec-row"><span>Distance</span><span class="track-spec-val">2.8 km / 3 Laps</span></div>
      <div class="track-spec-row"><span>Field</span><span class="track-spec-val">4 Hypercars (Grid Start)</span></div>

      <button class="btn-start-race" id="btn-start-engine">
        <span>IGNITE ENGINE</span> ▶
      </button>
    </div>
  </div>

  <!-- Real-time HUD -->
  <div id="hud">
    <div style="display:flex; flex-direction:column; gap:8px;">
      <div id="pos-badge">P4 / 4</div>
      <div class="hud-card">
        <div class="hud-label">Lap</div>
        <div class="hud-value" id="hud-lap">1 / 3</div>
      </div>
    </div>

    <div style="display:flex; gap:10px; align-items:flex-start; margin-right: 124px;">
      <div class="hud-card">
        <div class="hud-label">Speed</div>
        <div class="hud-value"><span id="hud-speed">0</span> <span style="font-size:12px; color:#aaa;">km/h</span></div>
      </div>
      <div class="hud-card">
        <div class="hud-label">Time</div>
        <div class="hud-value" id="hud-time">0:00.00</div>
      </div>
    </div>
  </div>

  <!-- Mini-Map Radar -->
  <div id="radar-container">
    <canvas id="miniMapCanvas" width="112" height="112"></canvas>
  </div>

  <div id="alert-banner">OFF TRACK</div>

  <!-- Countdown Overlay -->
  <div id="countdown-overlay">
    <div id="countdown-text">3</div>
  </div>

  <!-- Ergonomic Touch Pedals -->
  <div id="touch-controls">
    <div class="ctrl-group">
      <div class="btn-paddle" id="btn-left">◀</div>
      <div class="btn-paddle" id="btn-right">▶</div>
    </div>
    <div class="ctrl-group">
      <div class="pedal pedal-brake" id="btn-brake">
        <span style="font-size:11px; font-weight:800; color:#ef4444; letter-spacing:1px;">STOP</span>
      </div>
      <div class="pedal pedal-gas" id="btn-gas">
        <div class="pedal-gas-lines">
          <div class="pedal-gas-line"></div>
          <div class="pedal-gas-line"></div>
          <div class="pedal-gas-line"></div>
          <div class="pedal-gas-line"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Championship Results -->
  <div id="podium-modal">
    <div class="podium-card">
      <div class="podium-title" id="podium-rank">VICTORY!</div>
      <div class="podium-row"><span>Total Race Time:</span><span class="podium-val" id="podium-total-time">0:00.00</span></div>
      <div class="podium-row"><span>Fastest Lap:</span><span class="podium-val" id="podium-best-lap">0:00.00</span></div>
      <div class="podium-row"><span>Final Standing:</span><span class="podium-val" id="podium-pos">1st Place</span></div>
      <button class="action-btn btn-restart" id="btn-race-again">Race Again</button>
      <button class="action-btn btn-share" id="btn-share-ghost">Share Ghost Link</button>
    </div>
  </div>

  <script type="module">
    import * as THREE from 'three';

    /* =========================================================================
       1. PROCEDURAL AUDIO ENGINE
       ========================================================================= */
    let audioCtx = null;
    let engineOsc = null, engineGain = null, skidGain = null;

    function initAudio() {
      if (audioCtx) return;
      const AudioContext = window.AudioContext || window.webkitAudioContext;
      audioCtx = new AudioContext();

      engineOsc = audioCtx.createOscillator();
      engineOsc.type = 'sawtooth';
      engineOsc.frequency.setValueAtTime(50, audioCtx.currentTime);

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.setValueAtTime(420, audioCtx.currentTime);

      engineGain = audioCtx.createGain();
      engineGain.gain.setValueAtTime(0.04, audioCtx.currentTime);

      engineOsc.connect(filter);
      filter.connect(engineGain);
      engineGain.connect(audioCtx.destination);
      engineOsc.start();

      const bufferSize = audioCtx.sampleRate * 1.5;
      const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const output = noiseBuffer.getChannelData(0);
      for (let i = 0; i < bufferSize; i++) output[i] = Math.random() * 2 - 1;

      const noise = audioCtx.createBufferSource();
      noise.buffer = noiseBuffer;
      noise.loop = true;

      const skidFilter = audioCtx.createBiquadFilter();
      skidFilter.type = 'bandpass';
      skidFilter.frequency.setValueAtTime(1100, audioCtx.currentTime);

      skidGain = audioCtx.createGain();
      skidGain.gain.setValueAtTime(0.0, audioCtx.currentTime);

      noise.connect(skidFilter);
      skidFilter.connect(skidGain);
      skidGain.connect(audioCtx.destination);
      noise.start();
    }

    function playBeep(freq = 440, duration = 0.15) {
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
      gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + duration);
    }

    function playCrashSound() {
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(110, audioCtx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(25, audioCtx.currentTime + 0.35);
      gain.gain.setValueAtTime(0.4, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.35);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.35);
      if (navigator.vibrate) navigator.vibrate([40, 20, 80]);
    }

    /* =========================================================================
       2. THREE.JS SCENE, SKYBOX & LIGHTING
       ========================================================================= */
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x120a1c);
    scene.fog = new THREE.FogExp2(0x1a0f26, 0.0028);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.2, 1200);
    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.15;
    document.getElementById('canvas-container').appendChild(renderer.domElement);

    // Warm Sun Directional Light
    const sunLight = new THREE.DirectionalLight(0xffaa54, 2.8);
    sunLight.position.set(220, 90, -160);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 10;
    sunLight.shadow.camera.far = 600;
    sunLight.shadow.camera.left = -260;
    sunLight.shadow.camera.right = 260;
    sunLight.shadow.camera.top = 260;
    sunLight.shadow.camera.bottom = -260;
    scene.add(sunLight);

    const hemiLight = new THREE.HemisphereLight(0xffbe76, 0x1d112b, 0.95);
    scene.add(hemiLight);

    // Distant Mountain Silhouettes
    const mtnGeo = new THREE.ConeGeometry(85, 90, 5);
    const mtnMat = new THREE.MeshStandardMaterial({ color: 0x160e22, roughness: 0.95 });
    for (let i = 0; i < 18; i++) {
      const ang = (i / 18) * Math.PI * 2;
      const rad = 420 + Math.sin(i * 3) * 60;
      const mtn = new THREE.Mesh(mtnGeo, mtnMat);
      mtn.position.set(Math.cos(ang) * rad, 15 + Math.sin(i * 2) * 10, Math.sin(ang) * rad);
      mtn.scale.set(1.2 + Math.cos(i) * 0.4, 0.8 + Math.sin(i) * 0.5, 1.2);
      scene.add(mtn);
    }

    /* =========================================================================
       3. PROCEDURAL TEXTURED ASPHALT & LARGER GRAND PRIX CIRCUIT
       ========================================================================= */
    function createAsphaltTexture() {
      const cvs = document.createElement('canvas');
      cvs.width = 512; cvs.height = 512;
      const ctx = cvs.getContext('2d');

      // Base Asphalt
      ctx.fillStyle = '#1c1b22';
      ctx.fillRect(0, 0, 512, 512);

      // Fine Asphalt Noise
      const imgData = ctx.getImageData(0, 0, 512, 512);
      const d = imgData.data;
      for (let i = 0; i < d.length; i += 4) {
        const n = (Math.random() - 0.5) * 22;
        d[i] = Math.min(255, Math.max(0, d[i] + n));
        d[i+1] = Math.min(255, Math.max(0, d[i+1] + n));
        d[i+2] = Math.min(255, Math.max(0, d[i+2] + n));
      }
      ctx.putImageData(imgData, 0, 0);

      // Tire Skid Marks (Racing Line)
      ctx.fillStyle = 'rgba(10, 8, 14, 0.35)';
      ctx.fillRect(140, 0, 70, 512);
      ctx.fillRect(302, 0, 70, 512);

      // Crisp White Boundary Lines
      ctx.fillStyle = '#f2f2f2';
      ctx.fillRect(24, 0, 10, 512);
      ctx.fillRect(478, 0, 10, 512);

      const tex = new THREE.CanvasTexture(cvs);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(1, 48);
      return tex;
    }

    // Scaled-Up Grand Prix Circuit (1.75x Scale)
    const TRACK_POINTS = [
      [0, -240], [120, -240], [210, -190], [225, -85], [165, -25],
      [180, 80], [105, 155], [0, 140], [-70, 190], [-155, 155],
      [-140, 50], [-210, -15], [-190, -140], [-95, -210]
    ];
    const curve = new THREE.CatmullRomCurve3(
      TRACK_POINTS.map(p => new THREE.Vector3(p[0], 0, p[1])),
      true, 'catmullrom', 0.15
    );

    const NUM_SAMPLES = 640;
    const splineNodes = [];
    let minX = Infinity, maxX = -Infinity, minZ = Infinity, maxZ = -Infinity;

    for (let i = 0; i < NUM_SAMPLES; i++) {
      const t = i / NUM_SAMPLES;
      const pt = curve.getPointAt(t);
      const tangent = curve.getTangentAt(t).normalize();
      const normal = new THREE.Vector3(-tangent.z, 0, tangent.x).normalize();
      splineNodes.push({ x: pt.x, z: pt.z, tx: tangent.x, tz: tangent.z, nx: normal.x, nz: normal.z });

      if (pt.x < minX) minX = pt.x;
      if (pt.x > maxX) maxX = pt.x;
      if (pt.z < minZ) minZ = pt.z;
      if (pt.z > maxZ) maxZ = pt.z;
    }

    const TRACK_WIDTH = 14.0;
    const HALF_WIDTH = TRACK_WIDTH * 0.5;

    // Textured Road Mesh
    const roadGeo = new THREE.BufferGeometry();
    const vertices = [], normals = [], uvs = [];

    for (let i = 0; i <= NUM_SAMPLES; i++) {
      const node = splineNodes[i % NUM_SAMPLES];
      const lx = node.x - node.nx * HALF_WIDTH, lz = node.z - node.nz * HALF_WIDTH;
      const rx = node.x + node.nx * HALF_WIDTH, rz = node.z + node.nz * HALF_WIDTH;
      vertices.push(lx, 0.02, lz, rx, 0.02, rz);
      normals.push(0, 1, 0, 0, 1, 0);
      uvs.push(0, i / 8, 1, i / 8);
    }
    const indices = [];
    for (let i = 0; i < NUM_SAMPLES; i++) {
      const v = i * 2;
      indices.push(v, v + 1, v + 2, v + 1, v + 3, v + 2);
    }
    roadGeo.setAttribute('position', new THREE.Float32BufferAttribute(vertices, 3));
    roadGeo.setAttribute('normal', new THREE.Float32BufferAttribute(normals, 3));
    roadGeo.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
    roadGeo.setIndex(indices);

    const roadMat = new THREE.MeshStandardMaterial({
      map: createAsphaltTexture(),
      roughness: 0.82,
      metalness: 0.12
    });
    const roadMesh = new THREE.Mesh(roadGeo, roadMat);
    roadMesh.receiveShadow = true;
    scene.add(roadMesh);

    // Trackside Metallic Armco Barrier
    const barrierMat = new THREE.MeshStandardMaterial({ color: 0x8892a0, metalness: 0.85, roughness: 0.25 });
    const barrierGeo = new THREE.BoxGeometry(0.25, 0.8, 3.2);
    for (let i = 0; i < NUM_SAMPLES; i += 6) {
      const node = splineNodes[i];
      const bL = new THREE.Mesh(barrierGeo, barrierMat);
      bL.position.set(node.x - node.nx * (HALF_WIDTH + 1.2), 0.42, node.z - node.nz * (HALF_WIDTH + 1.2));
      bL.rotation.y = Math.atan2(node.tx, node.tz);
      bL.castShadow = true;

      const bR = new THREE.Mesh(barrierGeo, barrierMat);
      bR.position.set(node.x + node.nx * (HALF_WIDTH + 1.2), 0.42, node.z + node.nz * (HALF_WIDTH + 1.2));
      bR.rotation.y = Math.atan2(node.tx, node.tz);
      bR.castShadow = true;

      scene.add(bL, bR);
    }

    // Ground Landscape
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(1000, 1000),
      new THREE.MeshStandardMaterial({ color: 0x110c18, roughness: 0.95 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    /* =========================================================================
       4. REALISTIC HYPERCAR (Metallic Clearcoat, LED Projectors, Brembo Brakes)
       ========================================================================= */
    function createHyperCar(primaryColor = 0xff5a20) {
      const carGroup = new THREE.Group();
      const chassis = new THREE.Group();
      carGroup.add(chassis);

      // Deep Metallic Clearcoat Paint
      const paintMat = new THREE.MeshStandardMaterial({
        color: primaryColor,
        metalness: 0.75,
        roughness: 0.22
      });
      const carbonMat = new THREE.MeshStandardMaterial({ color: 0x151518, roughness: 0.45, metalness: 0.35 });
      const glassMat = new THREE.MeshStandardMaterial({ color: 0x08080c, roughness: 0.08, metalness: 0.95 });
      const chromeMat = new THREE.MeshStandardMaterial({ color: 0xffffff, metalness: 0.95, roughness: 0.1 });
      const ledWhiteMat = new THREE.MeshBasicMaterial({ color: 0xfff3e0 });
      const ledRedMat = new THREE.MeshBasicMaterial({ color: 0xff1522 });

      // Main Monocoque
      const body = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.44, 4.3), paintMat);
      body.position.y = 0.44;
      body.castShadow = true;
      chassis.add(body);

      // Sloped Cockpit Glasshouse
      const cockpit = new THREE.Mesh(new THREE.BoxGeometry(1.36, 0.38, 1.95), glassMat);
      cockpit.position.set(0, 0.74, -0.12);
      cockpit.castShadow = true;
      chassis.add(cockpit);

      // Front Aero Splitter
      const splitter = new THREE.Mesh(new THREE.BoxGeometry(2.02, 0.08, 0.65), carbonMat);
      splitter.position.set(0, 0.22, 2.2);
      chassis.add(splitter);

      // LED Headlight Projectors
      const hlL = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.08, 0.15), ledWhiteMat);
      hlL.position.set(-0.65, 0.48, 2.14);
      const hlR = hlL.clone();
      hlR.position.x = 0.65;
      chassis.add(hlL, hlR);

      // Rear GT Wing with Endplates
      const wing = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.06, 0.45), carbonMat);
      wing.position.set(0, 1.04, -2.0);
      chassis.add(wing);

      const wingPostL = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.42, 0.14), carbonMat);
      wingPostL.position.set(-0.55, 0.82, -2.0);
      const wingPostR = wingPostL.clone();
      wingPostR.position.x = 0.55;
      chassis.add(wingPostL, wingPostR);

      // Rear Taillight Lightbar
      const taillight = new THREE.Mesh(new THREE.BoxGeometry(1.72, 0.06, 0.12), ledRedMat);
      taillight.position.set(0, 0.5, -2.14);
      chassis.add(taillight);

      // Dual Chrome Exhaust Tips
      const exhaustL = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 0.25, 12), chromeMat);
      exhaustL.rotation.x = Math.PI / 2;
      exhaustL.position.set(-0.28, 0.32, -2.16);
      const exhaustR = exhaustL.clone();
      exhaustR.position.x = 0.28;
      chassis.add(exhaustL, exhaustR);

      // Detailed Wheels with Brake Calipers
      const wheelGeo = new THREE.CylinderGeometry(0.36, 0.36, 0.32, 18);
      wheelGeo.rotateZ(Math.PI / 2);
      const tireMat = new THREE.MeshStandardMaterial({ color: 0x161618, roughness: 0.85 });
      const caliperMat = new THREE.MeshStandardMaterial({ color: 0xff5e00, metalness: 0.5, roughness: 0.3 });

      const wheels = [];
      const offsets = [
        [-0.98, 0.36, 1.35], [0.98, 0.36, 1.35],
        [-0.98, 0.36, -1.35], [0.98, 0.36, -1.35]
      ];
      offsets.forEach((pos, idx) => {
        const pivot = new THREE.Group();
        pivot.position.set(pos[0], pos[1], pos[2]);

        const wMesh = new THREE.Mesh(wheelGeo, tireMat);
        wMesh.castShadow = true;
        pivot.add(wMesh);

        // Caliper
        const cal = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.16, 0.18), caliperMat);
        cal.position.set(pos[0] > 0 ? -0.1 : 0.1, 0.12, 0);
        pivot.add(cal);

        chassis.add(pivot);
        wheels.push({ pivot, mesh: wMesh, isFront: idx < 2 });
      });

      return { root: carGroup, chassis, wheels };
    }

    // Spawn Player Car
    const playerCar = createHyperCar(0xff5e20);
    scene.add(playerCar.root);

    // Spawn 3 AI Rival Cars
    const aiColors = [0x22c55e, 0x3b82f6, 0xa855f7];
    const aiCars = aiColors.map((col, idx) => {
      const car = createHyperCar(col);
      scene.add(car.root);
      return {
        ...car,
        progress: 0.012 * (3 - idx),
        lateralOffset: (idx - 1) * 2.8,
        speed: 40.0 + idx * 2.0,
        laps: 0,
        score: 0
      };
    });

    /* =========================================================================
       5. GAME STATES & STARTING GRID
       ========================================================================= */
    let gameState = 'MENU'; // 'MENU' | 'COUNTDOWN' | 'RACING' | 'FINISHED'
    let countdownTimer = 3.8;
    const TOTAL_RACE_LAPS = 3;

    let player = {
      x: 0, z: 0, speed: 0, heading: 0, steer: 0,
      pitch: 0, roll: 0, progress: 0, laps: 0, score: 0
    };

    const startNode = splineNodes[0];
    player.x = startNode.x - startNode.nx * 2.5;
    player.z = startNode.z - startNode.nz * 2.5;
    player.heading = Math.atan2(startNode.tx, startNode.tz);
    playerCar.root.position.set(player.x, 0, player.z);
    playerCar.root.rotation.y = player.heading;

    /* =========================================================================
       6. INPUT ENGINE
       ========================================================================= */
    const keys = { gas: false, brake: false, left: false, right: false };

    window.addEventListener('keydown', (e) => {
      initAudio();
      if (e.key === 'w' || e.key === 'ArrowUp') keys.gas = true;
      if (e.key === 's' || e.key === 'ArrowDown') keys.brake = true;
      if (e.key === 'a' || e.key === 'ArrowLeft') keys.left = true;
      if (e.key === 'd' || e.key === 'ArrowRight') keys.right = true;
    });

    window.addEventListener('keyup', (e) => {
      if (e.key === 'w' || e.key === 'ArrowUp') keys.gas = false;
      if (e.key === 's' || e.key === 'ArrowDown') keys.brake = false;
      if (e.key === 'a' || e.key === 'ArrowLeft') keys.left = false;
      if (e.key === 'd' || e.key === 'ArrowRight') keys.right = false;
    });

    function bindTouch(id, key) {
      const btn = document.getElementById(id);
      btn.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        initAudio();
        btn.setPointerCapture(e.pointerId);
        keys[key] = true;
        btn.classList.add('pressed');
      });
      const end = (e) => {
        e.preventDefault();
        keys[key] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointercancel', end);
    }
    bindTouch('btn-gas', 'gas');
    bindTouch('btn-brake', 'brake');
    bindTouch('btn-left', 'left');
    bindTouch('btn-right', 'right');

    /* =========================================================================
       7. MENU TRANSITION & BUTTONS
       ========================================================================= */
    const menuOverlay = document.getElementById('menu-overlay');
    const hud = document.getElementById('hud');
    const radarContainer = document.getElementById('radar-container');
    const touchControls = document.getElementById('touch-controls');
    const countdownOverlay = document.getElementById('countdown-overlay');

    document.getElementById('btn-start-engine').addEventListener('click', () => {
      initAudio();
      menuOverlay.classList.add('hidden');
      hud.classList.add('active');
      radarContainer.classList.add('active');
      touchControls.classList.add('active');
      countdownOverlay.style.display = 'flex';
      gameState = 'COUNTDOWN';
    });

    /* =========================================================================
       8. MINIMAP RADAR
       ========================================================================= */
    const radarCanvas = document.getElementById('miniMapCanvas');
    const rCtx = radarCanvas.getContext('2d');

    function worldToRadar(wx, wz) {
      const pad = 12;
      const nx = (wx - minX) / (maxX - minX);
      const ny = (wz - minZ) / (maxZ - minZ);
      return {
        x: pad + nx * (radarCanvas.width - pad * 2),
        y: pad + ny * (radarCanvas.height - pad * 2)
      };
    }

    function renderRadar() {
      rCtx.clearRect(0, 0, radarCanvas.width, radarCanvas.height);

      rCtx.beginPath();
      rCtx.strokeStyle = 'rgba(255, 157, 59, 0.45)';
      rCtx.lineWidth = 4;
      rCtx.lineCap = 'round';
      rCtx.lineJoin = 'round';

      for (let i = 0; i < splineNodes.length; i += 4) {
        const pt = worldToRadar(splineNodes[i].x, splineNodes[i].z);
        if (i === 0) rCtx.moveTo(pt.x, pt.y);
        else rCtx.lineTo(pt.x, pt.y);
      }
      rCtx.closePath();
      rCtx.stroke();

      aiCars.forEach(ai => {
        const pt = worldToRadar(ai.root.position.x, ai.root.position.z);
        rCtx.fillStyle = '#ef4444';
        rCtx.beginPath();
        rCtx.arc(pt.x, pt.y, 3, 0, Math.PI * 2);
        rCtx.fill();
      });

      const pPt = worldToRadar(player.x, player.z);
      rCtx.save();
      rCtx.translate(pPt.x, pPt.y);
      rCtx.rotate(-player.heading);
      rCtx.fillStyle = '#22c55e';
      rCtx.beginPath();
      rCtx.moveTo(0, -5);
      rCtx.lineTo(4, 4);
      rCtx.lineTo(-4, 4);
      rCtx.closePath();
      rCtx.fill();
      rCtx.restore();
    }

    /* =========================================================================
       9. RESTART & SHARING
       ========================================================================= */
    const hudPos = document.getElementById('pos-badge');
    const hudLap = document.getElementById('hud-lap');
    const hudSpeed = document.getElementById('hud-speed');
    const hudTime = document.getElementById('hud-time');
    const countdownText = document.getElementById('countdown-text');
    const alertBanner = document.getElementById('alert-banner');
    const podiumModal = document.getElementById('podium-modal');

    let raceStartTime = 0;
    let lapStartTime = 0;
    let bestLapTime = Infinity;
    let lastCountdownBeep = -1;

    function formatTime(ms) {
      const totalSec = ms / 1000;
      const m = Math.floor(totalSec / 60);
      const s = Math.floor(totalSec % 60);
      const c = Math.floor((ms % 1000) / 10);
      return `${m}:${s < 10 ? '0' : ''}${s}.${c < 10 ? '0' : ''}${c}`;
    }

    document.getElementById('btn-race-again').addEventListener('click', () => {
      podiumModal.style.display = 'none';
      player.speed = 0;
      player.laps = 0;
      player.progress = 0;
      player.x = startNode.x - startNode.nx * 2.5;
      player.z = startNode.z - startNode.nz * 2.5;
      player.heading = Math.atan2(startNode.tx, startNode.tz);

      aiCars.forEach((ai, idx) => {
        ai.progress = 0.012 * (3 - idx);
        ai.laps = 0;
      });

      countdownTimer = 3.8;
      gameState = 'COUNTDOWN';
      countdownOverlay.style.display = 'flex';
    });

    document.getElementById('btn-share-ghost').addEventListener('click', () => {
      const dummyGhost = btoa(JSON.stringify([[0,0,0,0], [10,0,10,1]]));
      const url = `${window.location.origin}${window.location.pathname}?time=${Math.round(bestLapTime)}&ghost=${dummyGhost}`;
      if (navigator.clipboard) {
        navigator.clipboard.writeText(url);
        alert('Ghost Challenge link copied to clipboard!');
      } else {
        prompt('Copy your challenge URL:', url);
      }
    });

    /* =========================================================================
       10. MAIN ENGINE LOOP & CINEMATIC SHOWCASE CAMERA
       ========================================================================= */
    const clock = new THREE.Clock();
    let menuCamAngle = 0.4;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.06);

      // --- 1. CINEMATIC TITLE ORBIT CAMERA ---
      if (gameState === 'MENU') {
        menuCamAngle += dt * 0.28;
        const orbitRadius = 6.2;
        camera.position.x = player.x + Math.cos(menuCamAngle) * orbitRadius;
        camera.position.z = player.z + Math.sin(menuCamAngle) * orbitRadius;
        camera.position.y = 1.35 + Math.sin(menuCamAngle * 0.5) * 0.25;
        camera.lookAt(player.x, 0.7, player.z);
        renderer.render(scene, camera);
        return;
      }

      // --- 2. COUNTDOWN LOGIC ---
      if (gameState === 'COUNTDOWN') {
        countdownTimer -= dt;
        const currentCount = Math.ceil(countdownTimer - 0.8);

        if (currentCount > 0) {
          countdownText.innerText = currentCount;
          if (currentCount !== lastCountdownBeep) {
            playBeep(440, 0.15);
            lastCountdownBeep = currentCount;
          }
        } else if (countdownTimer > 0) {
          countdownText.innerText = 'GO!';
          countdownText.style.color = '#22c55e';
          if (lastCountdownBeep !== 0) {
            playBeep(880, 0.35);
            lastCountdownBeep = 0;
          }
        } else {
          gameState = 'RACING';
          countdownOverlay.style.display = 'none';
          raceStartTime = performance.now();
          lapStartTime = performance.now();
        }
      }

      // --- 3. PHYSICS & CAR HANDLING ---
      const maxSpeed = 54.0; // ~194 km/h
      const accel = 28.0;
      const braking = 40.0;
      const naturalFric = 12.0;

      if (gameState === 'RACING') {
        if (keys.gas) player.speed += accel * dt;
        else if (keys.brake) player.speed -= braking * dt;
        else {
          if (player.speed > 0) player.speed = Math.max(0, player.speed - naturalFric * dt);
          else if (player.speed < 0) player.speed = Math.min(0, player.speed + naturalFric * dt);
        }
      } else {
        player.speed = Math.max(0, player.speed - naturalFric * 2 * dt);
      }
      player.speed = THREE.MathUtils.clamp(player.speed, -10.0, maxSpeed);

      const steerSpeed = 2.3;
      if (keys.left) player.steer = THREE.MathUtils.lerp(player.steer, 1.0, dt * 10);
      else if (keys.right) player.steer = THREE.MathUtils.lerp(player.steer, -1.0, dt * 10);
      else player.steer = THREE.MathUtils.lerp(player.steer, 0.0, dt * 10);

      const turnMult = (player.speed / maxSpeed);
      player.heading += player.steer * steerSpeed * turnMult * dt;

      player.x += Math.sin(player.heading) * player.speed * dt;
      player.z += Math.cos(player.heading) * player.speed * dt;

      // Distance to Spline & Off-Track Penalty
      let minDist = Infinity, closestIdx = 0;
      for (let i = 0; i < NUM_SAMPLES; i += 2) {
        const dx = player.x - splineNodes[i].x;
        const dz = player.z - splineNodes[i].z;
        const d = dx * dx + dz * dz;
        if (d < minDist) { minDist = d; closestIdx = i; }
      }
      const lateralDist = Math.sqrt(minDist);

      if (lateralDist > HALF_WIDTH) {
        alertBanner.style.display = 'block';
        if (player.speed > 14.0) player.speed -= 35.0 * dt;
        if (navigator.vibrate && Math.random() < 0.25) navigator.vibrate(15);
      } else {
        alertBanner.style.display = 'none';
      }

      // Lap Progression
      const progressRatio = closestIdx / NUM_SAMPLES;
      if (player.progress > 0.85 && progressRatio < 0.15) {
        player.laps++;
        const lapTime = performance.now() - lapStartTime;
        if (lapTime < bestLapTime) bestLapTime = lapTime;
        lapStartTime = performance.now();

        if (player.laps >= TOTAL_RACE_LAPS) {
          gameState = 'FINISHED';
          podiumModal.style.display = 'flex';
          document.getElementById('podium-total-time').innerText = formatTime(performance.now() - raceStartTime);
          document.getElementById('podium-best-lap').innerText = formatTime(bestLapTime);
          document.getElementById('podium-pos').innerText = hudPos.innerText;
          document.getElementById('podium-rank').innerText = hudPos.innerText.includes('P1') ? '🏆 VICTORY!' : 'RACE FINISHED';
        }
      }
      player.progress = progressRatio;
      player.score = player.laps + player.progress;

      // --- 4. AI RIVALS ---
      if (gameState === 'RACING') {
        aiCars.forEach(ai => {
          ai.progress += (ai.speed / 720.0) * dt;
          if (ai.progress >= 1.0) {
            ai.progress -= 1.0;
            ai.laps++;
          }
          ai.score = ai.laps + ai.progress;

          const sampleIdx = Math.floor(ai.progress * NUM_SAMPLES) % NUM_SAMPLES;
          const node = splineNodes[sampleIdx];
          ai.root.position.x = node.x + node.nx * ai.lateralOffset;
          ai.root.position.z = node.z + node.nz * ai.lateralOffset;
          ai.root.rotation.y = Math.atan2(node.tx, node.tz);

          const dx = player.x - ai.root.position.x;
          const dz = player.z - ai.root.position.z;
          const dist = Math.sqrt(dx * dx + dz * dz);
          if (dist < 2.2) {
            playCrashSound();
            player.speed *= 0.75;
            player.x += dx * 0.4;
            player.z += dz * 0.4;
          }
        });
      }

      // --- 5. LIVE RACE POSITIONS ---
      const scores = [
        { id: 'player', score: player.score },
        ...aiCars.map((ai, i) => ({ id: `ai_${i}`, score: ai.score }))
      ];
      scores.sort((a, b) => b.score - a.score);
      const playerRank = scores.findIndex(s => s.id === 'player') + 1;
      hudPos.innerText = `P${playerRank} / 4`;

      // --- 6. SUSPENSION TILT & WHEEL ROTATION ---
      player.roll = THREE.MathUtils.lerp(player.roll, -player.steer * (player.speed / maxSpeed) * 0.22, dt * 8);
      player.pitch = THREE.MathUtils.lerp(player.pitch, keys.gas ? -0.04 : (keys.brake ? 0.08 : 0), dt * 8);

      playerCar.chassis.rotation.z = player.roll;
      playerCar.chassis.rotation.x = player.pitch;
      playerCar.root.position.set(player.x, 0, player.z);
      playerCar.root.rotation.y = player.heading;

      playerCar.wheels.forEach(w => {
        if (w.isFront) w.pivot.rotation.y = player.steer * 0.45;
        w.mesh.rotation.x += (player.speed * dt) / 0.36;
      });

      // --- 7. STABLE HORIZON BANKING CHASE CAMERA ---
      const chaseDist = 6.4;
      const camTargetX = player.x - Math.sin(player.heading) * chaseDist;
      const camTargetZ = player.z - Math.cos(player.heading) * chaseDist;

      camera.position.x = THREE.MathUtils.lerp(camera.position.x, camTargetX, dt * 10);
      camera.position.z = THREE.MathUtils.lerp(camera.position.z, camTargetZ, dt * 10);
      camera.position.y = THREE.MathUtils.lerp(camera.position.y, 2.15, dt * 10);

      const lookTarget = new THREE.Vector3(
        player.x + Math.sin(player.heading) * 4.0,
        0.85,
        player.z + Math.cos(player.heading) * 4.0
      );
      camera.lookAt(lookTarget);

      const bankAngle = THREE.MathUtils.clamp(-player.steer * 0.08, -0.1, 0.1);
      camera.up.set(Math.sin(bankAngle), Math.cos(bankAngle), 0).normalize();

      camera.fov = THREE.MathUtils.lerp(camera.fov, 60 + (player.speed / maxSpeed) * 12, dt * 4);
      camera.updateProjectionMatrix();

      // --- 8. AUDIO UPDATE ---
      if (engineOsc && audioCtx) {
        const rpmFreq = 48 + Math.abs(player.speed) * 4.2;
        engineOsc.frequency.setTargetAtTime(rpmFreq, audioCtx.currentTime, 0.05);

        const isSkidding = Math.abs(player.steer) > 0.4 && player.speed > 25.0;
        skidGain.gain.setTargetAtTime(isSkidding ? 0.12 : 0.0, audioCtx.currentTime, 0.08);
      }

      // --- 9. HUD METRICS ---
      hudSpeed.innerText = Math.round(Math.max(0, player.speed * 3.6));
      hudLap.innerText = `${Math.min(player.laps + 1, TOTAL_RACE_LAPS)} / ${TOTAL_RACE_LAPS}`;

      if (gameState === 'RACING') {
        hudTime.innerText = formatTime(performance.now() - raceStartTime);
      }

      renderRadar();
      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
