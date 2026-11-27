```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>从宇宙奇点到人类文明 · 生命起源全景互动之旅</title>
  <meta name="description" content="跨越138亿年的全景互动网页：从宇宙大爆炸、深海热泉RNA、寒武纪大爆发、恐龙纪元、钻木取火到人类星辰大海，配有实时 Web Audio 合成声景与六大互动实验。" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;700&family=Noto+Serif+SC:wght@600;700;900&family=Noto+Sans+SC:wght@400;500;700;900&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans SC"', 'Inter', 'system-ui', 'sans-serif'],
            serif: ['"Noto Serif SC"', 'Cinzel', 'Georgia', 'serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
        },
      },
    };
  </script>

  <style>
    :root {
      --bg-void: #03050a;
      --accent-a: #fbbf24;
      --accent-b: #f97316;
      --accent-c: #38bdf8;
      --glow-a: rgba(251, 191, 36, 0.34);
      --glow-b: rgba(249, 115, 22, 0.25);
      --glass-bg: rgba(10, 14, 26, 0.76);
      --glass-border: rgba(255, 255, 255, 0.12);
      --ease-silk: cubic-bezier(0.22, 1, 0.36, 1);
    }

    body[data-epoch="0"] {
      --accent-a: #fbbf24;
      --accent-b: #f97316;
      --accent-c: #a855f7;
      --glow-a: rgba(251, 191, 36, 0.36);
      --glow-b: rgba(168, 85, 247, 0.26);
    }
    body[data-epoch="1"] {
      --accent-a: #00f0ff;
      --accent-b: #3b82f6;
      --accent-c: #10b981;
      --glow-a: rgba(0, 240, 255, 0.36);
      --glow-b: rgba(16, 185, 129, 0.28);
    }
    body[data-epoch="2"] {
      --accent-a: #34d399;
      --accent-b: #2dd4bf;
      --accent-c: #a3e635;
      --glow-a: rgba(52, 211, 153, 0.36);
      --glow-b: rgba(45, 212, 191, 0.28);
    }
    body[data-epoch="3"] {
      --accent-a: #f59e0b;
      --accent-b: #ef4444;
      --accent-c: #84cc16;
      --glow-a: rgba(245, 158, 11, 0.36);
      --glow-b: rgba(239, 68, 68, 0.28);
    }
    body[data-epoch="4"] {
      --accent-a: #fb923c;
      --accent-b: #f43f5e;
      --accent-c: #818cf8;
      --glow-a: rgba(251, 146, 60, 0.38);
      --glow-b: rgba(129, 140, 248, 0.28);
    }
    body[data-epoch="5"] {
      --accent-a: #38bdf8;
      --accent-b: #e879f9;
      --accent-c: #fde047;
      --glow-a: rgba(56, 189, 248, 0.38);
      --glow-b: rgba(232, 121, 249, 0.3);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: var(--bg-void);
      color: #f8fafc;
      font-family: var(--font-sans);
      user-select: none;
    }

    #cosmos-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      touch-action: none;
      cursor: crosshair;
      display: block;
    }

    .nebula-backdrop {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      background:
        radial-gradient(ellipse 75% 50% at 22% 18%, var(--glow-a), transparent 70%),
        radial-gradient(ellipse 70% 55% at 82% 78%, var(--glow-b), transparent 72%),
        #03050a;
      transition: background 900ms var(--ease-silk);
    }

    .glass-hud {
      background: linear-gradient(160deg, rgba(14, 19, 34, 0.80) 0%, rgba(6, 9, 18, 0.88) 100%);
      backdrop-filter: blur(18px) saturate(145%);
      -webkit-backdrop-filter: blur(18px) saturate(145%);
      border: 1px solid var(--glass-border);
      box-shadow: 0 20px 50px -20px rgba(0, 0, 0, 0.9), 0 0 32px -14px var(--glow-a);
      transition: border-color 350ms var(--ease-silk), box-shadow 500ms var(--ease-silk);
    }

    .action-pill {
      transition: transform 160ms var(--ease-silk), filter 160ms ease, background-color 200ms ease, border-color 200ms ease;
    }
    .action-pill:hover {
      filter: brightness(1.08);
      transform: translateY(-1px);
    }
    .action-pill:active {
      transform: scale(0.96);
    }

    /* 纯净影院模式 */
    body.cinema-mode .hud-chrome {
      opacity: 0 !important;
      pointer-events: none !important;
      transform: translateY(8px);
      transition: opacity 280ms var(--ease-silk), transform 280ms var(--ease-silk);
    }

    #cinema-exit-btn {
      display: none;
    }
    body.cinema-mode #cinema-exit-btn {
      display: inline-flex;
    }

    /* 音量滑块 */
    input[type="range"].cosmic-slider {
      -webkit-appearance: none;
      appearance: none;
      height: 5px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.16);
      outline: none;
    }
    input[type="range"].cosmic-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: var(--accent-a);
      box-shadow: 0 0 10px var(--glow-a);
      cursor: pointer;
    }

    /* 声波频谱小动画 */
    @keyframes wavePulse {
      0%, 100% { transform: scaleY(0.25); }
      50% { transform: scaleY(1); }
    }
    .wave-bar {
      width: 2.5px;
      height: 12px;
      border-radius: 9999px;
      background: var(--accent-a);
      transform-origin: bottom;
      transform: scaleY(0.25);
    }
    .audio-live .wave-bar:nth-child(1) { animation: wavePulse 0.62s ease-in-out infinite; }
    .audio-live .wave-bar:nth-child(2) { animation: wavePulse 0.45s ease-in-out 0.12s infinite; }
    .audio-live .wave-bar:nth-child(3) { animation: wavePulse 0.74s ease-in-out 0.24s infinite; }
    .audio-live .wave-bar:nth-child(4) { animation: wavePulse 0.52s ease-in-out 0.08s infinite; }

    /* 自定义横向滚动条隐藏 */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body data-epoch="0">
  <!-- 宇宙星云底色 -->
  <div class="nebula-backdrop" aria-hidden="true"></div>

  <!-- 60FPS 全景交互演化画布 -->
  <canvas id="cosmos-canvas" aria-label="生命起源六大纪元互动模拟画布"></canvas>

  <!-- 纯净影院模式退出按钮 -->
  <button
    id="cinema-exit-btn"
    type="button"
    onclick="toggleCinemaMode(false)"
    class="fixed top-4 right-4 z-50 items-center gap-2 px-3.5 py-2 rounded-full text-xs font-bold bg-black/80 backdrop-blur-md border border-white/25 text-white shadow-2xl cursor-pointer hover:bg-black"
  >
    <span>🌌</span>
    <span>退出纯净影院</span>
  </button>

  <!-- 全屏 HUD 交互层（pointer-events-none 保证画布可直接拖拽点击） -->
  <div class="fixed inset-0 z-10 pointer-events-none flex flex-col justify-between p-3 sm:p-5">

    <!-- 顶部栏：标题 + 实时科学遥测 + 声音与影院控制 -->
    <header class="hud-chrome pointer-events-auto flex flex-col lg:flex-row lg:items-center justify-between gap-2.5">
      <!-- 左侧标题与时代标签 -->
      <div class="glass-hud rounded-2xl px-3.5 py-2.5 flex items-center justify-between lg:justify-start gap-3">
        <div class="flex items-center gap-2.5">
          <span
            class="w-2.5 h-2.5 rounded-full shrink-0 animate-pulse"
            style="background: var(--accent-a); box-shadow: 0 0 12px var(--accent-a);"
          ></span>
          <div>
            <div class="text-xs sm:text-sm font-black tracking-wide text-white leading-tight">
              生命起源 · 从宇宙奇点到人类文明
            </div>
            <div class="text-[10px] font-mono text-slate-400">
              COSMIC GENESIS INTERACTIVE ODYSSEY
            </div>
          </div>
        </div>

        <span
          id="epoch-year-badge"
          class="px-2.5 py-1 rounded-full text-[11px] font-mono font-bold border"
          style="border-color: var(--accent-a); color: var(--accent-a); background: rgba(255,255,255,0.05);"
        >
          138 亿年前
        </span>
      </div>

      <!-- 中部实时演化遥测（时代年代 / 主导形态 / 复杂度指数） -->
      <div class="glass-hud rounded-2xl px-3.5 py-2 hidden sm:flex items-center gap-4 text-xs">
        <div>
          <span class="text-slate-400">主导演化：</span>
          <strong id="telemetry-domain" class="text-white font-bold">夸克与轻元素聚变</strong>
        </div>
        <span class="w-px h-4 bg-white/15"></span>
        <div class="flex items-center gap-2">
          <span class="text-slate-400">复杂度指数：</span>
          <div class="w-20 h-2 rounded-full bg-white/10 overflow-hidden">
            <div
              id="complexity-bar"
              class="h-full rounded-full transition-all duration-500"
              style="width: 8%; background: linear-gradient(90deg, var(--accent-a), var(--accent-c));"
            ></div>
          </div>
          <strong id="telemetry-complexity" class="font-mono" style="color: var(--accent-a);">8%</strong>
        </div>
      </div>

      <!-- 右侧声音合成器与功能按钮 -->
      <div class="glass-hud rounded-2xl px-3 py-2 flex flex-wrap items-center justify-between sm:justify-end gap-2">
        <!-- 音频波形指示 -->
        <div id="audio-meter" class="flex items-center gap-1.5 px-2 py-1 rounded-xl bg-white/5 border border-white/10">
          <div class="flex items-end gap-[2px] h-3">
            <span class="wave-bar"></span>
            <span class="wave-bar"></span>
            <span class="wave-bar"></span>
            <span class="wave-bar"></span>
          </div>
          <span id="audio-status-text" class="text-[11px] font-mono text-slate-300">点击唤醒声景</span>
        </div>

        <!-- 音量滑块 -->
        <div class="hidden md:flex items-center gap-1.5 px-2 py-1 rounded-xl bg-white/5 border border-white/10">
          <span class="text-[10px] font-mono text-slate-400">VOL</span>
          <input
            type="range"
            min="0"
            max="100"
            value="75"
            aria-label="主音量"
            oninput="setMasterVolume(this.value)"
            class="cosmic-slider w-16"
          />
        </div>

        <!-- 环境音开关 -->
        <button
          id="ambience-btn"
          type="button"
          onclick="toggleAmbience()"
          class="action-pill px-2.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 border border-white/15 text-slate-100 cursor-pointer"
          title="开启或关闭纪元环境背景声景"
        >
          <span id="ambience-icon">🌊</span>
          <span class="hidden sm:inline" id="ambience-label">声景开</span>
        </button>

        <!-- 主静音开关 -->
        <button
          id="mute-btn"
          type="button"
          onclick="toggleMute()"
          class="action-pill px-3 py-1.5 rounded-xl text-xs font-extrabold cursor-pointer"
          style="background: linear-gradient(135deg, var(--accent-a), var(--accent-b)); color: #05070d;"
        >
          <span id="mute-icon">🔊</span>
          <span id="mute-label">音效已启</span>
        </button>

        <!-- 冷知识胶囊按钮 -->
        <button
          type="button"
          onclick="toggleTriviaCard()"
          class="action-pill px-2.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 border border-white/15 text-amber-200 cursor-pointer"
          title="查看当前纪元的科学冷知识"
        >
          💡 冷知识
        </button>

        <!-- 纯净影院模式 -->
        <button
          type="button"
          onclick="toggleCinemaMode(true)"
          class="action-pill px-2.5 py-1.5 rounded-xl text-xs font-bold bg-white/10 border border-white/15 text-slate-200 cursor-pointer"
          title="隐藏界面，方便全屏欣赏或录屏分享"
        >
          🎬
        </button>
      </div>
    </header>

    <!-- 中间浮动冷知识胶囊（不遮挡主画布） -->
    <aside
      id="trivia-card"
      class="hud-chrome pointer-events-auto hidden self-end max-w-sm glass-hud rounded-2xl p-4 border border-white/20 space-y-2 shadow-2xl"
    >
      <div class="flex items-center justify-between">
        <span class="text-xs font-mono font-bold" style="color: var(--accent-a);">
          💡 演化冷知识胶囊
        </span>
        <button
          type="button"
          onclick="toggleTriviaCard(false)"
          class="text-xs text-slate-400 hover:text-white px-1.5 py-0.5 rounded cursor-pointer"
        >
          ✕
        </button>
      </div>
      <h3 id="trivia-title" class="text-sm font-extrabold text-white"></h3>
      <p id="trivia-body" class="text-xs text-slate-300 leading-relaxed"></p>
    </aside>

    <!-- 底部交互控制台 + 六大纪元时间轴导航 -->
    <footer class="hud-chrome pointer-events-auto space-y-2.5 max-w-5xl w-full mx-auto">
      <!-- 当前纪元叙事与互动任务面板 -->
      <section class="glass-hud rounded-3xl p-4 sm:p-5 border border-white/15">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
          <!-- 左侧纪元故事与任务说明 -->
          <div class="space-y-1.5 max-w-2xl">
            <div class="flex flex-wrap items-center gap-2">
              <span
                id="epoch-step-tag"
                class="font-mono text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-white/10"
                style="color: var(--accent-a);"
              >
                EPOCH 01 / 06
              </span>
              <h2 id="epoch-title" class="text-base sm:text-xl font-serif font-black text-white">
                宇宙奇点与大爆炸
              </h2>
            </div>
            <p id="epoch-desc" class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              所有时间、空间与物质都压缩在无限致密的奇点中。点击或长按画面压缩奇点并引爆大爆炸，随后拖动碰撞粒子合成重元素！
            </p>
          </div>

          <!-- 右侧纪元专属互动控制区（动态渲染按钮、进度条、自定义光信标输入框等） -->
          <div id="epoch-controls" class="flex flex-col sm:flex-row lg:flex-col items-stretch sm:items-center lg:items-end gap-2.5 shrink-0">
            <!-- 动态注入 -->
          </div>
        </div>
      </section>

      <!-- 底部六大纪元时间轴导航条 -->
      <nav aria-label="生命演化六大纪元时间轴" class="glass-hud rounded-2xl p-1.5 flex items-center justify-between gap-1.5">
        <button
          type="button"
          onclick="prevEpoch()"
          class="action-pill px-3 py-2 rounded-xl text-xs font-bold bg-white/5 hover:bg-white/15 text-slate-200 cursor-pointer shrink-0"
          title="上一纪元"
        >
          ←
        </button>

        <div id="timeline-tabs" class="flex-1 flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5">
          <!-- 6 个时间轴按钮由 JS 渲染 -->
        </div>

        <button
          type="button"
          onclick="nextEpoch()"
          class="action-pill px-3 py-2 rounded-xl text-xs font-extrabold cursor-pointer shrink-0"
          style="background: linear-gradient(135deg, var(--accent-a), var(--accent-b)); color: #05070d;"
        >
          下一纪元 →
        </button>
      </nav>
    </footer>
  </div>

  <!-- 轻提示 Toast -->
  <div
    id="cosmos-toast"
    class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none px-4 py-2 rounded-full text-xs sm:text-sm font-bold bg-black/85 backdrop-blur-xl border text-white shadow-2xl opacity-0 -translate-y-2 transition-all duration-200"
    style="border-color: var(--accent-a);"
  ></div>

  <!-- 生命演化总结护照弹窗 -->
  <div
    id="passport-modal"
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-md"
    role="dialog"
    aria-modal="true"
    aria-labelledby="passport-title"
  >
    <div class="glass-hud rounded-3xl max-w-lg w-full p-6 space-y-5 border border-white/25">
      <div class="flex items-center justify-between">
        <div>
          <span class="font-mono text-[11px] font-bold" style="color: var(--accent-a);">
            COSMIC EVOLUTION PASSPORT
          </span>
          <h3 id="passport-title" class="text-xl sm:text-2xl font-serif font-black text-white mt-0.5">
            生命演化总结护照
          </h3>
        </div>
        <button
          type="button"
          onclick="closePassportModal()"
          class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 text-white flex items-center justify-center cursor-pointer"
        >
          ✕
        </button>
      </div>

      <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
        你已跨越 138 亿年的时间长河，亲手参与了宇宙元素诞生、分子复制、多细胞觉醒、陆地征服、火种点燃与星际航行。
      </p>

      <div id="passport-stats-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 text-center">
        <!-- 动态渲染战绩统计 -->
      </div>

      <div id="passport-beacon-box" class="rounded-2xl p-4 bg-black/45 border border-white/15 space-y-1">
        <div class="text-[11px] font-mono text-slate-400">已发射的深空文明光信标</div>
        <div id="passport-beacon-text" class="text-sm font-bold text-white">
          “我们由星尘所铸，如今正仰望星辰。”
        </div>
      </div>

      <div class="flex flex-wrap items-center justify-end gap-2.5 pt-1">
        <button
          type="button"
          onclick="copyEvolutionSummary()"
          class="action-pill px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-extrabold cursor-pointer"
          style="background: linear-gradient(135deg, var(--accent-a), var(--accent-b)); color: #05070d;"
        >
          📋 一键复制演化护照战绩
        </button>
        <button
          type="button"
          onclick="closePassportModal()"
          class="action-pill px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold bg-white/10 hover:bg-white/15 text-white cursor-pointer"
        >
          继续探索宇宙
        </button>
      </div>
    </div>
  </div>

  <script>
    /* =====================================================================
       1. WEB AUDIO API 程序化多纪元声景与音效引擎（零外部音频文件）
       ===================================================================== */
    const CosmosAudio = (() => {
      let ctx = null;
      let masterGain = null;
      let compressor = null;
      let ambienceGain = null;
      let sfxGain = null;
      let droneOsc1 = null;
      let droneOsc2 = null;
      let droneFilter = null;
      let textureTimer = null;

      let volume = 0.75;
      let muted = false;
      let ambienceOn = true;
      let ready = false;

      // 六大纪元声景配置
      const EPOCH_SOUNDS = [
        { name: '奇点低频共鸣', f1: 55.0, f2: 82.41, cutoff: 320, wave: 'sine', scale: [261.63, 329.63, 392.0, 523.25, 659.25, 783.99] },
        { name: '深海热泉潜流', f1: 65.41, f2: 98.0, cutoff: 260, wave: 'triangle', scale: [293.66, 349.23, 440.0, 523.25, 659.25, 880.0] },
        { name: '寒武纪生物微光', f1: 110.0, f2: 164.81, cutoff: 980, wave: 'sine', scale: [329.63, 392.0, 493.88, 587.33, 739.99, 987.77] },
        { name: '远古风林低吟', f1: 73.42, f2: 110.0, cutoff: 520, wave: 'sawtooth', scale: [220.0, 261.63, 329.63, 392.0, 493.88, 659.25] },
        { name: '篝火噼啪与夜空', f1: 98.0, f2: 146.83, cutoff: 760, wave: 'triangle', scale: [293.66, 369.99, 440.0, 587.33, 659.25, 880.0] },
        { name: '星辰大海交响垫音', f1: 130.81, f2: 196.0, cutoff: 1420, wave: 'sine', scale: [261.63, 329.63, 392.0, 493.88, 587.33, 783.99] }
      ];

      function updateIndicator(label) {
        const txt = document.getElementById('audio-status-text');
        const meter = document.getElementById('audio-meter');
        if (txt && label) txt.textContent = label;
        if (meter) meter.classList.toggle('audio-live', ready && !muted);
      }

      function ensure() {
        try {
          if (!ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (!AudioCtx) return false;
            ctx = new AudioCtx();

            // 动态压缩器防止多音效叠加削波破音
            compressor = ctx.createDynamicsCompressor();
            compressor.threshold.value = -16;
            compressor.knee.value = 18;
            compressor.ratio.value = 6;
            compressor.attack.value = 0.005;
            compressor.release.value = 0.18;

            masterGain = ctx.createGain();
            ambienceGain = ctx.createGain();
            sfxGain = ctx.createGain();

            masterGain.gain.value = muted ? 0 : volume;
            ambienceGain.gain.value = ambienceOn ? 0.24 : 0;
            sfxGain.gain.value = 0.78;

            ambienceGain.connect(compressor);
            sfxGain.connect(compressor);
            compressor.connect(masterGain);
           