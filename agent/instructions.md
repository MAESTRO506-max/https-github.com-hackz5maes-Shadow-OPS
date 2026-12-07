<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
<title>SHADOW OPS | 3D Tactical Mobile FPS</title>
<style>
  :root {
    --bg-dark: #07090d;
    --bg-panel: rgba(14, 18, 26, 0.92);
    --bg-metal: linear-gradient(145deg, #1b212c 0%, #0d1017 100%);
    --border-metal: rgba(148, 163, 184, 0.22);
    --accent-red: #e11d48;
    --accent-red-glow: rgba(225, 29, 72, 0.55);
    --accent-gold: #f59e0b;
    --accent-cyan: #38bdf8;
    --text-main: #f1f5f9;
    --text-muted: #94a3b8;
    --hud-scale: 1;
  }

  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
    margin: 0;
    padding: 0;
  }

  html, body {
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: var(--bg-dark);
    color: var(--text-main);
    font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    touch-action: none;
  }

  canvas#game-canvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    z-index: 1;
  }

  /* Tactical UI Overlays */
  .ui-layer {
    position: fixed;
    inset: 0;
    z-index: 10;
    pointer-events: none;
  }
  .interactive { pointer-events: auto; }
  .hidden { display: none !important; }

  /* Metallic Tactical Buttons & Panels */
  .panel {
    background: var(--bg-panel);
    border: 1px solid var(--border-metal);
    box-shadow: 0 12px 40px rgba(0,0,0,0.75), inset 0 1px 0 rgba(255,255,255,0.08);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
  }

  .btn {
    background: var(--bg-metal);
    border: 1px solid var(--border-metal);
    color: var(--text-main);
    padding: 10px 18px;
    font-weight: 700;
    letter-spacing: 1.2px;
    text-transform: uppercase;
    font-size: 12px;
    cursor: pointer;
    transition: all 0.16s ease;
    position: relative;
    clip-path: polygon(8px 0, 100% 0, 100% calc(100% - 8px), calc(100% - 8px) 100%, 0 100%, 0 8px);
  }
  .btn:hover, .btn:active {
    border-color: var(--accent-red);
    box-shadow: 0 0 18px var(--accent-red-glow);
    transform: translateY(-1px);
  }
  .btn-primary {
    background: linear-gradient(135deg, #e11d48 0%, #881337 100%);
    border-color: #fb7185;
    box-shadow: 0 0 22px rgba(225, 29, 72, 0.45);
  }
  .btn-primary:hover {
    background: linear-gradient(135deg, #f43f5e 0%, #9f1239 100%);
  }

  /* Main Menu Lobby */
  #main-menu {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 14px 20px;
    background: radial-gradient(circle at 65% 45%, transparent 15%, rgba(5, 7, 11, 0.85) 75%);
  }

  .top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
  }

  .brand-block {
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .brand-logo {
    width: 42px; height: 42px;
    background: linear-gradient(135deg, var(--accent-red), #4c0519);
    border: 1px solid #fb7185;
    display: grid; place-items: center;
    font-weight: 900; font-size: 18px;
    clip-path: polygon(25% 0%, 100% 0%, 75% 100%, 0% 100%);
    box-shadow: 0 0 20px var(--accent-red-glow);
  }
  .brand-title h1 {
    font-size: clamp(18px, 3vw, 26px);
    letter-spacing: 4px;
    font-weight: 900;
    text-shadow: 0 0 14px rgba(225, 29, 72, 0.6);
  }
  .brand-title span {
    font-size: 10px;
    color: var(--accent-red);
    letter-spacing: 3px;
    font-weight: 700;
  }

  .player-strip {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px 14px;
  }
  .stat-pill {
    display: flex;
    flex-direction: column;
    font-size: 11px;
  }
  .stat-pill b { color: var(--accent-gold); font-size: 13px; }
  .rank-badge {
    padding: 4px 10px;
    background: rgba(225, 29, 72, 0.18);
    border: 1px solid var(--accent-red);
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1px;
    color: #fda4af;
  }

  .lobby-middle {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 16px;
    margin: auto 0;
  }

  .nav-rail {
    display: flex;
    flex-direction: column;
    gap: 8px;
    width: min(220px, 44vw);
  }
  .nav-rail .btn {
    text-align: left;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 16px;
  }
    .badge-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--bg-dark);
  }
</style>
</head>
<body>
<script src="https://cdn.jsdelivr.net/npm/..."></script>
  <!-- This connects your game.js file to the HTML -->
  <script src="game.js"></script>
<canvas id="gameCanvas"></canvas>
</body>
</html>