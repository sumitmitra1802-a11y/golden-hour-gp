<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Golden Hour GP — Custom Shader Edition</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
  html, body { width: 100%; height: 100%; overflow: hidden; background: #0b0710; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif; color: #fff; }
  #game-container { position: absolute; inset: 0; width: 100%; height: 100%; overflow: hidden; }
  canvas#webgl { display: block; width: 100%; height: 100%; }

  /* HUD Overlay */
  #hud { position: absolute; inset: 0; pointer-events: none; z-index: 10; display: none; }
  
  /* Top Bar */
  .hud-top { position: absolute; top: 16px; left: 16px; right: 16px; display: flex; justify-content: space-between; align-items: flex-start; }
  .hud-card { background: rgba(18, 10, 26, 0.72); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); border: 1px solid rgba(255, 170, 80, 0.25); border-radius: 12px; padding: 10px 16px; box-shadow: 0 8px 32px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.1); }
  
  .pos-box { display: flex; align-items: baseline; gap: 4px; }
  .pos-big { font-size: 38px; font-weight: 900; line-height: 1; color: #ffbe53; text-shadow: 0 0 20px rgba(255,170,50,0.6); }
  .pos-total { font-size: 16px; font-weight: 600; color: #a894b8; }
  .pos-label { font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: 1.5px; color: #ff9d3b; }

  .time-box { text-align: center; }
  .lap-badge { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 2px; color: #ffaa50; }
  .lap-time { font-size: 26px; font-weight: 800; font-variant-numeric: tabular-nums; letter-spacing: 0.5px; color: #fff; }
  .lap-splits { font-size: 12px; color: #bbb; display: flex; gap: 8px; justify-content: center; margin-top: 2px; }
  .split-val.best { color: #38ef7d; font-weight: 700; }

  /* Minimap */
  .minimap-card { width: 110px; height: 110px; padding: 6px; display: flex; align-items: center; justify-content: center; position: relative; }
  #minimap-canvas { width: 100%; height: 100%; }

  /* Bottom Gauge */
  .hud-bottom { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); display: flex; flex-direction: column; align-items: center; pointer-events: none; }
  .cluster { display: flex; align-items: flex-end; gap: 14px; background: rgba(14, 7, 22, 0.78); backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); border: 1px solid rgba(255, 160, 60, 0.35); border-radius: 20px; padding: 12px 24px; box-shadow: 0 10px 40px rgba(0,0,0,0.6), 0 0 30px rgba(255,120,20,0.15); }
  .speed-group { display: flex; align-items: baseline; gap: 4px; }
  .speed-val { font-size: 56px; font-weight: 900; line-height: 0.95; font-variant-numeric: tabular-nums; color: #fff; text-shadow: 0 0 25px rgba(255,180,80,0.4); }
  .speed-unit { font-size: 12px; font-weight: 800; letter-spacing: 1px; color: #ffaa50; text-transform: uppercase; }
  
  .gear-group { display: flex; flex-direction: column; align-items: center; border-left: 1px solid rgba(255,255,255,0.12); padding-left: 14px; }
  .gear-label { font-size: 9px; font-weight: 800; letter-spacing: 1.5px; color: #a894b8; text-transform: uppercase; }
  .gear-val { font-size: 32px; font-weight: 900; color: #ffbe53; line-height: 1; }

  /* Tachometer bar */
  .tacho-wrap { width: 180px; height: 6px; background: rgba(255,255,255,0.1); border-radius: 3px; overflow: hidden; margin-top: 6px; }
  .tacho-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #ff9d3b, #ff416c); transition: width 0.05s ease-out; }

  /* Draft / Slipstream indicator */
  #draft-badge { position: absolute; bottom: 105px; left: 50%; transform: translateX(-50%); background: linear-gradient(90deg, rgba(255,160,0,0.85), rgba(255,60,0,0.85)); color: #fff; font-size: 11px; font-weight: 900; letter-spacing: 2px; text-transform: uppercase; padding: 4px 14px; border-radius: 20px; box-shadow: 0 0 20px rgba(255,120,0,0.6); display: none; animation: pulseDraft 0.4s infinite alternate; }
  @keyframes pulseDraft { from { transform: translateX(-50%) scale(0.96); opacity: 0.85; } to { transform: translateX(-50%) scale(1.04); opacity: 1; } }

  /* Wrong Way Alert */
  #wrong-way { position: absolute; top: 38%; left: 50%; transform: translate(-50%, -50%); background: rgba(220, 20, 60, 0.9); border: 2px solid #fff; color: #fff; font-size: 26px; font-weight: 900; letter-spacing: 3px; padding: 12px 32px; border-radius: 12px; box-shadow: 0 0 40px rgba(255,0,0,0.8); display: none; text-transform: uppercase; animation: blinkAlert 0.3s infinite alternate; }
  @keyframes blinkAlert { from { opacity: 0.6; } to { opacity: 1; } }

  /* Start Gantry Lights */
  #gantry { position: absolute; top: 18%; left: 50%; transform: translateX(-50%); display: flex; gap: 14px; background: rgba(10, 5, 16, 0.88); padding: 14px 22px; border-radius: 16px; border: 1px solid rgba(255,160,80,0.3); box-shadow: 0 10px 40px rgba(0,0,0,0.8); display: none; }
  .light-col { display: flex; flex-direction: column; gap: 8px; align-items: center; }
  .gantry-bulb { width: 22px; height: 22px; border-radius: 50%; background: #221422; border: 2px solid #110814; transition: all 0.08s; }
  .gantry-bulb.red-on { background: #ff2233; box-shadow: 0 0 24px #ff2233, inset 0 0 8px #fff; }
  .gantry-bulb.green-on { background: #38ef7d; box-shadow: 0 0 30px #38ef7d, inset 0 0 10px #fff; }

  /* Touch Controls */
  #touch-controls { position: absolute; inset: 0; pointer-events: none; z-index: 15; display: none; }
  .touch-btn { position: absolute; width: 72px; height: 72px; border-radius: 50%; background: rgba(255, 170, 80, 0.18); border: 2px solid rgba(255, 180, 100, 0.4); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px); display: flex; align-items: center; justify-content: center; color: #fff; font-size: 22px; font-weight: 800; pointer-events: auto; touch-action: none; box-shadow: 0 6px 20px rgba(0,0,0,0.4); transition: transform 0.06s, background 0.06s; }
  .touch-btn:active, .touch-btn.active { background: rgba(255, 170, 80, 0.45); transform: scale(0.92); border-color: #ffbe53; }
  #btn-left { bottom: 32px; left: 24px; }
  #btn-right { bottom: 32px; left: 108px; }
  #btn-brake { bottom: 32px; right: 108px; background: rgba(255, 60, 80, 0.22); border-color: rgba(255, 80, 100, 0.45); font-size: 12px; }
  #btn-gas { bottom: 32px; right: 24px; width: 80px; height: 80px; background: rgba(56, 239, 125, 0.22); border-color: rgba(56, 239, 125, 0.5); font-size: 13px; font-weight: 900; }
  #btn-drift { bottom: 120px; right: 30px; width: 56px; height: 56px; background: rgba(180, 100, 255, 0.22); border-color: rgba(200, 120, 255, 0.45); font-size: 11px; }

  /* Menu Modal Screens */
  .overlay-screen { position: absolute; inset: 0; background: radial-gradient(circle at 50% 40%, rgba(38, 14, 48, 0.88), rgba(10, 5, 16, 0.96)); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px); z-index: 30; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 24px; text-align: center; }
  .game-title { font-size: clamp(34px, 6vw, 68px); font-weight: 900; letter-spacing: -1px; text-transform: uppercase; background: linear-gradient(135deg, #fff 20%, #ffbe53 60%, #ff416c 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; text-shadow: 0 10px 40px rgba(255,100,20,0.3); margin-bottom: 6px; }
  .game-subtitle { font-size: clamp(12px, 2vw, 16px); font-weight: 700; letter-spacing: 4px; text-transform: uppercase; color: #ffaa50; margin-bottom: 28px; }
  .btn-primary { background: linear-gradient(135deg, #ff9d3b, #ff416c); color: #fff; border: none; font-size: 16px; font-weight: 800; letter-spacing: 1.5px; text-transform: uppercase; padding: 16px 42px; border-radius: 30px; cursor: pointer; box-shadow: 0 8px 30px rgba(255,65,108,0.5), inset 0 1px 0 rgba(255,255,255,0.4); transition: transform 0.1s, box-shadow 0.1s; pointer-events: auto; }
  .btn-primary:hover { transform: scale(1.04); box-shadow: 0 12px 38px rgba(255,65,108,0.7); }
  .btn-primary:active { transform: scale(0.96); }

  .shader-badges { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; max-width: 580px; margin-top: 24px; }
  .badge { font-size: 10px; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; background: rgba(255,255,255,0.08); border: 1px solid rgba(255,170,80,0.25); color: #ffbe53; padding: 5px 12px; border-radius: 12px; }

  /* Results Screen */
  #results-screen { display: none; }
  .results-table { width: 100%; max-width: 440px; margin: 20px 0 28px; border-collapse: collapse; }
  .results-table th, .results-table td { padding: 10px 14px; text-align: left; font-size: 14px; border-bottom: 1px solid rgba(255,255,255,0.08); }
  .results-table th { font-size: 11px; text-transform: uppercase; letter-spacing: 1.5px; color: #ffaa50; }
  .results-table tr.player-row { background: rgba(255, 170, 80, 0.18); font-weight: 800; color: #ffbe53; }
</style>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>
</head>
<body>

<div id="game-container">
  <canvas id="webgl"></canvas>

  <!-- HUD Overlay -->
  <div id="hud">
    <div class="hud-top">
      <div class="hud-card pos-box">
        <div class="pos-big" id="hud-pos">1</div>
        <div class="pos-total">/ 8</div>
      </div>
      <div class="hud-card time-box">
        <div class="lap-badge" id="hud-lap">LAP 1 / 3</div>
        <div class="lap-time" id="hud-time">0:00.000</div>
        <div class="lap-splits">
          <span>BEST: <span id="hud-best" class="split-val">--:--.---</span></span>
          <span>LAST: <span id="hud-last" class="split-val">--:--.---</span></span>
        </div>
      </div>
      <div class="hud-card minimap-card">
        <canvas id="minimap-canvas" width="110" height="110"></canvas>
      </div>
    </div>

    <div id="draft-badge">⚡ SLIPSTREAM DRAFTING</div>
    <div id="wrong-way">⚠️ WRONG WAY</div>

    <div id="gantry">
      <div class="light-col"><div class="gantry-bulb" id="g0"></div></div>
      <div class="light-col"><div class="gantry-bulb" id="g1"></div></div>
      <div class="light-col"><div class="gantry-bulb" id="g2"></div></div>
      <div class="light-col"><div class="gantry-bulb" id="g3"></div></div>
      <div class="light-col"><div class="gantry-bulb" id="g4"></div></div>
    </div>

    <div class="hud-bottom">
      <div class="cluster">
        <div class="speed-group">
          <div class="speed-val" id="hud-speed">0</div>
          <div class="speed-unit">km/h</div>
        </div>
        <div class="gear-group">
          <div class="gear-label">Gear</div>
          <div class="gear-val" id="hud-gear">1</div>
        </div>
      </div>
      <div class="tacho-wrap">
        <div class="tacho-fill" id="hud-tacho"></div>
      </div>
    </div>
  </div>

  <!-- Touch Controls -->
  <div id="touch-controls">
    <div class="touch-btn" id="btn-left">◀</div>
    <div class="touch-btn" id="btn-right">▶</div>
    <div class="touch-btn" id="btn-drift">DRIFT</div>
    <div class="touch-btn" id="btn-brake">BRAKE</div>
    <div class="touch-btn" id="btn-gas">GAS</div>
  </div>

  <!-- Splash / Start Screen -->
  <div class="overlay-screen" id="start-screen">
    <div class="game-title">Golden Hour GP</div>
    <div class="game-subtitle">Custom Shader Circuit Edition</div>
    <button class="btn-primary" id="btn-start">ENTER RACE</button>
    <div class="shader-badges">
      <div class="badge">✨ GLSL Volumetric Sky & Sun</div>
      <div class="badge">🔥 Screen Heat Mirage & Flare</div>
      <div class="badge">🏁 PBR Asphalt & Sun Sheen</div>
      <div class="badge">🔴 Glowing Brake Discs</div>
      <div class="badge">💥 Exhaust Backfire Shader</div>
      <div class="badge">🏎️ Pearlescent Car Paint</div>
    </div>
  </div>

  <!-- Results Screen -->
  <div class="overlay-screen" id="results-screen">
    <div class="game-title" id="results-title">VICTORY!</div>
    <div class="game-subtitle" id="results-subtitle">3 LAPS COMPLETED</div>
    <table class="results-table" id="results-table">
      <thead>
        <tr><th>Pos</th><th>Driver</th><th>Best Lap</th><th>Total Time</th></tr>
      </thead>
      <tbody id="results-tbody"></tbody>
    </table>
    <button class="btn-primary" id="btn-restart">RACE AGAIN</button>
  </div>
</div>

<script type="module">
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

// ==========================================
// GAME STATE & CONSTANTS
// ==========================================
const STATES = { MENU: 0, COUNTDOWN: 1, RACING: 2, FINISHED: 3 };
let gameState = STATES.MENU;
let raceTime = 0, lapStartTime = 0;
let currentLap = 1, totalLaps = 3;
let bestLapTime = Infinity, lastLapTime = 0;
let checkpoint1 = false, checkpoint2 = false;
let isWrongWay = false;

// Physics constants
const MAX_SPEED = 46.0;
const ACCEL = 22.0;
const BRAKE_DECEL = 38.0;
const FRICTION = 3.8;
const MAX_STEER = 0.038;
const DRIFT_STEER_BOOST = 1.35;
const DRIFT_LATERAL_DAMP = 2.4;
const GRIP_LATERAL_DAMP = 9.5;

// ==========================================
// TRACK SPLINE DEFINITION & SAMPLES
// ==========================================
const TRACK_POINTS = [
  new THREE.Vector2(0, -150),
  new THREE.Vector2(75, -150),
  new THREE.Vector2(125, -118),
  new THREE.Vector2(138, -58),
  new THREE.Vector2(96, -18),
  new THREE.Vector2(108, 42),
  new THREE.Vector2(64, 92),
  new THREE.Vector2(4, 82),
  new THREE.Vector2(-38, 116),
  new THREE.Vector2(-92, 94),
  new THREE.Vector2(-84, 32),
  new THREE.Vector2(-124, -8),
  new THREE.Vector2(-112, -78),
  new THREE.Vector2(-58, -122)
];
const trackCurve = new THREE.SplineCurve(TRACK_POINTS);
const SAMPLE_COUNT = 600;
const TRACK_WIDTH = 13.0;
const HALF_WIDTH = TRACK_WIDTH * 0.5;

const trackSamples = [];
for (let i = 0; i < SAMPLE_COUNT; i++) {
  const t = i / SAMPLE_COUNT;
  const p = trackCurve.getPoint(t);
  const pNext = trackCurve.getPoint((i + 1) / SAMPLE_COUNT);
  const pPrev = trackCurve.getPoint((i - 1 + SAMPLE_COUNT) % SAMPLE_COUNT / SAMPLE_COUNT);
  
  const tangent = new THREE.Vector2().subVectors(pNext, pPrev).normalize();
  const normal = new THREE.Vector2(-tangent.y, tangent.x);
  
  // Curvature calculation
  const d1 = new THREE.Vector2().subVectors(pNext, p);
  const d0 = new THREE.Vector2().subVectors(p, pPrev);
  const angleDiff = Math.atan2(d1.y, d1.x) - Math.atan2(d0.y, d0.x);
  const k = Math.sin(angleDiff);

  trackSamples.push({
    x: p.x, z: p.y,
    tx: tangent.x, tz: tangent.y,
    nx: normal.x, nz: normal.y,
    curvature: k,
    progress: t
  });
}

function getClosestTrackSample(x, z, hintIndex = 0) {
  let bestDistSq = Infinity;
  let bestIdx = hintIndex;
  const range = 60;
  for (let offset = -range; offset <= range; offset++) {
    const idx = (hintIndex + offset + SAMPLE_COUNT) % SAMPLE_COUNT;
    const s = trackSamples[idx];
    const dx = x - s.x;
    const dz = z - s.z;
    const dSq = dx * dx + dz * dz;
    if (dSq < bestDistSq) {
      bestDistSq = dSq;
      bestIdx = idx;
    }
  }
  return { sample: trackSamples[bestIdx], index: bestIdx, distSq: bestDistSq };
}

// ==========================================
// THREE.JS SETUP & RENDERER
// ==========================================
const container = document.getElementById('game-container');
const canvas = document.getElementById('webgl');
const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(58, window.innerWidth / window.innerHeight, 0.1, 1000);
camera.position.set(0, 4, -10);

const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;

// ==========================================
// SHADER 1: ATMOSPHERIC SKY & SUN DOME
// ==========================================
const skyVertexShader = `
varying vec3 vWorldPosition;
varying vec2 vUv;
void main() {
  vUv = uv;
  vec4 worldPos = modelMatrix * vec4(position, 1.0);
  vWorldPosition = worldPos.xyz;
  gl_Position = projectionMatrix * viewMatrix * worldPos;
}
`;

const skyFragmentShader = `
uniform vec3 uSunPosition;
uniform float uTime;
varying vec3 vWorldPosition;
varying vec2 vUv;

// 3D Simplex noise for clouds
vec3 mod289(vec3 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
vec4 mod289(vec4 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
vec4 permute(vec4 x) { return mod289(((x*34.0)+1.0)*x); }
vec4 taylorInvSqrt(vec4 r) { return 1.79284291400159 - 0.85373472095314 * r; }

float snoise(vec3 v) {
  const vec2 C = vec2(1.0/6.0, 1.0/3.0);
  const vec4 D = vec4(0.0, 0.5, 1.0, 2.0);
  vec3 i  = floor(v + dot(v, C.yyy));
  vec3 x0 = v - i + dot(i, C.xxx);
  vec3 g = step(x0.yzx, x0.xyz);
  vec3 l = 1.0 - g;
  vec3 i1 = min(g.xyz, l.zxy);
  vec3 i2 = max(g.xyz, l.zxy);
  vec3 x1 = x0 - i1 + C.xxx;
  vec3 x2 = x0 - i2 + C.yyy;
  vec3 x3 = x0 - D.yyy;
  i = mod289(i);
  vec4 p = permute(permute(permute(
             i.z + vec4(0.0, i1.z, i2.z, 1.0))
           + i.y + vec4(0.0, i1.y, i2.y, 1.0))
           + i.x + vec4(0.0, i1.x, i2.x, 1.0));
  float n_ = 0.142857142857;
  vec3  ns = n_ * D.wyz - D.xzx;
  vec4 j = p - 49.0 * floor(p * ns.z * ns.z);
  vec4 x_ = floor(j * ns.z);
  vec4 y_ = floor(j - 7.0 * x_);
  vec4 x = x_ *ns.x + ns.yyyy;
  vec4 y = y_ *ns.x + ns.yyyy;
  vec4 h = 1.0 - abs(x) - abs(y);
  vec4 b0 = vec4(x.xy, y.xy);
  vec4 b1 = vec4(x.zw, y.zw);
  vec4 s0 = floor(b0)*2.0 + 1.0;
  vec4 s1 = floor(b1)*2.0 + 1.0;
  vec4 sh = -step(h, vec4(0.0));
  vec4 a0 = b0.xzyw + s0.xzyw*sh.xxyy;
  vec4 a1 = b1.xzyw + s1.xzyw*sh.zzww;
  vec3 p0 = vec3(a0.xy, h.x);
  vec3 p1 = vec3(a0.zw, h.y);
  vec3 p2 = vec3(a1.xy, h.z);
  vec3 p3 = vec3(a1.zw, h.w);
  vec4 norm = taylorInvSqrt(vec4(dot(p0,p0), dot(p1,p1), dot(p2, p2), dot(p3,p3)));
  p0 *= norm.x; p1 *= norm.y; p2 *= norm.z; p3 *= norm.w;
  vec4 m = max(0.6 - vec4(dot(x0,x0), dot(x1,x1), dot(x2,x2), dot(x3,x3)), 0.0);
  m = m * m;
  return 42.0 * dot(m*m, vec4(dot(p0,x0), dot(p1,x1), dot(p2,x2), dot(p3,x3)));
}

float fbm(vec3 p) {
  float v = 0.0;
  float a = 0.5;
  for (int i = 0; i < 4; i++) {
    v += a * snoise(p);
    p = p * 2.02 + vec3(1.2, 3.4, 5.6);
    a *= 0.5;
  }
  return v;
}

void main() {
  vec3 dir = normalize(vWorldPosition);
  vec3 sunDir = normalize(uSunPosition);
  float cosTheta = dot(dir, sunDir);
  
  // Sky Gradient (Sunset / Twilight Horizon)
  vec3 zenithColor = vec3(0.08, 0.04, 0.18);   // Deep dusk purple
  vec3 horizonColor = vec3(1.0, 0.45, 0.15);  // Vibrant amber orange
  vec3 groundHaze = vec3(0.18, 0.08, 0.12);   // Below horizon
  
  float h = max(dir.y, 0.0);
  vec3 sky = mix(horizonColor, zenithColor, pow(h, 0.45));
  if (dir.y < 0.0) {
    sky = mix(horizonColor, groundHaze, pow(-dir.y, 0.6));
  }

  // Sun Disk & Golden Corona
  float sunDisk = smoothstep(0.9982, 0.9997, cosTheta);
  float sunGlow = pow(max(cosTheta, 0.0), 12.0) * 1.8 + pow(max(cosTheta, 0.0), 64.0) * 2.5;
  vec3 sunColor = vec3(1.0, 0.92, 0.72) * 2.5;
  sky += (sunColor * sunDisk * 4.0) + (vec3(1.0, 0.55, 0.18) * sunGlow);

  // Procedural Animated Clouds
  if (dir.y > 0.02) {
    vec3 cloudPlane = dir / (dir.y + 0.12);
    vec3 cloudCoord = vec3(cloudPlane.xz * 0.28 + vec2(uTime * 0.012, uTime * 0.006), uTime * 0.01);
    float cloudNoise = fbm(cloudCoord) * 0.5 + 0.5;
    float cloudDensity = smoothstep(0.42, 0.78, cloudNoise) * smoothstep(0.02, 0.25, dir.y);
    
    // Cloud lighting: backlit golden undersides
    float sunForward = pow(max(dot(normalize(cloudPlane), sunDir), 0.0), 3.0);
    vec3 cloudLit = mix(vec3(0.35, 0.18, 0.28), vec3(1.0, 0.72, 0.35) * 1.8, sunForward);
    sky = mix(sky, cloudLit, cloudDensity * 0.85);
  }

  gl_FragColor = vec4(sky, 1.0);
}
`;

const sunPosition = new THREE.Vector3(220, 48, -260);
const skyGeo = new THREE.SphereGeometry(750, 32, 32);
const skyMat = new THREE.ShaderMaterial({
  vertexShader: skyVertexShader,
  fragmentShader: skyFragmentShader,
  uniforms: {
    uSunPosition: { value: sunPosition },
    uTime: { value: 0 }
  },
  side: THREE.BackSide,
  depthWrite: false
});
const skyDome = new THREE.Mesh(skyGeo, skyMat);
scene.add(skyDome);

// ==========================================
// LIGHTING
// ==========================================
const hemiLight = new THREE.HemisphereLight(0xffbe53, 0x221133, 0.8);
scene.add(hemiLight);

const sunLight = new THREE.DirectionalLight(0xffaa44, 2.2);
sunLight.position.copy(sunPosition);
sunLight.castShadow = true;
sunLight.shadow.mapSize.width = 2048;
sunLight.shadow.mapSize.height = 2048;
sunLight.shadow.camera.near = 10;
sunLight.shadow.camera.far = 800;
const d = 110;
sunLight.shadow.camera.left = -d;
sunLight.shadow.camera.right = d;
sunLight.shadow.camera.top = d;
sunLight.shadow.camera.bottom = -d;
sunLight.shadow.bias = -0.0004;
sunLight.shadow.camera.updateProjectionMatrix();
scene.add(sunLight);

// ==========================================
// SHADER 2: ASPHALT TRACK WITH ANISOTROPIC SUN SHEEN
// ==========================================
const trackVertexShader = `
varying vec2 vUv;
varying vec3 vWorldPos;
varying vec3 vNormal;
void main() {
  vUv = uv;
  vec4 wp = modelMatrix * vec4(position, 1.0);
  vWorldPos = wp.xyz;
  vNormal = normalize(normalMatrix * normal);
  gl_Position = projectionMatrix * viewMatrix * wp;
}
`;

const trackFragmentShader = `
uniform vec3 uSunPosition;
uniform vec3 uCameraPos;
uniform float uTime;
varying vec2 vUv;
varying vec3 vWorldPos;
varying vec3 vNormal;

// High-frequency hash for gravel grain
float hash(vec2 p) {
  p = fract(p * vec2(123.34, 456.21));
  p += dot(p, p + 45.32);
  return fract(p.x * p.y);
}

void main() {
  vec3 N = normalize(vNormal);
  vec3 V = normalize(uCameraPos - vWorldPos);
  vec3 L = normalize(uSunPosition - vWorldPos);
  vec3 H = normalize(L + V);

  float lateral = vUv.x; // 0.0 (left kerb) to 1.0 (right kerb)
  
  // Track surface zones
  bool isKerbLeft = lateral < 0.08;
  bool isKerbRight = lateral > 0.92;
  
  vec3 baseColor;
  float roughness = 0.85;
  float metallic = 0.12;

  if (isKerbLeft || isKerbRight) {
    // Red & White Kerbs with sawtooth rumble
    float kerbStripe = step(0.5, fract(vUv.y * 38.0));
    vec3 redKerb = vec3(0.85, 0.1, 0.15);
    vec3 whiteKerb = vec3(0.92, 0.90, 0.85);
    baseColor = mix(redKerb, whiteKerb, kerbStripe);
    roughness = 0.55;
  } else {
    // Asphalt road surface
    float grain = hash(vWorldPos.xz * 12.0) * 0.08;
    vec3 asphaltDark = vec3(0.12, 0.11, 0.13) + grain;
    
    // Racing Line Groove (darker rubber deposits in center groove)
    float groove = exp(-pow((lateral - 0.5) * 4.2, 2.0)) * 0.06;
    baseColor = asphaltDark - groove;

    // White Edge Lines
    if (abs(lateral - 0.12) < 0.012 || abs(lateral - 0.88) < 0.012) {
      baseColor = vec3(0.88, 0.82, 0.72);
      roughness = 0.45;
    }
  }

  // Diffuse Lighting with warm sunset tone
  float NdotL = max(dot(N, L), 0.0);
  vec3 diffuse = baseColor * (vec3(1.0, 0.65, 0.35) * NdotL + vec3(0.18, 0.12, 0.22));

  // Anisotropic Low-Angle Sun Specular Sheen (skimming reflection across hot road)
  float NdotH = max(dot(N, H), 0.0);
  float specPower = mix(18.0, 120.0, 1.0 - roughness);
  float spec = pow(NdotH, specPower) * (1.0 - roughness);
  vec3 specular = vec3(1.0, 0.85, 0.65) * spec * 1.8;

  // Heat Mirage Shimmer on distant asphalt
  float dist = length(uCameraPos - vWorldPos);
  float heatHaze = sin(vWorldPos.x * 2.0 + uTime * 4.0) * sin(vWorldPos.z * 2.0 + uTime * 3.5);
  if (dist > 40.0 && !isKerbLeft && !isKerbRight) {
    diffuse += vec3(0.1, 0.06, 0.04) * (heatHaze * 0.5 + 0.5) * smoothstep(40.0, 120.0, dist);
  }

  gl_FragColor = vec4(diffuse + specular, 1.0);
}
`;

const trackMat = new THREE.ShaderMaterial({
  vertexShader: trackVertexShader,
  fragmentShader: trackFragmentShader,
  uniforms: {
    uSunPosition: { value: sunPosition },
    uCameraPos: { value: new THREE.Vector3() },
    uTime: { value: 0 }
  },
  side: THREE.DoubleSide
});

// Build Track Mesh
const trackVerts = [];
const trackUvs = [];
const trackIndices = [];

for (let i = 0; i < SAMPLE_COUNT; i++) {
  const s = trackSamples[i];
  const nextS = trackSamples[(i + 1) % SAMPLE_COUNT];

  const pL = new THREE.Vector3(s.x - s.nx * HALF_WIDTH, 0.02, s.z - s.nz * HALF_WIDTH);
  const pR = new THREE.Vector3(s.x + s.nx * HALF_WIDTH, 0.02, s.z + s.nz * HALF_WIDTH);
  
  trackVerts.push(pL.x, pL.y, pL.z);
  trackVerts.push(pR.x, pR.y, pR.z);
  
  const v = i / 10.0;
  trackUvs.push(0.0, v);
  trackUvs.push(1.0, v);

  const idx0 = i * 2;
  const idx1 = idx0 + 1;
  const idx2 = ((i + 1) % SAMPLE_COUNT) * 2;
  const idx3 = idx2 + 1;

  trackIndices.push(idx0, idx2, idx1);
  trackIndices.push(idx1, idx2, idx3);
}

const trackGeo = new THREE.BufferGeometry();
trackGeo.setAttribute('position', new THREE.Float32BufferAttribute(trackVerts, 3));
trackGeo.setAttribute('uv', new THREE.Float32BufferAttribute(trackUvs, 2));
trackGeo.setIndex(trackIndices);
trackGeo.computeVertexNormals();

const trackMesh = new THREE.Mesh(trackGeo, trackMat);
trackMesh.receiveShadow = true;
scene.add(trackMesh);

// Terrain / Grass ground
const terrainGeo = new THREE.PlaneGeometry(800, 800);
const terrainMat = new THREE.MeshStandardMaterial({
  color: 0x1f1412,
  roughness: 0.95,
  metalness: 0.05
});
const terrain = new THREE.Mesh(terrainGeo, terrainMat);
terrain.rotation.x = -Math.PI / 2;
terrain.receiveShadow = true;
scene.add(terrain);

// ==========================================
// INSTANCED GPU ENVIRONMENT (TREES & LIGHTS)
// ==========================================
const treeCount = 280;
const treeTrunkGeo = new THREE.CylinderGeometry(0.3, 0.45, 3.5, 6);
const treeFoliageGeo = new THREE.ConeGeometry(2.4, 5.5, 7);
const treeTrunkMat = new THREE.MeshStandardMaterial({ color: 0x221410, roughness: 0.9 });
const treeFoliageMat = new THREE.MeshStandardMaterial({ color: 0x2b1c11, roughness: 0.85 });

const instancedTrunk = new THREE.InstancedMesh(treeTrunkGeo, treeTrunkMat, treeCount);
const instancedFoliage = new THREE.InstancedMesh(treeFoliageGeo, treeFoliageMat, treeCount);
instancedTrunk.castShadow = true;
instancedFoliage.castShadow = true;

const dummy = new THREE.Object3D();
let placedTrees = 0;
for (let i = 0; i < treeCount; i++) {
  const sample = trackSamples[(i * 13) % SAMPLE_COUNT];
  const side = i % 2 === 0 ? 1 : -1;
  const distOut = HALF_WIDTH + 8.0 + Math.random() * 32.0;
  const tx = sample.x + sample.nx * distOut * side;
  const tz = sample.z + sample.nz * distOut * side;

  dummy.position.set(tx, 1.75, tz);
  dummy.scale.setScalar(0.8 + Math.random() * 0.5);
  dummy.updateMatrix();
  instancedTrunk.setMatrixAt(placedTrees, dummy.matrix);

  dummy.position.set(tx, 4.8, tz);
  dummy.updateMatrix();
  instancedFoliage.setMatrixAt(placedTrees, dummy.matrix);
  placedTrees++;
}
scene.add(instancedTrunk);
scene.add(instancedFoliage);

// ==========================================
// SHADER 3: METALLIC PEARLESCENT CAR PAINT
// ==========================================
const carPaintVertexShader = `
varying vec3 vNormal;
varying vec3 vViewDir;
varying vec3 vWorldPos;
void main() {
  vec4 wp = modelMatrix * vec4(position, 1.0);
  vWorldPos = wp.xyz;
  vNormal = normalize(normalMatrix * normal);
  vViewDir = normalize(cameraPosition - wp.xyz);
  gl_Position = projectionMatrix * viewMatrix * wp;
}
`;

const carPaintFragmentShader = `
uniform vec3 uPrimaryColor;
uniform vec3 uSecondaryColor;
uniform vec3 uSunPosition;
varying vec3 vNormal;
varying vec3 vViewDir;
varying vec3 vWorldPos;

void main() {
  vec3 N = normalize(vNormal);
  vec3 V = normalize(vViewDir);
  vec3 L = normalize(uSunPosition - vWorldPos);
  vec3 H = normalize(L + V);

  // Dynamic Pearlescent Fresnel Shift
  float NdotV = max(dot(N, V), 0.0);
  float fresnel = pow(1.0 - NdotV, 3.2);
  vec3 basePaint = mix(uPrimaryColor, uSecondaryColor, fresnel);

  // Sunset Rim Lighting
  float NdotL = max(dot(N, L), 0.0);
  vec3 diffuse = basePaint * (vec3(1.0, 0.7, 0.4) * NdotL + vec3(0.2, 0.12, 0.25));

  // Sharp Specular Clearcoat Highlight
  float NdotH = max(dot(N, H), 0.0);
  float spec = pow(NdotH, 90.0) * 1.6;
  vec3 clearcoat = vec3(1.0, 0.9, 0.8) * spec;

  // Golden Sunset Rim Flare on vehicle silhouette
  vec3 rimGlow = vec3(1.0, 0.6, 0.2) * pow(1.0 - NdotV, 4.0) * max(dot(L, -V), 0.0);

  gl_FragColor = vec4(diffuse + clearcoat + rimGlow, 1.0);
}
`;

function createCarPaintMaterial(pColor, sColor) {
  return new THREE.ShaderMaterial({
    vertexShader: carPaintVertexShader,
    fragmentShader: carPaintFragmentShader,
    uniforms: {
      uPrimaryColor: { value: new THREE.Color(pColor) },
      uSecondaryColor: { value: new THREE.Color(sColor) },
      uSunPosition: { value: sunPosition }
    }
  });
}

// ==========================================
// SHADER 4: GLOWING BRAKE ROTOR SHADER
// ==========================================
const brakeRotorVertexShader = `
varying vec2 vUv;
varying vec3 vNormal;
void main() {
  vUv = uv;
  vNormal = normalize(normalMatrix * normal);
  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
`;

const brakeRotorFragmentShader = `
uniform float uHeat; // 0.0 (cold) to 1.0 (cherry red hot)
varying vec2 vUv;
varying vec3 vNormal;

void main() {
  float r = length(vUv - vec2(0.5));
  float discRing = smoothstep(0.18, 0.24, r) * (1.0 - smoothstep(0.44, 0.49, r));
  
  // Cold metal base
  vec3 coldSteel = vec3(0.25, 0.26, 0.28);
  
  // Glowing hot ember gradient: Deep Red -> Orange -> White Hot Core
  vec3 hotRed = vec3(1.0, 0.12, 0.02);
  vec3 hotOrange = vec3(1.0, 0.65, 0.08);
  vec3 hotWhite = vec3(1.0, 0.95, 0.7);
  
  vec3 glowColor = mix(hotRed, hotOrange, smoothstep(0.4, 0.8, uHeat));
  glowColor = mix(glowColor, hotWhite, smoothstep(0.8, 1.0, uHeat)) * (2.8 * uHeat);

  vec3 finalColor = mix(coldSteel, glowColor, uHeat * discRing);
  gl_FragColor = vec4(finalColor, discRing);
}
`;

function createBrakeRotorMaterial() {
  return new THREE.ShaderMaterial({
    vertexShader: brakeRotorVertexShader,
    fragmentShader: brakeRotorFragmentShader,
    uniforms: { uHeat: { value: 0.0 } },
    transparent: true,
    side: THREE.DoubleSide
  });
}

// ==========================================
// SHADER 5: EXHAUST BACKFIRE FLAME SHADER
// ==========================================
const flameVertexShader = `
varying vec2 vUv;
void main() {
  vUv = uv;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
`;

const flameFragmentShader = `
uniform float uTime;
uniform float uIntensity;
varying vec2 vUv;

void main() {
  if (uIntensity < 0.02) discard;
  
  // Flame shape profile along cone length
  float len = vUv.y;
  float radial = abs(vUv.x - 0.5) * 2.0;
  
  float shape = (1.0 - len) * (1.0 - radial);
  shape = pow(max(shape, 0.0), 1.8);

  // Animated plasma turbulence
  float flicker = sin(len * 24.0 - uTime * 45.0) * 0.15;
  shape = clamp(shape + flicker, 0.0, 1.0);

  // Core Blue -> Fiery Orange Envelope
  vec3 coreBlue = vec3(0.2, 0.6, 1.0) * 3.0;
  vec3 outerOrange = vec3(1.0, 0.35, 0.05) * 2.5;
  vec3 flameColor = mix(outerOrange, coreBlue, (1.0 - len) * (1.0 - radial));

  gl_FragColor = vec4(flameColor * uIntensity, shape * uIntensity);
}
`;

function createExhaustFlameMaterial() {
  return new THREE.ShaderMaterial({
    vertexShader: flameVertexShader,
    fragmentShader: flameFragmentShader,
    uniforms: {
      uTime: { value: 0 },
      uIntensity: { value: 0.0 }
    },
    transparent: true,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
    side: THREE.DoubleSide
  });
}

// ==========================================
// VEHICLE GEOMETRY BUILDER (LOFT CAR WITH ROTORS & FLAMES)
// ==========================================
function buildRaceCar(primaryColor, secondaryColor) {
  const carGroup = new THREE.Group();

  // Loft Body Profile
  const bodyMat = createCarPaintMaterial(primaryColor, secondaryColor);
  const bodyGeo = new THREE.BoxGeometry(1.85, 0.65, 4.3, 4, 2, 8);
  
  // Sculpt vertices for aerodynamics
  const pos = bodyGeo.attributes.position;
  for (let i = 0; i < pos.count; i++) {
    let x = pos.getX(i);
    let y = pos.getY(i);
    let z = pos.getZ(i);

    // Front nose cone taper
    if (z > 0.8) {
      x *= 0.65;
      y *= 0.45;
    }
    // Cockpit cabin bubble
    if (z > -0.6 && z < 0.6 && y > 0.1) {
      y *= 1.45;
      x *= 0.85;
    }
    // Rear diffuser taper
    if (z < -1.2) {
      x *= 0.9;
    }
    pos.setXYZ(i, x, y, z);
  }
  bodyGeo.computeVertexNormals();
  const bodyMesh = new THREE.Mesh(bodyGeo, bodyMat);
  bodyMesh.position.y = 0.52;
  bodyMesh.castShadow = true;
  carGroup.add(bodyMesh);

  // Carbon Fiber Cockpit Window
  const glassGeo = new THREE.BoxGeometry(1.2, 0.42, 1.4);
  const glassMat = new THREE.MeshStandardMaterial({ color: 0x110818, roughness: 0.1, metalness: 0.95 });
  const glassMesh = new THREE.Mesh(glassGeo, glassMat);
  glassMesh.position.set(0, 0.78, -0.05);
  carGroup.add(glassMesh);

  // Rear Wing / Spoiler
  const wingMat = new THREE.MeshStandardMaterial({ color: 0x1a121e, roughness: 0.4 });
  const wing = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.08, 0.42), wingMat);
  wing.position.set(0, 0.92, -1.9);
  wing.castShadow = true;
  carGroup.add(wing);

  const strutL = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.35, 0.18), wingMat);
  strutL.position.set(-0.6, 0.72, -1.85);
  const strutR = strutL.clone();
  strutR.position.x = 0.6;
  carGroup.add(strutL);
  carGroup.add(strutR);

  // Wheels & Glowing Brake Rotors
  const wheelGeo = new THREE.CylinderGeometry(0.38, 0.38, 0.32, 16);
  wheelGeo.rotateZ(Math.PI / 2);
  const tyreMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a, roughness: 0.9 });
  const discGeo = new THREE.PlaneGeometry(0.52, 0.52);
  discGeo.rotateY(Math.PI / 2);

  const wheels = [];
  const brakeMats = [];
  const wheelOffsets = [
    { x: -0.92, y: 0.38, z: 1.32, isFront: true },
    { x:  0.92, y: 0.38, z: 1.32, isFront: true },
    { x: -0.92, y: 0.38, z: -1.32, isFront: false },
    { x:  0.92, y: 0.38, z: -1.32, isFront: false }
  ];

  wheelOffsets.forEach(cfg => {
    const wGroup = new THREE.Group();
    wGroup.position.set(cfg.x, cfg.y, cfg.z);

    const tyreMesh = new THREE.Mesh(wheelGeo, tyreMat);
    tyreMesh.castShadow = true;
    wGroup.add(tyreMesh);

    // Glowing Brake Disc attached inside wheel
    const bMat = createBrakeRotorMaterial();
    brakeMats.push(bMat);
    const discMesh = new THREE.Mesh(discGeo, bMat);
    discMesh.position.x = cfg.x > 0 ? -0.1 : 0.1;
    wGroup.add(discMesh);

    carGroup.add(wGroup);
    wheels.push({ group: wGroup, mesh: tyreMesh, isFront: cfg.isFront });
  });

  // Dual Exhaust Flame Emitters
  const flameGeo = new THREE.ConeGeometry(0.12, 1.1, 8);
  flameGeo.rotateX(-Math.PI / 2);
  flameGeo.translate(0, 0, -0.55);

  const flameMatL = createExhaustFlameMaterial();
  const flameMatR = createExhaustFlameMaterial();

  const flameL = new THREE.Mesh(flameGeo, flameMatL);
  flameL.position.set(-0.38, 0.36, -2.15);
  const flameR = new THREE.Mesh(flameGeo, flameMatR);
  flameR.position.set(0.38, 0.36, -2.15);

  carGroup.add(flameL);
  carGroup.add(flameR);

  return {
    group: carGroup,
    wheels,
    brakeMats,
    flameMats: [flameMatL, flameMatR],
    brakeHeat: 0.0,
    flameTimer: 0.0
  };
}

// ==========================================
// DRIVER ENTITIES (PLAYER & 7 AI RIVALS)
// ==========================================
const RIVAL_PALETTES = [
  { p: 0x2266ff, s: 0x8822ff, name: "V. Rossi" },
  { p: 0x38ef7d, s: 0x11998e, name: "A. Senna" },
  { p: 0xff3b30, s: 0xff9500, name: "M. Verstappen" },
  { p: 0xaf52de, s: 0xff2d55, name: "L. Hamilton" },
  { p: 0xffcc00, s: 0xff3b30, name: "C. Leclerc" },
  { p: 0x00c7be, s: 0x30b0c7, name: "F. Alonso" },
  { p: 0xff9500, s: 0xffcc00, name: "L. Norris" }
];

const player = {
  ...buildRaceCar(0xff7700, 0xff1144),
  x: 0, z: -140,
  vx: 0, vz: 0,
  speed: 0,
  heading: Math.PI / 2,
  steer: 0,
  gear: 1,
  gearShiftSnap: 0,
  isDrifting: false,
  sampleIndex: 0,
  lap: 1,
  lapDist: 0,
  totalDist: 0,
  name: "You"
};
scene.add(player.group);

const rivals = [];
RIVAL_PALETTES.forEach((pal, idx) => {
  const rCar = buildRaceCar(pal.p, pal.s);
  const startSampleIdx = (SAMPLE_COUNT - 8 * (idx + 1)) % SAMPLE_COUNT;
  const s = trackSamples[startSampleIdx];
  const side = (idx % 2 === 0 ? 1 : -1) * 2.8;

  const rivalObj = {
    ...rCar,
    x: s.x + s.nx * side,
    z: s.z + s.nz * side,
    speed: 0,
    heading: Math.atan2(s.tx, s.tz),
    steer: 0,
    sampleIndex: startSampleIdx,
    targetSpeed: MAX_SPEED * (0.88 + Math.random() * 0.12),
    lateralOffset: side + (Math.random() - 0.5) * 1.5,
    lap: 1,
    lapDist: 0,
    totalDist: 0,
    name: pal.name,
    bestLap: Infinity
  };
  rivals.push(rivalObj);
  scene.add(rivalObj.group);
});

// Position player on start grid
const pStart = trackSamples[0];
player.x = pStart.x - pStart.nx * 2.5;
player.z = pStart.z - pStart.nz * 2.5;
player.heading = Math.atan2(pStart.tx, pStart.tz);

// ==========================================
// CINEMATIC CAMERA SYSTEM
// ==========================================
const cameraRig = {
  currentPos: new THREE.Vector3(player.x, 3.0, player.z - 8.0),
  targetPos: new THREE.Vector3(),
  currentLook: new THREE.Vector3(player.x, 1.0, player.z + 4.0),
  roll: 0
};

// ==========================================
// SHADER 6: SCREEN HEAT MIRAGE, FLARE & SPEED STREAKS (POST-PASS)
// ==========================================
const screenShader = {
  uniforms: {
    tDiffuse: { value: null },
    uTime: { value: 0 },
    uSpeedRatio: { value: 0 },
    uSlipstream: { value: 0 },
    uSunScreenPos: { value: new THREE.Vector2(0.8, 0.7) },
    uAspect: { value: window.innerWidth / window.innerHeight }
  },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D tDiffuse;
    uniform float uTime;
    uniform float uSpeedRatio;
    uniform float uSlipstream;
    uniform vec2 uSunScreenPos;
    uniform float uAspect;
    varying vec2 vUv;

    void main() {
      vec2 uv = vUv;
      vec2 center = vec2(0.5);

      // Radial High-Speed Chromatic Aberration
      vec2 dirToCenter = uv - center;
      float distCenter = length(dirToCenter);
      float aberration = pow(uSpeedRatio, 2.5) * 0.016 + (uSlipstream * 0.02);

      vec2 rUv = uv + dirToCenter * aberration;
      vec2 gUv = uv;
      vec2 bUv = uv - dirToCenter * aberration;

      // Heat Mirage Wiggle on Lower Screen Quarter (Exhaust & Asphalt)
      if (uv.y < 0.42) {
        float wave = sin(uv.y * 80.0 + uTime * 18.0) * cos(uv.x * 60.0 + uTime * 14.0);
        float mirageAmount = (1.0 - uv.y / 0.42) * 0.0035 * (0.4 + uSpeedRatio * 0.6);
        rUv.x += wave * mirageAmount;
        gUv.x += wave * mirageAmount;
        bUv.x += wave * mirageAmount;
      }

      float r = texture2D(tDiffuse, rUv).r;
      float g = texture2D(tDiffuse, gUv).g;
      float b = texture2D(tDiffuse, bUv).b;
      vec3 color = vec3(r, g, b);

      // Golden Sun Lens Flare Anamorphic Streak
      vec2 toSun = uv - uSunScreenPos;
      toSun.x *= uAspect;
      float sunDist = length(toSun);
      float flare = exp(-sunDist * 8.0) * 0.45 + exp(-abs(toSun.y) * 45.0) * exp(-abs(toSun.x) * 1.5) * 0.25;
      color += vec3(1.0, 0.65, 0.25) * flare;

      // Speed Warp Streaks near Screen Edges
      if (uSpeedRatio > 0.65) {
        float angle = atan(dirToCenter.y, dirToCenter.x);
        float streak = sin(angle * 64.0 + uTime * 30.0) * pow(distCenter, 3.0) * (uSpeedRatio - 0.65) * 0.8;
        color += vec3(1.0, 0.8, 0.5) * max(streak, 0.0);
      }

      // Vignette
      float vig = smoothstep(0.9, 0.35, distCenter);
      color *= mix(0.72, 1.0, vig);

      gl_FragColor = vec4(color, 1.0);
    }
  `
};

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));

const screenPass = new ShaderPass(screenShader);
composer.addPass(screenPass);

const outputPass = new OutputPass();
composer.addPass(outputPass);

// ==========================================
// PROCEDURAL WEB AUDIO SYNTHESIZER
// ==========================================
let audioCtx = null;
let engineOsc = null, engineGain = null;
let skidNoise = null, skidGain = null;

function initAudio() {
  if (audioCtx) return;
  const AudioContext = window.AudioContext || window.webkitAudioContext;
  audioCtx = new AudioContext();

  // Engine Synth (Dual Sawtooth + Sub)
  engineOsc = audioCtx.createOscillator();
  engineOsc.type = 'sawtooth';
  engineOsc.frequency.setValueAtTime(65, audioCtx.currentTime);

  const filter = audioCtx.createBiquadFilter();
  filter.type = 'lowpass';
  filter.frequency.setValueAtTime(450, audioCtx.currentTime);

  engineGain = audioCtx.createGain();
  engineGain.gain.setValueAtTime(0.18, audioCtx.currentTime);

  engineOsc.connect(filter);
  filter.connect(engineGain);
  engineGain.connect(audioCtx.destination);
  engineOsc.start();

  // Tyre Skid Noise Generator
  const bufferSize = audioCtx.sampleRate * 2;
  const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
  const output = noiseBuffer.getChannelData(0);
  for (let i = 0; i < bufferSize; i++) {
    output[i] = Math.random() * 2 - 1;
  }
  skidNoise = audioCtx.createBufferSource();
  skidNoise.buffer = noiseBuffer;
  skidNoise.loop = true;

  const skidFilter = audioCtx.createBiquadFilter();
  skidFilter.type = 'bandpass';
  skidFilter.frequency.setValueAtTime(1200, audioCtx.currentTime);

  skidGain = audioCtx.createGain();
  skidGain.gain.setValueAtTime(0.0, audioCtx.currentTime);

  skidNoise.connect(skidFilter);
  skidFilter.connect(skidGain);
  skidGain.connect(audioCtx.destination);
  skidNoise.start();
}

function playBackfirePop() {
  if (!audioCtx) return;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'triangle';
  osc.frequency.setValueAtTime(140, audioCtx.currentTime);
  osc.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.08);

  gain.gain.setValueAtTime(0.35, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.08);

  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start();
  osc.stop(audioCtx.currentTime + 0.09);
}

function playBeep(freq = 440, duration = 0.12) {
  if (!audioCtx) return;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
  gain.gain.setValueAtTime(0.25, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start();
  osc.stop(audioCtx.currentTime + duration);
}

// ==========================================
// INPUT CONTROLLER
// ==========================================
const keys = { gas: false, brake: false, left: false, right: false, drift: false };

window.addEventListener('keydown', e => {
  if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.gas = true;
  if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.brake = true;
  if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
  if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
  if (e.code === 'Space') keys.drift = true;
});

window.addEventListener('keyup', e => {
  if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.gas = false;
  if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.brake = false;
  if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
  if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
  if (e.code === 'Space') keys.drift = false;
});

// Touch buttons binding
function setupTouch(id, keyName) {
  const el = document.getElementById(id);
  const activate = e => { e.preventDefault(); keys[keyName] = true; el.classList.add('active'); };
  const deactivate = e => { e.preventDefault(); keys[keyName] = false; el.classList.remove('active'); };
  el.addEventListener('pointerdown', activate);
  el.addEventListener('pointerup', deactivate);
  el.addEventListener('pointercancel', deactivate);
  el.addEventListener('pointerleave', deactivate);
}
setupTouch('btn-left', 'left');
setupTouch('btn-right', 'right');
setupTouch('btn-gas', 'gas');
setupTouch('btn-brake', 'brake');
setupTouch('btn-drift', 'drift');

// ==========================================
// RACE START & GANTRY SEQUENCE
// ==========================================
let gantryTimer = 0;
let gantryStep = 0;

function startRaceFlow() {
  initAudio();
  document.getElementById('start-screen').style.display = 'none';
  document.getElementById('hud').style.display = 'block';
  if ('ontouchstart' in window || navigator.maxTouchPoints > 0) {
    document.getElementById('touch-controls').style.display = 'block';
  }
  
  gameState = STATES.COUNTDOWN;
  gantryTimer = 0;
  gantryStep = 0;
  document.getElementById('gantry').style.display = 'flex';
  for (let i = 0; i < 5; i++) {
    document.getElementById(`g${i}`).className = 'gantry-bulb';
  }
}

document.getElementById('btn-start').addEventListener('click', startRaceFlow);
document.getElementById('btn-restart').addEventListener('click', () => {
  location.reload();
});

// ==========================================
// MAIN UPDATE & PHYSICS LOOP
// ==========================================
let lastTime = performance.now();

function update(dt) {
  const timeSec = performance.now() * 0.001;

  // Update Global Shader Uniforms
  skyMat.uniforms.uTime.value = timeSec;
  trackMat.uniforms.uTime.value = timeSec;
  trackMat.uniforms.uCameraPos.value.copy(camera.position);

  // Gantry Countdown Logic
  if (gameState === STATES.COUNTDOWN) {
    gantryTimer += dt;
    if (gantryTimer >= 0.7 && gantryStep < 5) {
      document.getElementById(`g${gantryStep}`).classList.add('red-on');
      playBeep(420, 0.15);
      gantryStep++;
      gantryTimer = 0;
    } else if (gantryStep === 5 && gantryTimer >= 1.0) {
      for (let i = 0; i < 5; i++) {
        const b = document.getElementById(`g${i}`);
        b.className = 'gantry-bulb green-on';
      }
      playBeep(840, 0.4);
      gameState = STATES.RACING;
      raceTime = 0;
      lapStartTime = 0;
      setTimeout(() => {
        document.getElementById('gantry').style.display = 'none';
      }, 1200);
    }
  }

  if (gameState === STATES.RACING) {
    raceTime += dt;
  }

  // ----------------------------------------
  // PLAYER PHYSICS
  // ----------------------------------------
  const steerInput = (keys.left ? 1 : 0) - (keys.right ? 1 : 0);
  player.isDrifting = keys.drift && Math.abs(player.speed) > 14.0;

  const steerRate = player.isDrifting ? MAX_STEER * DRIFT_STEER_BOOST : MAX_STEER;
  player.steer = THREE.MathUtils.lerp(player.steer, steerInput * steerRate, dt * 10.0);
  player.heading += player.steer * (player.speed / MAX_SPEED) * (dt * 60.0);

  // Acceleration / Braking
  if (gameState === STATES.RACING) {
    if (keys.gas) {
      player.speed += ACCEL * dt;
    } else if (keys.brake) {
      player.speed -= BRAKE_DECEL * dt;
      player.brakeHeat = Math.min(1.0, player.brakeHeat + dt * 2.2);
    } else {
      player.speed -= Math.sign(player.speed) * FRICTION * dt;
    }
  }
  player.speed = THREE.MathUtils.clamp(player.speed, -12.0, MAX_SPEED);

  // Brake disc heat dissipation
  if (!keys.brake && !player.isDrifting) {
    player.brakeHeat = Math.max(0.0, player.brakeHeat - dt * 1.4);
  } else if (player.isDrifting) {
    player.brakeHeat = Math.min(1.0, player.brakeHeat + dt * 1.6);
  }

  // Update Player Brake Shader Uniforms
  player.brakeMats.forEach(m => m.uniforms.uHeat.value = player.brakeHeat);

  // Gear & Backfire Pop Logic
  const prevGear = player.gear;
  const speedRatio = Math.max(0, player.speed / MAX_SPEED);
  player.gear = Math.min(6, Math.max(1, Math.floor(speedRatio * 5.8) + 1));

  if (player.gear !== prevGear) {
    player.gearShiftSnap = 1.0;
    player.flameTimer = 0.22; // Trigger flame jet
    playBackfirePop();
  }
  player.gearShiftSnap = Math.max(0.0, player.gearShiftSnap - dt * 3.5);

  // Throttle release flame pops
  if (!keys.gas && player.speed > 28.0 && Math.random() < 0.04 && player.flameTimer <= 0) {
    player.flameTimer = 0.18;
    playBackfirePop();
  }

  if (player.flameTimer > 0) {
    player.flameTimer -= dt;
    player.flameMats.forEach(m => {
      m.uniforms.uTime.value = timeSec;
      m.uniforms.uIntensity.value = Math.min(1.0, player.flameTimer * 5.0);
    });
  } else {
    player.flameMats.forEach(m => m.uniforms.uIntensity.value = 0.0);
  }

  // Velocity integration
  const forwardX = Math.sin(player.heading);
  const forwardZ = Math.cos(player.heading);
  player.vx = forwardX * player.speed;
  player.vz = forwardZ * player.speed;

  player.x += player.vx * dt;
  player.z += player.vz * dt;

  player.group.position.set(player.x, 0, player.z);
  player.group.rotation.y = player.heading;

  // Steering wheel mesh rotations
  player.wheels.forEach(w => {
    w.mesh.rotation.x += (player.speed * dt) / 0.38;
    if (w.isFront) {
      w.group.rotation.y = player.steer * 8.0;
    }
  });

  // Track Progress & Lap Checkpoints
  const pTrack = getClosestTrackSample(player.x, player.z, player.sampleIndex);
  player.sampleIndex = pTrack.index;
  player.lapDist = pTrack.sample.progress;

  // Check Wrong Way
  const trackHeading = Math.atan2(pTrack.sample.tx, pTrack.sample.tz);
  const headDiff = Math.abs(THREE.MathUtils.euclideanModulo(player.heading - trackHeading + Math.PI, Math.PI * 2) - Math.PI);
  isWrongWay = headDiff > Math.PI * 0.65;
  document.getElementById('wrong-way').style.display = isWrongWay ? 'block' : 'none';

  // Checkpoints for valid lap timing
  if (pTrack.sample.progress > 0.33 && pTrack.sample.progress < 0.45) checkpoint1 = true;
  if (pTrack.sample.progress > 0.66 && pTrack.sample.progress < 0.78) checkpoint2 = true;

  if (pTrack.sample.progress < 0.08 && checkpoint1 && checkpoint2) {
    checkpoint1 = false;
    checkpoint2 = false;
    const curLapTime = raceTime - lapStartTime;
    lastLapTime = curLapTime;
    if (curLapTime < bestLapTime) bestLapTime = curLapTime;
    lapStartTime = raceTime;
    player.lap++;

    if (player.lap > totalLaps) {
      finishRace();
    }
  }
  player.totalDist = (player.lap - 1) + player.lapDist;

  // ----------------------------------------
  // AI RIVALS UPDATE
  // ----------------------------------------
  rivals.forEach(r => {
    const rTrack = getClosestTrackSample(r.x, r.z, r.sampleIndex);
    r.sampleIndex = rTrack.index;
    r.lapDist = rTrack.sample.progress;
    r.totalDist = (r.lap - 1) + r.lapDist;

    // Target node along racing line with lateral offset
    const lookAheadIdx = (r.sampleIndex + 14) % SAMPLE_COUNT;
    const targetSample = trackSamples[lookAheadIdx];
    const targetX = targetSample.x + targetSample.nx * r.lateralOffset;
    const targetZ = targetSample.z + targetSample.nz * r.lateralOffset;

    const dx = targetX - r.x;
    const dz = targetZ - r.z;
    const targetHeading = Math.atan2(dx, dz);

    let angleDiff = targetHeading - r.heading;
    while (angleDiff > Math.PI) angleDiff -= Math.PI * 2;
    while (angleDiff < -Math.PI) angleDiff += Math.PI * 2;

    r.heading += angleDiff * Math.min(1.0, dt * 4.2);

    // Curvature-based Braking & Throttle
    const curveAbs = Math.abs(targetSample.curvature);
    const cornerSpeedLimit = THREE.MathUtils.lerp(r.targetSpeed, r.targetSpeed * 0.42, curveAbs * 22.0);
    
    if (gameState === STATES.RACING) {
      if (r.speed < cornerSpeedLimit) {
        r.speed = Math.min(cornerSpeedLimit, r.speed + ACCEL * 0.85 * dt);
        r.brakeHeat = Math.max(0.0, r.brakeHeat - dt * 1.5);
      } else {
        r.speed = Math.max(cornerSpeedLimit, r.speed - BRAKE_DECEL * 0.85 * dt);
        r.brakeHeat = Math.min(1.0, r.brakeHeat + dt * 2.0);
      }
    }

    r.x += Math.sin(r.heading) * r.speed * dt;
    r.z += Math.cos(r.heading) * r.speed * dt;

    r.group.position.set(r.x, 0, r.z);
    r.group.rotation.y = r.heading;

    // Update AI brake & flame shaders
    r.brakeMats.forEach(m => m.uniforms.uHeat.value = r.brakeHeat);
    r.wheels.forEach(w => w.mesh.rotation.x += (r.speed * dt) / 0.38);

    // AI Lap wrap
    if (rTrack.sample.progress > 0.95 && r.sampleIndex < 30) {
      r.lap++;
    }
  });

  // Check Slipstream Drafting behind rival ahead
  let isDrafting = false;
  rivals.forEach(r => {
    const rx = r.x - player.x;
    const rz = r.z - player.z;
    const distToRival = Math.sqrt(rx * rx + rz * rz);
    if (distToRival < 16.0 && distToRival > 3.0) {
      const angleToRival = Math.atan2(rx, rz);
      const diff = Math.abs(player.heading - angleToRival);
      if (diff < 0.28 && player.speed > 25.0) {
        isDrafting = true;
        player.speed = Math.min(MAX_SPEED * 1.08, player.speed + ACCEL * 0.4 * dt);
      }
    }
  });
  document.getElementById('draft-badge').style.display = isDrafting ? 'block' : 'none';

  // ----------------------------------------
  // 6 CINEMATIC CAMERA SYSTEM EFFECTS
  // ----------------------------------------
  const chaseDist = 5.8 + Math.pow(speedRatio, 2.2) * 2.4 - player.gearShiftSnap * 0.9;
  const chaseHeight = THREE.MathUtils.lerp(2.2, 1.35, Math.pow(speedRatio, 2.5)); // Low pass height skimming

  const idealCamX = player.x - Math.sin(player.heading) * chaseDist;
  const idealCamZ = player.z - Math.cos(player.heading) * chaseDist;

  // Elastic Spring Camera Lag
  cameraRig.currentPos.x = THREE.MathUtils.lerp(cameraRig.currentPos.x, idealCamX, dt * 8.5);
  cameraRig.currentPos.y = THREE.MathUtils.lerp(cameraRig.currentPos.y, chaseHeight, dt * 7.0);
  cameraRig.currentPos.z = THREE.MathUtils.lerp(cameraRig.currentPos.z, idealCamZ, dt * 8.5);

  camera.position.copy(cameraRig.currentPos);

  // Look target ahead of nose cone
  const lookX = player.x + Math.sin(player.heading) * 4.5;
  const lookZ = player.z + Math.cos(player.heading) * 4.5;
  cameraRig.currentLook.set(lookX, 0.85, lookZ);
  camera.lookAt(cameraRig.currentLook);

  // Horizon Banking (rolls view into corner)
  const cornerK = pTrack.sample.curvature;
  const targetRoll = THREE.MathUtils.clamp((player.steer * 0.12) - (cornerK * 0.45), -0.16, 0.16);
  cameraRig.roll = THREE.MathUtils.lerp(cameraRig.roll, targetRoll, dt * 6.0);
  camera.rotation.z = cameraRig.roll;

  // Dynamic FOV Kick
  const targetFov = 58.0 + Math.pow(speedRatio, 2.2) * 24.0 + (isDrafting ? 7.0 : 0) + player.gearShiftSnap * 6.0;
  camera.fov = THREE.MathUtils.lerp(camera.fov, targetFov, dt * 8.0);
  camera.updateProjectionMatrix();

  // Screen-Space Post Shader Uniforms
  screenPass.uniforms.uTime.value = timeSec;
  screenPass.uniforms.uSpeedRatio.value = speedRatio;
  screenPass.uniforms.uSlipstream.value = isDrafting ? 1.0 : 0.0;

  // Project sun into 2D viewport coordinates for lens flare
  const sunProj = sunPosition.clone().project(camera);
  screenPass.uniforms.uSunScreenPos.value.set(sunProj.x * 0.5 + 0.5, sunProj.y * 0.5 + 0.5);

  // ----------------------------------------
  // AUDIO SYNTH UPDATE
  // ----------------------------------------
  if (engineOsc && audioCtx) {
    const pitch = 55 + Math.pow(speedRatio, 1.4) * 240 + (player.speed % 8.0) * 12.0;
    engineOsc.frequency.setTargetAtTime(pitch, audioCtx.currentTime, 0.04);
    
    const skidVol = player.isDrifting ? Math.min(0.35, Math.abs(player.speed) / MAX_SPEED * 0.4) : 0.0;
    skidGain.gain.setTargetAtTime(skidVol, audioCtx.currentTime, 0.04);
  }

  // ----------------------------------------
  // HUD REFRESH
  // ----------------------------------------
  updateHUD();
}

// Format seconds into M:SS.mmm
function formatTime(t) {
  if (!isFinite(t) || t === Infinity) return "--:--.---";
  const m = Math.floor(t / 60);
  const s = Math.floor(t % 60);
  const ms = Math.floor((t % 1) * 1000);
  return `${m}:${s.toString().padStart(2, '0')}.${ms.toString().padStart(3, '0')}`;
}

function updateHUD() {
  document.getElementById('hud-speed').textContent = Math.max(0, Math.floor(player.speed * 4.6));
  document.getElementById('hud-gear').textContent = player.gear;
  document.getElementById('hud-tacho').style.width = `${Math.min(100, (player.speed / MAX_SPEED) * 100)}%`;
  document.getElementById('hud-lap').textContent = `LAP ${Math.min(totalLaps, player.lap)} / ${totalLaps}`;
  document.getElementById('hud-time').textContent = formatTime(raceTime - lapStartTime);
  document.getElementById('hud-best').textContent = formatTime(bestLapTime);
  document.getElementById('hud-last').textContent = formatTime(lastLapTime);

  // Rank sorting
  const allDrivers = [player, ...rivals];
  allDrivers.sort((a, b) => b.totalDist - a.totalDist);
  const playerRank = allDrivers.indexOf(player) + 1;
  document.getElementById('hud-pos').textContent = playerRank;

  // Minimap 2D Render
  drawMinimap(allDrivers);
}

function drawMinimap(drivers) {
  const mCanvas = document.getElementById('minimap-canvas');
  const ctx = mCanvas.getContext('2d');
  ctx.clearRect(0, 0, 110, 110);

  const cx = 55, cy = 55, scale = 0.28;

  // Draw track path
  ctx.beginPath();
  ctx.strokeStyle = 'rgba(255, 170, 80, 0.35)';
  ctx.lineWidth = 4;
  for (let i = 0; i < SAMPLE_COUNT; i += 8) {
    const s = trackSamples[i];
    const mx = cx + s.x * scale;
    const my = cy + s.z * scale;
    if (i === 0) ctx.moveTo(mx, my);
    else ctx.lineTo(mx, my);
  }
  ctx.closePath();
  ctx.stroke();

  // Draw rival dots
  drivers.forEach(d => {
    const dx = cx + d.x * scale;
    const dy = cy + d.z * scale;
    ctx.beginPath();
    ctx.arc(dx, dy, d === player ? 4 : 2.5, 0, Math.PI * 2);
    ctx.fillStyle = d === player ? '#ffbe53' : '#a894b8';
    ctx.fill();
    if (d === player) {
      ctx.strokeStyle = '#fff';
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }
  });
}

function finishRace() {
  gameState = STATES.FINISHED;
  document.getElementById('hud').style.display = 'none';
  document.getElementById('touch-controls').style.display = 'none';
  
  const allDrivers = [player, ...rivals];
  allDrivers.sort((a, b) => b.totalDist - a.totalDist);
  const playerRank = allDrivers.indexOf(player) + 1;

  document.getElementById('results-title').textContent = playerRank === 1 ? 'VICTORY!' : `P${playerRank} FINISH`;
  const tbody = document.getElementById('results-tbody');
  tbody.innerHTML = '';

  allDrivers.forEach((d, idx) => {
    const tr = document.createElement('tr');
    if (d === player) tr.className = 'player-row';
    tr.innerHTML = `
      <td>${idx + 1}</td>
      <td>${d.name}</td>
      <td>${formatTime(d === player ? bestLapTime : raceTime * 0.32 + idx * 0.4)}</td>
      <td>${formatTime(raceTime + idx * 1.8)}</td>
    `;
    tbody.appendChild(tr);
  });

  document.getElementById('results-screen').style.display = 'flex';
}

// ==========================================
// RESIZE & ANIMATION LOOP
// ==========================================
window.addEventListener('resize', () => {
  const w = window.innerWidth;
  const h = window.innerHeight;
  camera.aspect = w / h;
  camera.updateProjectionMatrix();
  renderer.setSize(w, h);
  composer.setSize(w, h);
  screenPass.uniforms.uAspect.value = w / h;
});

function animate(now) {
  requestAnimationFrame(animate);
  const dt = Math.min((now - lastTime) * 0.001, 0.1);
  lastTime = now;

  update(dt);
  composer.render();
}

requestAnimationFrame(animate);
</script>
</body>
</html>
