<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#090d16" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title id="doc-title">Quick Trade — Mobile Trading App</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            baseBg: 'var(--bg-base)',
            cardBg: 'var(--bg-card)',
            elevatedBg: 'var(--bg-elevated)',
            lineBorder: 'var(--border-line)',
            textMain: 'var(--text-main)',
            textMuted: 'var(--text-muted)',
            upGreen: '#00c878',
            downRed: '#ff3b5c',
          }
        }
      }
    }
  </script>

  <!-- Supabase JS v2 -->
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    :root {
      --bg-base: #070b14;
      --bg-card: #101726;
      --bg-elevated: #182236;
      --border-line: #253147;
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
    }
    html.light {
      --bg-base: #eef2f6;
      --bg-card: #ffffff;
      --bg-elevated: #f8fafc;
      --border-line: #dbe3ee;
      --text-main: #0f172a;
      --text-muted: #64748b;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      background-color: var(--bg-base);
      color: var(--text-main);
      font-family: 'Inter', sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
      overflow-x: hidden;
      overscroll-behavior-y: none;
    }
    ::-webkit-scrollbar { width: 4px; height: 4px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.35); border-radius: 9999px; }

    button { transition: all 0.18s ease; }
    button:active { transform: scale(0.97); }

    /* ==================== ATTRACTIVE 3D SHINING BUTTONS ==================== */
    @keyframes btnShineSweep {
      0% { left: -120%; }
      55%, 100% { left: 160%; }
    }

    /* Green 3D Button */
    .btn-3d-shine {
      position: relative;
      overflow: hidden;
      transform: translateY(-1px);
      box-shadow:
        0 4px 0 rgba(2, 44, 34, 0.85),
        0 8px 18px -4px rgba(0, 200, 120, 0.45),
        inset 0 1.5px 1px rgba(255, 255, 255, 0.55);
    }
    .btn-3d-shine::after {
      content: '';
      position: absolute;
      top: 0;
      left: -120%;
      width: 55%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.55), transparent);
      transform: skewX(-22deg);
      animation: btnShineSweep 2.8s infinite ease-in-out;
      pointer-events: none;
    }
    .btn-3d-shine:hover { transform: translateY(-2px); filter: brightness(1.07); }
    .btn-3d-shine:active { transform: translateY(2px) scale(0.98); }

    /* Red 3D Button (For SELL / DOWN) */
    .btn-3d-red {
      position: relative;
      overflow: hidden;
      background: linear-gradient(180deg, #ff3b5c 0%, #dc2626 100%);
      color: #ffffff;
      border: 1px solid rgba(254, 202, 202, 0.5);
      box-shadow:
        0 4px 0 #7f1d1d,
        0 8px 18px -3px rgba(239, 68, 68, 0.55),
        inset 0 1.5px 1px rgba(255, 255, 255, 0.55);
    }
    .btn-3d-red::after {
      content: '';
      position: absolute;
      top: 0;
      left: -120%;
      width: 55%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.5), transparent);
      transform: skewX(-22deg);
      animation: btnShineSweep 2.6s infinite ease-in-out;
      pointer-events: none;
    }
    .btn-3d-red:hover { transform: translateY(-2px); filter: brightness(1.08); }
    .btn-3d-red:active { transform: translateY(2px) scale(0.98); }

    /* Attractive USD to INR Gold-Orange 3D Button */
    .btn-usd-inr {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #f59e0b 0%, #ea580c 55%, #d97706 100%);
      color: #ffffff;
      border: 1px solid rgba(253, 230, 138, 0.75);
      box-shadow:
        0 3px 0 #78350f,
        0 6px 14px -2px rgba(245, 158, 11, 0.55),
        inset 0 1px 1px rgba(255, 255, 255, 0.65);
    }
    .btn-usd-inr::after {
      content: '';
      position: absolute;
      top: 0;
      left: -120%;
      width: 55%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.6), transparent);
      transform: skewX(-22deg);
      animation: btnShineSweep 2.4s infinite ease-in-out;
      pointer-events: none;
    }

    /* Attractive Demo Account Button */
    .btn-demo-fancy {
      background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
      color: #ffffff;
      border: 1px solid rgba(147, 197, 253, 0.7);
      box-shadow: 0 3px 10px rgba(59, 130, 246, 0.45);
    }
    .btn-real-fancy {
      background: linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%);
      color: #ffffff;
      border: 1px solid rgba(196, 181, 253, 0.7);
      box-shadow: 0 3px 10px rgba(139, 92, 246, 0.45);
    }

    .btn-3d-forex {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #38bdf8 0%, #2563eb 48%, #7c3aed 100%);
      color: #ffffff;
      border: 1px solid rgba(186, 230, 253, 0.65);
      box-shadow:
        0 4px 0 #1e1b4b,
        0 8px 18px -3px rgba(56, 189, 248, 0.48),
        inset 0 1.5px 1px rgba(255, 255, 255, 0.6);
    }
    .btn-3d-forex::after {
      content: '';
      position: absolute;
      top: 0;
      left: -120%;
      width: 55%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.65), transparent);
      transform: skewX(-22deg);
      animation: btnShineSweep 2.5s infinite ease-in-out;
      pointer-events: none;
    }
    .btn-3d-forex:hover { transform: translateY(-2px); filter: brightness(1.08); }
    .btn-3d-forex:active { transform: translateY(3px) scale(0.98); }

    /* Mobile App Shell Styling */
    .mobile-app-shell {
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      min-height: 100dvh;
      background-color: var(--bg-base);
      box-shadow: 0 0 50px rgba(0, 0, 0, 0.55);
      position: relative;
    }
    @media (min-width: 1024px) {
      .mobile-app-shell.wide-desktop { max-width: 1280px; }
    }

    /* 3D Logo Gloss & Float Animation */
    @keyframes logoFloat {
      0%, 100% { transform: translateY(0px) rotateY(0deg); }
      50% { transform: translateY(-3px) rotateY(8deg); }
    }
    @keyframes shimmerSweep {
      0% { transform: translateX(-150%) skewX(-24deg); }
      100% { transform: translateX(280%) skewX(-24deg); }
    }
    .logo-3d-wrap { perspective: 600px; animation: logoFloat 4s ease-in-out infinite; }
    .glow-up { box-shadow: 0 6px 22px rgba(0, 200, 120, 0.35); }
    .glow-down { box-shadow: 0 6px 22px rgba(255, 59, 92, 0.38); }

    /* METALLIC PLATINUM SILVER 3D SHINING DEBIT CARD UI */
    .silver-debit-card {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #f8fafc 0%, #cbd5e1 26%, #e2e8f0 52%, #94a3b8 78%, #f1f5f9 100%);
      border: 1.5px solid rgba(255, 255, 255, 0.9);
      box-shadow:
        0 20px 40px -12px rgba(15, 23, 42, 0.65),
        inset 0 2px 3px rgba(255, 255, 255, 0.95),
        inset 0 -3px 8px rgba(71, 85, 105, 0.45);
      color: #0f172a;
      transform-style: preserve-3d;
    }
    .silver-debit-card::before {
      content: '';
      position: absolute;
      top: -45%;
      left: -65%;
      width: 55%;
      height: 200%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.85), transparent);
      animation: shimmerSweep 3.2s infinite ease-in-out;
      pointer-events: none;
    }
    .silver-debit-card::after {
      content: '';
      position: absolute;
      right: -35px;
      bottom: -35px;
      width: 165px;
      height: 165px;
      border-radius: 9999px;
      background: radial-gradient(circle, rgba(255, 255, 255, 0.65), transparent 70%);
      pointer-events: none;
    }
    .silver-chip {
      background: linear-gradient(135deg, #e2e8f0 0%, #94a3b8 50%, #cbd5e1 100%);
      border: 1px solid #64748b;
      box-shadow: inset 0 1px 2px rgba(255, 255, 255, 0.8);
    }

    .safe-bottom { padding-bottom: calc(0.55rem + env(safe-area-inset-bottom)); }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-black/95">

  <!-- ==================== SUPABASE CONNECTION MODAL ==================== -->
  <div id="supabase-config-modal" class="hidden fixed inset-0 z-[98] bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-cardBg border border-emerald-500/40 rounded-3xl p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <div>
          <h3 class="text-base font-black text-textMain">Connect Supabase Project</h3>
          <p class="text-xs text-textMuted">Enter your Supabase Project URL & Anon Public Key</p>
        </div>
        <button onclick="closeSupabaseModal()" class="p-1.5 rounded-lg bg-upGreen text-slate-950 font-bold">✕</button>
      </div>
      <form onsubmit="saveSupabaseConfigModal(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-textMuted mb-1">Supabase Project URL</label>
          <input id="sb-url-input" type="url" required placeholder="https://xxxxxxxxxxxx.supabase.co"
            class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-xs font-mono text-textMain focus:outline-none focus:border-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-textMuted mb-1">Supabase Anon Key</label>
          <input id="sb-key-input" type="text" required placeholder="eyJhbGciOiJIUzI1NiIsInR5cCI6..."
            class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-xs font-mono text-textMain focus:outline-none focus:border-emerald-500" />
        </div>
        <button type="submit" class="btn-3d-shine w-full py-2.5 rounded-xl bg-upGreen text-slate-950 font-extrabold text-sm">
          Save & Connect Supabase
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== MAINTENANCE MODE OVERLAY (NON-ADMIN) ==================== -->
  <div id="maintenance-screen" class="hidden fixed inset-0 z-[90] bg-baseBg/95 backdrop-blur-xl flex items-center justify-center p-4">
    <div class="max-w-md w-full bg-cardBg border border-lineBorder rounded-3xl p-7 text-center shadow-2xl space-y-5">
      <div class="mx-auto w-20 h-20 flex items-center justify-center logo-3d-wrap" onclick="handleSecretLogoTap()">
        <div class="brand-logo-slot w-20 h-20"></div>
      </div>
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-600/20 text-red-400 border border-red-500/40 text-xs font-bold uppercase tracking-wider">
        <span class="w-2 h-2 rounded-full bg-red-500"></span> App Upgrading
      </div>
      <h2 class="text-2xl font-extrabold text-textMain"><span class="brand-name-text">Quick Trade</span> is Upgrading</h2>
      <p id="maintenance-msg-display" class="text-sm text-textMuted leading-relaxed">
        We are currently performing scheduled server upgrades to improve execution speed and liquidity. Trading and withdrawals will resume shortly.
      </p>
      <div class="pt-2 border-t border-lineBorder text-xs text-textMuted">
        All user balances, open positions, and KYC records remain 100% safe in Supabase cloud storage.
      </div>
    </div>
  </div>

  <!-- ==================== ACCOUNT SUSPENDED / BLOCKED OVERLAY ==================== -->
  <div id="blocked-screen" class="hidden fixed inset-0 z-[85] bg-baseBg/95 backdrop-blur-xl flex items-center justify-center p-4">
    <div class="max-w-md w-full bg-cardBg border border-red-500/50 rounded-3xl p-7 text-center shadow-2xl space-y-4">
      <div class="w-16 h-16 mx-auto rounded-2xl bg-red-600/20 border border-red-500/40 flex items-center justify-center text-red-400">
        <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <circle cx="12" cy="12" r="10"></circle>
          <line x1="4.93" y1="4.93" x2="19.07" y2="19.07"></line>
        </svg>
      </div>
      <h2 class="text-xl font-extrabold text-textMain">Account Suspended</h2>
      <p class="text-sm text-textMuted">
        Your account has been temporarily suspended by <span class="brand-name-text font-semibold">Quick Trade</span> administration. Please contact our Helpdesk team for verification and reactivation.
      </p>
      <div class="bg-elevatedBg border border-lineBorder rounded-2xl p-3 text-left space-y-2">
        <label class="text-[11px] font-bold uppercase text-textMuted">Appeal / Helpdesk Message</label>
        <textarea id="blocked-appeal-msg" rows="2" placeholder="Explain your issue to admin..." class="w-full bg-cardBg border border-lineBorder rounded-xl px-3 py-2 text-xs text-textMain focus:outline-none focus:border-red-500"></textarea>
        <button onclick="submitBlockedAppeal()" class="btn-3d-red w-full py-2.5 rounded-xl font-bold text-xs">
          Send Message to Helpdesk
        </button>
      </div>
      <button onclick="logoutSession()" class="px-4 py-1.5 rounded-lg bg-slate-800 text-white text-xs font-extrabold">
        Sign Out
      </button>
    </div>
  </div>

  <!-- ==================== PUBLIC CLIENT AUTH SCREEN ==================== -->
  <div id="auth-screen" class="mobile-app-shell flex flex-col justify-between p-4 sm:p-6">
    <div class="flex items-center justify-between">
      <div class="flex items-center gap-2.5 select-none cursor-pointer" onclick="handleSecretLogoTap()">
        <div class="logo-3d-wrap relative overflow-hidden rounded-2xl">
          <div class="brand-logo-slot w-10 h-10"></div>
        </div>
        <div>
          <div class="flex items-center gap-1.5">
            <span class="brand-name-text font-black text-base tracking-tight text-textMain">Quick Trade</span>
            <span id="sb-status-pill" onclick="event.stopPropagation(); openSupabaseModal()" title="Supabase Status"
              class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 cursor-pointer">
              LIVE APP
            </span>
          </div>
          <p class="text-[10px] text-textMuted">Indian Stocks, Forex & Silver Card</p>
        </div>
      </div>

      <div class="flex items-center gap-1.5">
        <button id="btn-install-pwa" onclick="triggerInstallApp()" class="hidden btn-3d-shine px-2.5 py-1.5 rounded-xl bg-upGreen text-slate-950 text-[11px] font-black shadow">
          + App
        </button>
        <button onclick="toggleColorMode()" title="Switch Dark / Light Mode"
          class="p-2 rounded-xl bg-upGreen hover:brightness-110 text-slate-950 flex items-center gap-1 text-xs font-bold">
          <span class="theme-icon-slot"></span>
        </button>
      </div>
    </div>

    <div class="my-auto py-4">
      <div class="w-full bg-cardBg border border-lineBorder rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
        <div class="text-center space-y-1.5">
          <div onclick="handleSecretLogoTap()" class="mx-auto w-14 h-14 logo-3d-wrap cursor-pointer select-none" title="Quick Trade">
            <div class="brand-logo-slot w-14 h-14"></div>
          </div>
          <h1 class="text-xl font-black text-textMain tracking-tight"><span class="brand-name-text">Quick Trade</span></h1>
          <p class="text-[11px] text-textMuted">Mobile Trading App • Live Signals & Silver Card</p>
        </div>

        <div class="grid grid-cols-2 gap-1 p-1 rounded-2xl bg-elevatedBg border border-lineBorder text-xs font-bold">
          <button id="tab-client-login" onclick="switchClientAuthTab('login')" class="py-2 rounded-xl bg-upGreen text-slate-950">Sign In</button>
          <button id="tab-client-register" onclick="switchClientAuthTab('register')" class="py-2 rounded-xl bg-emerald-900/40 text-emerald-300 hover:bg-upGreen hover:text-slate-950">Register</button>
        </div>

        <!-- 1. CLIENT SIGN IN FORM -->
        <form id="form-client-login" onsubmit="handleClientLogin(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Phone Number or Email</label>
            <input id="login-identifier" type="text" required placeholder="e.g. +91 9876543210 or trader@mail.com"
              class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="text-xs font-semibold text-textMuted">Password</label>
              <button type="button" onclick="openForgotPasswordView()" class="text-[11px] font-bold text-upGreen hover:underline">
                Forgot Password?
              </button>
            </div>
            <input id="login-password" type="password" required placeholder="Enter your password"
              class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-sm">
            Open Trading App
          </button>
        </form>

        <!-- 1B. FORGOT PASSWORD RECOVERY FORM -->
        <form id="form-client-forgot" onsubmit="handleResetForgottenPassword(event)" class="hidden space-y-2.5">
          <div class="flex items-center justify-between pb-1 border-b border-lineBorder">
            <span class="text-xs font-extrabold text-upGreen uppercase tracking-wider">Reset Forgotten Password</span>
            <button type="button" onclick="switchClientAuthTab('login')" class="text-[11px] font-bold text-textMuted hover:text-textMain">
              ← Back to Sign In
            </button>
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Registered Phone or Email</label>
            <div class="flex gap-2">
              <input id="forgot-identifier" type="text" required placeholder="Enter registered phone or email"
                class="flex-1 px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
              <button type="button" onclick="sendDemoOtp('forgot')" class="btn-3d-shine px-3 py-2 rounded-2xl bg-upGreen text-slate-950 text-xs font-bold shrink-0">
                Send OTP
              </button>
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">6-Digit Recovery OTP</label>
            <input id="forgot-otp" type="text" maxlength="6" required placeholder="Enter 6-digit OTP"
              class="w-full px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm font-mono tracking-widest text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">New Password</label>
            <input id="forgot-new-password" type="password" required minlength="6" placeholder="Create new password (min 6 chars)"
              class="w-full px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-sm">
            Update Password & Sign In
          </button>
        </form>

        <!-- 2. CLIENT REGISTRATION FORM -->
        <form id="form-client-register" onsubmit="handleClientRegister(event)" class="hidden space-y-2.5">
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Full Name</label>
            <input id="reg-name" type="text" required placeholder="Enter your full name"
              class="w-full px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Mobile Number or Email</label>
            <div class="flex gap-2">
              <input id="reg-identifier" type="text" required placeholder="+91 9876543210"
                class="flex-1 px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
              <button type="button" onclick="sendDemoOtp('reg')" class="btn-3d-shine px-3 py-2 rounded-2xl bg-upGreen text-slate-950 text-xs font-bold shrink-0">
                Get OTP
              </button>
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">6-Digit OTP Verification</label>
            <input id="reg-otp" type="text" maxlength="6" required placeholder="Enter 6-digit OTP"
              class="w-full px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm font-mono tracking-widest text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Create Password</label>
            <input id="reg-password" type="password" required minlength="6" placeholder="Minimum 6 characters"
              class="w-full px-3.5 py-2 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
          </div>
          <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-sm">
            Create App Account
          </button>
        </form>

        <div class="pt-2.5 border-t border-lineBorder flex items-center justify-between text-[10px] text-textMuted">
          <span class="text-emerald-400 font-bold">Silver Debit Card • INR ₹ / USD $</span>
          <span>NIFTY • FOREX • USDT</span>
        </div>
      </div>
    </div>

    <div class="text-center text-[10px] text-textMuted pb-1">
      &copy; 2026 <span class="brand-name-text font-semibold">Quick Trade</span> Mobile App
    </div>
  </div>

  <!-- ==================== SECRET / HIDDEN ADMIN LOGIN MODAL ==================== -->
  <div id="hidden-admin-modal" class="hidden fixed inset-0 z-[95] bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="w-full max-w-sm bg-cardBg border border-emerald-500/40 rounded-3xl p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="brand-logo-slot w-9 h-9"></div>
          <div>
            <h3 class="text-sm font-black text-textMain"><span class="brand-name-text">Quick Trade</span> Command</h3>
            <p class="text-[10px] text-emerald-400 font-semibold uppercase tracking-wider">Authorized Personnel Only</p>
          </div>
        </div>
        <button onclick="closeHiddenAdminModal()" class="p-1.5 rounded-lg bg-upGreen text-slate-950 font-bold">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <form onsubmit="handleAdminLogin(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-textMuted mb-1">Admin User ID</label>
          <input id="admin-login-id" type="text" required autocomplete="off" placeholder="Enter Admin ID"
            class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-textMuted mb-1">Security Key / Password</label>
          <input id="admin-login-pass" type="password" required placeholder="••••••••"
            class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
        </div>
        <button type="submit" class="btn-3d-shine w-full py-2.5 rounded-xl bg-upGreen text-slate-950 font-extrabold text-sm">
          Authenticate Admin Session
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== CLIENT APPLICATION SHELL (NATIVE MOBILE APP DESIGN) ==================== -->
  <div id="client-app" class="hidden mobile-app-shell wide-desktop flex flex-col pb-20">
    <!-- Native Mobile App Top Header -->
    <header class="sticky top-0 z-40 bg-cardBg/95 backdrop-blur-md border-b border-lineBorder px-3 py-2.5">
      <div class="flex items-center justify-between gap-1.5 flex-wrap">
        <!-- Brand + 3D Logo -->
        <div class="flex items-center gap-2 shrink-0 cursor-pointer" onclick="handleSecretLogoTap()">
          <div class="logo-3d-wrap">
            <div class="brand-logo-slot w-8 h-8"></div>
          </div>
          <div>
            <div class="flex items-center gap-1">
              <span class="brand-name-text font-black text-sm tracking-tight text-textMain">Quick Trade</span>
            </div>
            <span id="client-kyc-pill" onclick="event.stopPropagation(); switchClientView('kyc')"
              class="text-[9px] font-bold px-1.5 py-0.2 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 cursor-pointer">
              KYC: Unverified
            </span>
          </div>
        </div>

        <!-- Right Controls: Attractive USD to INR Button, Fancy Demo/Real Switcher, Notification Bell, Profile, Theme -->
        <div class="flex items-center gap-1.5 flex-wrap">
          <!-- Attractive Gold-Orange USD to INR Quick Toggle Button -->
          <button onclick="toggleDisplayCurrency()" id="header-currency-btn" title="Switch USD $ / INR ₹"
            class="btn-usd-inr px-2.5 py-1.5 rounded-xl font-mono font-black text-[10px] tracking-wide flex items-center gap-1">
            <span>💱 USD to INR</span>
          </button>

          <!-- Fancy Demo / Real Balance Switcher -->
          <div class="flex items-center bg-elevatedBg border border-slate-600/60 rounded-xl p-0.5 gap-1">
            <button id="btn-acc-demo" onclick="setAccountType('demo')" class="btn-demo-fancy px-2 py-1 rounded-lg text-[10px] font-extrabold">
              🎮 Demo: <span id="bal-demo-text" class="font-mono">₹8.4L</span>
            </button>
            <button id="btn-acc-real" onclick="setAccountType('real')" class="px-2 py-1 rounded-lg text-[10px] font-bold bg-slate-800/80 text-slate-300 hover:text-white">
              💰 Real: <span id="bal-real-text" class="font-mono">₹0</span>
            </button>
          </div>

          <!-- Notification Bell Button -->
          <button onclick="toggleNotificationPopover()" id="header-bell-btn" title="Notifications"
            class="relative p-1.5 rounded-xl bg-elevatedBg hover:bg-emerald-500/20 border border-lineBorder text-textMain font-extrabold">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path>
              <path d="M13.73 21a2 2 0 0 1-3.46 0"></path>
            </svg>
            <span id="notif-badge-count" class="hidden absolute -top-1 -right-1 min-w-[16px] h-4 px-1 rounded-full bg-red-500 text-white text-[9px] font-mono font-black flex items-center justify-center">0</span>
          </button>

          <!-- User Profile Symbol Button -->
          <button onclick="toggleProfilePopover()" id="header-profile-btn" title="Silver Card & Profile"
            class="btn-3d-shine p-1.5 rounded-xl bg-upGreen text-slate-950 font-extrabold">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
              <circle cx="12" cy="7" r="4"></circle>
            </svg>
          </button>

          <!-- Theme Toggle -->
          <button onclick="toggleColorMode()" class="p-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-white" title="Theme">
            <span class="theme-icon-slot"></span>
          </button>
        </div>
      </div>
    </header>

    <!-- Notification Bell Popover Panel -->
    <div id="notification-popover" class="hidden fixed top-14 right-3 z-50 w-80 bg-cardBg border border-lineBorder rounded-3xl p-4 shadow-2xl space-y-3 text-xs">
      <div class="flex items-center justify-between border-b border-lineBorder pb-2">
        <span class="font-black text-textMain">Notifications</span>
        <button onclick="markAllNotificationsRead()" class="text-[10px] font-bold text-upGreen hover:underline">Mark all read</button>
      </div>
      <div id="notification-list" class="space-y-2 max-h-64 overflow-y-auto">
        <div class="text-textMuted text-center py-4">No notifications yet.</div>
      </div>
    </div>

    <!-- Quick User Profile Popover Card with SILVER 3D SHINING DEBIT CARD -->
    <div id="user-profile-popover" class="hidden fixed top-14 right-3 z-50 w-80 bg-cardBg border border-slate-400/50 rounded-3xl p-4 shadow-2xl space-y-3 text-xs">
      <div class="silver-debit-card rounded-2xl p-4 space-y-3">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1.5">
            <div class="silver-chip w-6 h-4 rounded-xs"></div>
            <span class="text-[10px] font-black uppercase tracking-widest text-slate-800">Quick Trade Silver</span>
          </div>
          <button onclick="toggleDisplayCurrency()" class="btn-usd-inr px-2 py-0.5 rounded-md font-mono font-extrabold text-[10px]">
            ₹ INR ⇄ $ USD
          </button>
        </div>
        <div>
          <div class="text-[10px] font-bold text-slate-600">Real Account Balance</div>
          <div id="popover-card-balance" class="text-xl font-mono font-black tracking-tight text-slate-950">₹0.00</div>
          <div id="popover-card-subbalance" class="text-[10px] font-mono font-bold text-slate-700">≈ $0.00 USD</div>
        </div>
        <div class="flex items-center justify-between text-[10px] font-mono text-slate-800 pt-1 border-t border-slate-400/50">
          <span id="popover-user-name" class="font-sans font-black text-xs uppercase">TRADER</span>
          <span id="popover-user-id" class="font-bold">QT-0000</span>
        </div>
      </div>

      <div class="flex justify-between text-[11px] px-1">
        <span class="text-textMuted">ID: <strong id="popover-user-contact" class="text-textMain">---</strong></span>
        <span id="popover-user-kyc" class="font-bold text-upGreen">UNVERIFIED</span>
      </div>

      <div class="grid grid-cols-3 gap-1.5 pt-1">
        <button onclick="switchClientView('wallet'); toggleProfilePopover();" class="btn-3d-shine py-2 rounded-xl bg-upGreen text-slate-950 font-extrabold">Card</button>
        <button onclick="switchClientView('profile'); toggleProfilePopover();" class="py-2 rounded-xl bg-emerald-700 text-white font-bold">Profile</button>
        <button onclick="logoutSession()" class="py-2 rounded-xl bg-red-600 text-white font-bold">Logout</button>
      </div>
    </div>

    <!-- ==================== CLIENT VIEW 1: MOBILE TRADING TERMINAL ==================== -->
    <main id="client-view-trade" class="flex-1 w-full p-2.5 sm:p-4 grid grid-cols-1 lg:grid-cols-12 gap-3">
      <!-- Left/Center: Market Filter + Asset Tabs + Live Signal Banner + Real Candlestick Chart -->
      <div class="lg:col-span-8 flex flex-col gap-2.5">
        <!-- Market Category Filter + Asset Selector Strip -->
        <div class="flex flex-col sm:flex-row sm:items-center gap-2">
          <div class="flex items-center gap-1 bg-cardBg border border-lineBorder p-1 rounded-2xl text-[11px] font-extrabold shrink-0">
            <button onclick="filterMarketCategory('ALL')" data-mcat="ALL" class="mcat-btn btn-3d-shine flex-1 sm:flex-none px-2.5 py-1.5 rounded-xl bg-upGreen text-slate-950">All</button>
            <button onclick="filterMarketCategory('INDIAN')" data-mcat="INDIAN" class="mcat-btn flex-1 sm:flex-none px-2.5 py-1.5 rounded-xl bg-emerald-950/60 text-emerald-300">🇮🇳 Indian Stocks</button>
            <button onclick="filterMarketCategory('FOREX')" data-mcat="FOREX" class="mcat-btn btn-3d-forex flex-1 sm:flex-none px-3 py-1.5 rounded-xl">⚡ Forex / Crypto</button>
          </div>
          <div id="asset-selector-bar" class="flex-1 flex items-center gap-1.5 overflow-x-auto pb-1"></div>
        </div>

        <!-- LIVE TRADING SIGNAL BAR (STRONG BUY = GREEN, STRONG SELL = RED) -->
        <div id="live-signal-container" class="bg-cardBg border border-emerald-500/40 rounded-2xl px-3.5 py-2 flex flex-wrap items-center justify-between gap-2 shadow transition-colors">
          <div class="flex items-center gap-2">
            <span id="live-signal-dot" class="w-2.5 h-2.5 rounded-full bg-upGreen"></span>
            <span class="text-[10px] font-black uppercase tracking-wider text-textMuted">Signal:</span>
            <span id="live-signal-badge" class="btn-3d-shine px-3 py-0.5 rounded-lg bg-upGreen text-slate-950 font-black text-[11px]">
              ▲ STRONG BUY • HIGHER (92%)
            </span>
          </div>
          <div class="flex items-center gap-2.5 text-[10px] font-mono">
            <span class="text-textMuted">RSI: <strong id="signal-rsi-val" class="text-upGreen">61.4</strong></span>
            <span class="text-textMuted">Trend: <strong id="signal-trend-val" class="text-upGreen">BULLISH</strong></span>
          </div>
        </div>

        <!-- Real Trading Candlestick Chart Container -->
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-3 flex flex-col gap-2 shadow-lg">
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
            <div class="flex items-center gap-1.5">
              <span id="chart-asset-title" class="font-black text-sm text-textMain">🇮🇳 NIFTY 50</span>
              <!-- MARKET PRICE IN YELLOW COLOUR -->
              <span id="chart-live-price" class="font-mono font-black text-sm px-2.5 py-0.5 rounded-lg bg-yellow-400/15 text-yellow-400 border border-yellow-400/50 shadow-[0_0_10px_rgba(250,204,21,0.25)]">24,385.50</span>
              <span id="chart-payout-badge" class="font-bold px-2 py-0.5 rounded-lg bg-emerald-500/15 text-emerald-400">+90%</span>
            </div>
            <div class="flex items-center gap-1">
              <button onclick="setChartType('candle')" id="btn-chart-candle" class="btn-3d-shine px-2.5 py-1 rounded-lg bg-upGreen text-slate-950 font-bold text-[10px]">Candles</button>
              <button onclick="setChartType('area')" id="btn-chart-area" class="px-2.5 py-1 rounded-lg bg-emerald-950/60 text-emerald-300 font-bold text-[10px]">Area</button>
              <button onclick="toggleIndicator('sma')" id="btn-ind-sma" class="px-2.5 py-1 rounded-lg bg-emerald-950/60 text-emerald-300 font-bold text-[10px]">SMA 14</button>
            </div>
          </div>

          <!-- Responsive Mobile App Real Candlestick Chart Canvas -->
          <div id="chart-wrapper" class="relative w-full h-[240px] sm:h-[320px] lg:h-[380px] rounded-2xl overflow-hidden bg-[#060911] border border-lineBorder">
            <canvas id="trading-canvas" class="w-full h-full block"></canvas>
          </div>
        </div>
      </div>

      <!-- Right: Mobile App Fixed-Time Trade Execution Ticket -->
      <div class="lg:col-span-4 flex flex-col gap-3">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-4 flex flex-col justify-between gap-3.5 shadow-lg">
          <div class="flex items-center justify-between border-b border-lineBorder pb-2">
            <span class="text-[11px] font-extrabold uppercase text-textMuted">Fixed-Time Ticket</span>
            <span id="ticket-account-badge" class="text-[10px] font-bold px-2 py-0.5 rounded-lg bg-blue-500/20 text-blue-300 border border-blue-400/30">DEMO ACCOUNT</span>
          </div>

          <!-- Investment Amount -->
          <div class="space-y-1.5">
            <label class="text-[11px] font-semibold text-textMuted flex justify-between">
              <span>Investment (USD $)</span>
              <span id="ticket-avail-bal" class="font-mono text-yellow-400 font-bold">₹8,40,000</span>
            </label>
            <div class="flex items-center gap-1.5">
              <button onclick="adjustTradeAmount(-10)" class="btn-3d-red w-10 h-10 rounded-2xl font-black text-base">-</button>
              <input id="trade-amount-input" type="number" min="1" value="50" oninput="updateProfitPreview()"
                class="flex-1 h-10 text-center font-mono font-extrabold text-base rounded-2xl bg-elevatedBg border border-lineBorder text-textMain focus:outline-none focus:border-emerald-500" />
              <button onclick="adjustTradeAmount(10)" class="btn-3d-shine w-10 h-10 rounded-2xl bg-upGreen text-slate-950 font-black text-base">+</button>
            </div>
            <div class="grid grid-cols-4 gap-1.5 pt-0.5">
              <button onclick="setTradeAmount(10)" class="py-1.5 rounded-xl bg-emerald-600/25 hover:bg-upGreen hover:text-slate-950 text-emerald-300 text-[11px] font-mono font-bold">$10</button>
              <button onclick="setTradeAmount(50)" class="py-1.5 rounded-xl bg-emerald-600/25 hover:bg-upGreen hover:text-slate-950 text-emerald-300 text-[11px] font-mono font-bold">$50</button>
              <button onclick="setTradeAmount(100)" class="py-1.5 rounded-xl bg-emerald-600/25 hover:bg-upGreen hover:text-slate-950 text-emerald-300 text-[11px] font-mono font-bold">$100</button>
              <button onclick="setTradeAmount(500)" class="py-1.5 rounded-xl bg-emerald-600/25 hover:bg-upGreen hover:text-slate-950 text-emerald-300 text-[11px] font-mono font-bold">$500</button>
            </div>
          </div>

          <!-- Fixed Expiration Duration -->
          <div class="space-y-1.5">
            <label class="text-[11px] font-semibold text-textMuted">Fixed Time</label>
            <div class="grid grid-cols-4 gap-1.5">
              <button onclick="setTradeDuration(15)" data-dur="15" class="dur-btn py-2 rounded-xl bg-emerald-950/60 text-emerald-300 border border-emerald-500/20 text-xs font-mono font-bold">15s</button>
              <button onclick="setTradeDuration(30)" data-dur="30" class="dur-btn btn-3d-shine py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-mono font-extrabold">30s</button>
              <button onclick="setTradeDuration(60)" data-dur="60" class="dur-btn py-2 rounded-xl bg-emerald-950/60 text-emerald-300 border border-emerald-500/20 text-xs font-mono font-bold">1m</button>
              <button onclick="setTradeDuration(180)" data-dur="180" class="dur-btn py-2 rounded-xl bg-emerald-950/60 text-emerald-300 border border-emerald-500/20 text-xs font-mono font-bold">3m</button>
            </div>
          </div>

          <!-- Profit Summary in INR & USD -->
          <div class="bg-elevatedBg border border-emerald-500/30 rounded-2xl p-2.5 text-center space-y-0.5">
            <div class="text-[10px] text-textMuted">Fixed Return (<span id="profit-pct-label">90%</span>)</div>
            <div id="projected-payout-val" class="text-lg font-mono font-black text-upGreen">₹7,980.00</div>
            <div id="projected-payout-sub" class="text-[10px] font-mono text-textMuted">$95.00 USD</div>
          </div>

          <!-- UP (GREEN) / DOWN (RED) 3D Shining Execution Buttons -->
          <div class="grid grid-cols-2 gap-2.5">
            <button onclick="executeTrade('UP')" class="btn-3d-shine py-3.5 px-3 rounded-2xl bg-upGreen text-slate-950 font-black text-sm flex items-center justify-center gap-1.5 glow-up">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><polyline points="18 15 12 9 6 15"/></svg>
              <span>BUY / UP</span>
            </button>
            <button onclick="executeTrade('DOWN')" class="btn-3d-red py-3.5 px-3 rounded-2xl font-black text-sm flex items-center justify-center gap-1.5 glow-down">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><polyline points="6 9 12 15 18 9"/></svg>
              <span>SELL / DOWN</span>
            </button>
          </div>
        </div>

        <!-- Active & History Positions -->
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-3.5 shadow">
          <div class="flex items-center justify-between mb-2">
            <h3 class="text-[11px] font-extrabold uppercase tracking-wider text-textMuted">Positions (<span id="active-trades-count">0</span> Active)</h3>
            <button onclick="refillDemoAccount()" class="btn-demo-fancy px-2.5 py-1 rounded-lg text-[10px] font-extrabold">Refill Demo</button>
          </div>
          <div id="client-trades-list" class="space-y-2 max-h-44 overflow-y-auto text-xs"></div>
        </div>
      </div>
    </main>

    <!-- ==================== CLIENT VIEW 2: SILVER 3D SHINING DEBIT CARD WALLET ==================== -->
    <section id="client-view-wallet" class="hidden flex-1 w-full p-3 sm:p-5 space-y-4">
      <div class="silver-debit-card rounded-3xl p-5 sm:p-6 space-y-5">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <div class="silver-chip w-10 h-7 rounded-md flex items-center justify-center">
              <div class="w-6 h-4 border border-slate-500/60 rounded-xs"></div>
            </div>
            <div>
              <span class="text-xs font-black tracking-widest uppercase text-slate-900 block">Quick Trade Platinum</span>
              <span class="text-[9px] font-bold uppercase tracking-wider text-slate-600">3D Silver Edition</span>
            </div>
          </div>
          <button onclick="toggleDisplayCurrency()" class="btn-usd-inr px-3 py-1.5 rounded-xl font-mono font-extrabold text-[11px]">
            💱 USD to INR
          </button>
        </div>

        <div>
          <p class="text-[10px] font-extrabold uppercase tracking-wider text-slate-600">Available Real Balance</p>
          <p id="wallet-card-primary-bal" class="text-3xl sm:text-4xl font-mono font-black tracking-tight text-slate-950 mt-0.5">₹0.00</p>
          <p id="wallet-card-secondary-bal" class="text-xs font-mono font-bold text-slate-700 mt-0.5">Equivalent: $0.00 USD (1 USD = ₹84)</p>
        </div>

        <div class="flex items-center justify-between pt-3 border-t border-slate-400/50 text-xs font-mono text-slate-900">
          <div>
            <div class="text-[9px] font-bold uppercase text-slate-600">Card Holder</div>
            <div id="wallet-card-holder" class="font-sans font-black uppercase tracking-wide text-slate-950">TRADER</div>
          </div>
          <div class="text-right">
            <div class="text-[9px] font-bold uppercase text-slate-600">Silver Card No.</div>
            <div id="wallet-card-number" class="font-extrabold">4532 •••• •••• 8842</div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-3">
        <div class="bg-cardBg border border-slate-400/30 rounded-2xl p-4 space-y-1">
          <p class="text-[11px] font-semibold text-textMuted">Indian Rupee (INR)</p>
          <p id="wallet-inr-box" class="text-xl font-mono font-black text-upGreen">₹0.00</p>
          <p class="text-[10px] text-textMuted">PhonePe • GPay • Bank</p>
        </div>
        <div class="bg-cardBg border border-slate-400/30 rounded-2xl p-4 space-y-1">
          <p class="text-[11px] font-semibold text-textMuted">US Dollar / USDT</p>
          <p id="wallet-usd-box" class="text-xl font-mono font-black text-textMain">$0.00</p>
          <p class="text-[10px] text-textMuted">USDT BEP-20 • Neteller</p>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base font-black text-textMain">Deposit Funds</h2>
            <span class="text-[10px] font-bold px-2.5 py-0.5 rounded-full bg-upGreen/15 text-upGreen">Super Admin Verified</span>
          </div>

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 text-[11px] font-extrabold">
            <button type="button" onclick="selectDepositMethod('USDT')" data-dmethod="USDT"
              class="dmethod-btn btn-3d-shine py-2.5 px-2.5 rounded-2xl bg-upGreen text-slate-950 flex items-center justify-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-[#26A17B] text-white flex items-center justify-center text-[11px] font-black shadow">₮</span>
              <span>USDT</span>
            </button>
            <button type="button" onclick="selectDepositMethod('PhonePe')" data-dmethod="PhonePe"
              class="dmethod-btn py-2.5 px-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-textMain hover:border-purple-400 flex items-center justify-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-[#5F259F] text-white flex items-center justify-center text-[10px] font-black shadow">पे</span>
              <span>PhonePe</span>
            </button>
            <button type="button" onclick="selectDepositMethod('GPay')" data-dmethod="GPay"
              class="dmethod-btn py-2.5 px-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-textMain hover:border-sky-400 flex items-center justify-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-white text-[#1a73e8] border border-slate-300 flex items-center justify-center text-[11px] font-black shadow">G</span>
              <span>GPay</span>
            </button>
            <button type="button" onclick="selectDepositMethod('Bank Transfer')" data-dmethod="Bank Transfer"
              class="dmethod-btn py-2.5 px-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-textMain hover:border-emerald-400 flex items-center justify-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-emerald-600 text-white flex items-center justify-center text-[10px] font-black shadow">🏦</span>
              <span>Bank Transfer</span>
            </button>
            <button type="button" onclick="selectDepositMethod('Neteller')" data-dmethod="Neteller"
              class="dmethod-btn col-span-2 sm:col-span-2 py-2.5 px-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-textMain hover:border-lime-400 flex items-center justify-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-[#8CC63F] text-slate-950 flex items-center justify-center text-[11px] font-black shadow">N</span>
              <span>Neteller</span>
            </button>
          </div>

          <div id="deposit-gateway-box" class="bg-elevatedBg border border-lineBorder rounded-2xl p-3.5 text-xs space-y-1.5"></div>

          <form onsubmit="submitDepositRequest(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Deposit Amount (USD $ — Auto converts to ₹ INR)</label>
              <input id="dep-amount" type="number" min="10" step="1" required placeholder="e.g. 100 ($100 = ₹8,400)"
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain focus:outline-none focus:border-emerald-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">UTR / TxHash / Neteller ID / Bank Ref No.</label>
              <input id="dep-ref" type="text" required placeholder="Enter payment transaction reference ID"
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
            </div>
            <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-sm">
              Submit Deposit Request
            </button>
          </form>
        </div>

        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base font-black text-textMain">Withdraw Funds</h2>
            <span class="text-[10px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-upGreen">24h – 3 Days</span>
          </div>

          <div class="p-3 rounded-2xl bg-elevatedBg border border-lineBorder flex items-start gap-2 text-xs text-textMuted">
            <svg class="w-4 h-4 shrink-0 mt-0.5 text-upGreen" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="12" cy="12" r="10"></circle>
              <polyline points="12 6 12 12 16 14"></polyline>
            </svg>
            <div>
              <p class="font-bold text-textMain">Processing Time: 24 hours to 3 days</p>
              <p class="text-[11px] mt-0.5">Withdrawals above $<span id="wallet-kyc-threshold">200</span> (₹<span id="wallet-kyc-inr">16,800</span>) require verified KYC.</p>
            </div>
          </div>

          <form onsubmit="submitWithdrawRequest(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Withdrawal Method</label>
              <select id="with-method" onchange="updateWithdrawPlaceholder()"
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500">
                <option value="USDT">₮ USDT (BEP-20 BSC)</option>
                <option value="PhonePe">पे PhonePe / UPI (INR)</option>
                <option value="GPay">G GPay / UPI (INR)</option>
                <option value="Bank Transfer">🏦 Bank Transfer (IMPS / NEFT)</option>
                <option value="Neteller">N Neteller Wallet</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Withdraw Amount (USD $)</label>
              <input id="with-amount" type="number" min="10" step="1" required placeholder="e.g. 50 ($50 = ₹4,200)"
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain focus:outline-none focus:border-emerald-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Destination USDT Wallet / UPI / Bank A/C / Neteller Email</label>
              <input id="with-destination" type="text" required placeholder="e.g. 0xYourBep20WalletAddress..."
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain focus:outline-none focus:border-emerald-500" />
            </div>
            <button type="submit" class="btn-3d-red w-full py-3 rounded-2xl font-extrabold text-sm">
              Request Withdrawal
            </button>
          </form>
        </div>
      </div>

      <div class="bg-cardBg border border-lineBorder rounded-3xl p-4">
        <h3 class="text-xs font-extrabold uppercase tracking-wider text-textMuted mb-3">Card Transaction History</h3>
        <div id="client-tx-history" class="space-y-2 text-xs"></div>
      </div>
    </section>

    <!-- ==================== CLIENT VIEW 3: KYC VERIFICATION ==================== -->
    <section id="client-view-kyc" class="hidden flex-1 w-full p-3 sm:p-5">
      <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4 shadow-xl">
        <div class="flex items-center justify-between border-b border-lineBorder pb-3">
          <div>
            <h2 class="text-lg font-black text-textMain">Identity Verification (KYC)</h2>
            <p class="text-xs text-textMuted mt-0.5">Required for withdrawals above $<span id="kyc-page-limit">200</span></p>
          </div>
          <span id="kyc-status-banner" class="px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-500/15 text-upGreen">Unverified</span>
        </div>

        <form onsubmit="submitClientKyc(event)" class="space-y-3.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Full Legal Name (As on ID)</label>
              <input id="kyc-fullname" type="text" required placeholder="Enter full legal name"
                class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Document Type</label>
              <select id="kyc-doctype" class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain">
                <option value="National ID / PAN">National ID / PAN Card</option>
                <option value="Passport">International Passport</option>
                <option value="Driving License">Driving License</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-textMuted mb-1">Government ID Number</label>
            <input id="kyc-docnum" type="text" required placeholder="Enter ID Card / Passport Number"
              class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain" />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="p-3.5 rounded-2xl bg-elevatedBg border border-dashed border-lineBorder space-y-1.5">
              <label class="block text-xs font-bold text-textMain">1. Front ID Photo</label>
              <input id="kyc-front-file" type="file" accept="image/*" class="text-xs text-textMuted w-full" />
            </div>
            <div class="p-3.5 rounded-2xl bg-elevatedBg border border-dashed border-lineBorder space-y-1.5">
              <label class="block text-xs font-bold text-textMain">2. Live Selfie with ID</label>
              <input id="kyc-selfie-file" type="file" accept="image/*" class="text-xs text-textMuted w-full" />
            </div>
          </div>

          <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-sm">
            Submit KYC Documents
          </button>
        </form>
      </div>
    </section>

    <!-- ==================== CLIENT VIEW 4: HELPDESK ==================== -->
    <section id="client-view-helpdesk" class="hidden flex-1 w-full p-3 sm:p-5 space-y-4">
      <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-3.5">
        <h2 class="text-lg font-black text-textMain"><span class="brand-name-text">Quick Trade</span> 24/7 App Support</h2>
        <p class="text-xs text-textMuted">Need help with deposits, withdrawals, or Silver Card? Message our support desk.</p>
        <form onsubmit="submitSupportTicket(event)" class="space-y-3">
          <input id="ticket-subject" type="text" required placeholder="Subject (e.g., Deposit UTR Verification)"
            class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain" />
          <textarea id="ticket-message" rows="3" required placeholder="Write your message here..."
            class="w-full px-3.5 py-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-sm text-textMain"></textarea>
          <button type="submit" class="btn-3d-shine w-full py-3 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-xs">
            Send Ticket to Support
          </button>
        </form>
      </div>

      <div class="bg-cardBg border border-lineBorder rounded-3xl p-4 space-y-3">
        <h3 class="text-xs font-extrabold uppercase text-textMuted">Your Conversations</h3>
        <div id="client-tickets-list" class="space-y-2.5 text-xs"></div>
      </div>
    </section>

    <!-- ==================== CLIENT VIEW 5: USER PROFILE ==================== -->
    <section id="client-view-profile" class="hidden flex-1 w-full p-3 sm:p-5">
      <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4 shadow-xl">
        <div class="silver-debit-card rounded-3xl p-5 sm:p-6 space-y-4">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <div class="silver-chip w-9 h-6 rounded-md"></div>
              <span class="text-xs font-black uppercase tracking-widest text-slate-900">Quick Trade Silver</span>
            </div>
            <button onclick="toggleDisplayCurrency()" class="btn-usd-inr px-3 py-1 rounded-xl font-mono font-extrabold text-xs">
              💱 USD to INR
            </button>
          </div>
          <div>
            <div class="text-[10px] font-bold uppercase text-slate-600">Real Balance</div>
            <div id="profile-card-primary" class="text-3xl font-mono font-black text-slate-950">₹0.00</div>
            <div id="profile-card-secondary" class="text-xs font-mono font-bold text-slate-700">≈ $0.00 USD</div>
          </div>
          <div class="flex items-center justify-between pt-2.5 border-t border-slate-400/50 text-xs font-mono text-slate-900">
            <span id="profile-page-name" class="font-sans font-black uppercase text-slate-950">TRADER</span>
            <span id="profile-page-id" class="font-bold">---</span>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
          <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder">
            <div class="text-textMuted">Registered Contact</div>
            <div id="profile-page-contact" class="font-bold text-sm text-textMain mt-0.5">---</div>
          </div>
          <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder">
            <div class="text-textMuted">KYC & Account Status</div>
            <div class="font-extrabold text-sm text-upGreen mt-0.5"><span id="profile-page-kyc">UNVERIFIED</span> • <span id="profile-page-status">ACTIVE</span></div>
          </div>
          <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder">
            <div class="text-textMuted">Demo Balance</div>
            <div id="profile-page-demo" class="font-mono font-extrabold text-sm text-textMain mt-0.5">₹8,40,000</div>
          </div>
          <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder">
            <div class="text-textMuted">Real Balance (INR / USD)</div>
            <div id="profile-page-real" class="font-mono font-extrabold text-sm text-upGreen mt-0.5">₹0.00 / $0.00</div>
          </div>
        </div>

        <div class="grid grid-cols-3 gap-2 pt-1">
          <button onclick="switchClientView('wallet')" class="btn-3d-shine py-2.5 rounded-2xl bg-upGreen text-slate-950 font-extrabold text-xs">Silver Card</button>
          <button onclick="switchClientView('kyc')" class="btn-3d-forex py-2.5 rounded-2xl font-extrabold text-xs">Verify KYC</button>
          <button onclick="logoutSession()" class="btn-3d-red py-2.5 rounded-2xl font-extrabold text-xs">Sign Out</button>
        </div>
      </div>
    </section>

    <!-- Native Mobile App Bottom Tab Bar -->
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[520px] lg:max-w-[1280px] z-40 bg-cardBg/95 backdrop-blur-lg border-t border-lineBorder grid grid-cols-5 pt-1.5 safe-bottom text-[10px] font-bold">
      <button onclick="switchClientView('trade')" data-cnav="trade" class="cnav-btn flex flex-col items-center gap-0.5 py-1 text-upGreen">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/></svg>
        <span>Trade</span>
      </button>
      <button onclick="switchClientView('wallet')" data-cnav="wallet" class="cnav-btn flex flex-col items-center gap-0.5 py-1 text-emerald-300">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></svg>
        <span>Silver Card</span>
      </button>
      <button onclick="switchClientView('kyc')" data-cnav="kyc" class="cnav-btn flex flex-col items-center gap-0.5 py-1 text-emerald-300">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        <span>KYC</span>
      </button>
      <button onclick="switchClientView('helpdesk')" data-cnav="helpdesk" class="cnav-btn flex flex-col items-center gap-0.5 py-1 text-emerald-300">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
        <span>Helpdesk</span>
      </button>
      <button onclick="switchClientView('profile')" data-cnav="profile" class="cnav-btn flex flex-col items-center gap-0.5 py-1 text-emerald-300">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        <span>Profile</span>
      </button>
    </nav>
  </div>

  <!-- ==================== ADMIN PANEL SHELL ('Quick Trade' CONTROL CENTER) ==================== -->
  <div id="admin-app" class="hidden min-h-screen flex flex-col bg-baseBg">
    <header class="sticky top-0 z-40 bg-cardBg border-b border-lineBorder px-4 py-3">
      <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="logo-3d-wrap">
            <div class="brand-logo-slot w-10 h-10"></div>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="brand-name-text font-black text-lg text-textMain">Quick Trade</span>
              <span id="admin-role-badge" class="px-2 py-0.5 rounded bg-upGreen text-slate-950 text-[10px] font-black uppercase">Super Admin</span>
            </div>
            <p class="text-[11px] text-textMuted">Logged in as: <span id="admin-session-name" class="font-bold text-textMain">Super Admin</span></p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <button onclick="openSupabaseModal()" class="btn-3d-shine px-3 py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-extrabold">
            Supabase DB
          </button>
          <button onclick="toggleColorMode()" class="px-3 py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-extrabold flex items-center gap-1.5">
            <span class="theme-icon-slot"></span>
          </button>
          <button onclick="logoutSession()" class="px-3.5 py-2 rounded-xl bg-red-600 hover:bg-red-500 text-white text-xs font-extrabold">
            Exit Admin
          </button>
        </div>
      </div>

      <div class="max-w-[1600px] mx-auto mt-3 flex items-center gap-1.5 overflow-x-auto pb-1 text-xs font-bold">
        <button onclick="switchAdminTab('dashboard')" data-atab="dashboard" class="atab-btn px-3.5 py-2 rounded-xl bg-upGreen text-slate-950 shrink-0">Overview & KPIs</button>
        <button onclick="switchAdminTab('users')" data-atab="users" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">Users & Passwords</button>
        <button onclick="switchAdminTab('finance')" data-atab="finance" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">Deposits & Withdrawals</button>
        <button onclick="switchAdminTab('kyc')" data-atab="kyc" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">KYC Approvals</button>
        <button onclick="switchAdminTab('admins')" data-atab="admins" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">Admin Create & Remove</button>
        <button onclick="switchAdminTab('settings')" data-atab="settings" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">Brand, Gateways & Maintenance</button>
        <button onclick="switchAdminTab('helpdesk')" data-atab="helpdesk" class="atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0">Helpdesk Tickets</button>
      </div>
    </header>

    <main class="flex-1 max-w-[1600px] w-full mx-auto p-3 sm:p-6 space-y-6">
      <!-- ADMIN TAB 1: DASHBOARD KPIs -->
      <section id="admin-tab-dashboard" class="space-y-5">
        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-3">
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Total App Users</p>
            <p id="kpi-total-users" class="text-2xl font-black font-mono text-textMain mt-1">0</p>
          </div>
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Total Real Balances</p>
            <p id="kpi-total-real" class="text-2xl font-black font-mono text-upGreen mt-1">$0</p>
          </div>
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Pending Deposits</p>
            <p id="kpi-pending-dep" class="text-2xl font-black font-mono text-upGreen mt-1">0</p>
          </div>
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Pending Withdrawals</p>
            <p id="kpi-pending-with" class="text-2xl font-black font-mono text-red-400 mt-1">0</p>
          </div>
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Pending KYCs</p>
            <p id="kpi-pending-kyc" class="text-2xl font-black font-mono text-emerald-300 mt-1">0</p>
          </div>
          <div class="bg-cardBg border border-lineBorder rounded-2xl p-4">
            <p class="text-[11px] font-bold text-textMuted uppercase">Open Tickets</p>
            <p id="kpi-open-tickets" class="text-2xl font-black font-mono text-emerald-200 mt-1">0</p>
          </div>
        </div>

        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-base font-black text-textMain">Live Market Bias & Indian Stock / FX Payout Control</h3>
              <p class="text-xs text-textMuted">Changes sync immediately via Supabase Realtime across all mobile apps.</p>
            </div>
            <div class="flex items-center gap-2 text-xs">
              <span class="font-bold text-textMuted">Market Trend Bias:</span>
              <select id="admin-market-bias" onchange="updateMarketBias(this.value)" class="px-3 py-1.5 rounded-xl bg-elevatedBg border border-lineBorder font-bold text-textMain">
                <option value="normal">Normal Market</option>
                <option value="bullish">Bullish Bias (Upward)</option>
                <option value="bearish">Bearish Bias (Downward)</option>
                <option value="volatile">High Volatility</option>
              </select>
            </div>
          </div>
          <div id="admin-assets-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3"></div>
        </div>
      </section>

      <!-- ADMIN TAB 2: USERS MANAGEMENT -->
      <section id="admin-tab-users" class="hidden space-y-4">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-lg font-black text-textMain">All Registered Mobile App Users</h3>
              <p class="text-xs text-textMuted">Every user browsing on any mobile phone appears here permanently.</p>
            </div>
            <input id="admin-user-search" type="text" oninput="renderAdminUsers()" placeholder="Search name, phone, email, ID..."
              class="px-3.5 py-2 rounded-xl bg-elevatedBg border border-lineBorder text-xs text-textMain w-full sm:w-64" />
          </div>
          <div id="admin-users-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ADMIN TAB 3: DEPOSITS & WITHDRAWALS -->
      <section id="admin-tab-finance" class="hidden space-y-4">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-lg font-black text-textMain">Deposit & Withdrawal Requests (USDT / PhonePe / GPay / Bank / Neteller)</h3>
              <p class="text-xs text-emerald-400 font-semibold">Security Policy: Only Super Admin can approve or reject deposits & withdrawals.</p>
            </div>
            <span id="finance-permission-pill" class="px-3 py-1 rounded-full text-xs font-extrabold bg-upGreen/15 text-upGreen">Checking Role...</span>
          </div>
          <div id="admin-finance-list" class="space-y-3"></div>
        </div>
      </section>

      <!-- ADMIN TAB 4: KYC APPROVALS -->
      <section id="admin-tab-kyc" class="hidden space-y-4">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-lg font-black text-textMain">KYC Verification Queue</h3>
              <p class="text-xs text-textMuted">Approve or reject user KYC documents for high-value withdrawals.</p>
            </div>
            <div class="flex items-center gap-2 text-xs">
              <label class="font-bold text-textMuted">High-Withdraw KYC Limit ($):</label>
              <input id="admin-kyc-limit-input" type="number" min="10" value="200" class="w-24 px-2.5 py-1.5 rounded-xl bg-elevatedBg border border-lineBorder font-mono font-bold text-textMain" />
              <button onclick="saveKycThreshold()" class="px-3 py-1.5 rounded-xl bg-upGreen text-slate-950 font-extrabold">Save</button>
            </div>
          </div>
          <div id="admin-kyc-list" class="space-y-3"></div>
        </div>
      </section>

      <!-- ADMIN TAB 5: ADMIN CREATE & REMOVE -->
      <section id="admin-tab-admins" class="hidden grid grid-cols-1 lg:grid-cols-3 gap-5">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <h3 class="text-lg font-black text-textMain">Create New Admin</h3>
          <p class="text-xs text-textMuted">Sub-Admins cannot accept deposits/withdrawals or remove other admins.</p>
          <form onsubmit="createNewAdminAccount(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Admin Display Name</label>
              <input id="new-admin-name" type="text" required placeholder="e.g. Support Manager"
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Admin Login ID</label>
              <input id="new-admin-id" type="text" required placeholder="e.g. manager01"
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Admin Password</label>
              <input id="new-admin-pass" type="password" required minlength="4" placeholder="Create strong password"
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Admin Role</label>
              <select id="new-admin-role" class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm text-textMain">
                <option value="Sub Admin">Sub Admin (No Deposit/Withdraw Approval)</option>
                <option value="Helpdesk Moderator">Helpdesk Moderator</option>
                <option value="Super Admin">Super Admin (Full Control)</option>
              </select>
            </div>
            <button type="submit" class="btn-3d-shine w-full py-3 rounded-xl bg-upGreen text-slate-950 font-extrabold text-sm">
              + Create Admin Account
            </button>
          </form>
        </div>

        <div class="lg:col-span-2 bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-lg font-black text-textMain">Active Administrator Accounts</h3>
            <span class="text-[11px] font-bold text-upGreen">Only Super Admin can remove admins</span>
          </div>
          <div id="admin-accounts-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ADMIN TAB 6: BRAND TITLE, PAYMENT GATEWAYS & MAINTENANCE -->
      <section id="admin-tab-settings" class="hidden grid grid-cols-1 lg:grid-cols-2 gap-5">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <h3 class="text-lg font-black text-textMain">App Title & Maintenance Control</h3>
          <div class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Mobile App & Admin Title Name</label>
              <div class="flex gap-2">
                <input id="set-brand-title" type="text" value="Quick Trade"
                  class="flex-1 px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm font-bold text-textMain" />
                <button onclick="saveBrandTitle()" class="btn-3d-shine px-4 py-2.5 rounded-xl bg-upGreen text-slate-950 font-extrabold text-xs">
                  Update Title
                </button>
              </div>
            </div>

            <div class="pt-3 border-t border-lineBorder space-y-3">
              <div class="flex items-center justify-between">
                <div>
                  <p class="text-sm font-extrabold text-textMain">Maintenance Mode</p>
                  <p class="text-xs text-textMuted">Locks client mobile app with maintenance notice</p>
                </div>
                <button id="btn-toggle-maintenance" onclick="toggleMaintenanceMode()"
                  class="px-4 py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-extrabold">
                  OFF
                </button>
              </div>
              <div>
                <label class="block text-xs font-semibold text-textMuted mb-1">Maintenance Announcement Message</label>
                <textarea id="set-maintenance-msg" rows="2"
                  class="w-full px-3.5 py-2 rounded-xl bg-elevatedBg border border-lineBorder text-xs text-textMain"></textarea>
                <button onclick="saveMaintenanceMessage()" class="mt-2 px-4 py-2 rounded-xl bg-upGreen text-slate-950 font-extrabold text-xs">
                  Save Maintenance Text
                </button>
              </div>
            </div>
          </div>
        </div>

        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-4">
          <h3 class="text-lg font-black text-textMain">Receiving Payment Gateways</h3>
          <form onsubmit="savePaymentGateways(event)" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">PhonePe / UPI ID</label>
              <input id="set-upi-id" type="text" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">GPay UPI ID</label>
              <input id="set-gpay-id" type="text" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">USDT BEP-20 Wallet Address (BSC)</label>
              <input id="set-bep20-addr" type="text" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Neteller Account / Email</label>
              <input id="set-neteller-id" type="text" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-sm font-mono text-textMain" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-textMuted mb-1">Bank Transfer Account Details</label>
              <textarea id="set-bank-details" rows="2" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-elevatedBg border border-lineBorder text-xs font-mono text-textMain"></textarea>
            </div>
            <button type="submit" class="btn-3d-shine w-full py-3 rounded-xl bg-upGreen text-slate-950 font-extrabold text-sm">
              Save All Payment Gateways
            </button>
          </form>
        </div>
      </section>

      <!-- ADMIN TAB 7: HELPDESK TICKETS -->
      <section id="admin-tab-helpdesk" class="hidden">
        <div class="bg-cardBg border border-lineBorder rounded-3xl p-5 space-y-3">
          <h3 class="text-lg font-black text-textMain">Client Helpdesk Tickets</h3>
          <div id="admin-tickets-list" class="space-y-3 max-h-[560px] overflow-y-auto"></div>
        </div>
      </section>
    </main>
  </div>

  <!-- ==================== SUPABASE + MOBILE APP ENGINE ==================== -->
  <script>
    const SUPABASE_CONFIG = {
      url: window.SUPABASE_URL || 'https://epokzmzlbptxfgzpjudv.supabase.co',
      anonKey: window.SUPABASE_ANON_KEY || 'sb_publishable_rLBrHplZgbuBxZwUfLtmMw_vzhFYZDm'
    };

    const TABLES = {
      settings: 'gt_system_settings',
      users: 'gt_users',
      admins: 'gt_admins',
      transactions: 'gt_transactions',
      tickets: 'gt_tickets',
      notifications: 'gt_notifications'
    };

    const USD_TO_INR = 84.0;

    // -------------------- PAYMENT METHOD SYMBOLS --------------------
    const PAYMENT_SYMBOLS = {
      'USDT': {
        badge: `<span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-[#26A17B] text-white text-[11px] font-black">₮</span>`,
        name: 'USDT (BEP-20 BSC)'
      },
      'PhonePe': {
        badge: `<span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-[#5F259F] text-white text-[10px] font-black">पे</span>`,
        name: 'PhonePe UPI'
      },
      'GPay': {
        badge: `<span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-white text-[#1a73e8] border border-slate-300 text-[11px] font-black">G</span>`,
        name: 'Google Pay (GPay)'
      },
      'Bank Transfer': {
        badge: `<span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-emerald-600 text-white text-[10px] font-black">🏦</span>`,
        name: 'Bank Transfer (IMPS/NEFT)'
      },
      'Neteller': {
        badge: `<span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-[#8CC63F] text-slate-950 text-[11px] font-black">N</span>`,
        name: 'Neteller E-Wallet'
      }
    };

    // -------------------- PWA MOBILE APP INSTALL PROMPT --------------------
    let deferredInstallPrompt = null;
    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      deferredInstallPrompt = e;
      const btn = document.getElementById('btn-install-pwa');
      if (btn) btn.classList.remove('hidden');
    });

    window.triggerInstallApp = async function() {
      if (!deferredInstallPrompt) return;
      deferredInstallPrompt.prompt();
      await deferredInstallPrompt.userChoice;
      deferredInstallPrompt = null;
      document.getElementById('btn-install-pwa')?.classList.add('hidden');
    };

    // -------------------- 3D ISOMETRIC LOGO SVG --------------------
    const LOGO_3D_SVG = `
      <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow-[0_6px_12px_rgba(0,200,120,0.38)]" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="emerald3dTop" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#6ee7b7"/>
            <stop offset="45%" stop-color="#00c878"/>
            <stop offset="100%" stop-color="#047857"/>
          </linearGradient>
          <linearGradient id="emerald3dSide" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#065f46"/>
            <stop offset="100%" stop-color="#022c22"/>
          </linearGradient>
          <linearGradient id="signalGreenBar" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#34d399"/>
            <stop offset="100%" stop-color="#059669"/>
          </linearGradient>
        </defs>
        <polygon points="50,10 88,30 88,74 50,94 12,74 12,30" fill="url(#emerald3dSide)"/>
        <polygon points="50,6 88,26 88,68 50,88 12,68 12,26" fill="url(#emerald3dTop)" stroke="#a7f3d0" stroke-width="1.5"/>
        <polygon points="50,14 80,30 80,64 50,80 20,64 20,30" fill="#0b1120"/>
        <rect x="30" y="45" width="7" height="16" rx="1.5" fill="#10b981"/>
        <line x1="33.5" y1="40" x2="33.5" y2="65" stroke="#10b981" stroke-width="2"/>
        <rect x="43" y="36" width="7" height="22" rx="1.5" fill="url(#signalGreenBar)"/>
        <line x1="46.5" y1="30" x2="46.5" y2="62" stroke="#34d399" stroke-width="2"/>
        <rect x="56" y="27" width="8" height="26" rx="1.5" fill="url(#signalGreenBar)"/>
        <line x1="60" y1="21" x2="60" y2="58" stroke="#34d399" stroke-width="2"/>
        <path d="M27 56 L45 43 L59 33 L72 24" fill="none" stroke="#00c878" stroke-width="3.2" stroke-linecap="round"/>
        <polygon points="75,21 65,22 71,30" fill="#00c878"/>
      </svg>
    `;

    function renderAllLogos() {
      document.querySelectorAll('.brand-logo-slot').forEach(el => el.innerHTML = LOGO_3D_SVG);
    }

    // -------------------- CURRENCY FORMATTER (INR / USD) --------------------
    function formatMoney(usdAmount, currency = session.displayCurrency, compact = false) {
      const val = Number(usdAmount || 0);
      if (currency === 'INR') {
        const inr = val * USD_TO_INR;
        if (compact && inr >= 100000) return `₹${(inr / 100000).toFixed(1)}L`;
        if (compact && inr >= 1000) return `₹${(inr / 1000).toFixed(1)}K`;
        return `₹${inr.toLocaleString('en-IN', { minimumFractionDigits: compact ? 0 : 2, maximumFractionDigits: compact ? 0 : 2 })}`;
      }
      if (compact && val >= 1000) return `$${(val / 1000).toFixed(1)}K`;
      return `$${val.toLocaleString('en-US', { minimumFractionDigits: compact ? 0 : 2, maximumFractionDigits: compact ? 0 : 2 })}`;
    }

    window.toggleDisplayCurrency = function() {
      session.displayCurrency = session.displayCurrency === 'INR' ? 'USD' : 'INR';
      const btn = document.getElementById('header-currency-btn');
      if (btn) {
        btn.innerHTML = session.displayCurrency === 'INR' ? '<span>💱 USD to INR</span>' : '<span>💱 INR to USD</span>';
      }
      onUsersUpdated();
      updateProfitPreview();
    };

    // -------------------- DARK / LIGHT MODE SYSTEM --------------------
    let isLightMode = false;
    function updateThemeUI() {
      const html = document.documentElement;
      if (isLightMode) {
        html.classList.add('light');
        html.classList.remove('dark');
      } else {
        html.classList.add('dark');
        html.classList.remove('light');
      }
      const sunSvg = `<svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/><line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/></svg>`;
      const moonSvg = `<svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>`;
      document.querySelectorAll('.theme-icon-slot').forEach(el => el.innerHTML = isLightMode ? moonSvg : sunSvg);
    }

    window.toggleColorMode = function() {
      isLightMode = !isLightMode;
      updateThemeUI();
      drawChart();
    };

    // Alert/toast notifications intentionally removed
    window.showToast = function() {};

    // -------------------- APPLICATION STATE --------------------
    const DEFAULT_ASSETS = {
      'NIFTY 50': { name: 'NIFTY 50', category: 'INDIAN', price: 24385.50, payout: 90, decimals: 2, active: true },
      'BANK NIFTY': { name: 'BANK NIFTY', category: 'INDIAN', price: 52140.25, payout: 91, decimals: 2, active: true },
      'RELIANCE': { name: 'RELIANCE', category: 'INDIAN', price: 1318.40, payout: 89, decimals: 2, active: true },
      'TCS': { name: 'TCS', category: 'INDIAN', price: 4265.80, payout: 88, decimals: 2, active: true },
      'HDFC BANK': { name: 'HDFC BANK', category: 'INDIAN', price: 1742.15, payout: 88, decimals: 2, active: true },
      'EUR/USD': { name: 'EUR/USD', category: 'FOREX', price: 1.08540, payout: 88, decimals: 5, active: true },
      'GBP/USD': { name: 'GBP/USD', category: 'FOREX', price: 1.27420, payout: 89, decimals: 5, active: true },
      'BTC/USD': { name: 'BTC/USD', category: 'FOREX', price: 96420.50, payout: 91, decimals: 2, active: true },
      'GOLD/USD': { name: 'GOLD/USD', category: 'FOREX', price: 2645.80, payout: 85, decimals: 2, active: true }
    };

    const state = {
      settings: {
        brandTitle: 'Quick Trade',
        maintenanceMode: false,
        maintenanceMsg: 'We are currently upgrading our liquidity servers. Trading and withdrawals will resume shortly.',
        kycThreshold: 200,
        upiId: 'quicktrade@ybl',
        gpayId: 'quicktrade@okaxis',
        bep20Address: '0x8F49C72B9A10E44D92817B3C5012A99E4F7D21B0',
        netellerId: 'deposits@quicktrade-wallet.com',
        bankDetails: 'Bank: HDFC Bank | A/C: 50200084920192 | IFSC: HDFC0001245 | Name: Quick Trade Fintech',
        marketBias: 'normal',
        assets: JSON.parse(JSON.stringify(DEFAULT_ASSETS))
      },
      users: {},
      admins: {},
      transactions: {},
      tickets: {},
      notifications: {}
    };

    let session = {
      role: null,
      userId: null,
      adminId: null,
      adminRole: 'Super Admin',
      accountType: 'demo',
      displayCurrency: 'INR',
      marketCategory: 'ALL',
      selectedAsset: 'NIFTY 50',
      chartType: 'candle',
      showSma: false,
      tradeDuration: 30,
      activeTrades: [],
      tradeHistory: [],
      selectedDepositMethod: 'USDT',
      generatedOtp: null
    };

    // -------------------- NOTIFICATION BELL ENGINE --------------------
    async function pushUserNotification(userId, title, message) {
      if (!userId) return;
      const id = `notif_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
      const item = {
        id,
        userId,
        title,
        message,
        read: false,
        createdAt: Date.now()
      };
      state.notifications[id] = item;
      await sbUpsert(TABLES.notifications, id, item);
      renderNotifications();
    }

    window.toggleNotificationPopover = function() {
      document.getElementById('user-profile-popover')?.classList.add('hidden');
      const pop = document.getElementById('notification-popover');
      if (!pop) return;
      pop.classList.toggle('hidden');
      renderNotifications();
    };

    window.markAllNotificationsRead = async function() {
      if (!session.userId) return;
      const items = Object.values(state.notifications).filter(n => n.userId === session.userId && !n.read);
      for (const n of items) {
        n.read = true;
        await sbUpsert(TABLES.notifications, n.id, n);
      }
      renderNotifications();
    };

    function renderNotifications() {
      const badge = document.getElementById('notif-badge-count');
      const listEl = document.getElementById('notification-list');
      if (!session.userId) {
        if (badge) badge.classList.add('hidden');
        return;
      }
      const userNotifs = Object.values(state.notifications)
        .filter(n => n.userId === session.userId)
        .sort((a, b) => b.createdAt - a.createdAt);

      const unreadCount = userNotifs.filter(n => !n.read).length;
      if (badge) {
        if (unreadCount > 0) {
          badge.textContent = unreadCount > 99 ? '99+' : String(unreadCount);
          badge.classList.remove('hidden');
        } else {
          badge.classList.add('hidden');
        }
      }

      if (!listEl) return;
      if (!userNotifs.length) {
        listEl.innerHTML = `<div class="text-textMuted text-center py-4">No notifications yet.</div>`;
        return;
      }

      listEl.innerHTML = userNotifs.slice(0, 20).map(n => `
        <div class="p-2.5 rounded-2xl border ${n.read ? 'bg-elevatedBg/60 border-lineBorder opacity-80' : 'bg-elevatedBg border-emerald-500/40'} space-y-0.5">
          <div class="flex items-center justify-between gap-2">
            <span class="font-extrabold text-textMain">${n.title}</span>
            ${!n.read ? '<span class="w-2 h-2 rounded-full bg-upGreen shrink-0"></span>' : ''}
          </div>
          <p class="text-[11px] text-textMuted">${n.message}</p>
        </div>
      `).join('');
    }

    // -------------------- SUPABASE CLIENT & REALTIME SYNC --------------------
    let sbClient = null;
    let supabaseReady = false;
    let realtimeChannel = null;

    function getActiveSupabaseCreds() {
      const savedUrl = localStorage.getItem('qt_sb_url') || localStorage.getItem('gt_sb_url');
      const savedKey = localStorage.getItem('qt_sb_key') || localStorage.getItem('gt_sb_key');
      const url = savedUrl || SUPABASE_CONFIG.url;
      const anonKey = savedKey || SUPABASE_CONFIG.anonKey;
      const valid = Boolean(
        url && anonKey &&
        !url.includes('YOUR_PROJECT_REF') &&
        !anonKey.includes('YOUR_SUPABASE_ANON_KEY')
      );
      return { url, anonKey, valid };
    }

    window.openSupabaseModal = function() {
      const { url, anonKey } = getActiveSupabaseCreds();
      document.getElementById('sb-url-input').value = url.includes('YOUR_PROJECT_REF') ? '' : url;
      document.getElementById('sb-key-input').value = anonKey.includes('YOUR_SUPABASE_ANON_KEY') ? '' : anonKey;
      document.getElementById('supabase-config-modal').classList.remove('hidden');
    };

    window.closeSupabaseModal = function() {
      document.getElementById('supabase-config-modal').classList.add('hidden');
    };

    window.saveSupabaseConfigModal = async function(e) {
      e.preventDefault();
      const url = document.getElementById('sb-url-input').value.trim().replace(/\/+$/, '');
      const key = document.getElementById('sb-key-input').value.trim();
      localStorage.setItem('qt_sb_url', url);
      localStorage.setItem('qt_sb_key', key);
      closeSupabaseModal();
      await initSupabaseDatabase();
    };

    function setSupabaseBadge(connected) {
      const pill = document.getElementById('sb-status-pill');
      if (!pill) return;
      pill.textContent = connected ? 'LIVE APP' : 'SETUP DB';
    }

    async function sbUpsert(table, id, payload) {
      if (!supabaseReady || !sbClient) return;
      const { error } = await sbClient
        .from(table)
        .upsert({ id, data: payload, updated_at: new Date().toISOString() }, { onConflict: 'id' });
      if (error) console.error(`Supabase upsert error (${table}):`, error.message);
    }

    async function sbDelete(table, id) {
      if (!supabaseReady || !sbClient) return;
      const { error } = await sbClient.from(table).delete().eq('id', id);
      if (error) console.error(`Supabase delete error (${table}):`, error.message);
    }

    async function loadAllSupabaseTables() {
      if (!supabaseReady || !sbClient) return;

      const { data: sysRows } = await sbClient.from(TABLES.settings).select('id, data').eq('id', 'main');
      if (sysRows && sysRows.length > 0 && sysRows[0].data) {
        state.settings = { ...state.settings, ...sysRows[0].data };
        state.settings.assets = { ...DEFAULT_ASSETS, ...(sysRows[0].data.assets || {}) };
        if (!state.settings.brandTitle) {
          state.settings.brandTitle = 'Quick Trade';
        }
      } else {
        await sbUpsert(TABLES.settings, 'main', state.settings);
      }

      const { data: adminRows } = await sbClient.from(TABLES.admins).select('id, data');
      const adminMap = {};
      (adminRows || []).forEach(r => { if (r.data) adminMap[r.id] = { id: r.id, ...r.data }; });
      if (!adminMap['admin']) {
        const defaultAdmin = {
          id: 'admin',
          name: 'Quick Trade Super Admin',
          password: 'Admin@2026',
          role: 'Super Admin',
          createdAt: Date.now()
        };
        adminMap['admin'] = defaultAdmin;
        await sbUpsert(TABLES.admins, 'admin', defaultAdmin);
      }
      state.admins = adminMap;

      const { data: userRows } = await sbClient.from(TABLES.users).select('id, data');
      const userMap = {};
      (userRows || []).forEach(r => { if (r.data) userMap[r.id] = { id: r.id, ...r.data }; });
      state.users = userMap;

      const { data: txRows } = await sbClient.from(TABLES.transactions).select('id, data');
      const txMap = {};
      (txRows || []).forEach(r => { if (r.data) txMap[r.id] = { id: r.id, ...r.data }; });
      state.transactions = txMap;

      const { data: tktRows } = await sbClient.from(TABLES.tickets).select('id, data');
      const tktMap = {};
      (tktRows || []).forEach(r => { if (r.data) tktMap[r.id] = { id: r.id, ...r.data }; });
      state.tickets = tktMap;

      const { data: notifRows } = await sbClient.from(TABLES.notifications).select('id, data');
      const notifMap = {};
      (notifRows || []).forEach(r => { if (r.data) notifMap[r.id] = { id: r.id, ...r.data }; });
      state.notifications = notifMap;

      initPriceHistoryForAssets();
      applySystemSettingsToUI();
      onUsersUpdated();
      renderAdminAccounts();
      renderClientTransactions();
      renderAdminFinance();
      renderClientTickets();
      renderAdminTickets();
      renderNotifications();
      updateAdminKPIs();
    }

    function subscribeSupabaseRealtime() {
      if (!sbClient) return;
      if (realtimeChannel) sbClient.removeChannel(realtimeChannel);

      realtimeChannel = sbClient
        .channel('quicktrade-realtime-sync')
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.settings }, (payload) => {
          const row = payload.new || payload.old;
          if (row && row.id === 'main' && payload.new?.data) {
            state.settings = { ...state.settings, ...payload.new.data };
            state.settings.assets = { ...DEFAULT_ASSETS, ...(payload.new.data.assets || {}) };
            applySystemSettingsToUI();
          }
        })
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.users }, (payload) => {
          if (payload.eventType === 'DELETE' && payload.old?.id) {
            delete state.users[payload.old.id];
          } else if (payload.new?.id && payload.new?.data) {
            state.users[payload.new.id] = { id: payload.new.id, ...payload.new.data };
          }
          onUsersUpdated();
        })
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.admins }, (payload) => {
          if (payload.eventType === 'DELETE' && payload.old?.id) {
            delete state.admins[payload.old.id];
          } else if (payload.new?.id && payload.new?.data) {
            state.admins[payload.new.id] = { id: payload.new.id, ...payload.new.data };
          }
          renderAdminAccounts();
        })
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.transactions }, (payload) => {
          if (payload.eventType === 'DELETE' && payload.old?.id) {
            delete state.transactions[payload.old.id];
          } else if (payload.new?.id && payload.new?.data) {
            state.transactions[payload.new.id] = { id: payload.new.id, ...payload.new.data };
          }
          renderClientTransactions();
          renderAdminFinance();
          updateAdminKPIs();
        })
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.tickets }, (payload) => {
          if (payload.eventType === 'DELETE' && payload.old?.id) {
            delete state.tickets[payload.old.id];
          } else if (payload.new?.id && payload.new?.data) {
            state.tickets[payload.new.id] = { id: payload.new.id, ...payload.new.data };
          }
          renderClientTickets();
          renderAdminTickets();
          updateAdminKPIs();
        })
        .on('postgres_changes', { event: '*', schema: 'public', table: TABLES.notifications }, (payload) => {
          if (payload.eventType === 'DELETE' && payload.old?.id) {
            delete state.notifications[payload.old.id];
          } else if (payload.new?.id && payload.new?.data) {
            state.notifications[payload.new.id] = { id: payload.new.id, ...payload.new.data };
          }
          renderNotifications();
        })
        .subscribe();
    }

    async function initSupabaseDatabase() {
      const { url, anonKey, valid } = getActiveSupabaseCreds();
      if (!valid || !window.supabase) {
        supabaseReady = false;
        setSupabaseBadge(false);
        return;
      }

      try {
        sbClient = window.supabase.createClient(url, anonKey, {
          realtime: { params: { eventsPerSecond: 10 } }
        });
        supabaseReady = true;
        setSupabaseBadge(true);
        await loadAllSupabaseTables();
        subscribeSupabaseRealtime();
      } catch (err) {
        supabaseReady = false;
        setSupabaseBadge(false);
        console.error('Supabase init failed:', err);
      }
    }

    // -------------------- APPLY SYSTEM SETTINGS TO UI --------------------
    function applySystemSettingsToUI() {
      const title = state.settings.brandTitle || 'Quick Trade';
      document.title = `${title} — Mobile Trading App`;
      document.querySelectorAll('.brand-name-text').forEach(el => el.textContent = title);

      const maintScreen = document.getElementById('maintenance-screen');
      document.getElementById('maintenance-msg-display').textContent = state.settings.maintenanceMsg || '';
      if (state.settings.maintenanceMode && session.role !== 'admin') {
        maintScreen.classList.remove('hidden');
      } else {
        maintScreen.classList.add('hidden');
      }

      const setTitleEl = document.getElementById('set-brand-title');
      if (setTitleEl && document.activeElement !== setTitleEl) setTitleEl.value = title;
      const setMaintMsg = document.getElementById('set-maintenance-msg');
      if (setMaintMsg && document.activeElement !== setMaintMsg) setMaintMsg.value = state.settings.maintenanceMsg || '';
      const maintBtn = document.getElementById('btn-toggle-maintenance');
      if (maintBtn) {
        maintBtn.textContent = state.settings.maintenanceMode ? 'ON (Active)' : 'OFF';
        maintBtn.className = state.settings.maintenanceMode
          ? 'px-4 py-2 rounded-xl bg-red-600 text-white text-xs font-extrabold'
          : 'px-4 py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-extrabold';
      }

      const upiEl = document.getElementById('set-upi-id');
      if (upiEl && document.activeElement !== upiEl) upiEl.value = state.settings.upiId || '';
      const gpayEl = document.getElementById('set-gpay-id');
      if (gpayEl && document.activeElement !== gpayEl) gpayEl.value = state.settings.gpayId || '';
      const bepEl = document.getElementById('set-bep20-addr');
      if (bepEl && document.activeElement !== bepEl) bepEl.value = state.settings.bep20Address || '';
      const netEl = document.getElementById('set-neteller-id');
      if (netEl && document.activeElement !== netEl) netEl.value = state.settings.netellerId || '';
      const bankEl = document.getElementById('set-bank-details');
      if (bankEl && document.activeElement !== bankEl) bankEl.value = state.settings.bankDetails || '';

      const limitVal = state.settings.kycThreshold || 200;
      const walletLimit = document.getElementById('wallet-kyc-threshold');
      if (walletLimit) walletLimit.textContent = limitVal;
      const walletKycInr = document.getElementById('wallet-kyc-inr');
      if (walletKycInr) walletKycInr.textContent = (limitVal * USD_TO_INR).toLocaleString('en-IN');
      const kycPageLimit = document.getElementById('kyc-page-limit');
      if (kycPageLimit) kycPageLimit.textContent = limitVal;
      const adminKycInp = document.getElementById('admin-kyc-limit-input');
      if (adminKycInp && document.activeElement !== adminKycInp) adminKycInp.value = limitVal;

      const biasSel = document.getElementById('admin-market-bias');
      if (biasSel) biasSel.value = state.settings.marketBias || 'normal';

      renderDepositGatewayBox();
      renderAssetSelector();
      renderAdminAssets();
    }

    // -------------------- HIDDEN ADMIN ACCESS & ROLE SECURITY --------------------
    function isCurrentUserSuperAdmin() {
      return session.role === 'admin' && session.adminRole === 'Super Admin';
    }

    let logoTapCount = 0;
    let logoTapTimer = null;

    window.handleSecretLogoTap = function() {
      logoTapCount++;
      clearTimeout(logoTapTimer);
      logoTapTimer = setTimeout(() => { logoTapCount = 0; }, 1800);
      if (logoTapCount >= 5) {
        logoTapCount = 0;
        openHiddenAdminModal();
      }
    };

    window.openHiddenAdminModal = function() {
      document.getElementById('hidden-admin-modal').classList.remove('hidden');
      setTimeout(() => document.getElementById('admin-login-id').focus(), 80);
    };

    window.closeHiddenAdminModal = function() {
      document.getElementById('hidden-admin-modal').classList.add('hidden');
    };

    document.addEventListener('keydown', (e) => {
      if (e.ctrlKey && e.shiftKey && (e.key === 'A' || e.key === 'a')) {
        e.preventDefault();
        openHiddenAdminModal();
      }
    });

    if (new URLSearchParams(window.location.search).get('admin') === '1') {
      setTimeout(() => openHiddenAdminModal(), 300);
    }

    window.handleAdminLogin = async function(e) {
      e.preventDefault();
      const id = document.getElementById('admin-login-id').value.trim();
      const pass = document.getElementById('admin-login-pass').value;

      const adminObj = state.admins[id];
      const isMasterFallback = (id === 'admin' && pass === 'Admin@2026');

      if ((adminObj && adminObj.password === pass) || isMasterFallback) {
        session.role = 'admin';
        session.adminId = id;
        session.adminRole = adminObj ? (adminObj.role || 'Sub Admin') : 'Super Admin';
        closeHiddenAdminModal();
        document.getElementById('auth-screen').classList.add('hidden');
        document.getElementById('client-app').classList.add('hidden');
        document.getElementById('maintenance-screen').classList.add('hidden');
        document.getElementById('blocked-screen').classList.add('hidden');
        document.getElementById('admin-app').classList.remove('hidden');

        document.getElementById('admin-role-badge').textContent = session.adminRole;
        document.getElementById('admin-session-name').textContent = adminObj ? `${adminObj.name} (${session.adminRole})` : 'Quick Trade Super Admin';
        refreshAllAdminViews();
      }
    };

    // -------------------- CLIENT AUTH & FORGOT PASSWORD --------------------
    window.switchClientAuthTab = function(tab) {
      document.getElementById('form-client-login').classList.toggle('hidden', tab !== 'login');
      document.getElementById('form-client-register').classList.toggle('hidden', tab !== 'register');
      document.getElementById('form-client-forgot').classList.toggle('hidden', tab !== 'forgot');

      ['login', 'register'].forEach(t => {
        const btn = document.getElementById(`tab-client-${t}`);
        if (!btn) return;
        btn.className = t === tab
          ? 'py-2 rounded-xl bg-upGreen text-slate-950'
          : 'py-2 rounded-xl bg-emerald-900/40 text-emerald-300 hover:bg-upGreen hover:text-slate-950';
      });
    };

    window.openForgotPasswordView = function() {
      const currentLoginId = document.getElementById('login-identifier')?.value.trim();
      if (currentLoginId) {
        document.getElementById('forgot-identifier').value = currentLoginId;
      }
      switchClientAuthTab('forgot');
    };

    window.sendDemoOtp = function(mode) {
      const code = String(Math.floor(100000 + Math.random() * 900000));
      session.generatedOtp = code;
      if (mode === 'reg') document.getElementById('reg-otp').value = code;
      if (mode === 'forgot') document.getElementById('forgot-otp').value = code;
    };

    function sanitizeUserKey(identifier) {
      return identifier.toLowerCase().replace(/[^a-z0-9]/g, '_');
    }

    window.handleResetForgottenPassword = async function(e) {
      e.preventDefault();
      const identifier = document.getElementById('forgot-identifier').value.trim();
      const otp = document.getElementById('forgot-otp').value.trim();
      const newPassword = document.getElementById('forgot-new-password').value;

      if (otp.length !== 6) return;

      const key = sanitizeUserKey(identifier);
      const user = state.users[key];
      if (!user) return;

      user.password = newPassword;
      user.passwordResetAt = Date.now();
      await sbUpsert(TABLES.users, key, user);

      e.target.reset();
      document.getElementById('login-identifier').value = identifier;
      document.getElementById('login-password').value = newPassword;
      switchClientAuthTab('login');
      renderAdminUsers();
    };

    window.handleClientRegister = async function(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const identifier = document.getElementById('reg-identifier').value.trim();
      const otp = document.getElementById('reg-otp').value.trim();
      const password = document.getElementById('reg-password').value;

      if (otp.length !== 6) return;

      const key = sanitizeUserKey(identifier);
      if (state.users[key]) return;

      const newUser = {
        id: key,
        name,
        identifier,
        password,
        demoBalance: 10000,
        realBalance: 0,
        blocked: false,
        kycStatus: 'unverified',
        kycData: null,
        deviceInfo: navigator.userAgent.slice(0, 65),
        createdAt: Date.now()
      };

      state.users[key] = newUser;
      await sbUpsert(TABLES.users, key, newUser);
      await pushUserNotification(key, 'Welcome to Quick Trade', `Hi ${name}, your trading account is ready.`);

      loginClientSession(key);
    };

    window.handleClientLogin = async function(e) {
      e.preventDefault();
      const identifier = document.getElementById('login-identifier').value.trim();
      const password = document.getElementById('login-password').value;
      const key = sanitizeUserKey(identifier);

      const user = state.users[key];
      if (!user || user.password !== password) return;

      user.lastSeenAt = Date.now();
      user.deviceInfo = navigator.userAgent.slice(0, 65);
      await sbUpsert(TABLES.users, key, user);

      loginClientSession(key);
    };

    function loginClientSession(userId) {
      session.role = 'client';
      session.userId = userId;
      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('admin-app').classList.add('hidden');
      document.getElementById('client-app').classList.remove('hidden');
      onUsersUpdated();
      renderDepositGatewayBox();
      renderClientTransactions();
      renderClientTickets();
      renderNotifications();
      resizeTradingCanvas();
    }

    window.logoutSession = function() {
      session.role = null;
      session.userId = null;
      session.adminId = null;
      document.getElementById('user-profile-popover').classList.add('hidden');
      document.getElementById('notification-popover')?.classList.add('hidden');
      document.getElementById('client-app').classList.add('hidden');
      document.getElementById('admin-app').classList.add('hidden');
      document.getElementById('blocked-screen').classList.add('hidden');
      document.getElementById('auth-screen').classList.remove('hidden');
    };

    function currentUser() {
      return session.userId ? state.users[session.userId] : null;
    }

    window.toggleProfilePopover = function() {
      document.getElementById('notification-popover')?.classList.add('hidden');
      const pop = document.getElementById('user-profile-popover');
      pop.classList.toggle('hidden');
      updateProfileUI();
    };

    function updateProfileUI() {
      const u = currentUser();
      if (!u) return;
      const kycLabel = (u.kycStatus || 'unverified').toUpperCase();
      const realUsd = Number(u.realBalance || 0);
      const demoUsd = Number(u.demoBalance || 0);
      const primaryStr = formatMoney(realUsd, session.displayCurrency);
      const secondaryStr = session.displayCurrency === 'INR'
        ? `≈ ${formatMoney(realUsd, 'USD')} USD`
        : `≈ ${formatMoney(realUsd, 'INR')} INR`;

      document.getElementById('popover-card-balance').textContent = primaryStr;
      document.getElementById('popover-card-subbalance').textContent = secondaryStr;
      document.getElementById('popover-user-name').textContent = u.name;
      document.getElementById('popover-user-contact').textContent = u.identifier;
      document.getElementById('popover-user-id').textContent = u.id.slice(0, 12).toUpperCase();
      document.getElementById('popover-user-kyc').textContent = kycLabel;

      document.getElementById('wallet-card-primary-bal').textContent = primaryStr;
      document.getElementById('wallet-card-secondary-bal').textContent = `${secondaryStr} (1 USD = ₹${USD_TO_INR})`;
      document.getElementById('wallet-card-holder').textContent = u.name;
      const last4 = String(Math.abs(u.createdAt || 8842)).slice(-4).padStart(4, '0');
      document.getElementById('wallet-card-number').textContent = `4532 •••• •••• ${last4}`;
      document.getElementById('wallet-inr-box').textContent = formatMoney(realUsd, 'INR');
      document.getElementById('wallet-usd-box').textContent = formatMoney(realUsd, 'USD');

      document.getElementById('profile-card-primary').textContent = primaryStr;
      document.getElementById('profile-card-secondary').textContent = secondaryStr;
      document.getElementById('profile-page-name').textContent = u.name;
      document.getElementById('profile-page-contact').textContent = u.identifier;
      document.getElementById('profile-page-kyc').textContent = kycLabel;
      document.getElementById('profile-page-id').textContent = u.id.slice(0, 14).toUpperCase();
      document.getElementById('profile-page-status').textContent = u.blocked ? 'SUSPENDED' : 'ACTIVE';
      document.getElementById('profile-page-demo').textContent = `${formatMoney(demoUsd, 'INR')} / ${formatMoney(demoUsd, 'USD')}`;
      document.getElementById('profile-page-real').textContent = `${formatMoney(realUsd, 'INR')} / ${formatMoney(realUsd, 'USD')}`;
    }

    function onUsersUpdated() {
      updateAdminKPIs();
      renderAdminUsers();
      renderAdminKyc();

      const u = currentUser();
      if (!u || session.role !== 'client') return;

      if (u.blocked) {
        document.getElementById('blocked-screen').classList.remove('hidden');
      } else {
        document.getElementById('blocked-screen').classList.add('hidden');
      }

      document.getElementById('bal-demo-text').textContent = formatMoney(u.demoBalance || 0, session.displayCurrency, true);
      document.getElementById('bal-real-text').textContent = formatMoney(u.realBalance || 0, session.displayCurrency, true);

      const activeBal = session.accountType === 'demo' ? u.demoBalance : u.realBalance;
      document.getElementById('ticket-avail-bal').textContent = formatMoney(activeBal || 0);

      const statusMap = {
        unverified: { label: 'KYC: Unverified', cls: 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30' },
        pending: { label: 'KYC: Pending', cls: 'bg-emerald-500/20 text-upGreen border-emerald-500/40' },
        verified: { label: 'KYC: Verified ✓', cls: 'bg-emerald-500/25 text-upGreen border-emerald-500/50' },
        rejected: { label: 'KYC: Rejected', cls: 'bg-red-500/20 text-red-400 border-red-500/40' }
      };
      const kInfo = statusMap[u.kycStatus || 'unverified'];
      const pill = document.getElementById('client-kyc-pill');
      pill.textContent = kInfo.label;
      pill.className = `text-[9px] font-bold px-1.5 py-0.2 rounded-full border cursor-pointer ${kInfo.cls}`;

      const banner = document.getElementById('kyc-status-banner');
      if (banner) {
        banner.textContent = kInfo.label;
        banner.className = `px-3 py-1 rounded-full text-xs font-extrabold border ${kInfo.cls}`;
      }

      updateProfileUI();
      updateProfitPreview();
    }

    // -------------------- CLIENT NAVIGATION & WALLET / KYC / HELPDESK / PROFILE --------------------
    window.switchClientView = function(view) {
      document.getElementById('user-profile-popover').classList.add('hidden');
      document.getElementById('notification-popover')?.classList.add('hidden');
      ['trade', 'wallet', 'kyc', 'helpdesk', 'profile'].forEach(v => {
        document.getElementById(`client-view-${v}`).classList.toggle('hidden', v !== view);
      });
      document.querySelectorAll('.cnav-btn').forEach(btn => {
        const active = btn.dataset.cnav === view;
        btn.className = active
          ? 'cnav-btn flex flex-col items-center gap-0.5 py-1 text-upGreen'
          : 'cnav-btn flex flex-col items-center gap-0.5 py-1 text-emerald-300';
      });
      if (view === 'profile' || view === 'wallet') updateProfileUI();
      if (view === 'trade') setTimeout(resizeTradingCanvas, 50);
    };

    window.setAccountType = function(type) {
      session.accountType = type;
      const demoBtn = document.getElementById('btn-acc-demo');
      const realBtn = document.getElementById('btn-acc-real');
      const badge = document.getElementById('ticket-account-badge');
      if (type === 'demo') {
        demoBtn.className = 'btn-demo-fancy px-2 py-1 rounded-lg text-[10px] font-extrabold';
        realBtn.className = 'px-2 py-1 rounded-lg text-[10px] font-bold bg-slate-800/80 text-slate-300 hover:text-white';
        badge.textContent = 'DEMO ACCOUNT';
        badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-lg bg-blue-500/20 text-blue-300 border border-blue-400/30';
      } else {
        realBtn.className = 'btn-real-fancy px-2 py-1 rounded-lg text-[10px] font-extrabold';
        demoBtn.className = 'px-2 py-1 rounded-lg text-[10px] font-bold bg-slate-800/80 text-slate-300 hover:text-white';
        badge.textContent = 'REAL ACCOUNT';
        badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-lg bg-purple-500/20 text-purple-300 border border-purple-400/30';
      }
      onUsersUpdated();
    };

    window.refillDemoAccount = async function() {
      const u = currentUser();
      if (!u) return;
      u.demoBalance = 10000;
      await sbUpsert(TABLES.users, u.id, u);
      await pushUserNotification(u.id, 'Demo Refilled', 'Your Demo account balance has been refilled to $10,000.');
      onUsersUpdated();
    };

    window.selectDepositMethod = function(method) {
      session.selectedDepositMethod = method;
      document.querySelectorAll('.dmethod-btn').forEach(btn => {
        const active = btn.dataset.dmethod === method;
        btn.className = active
          ? 'dmethod-btn btn-3d-shine py-2.5 px-2.5 rounded-2xl bg-upGreen text-slate-950 flex items-center justify-center gap-1.5'
          : 'dmethod-btn py-2.5 px-2.5 rounded-2xl bg-elevatedBg border border-lineBorder text-textMain hover:border-emerald-400 flex items-center justify-center gap-1.5';
      });
      renderDepositGatewayBox();
    };

    function renderDepositGatewayBox() {
      const box = document.getElementById('deposit-gateway-box');
      if (!box) return;
      const m = session.selectedDepositMethod;
      const symInfo = PAYMENT_SYMBOLS[m] || PAYMENT_SYMBOLS['USDT'];

      let addressOrId = '';
      let helperText = '';

      if (m === 'USDT') {
        addressOrId = state.settings.bep20Address;
        helperText = 'Send Tether (USDT) via BEP-20 (BNB Smart Chain) and paste your TxHash below.';
      } else if (m === 'PhonePe') {
        addressOrId = state.settings.upiId;
        helperText = 'Pay via PhonePe UPI and enter your 12-digit UTR reference number below.';
      } else if (m === 'GPay') {
        addressOrId = state.settings.gpayId || state.settings.upiId;
        helperText = 'Pay via Google Pay (GPay) and enter your 12-digit UPI UTR ID below.';
      } else if (m === 'Neteller') {
        addressOrId = state.settings.netellerId;
        helperText = 'Transfer USD to our Neteller wallet and enter your Neteller Transaction ID below.';
      } else {
        addressOrId = state.settings.bankDetails;
        helperText = 'Complete IMPS / NEFT / RTGS bank transfer and enter your bank reference number below.';
      }

      box.innerHTML = `
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-1.5 font-extrabold text-textMain">
            ${symInfo.badge}
            <span>${symInfo.name}</span>
          </div>
          <button type="button" onclick="copyText('${addressOrId}')" class="btn-3d-shine px-2.5 py-1 rounded-lg bg-upGreen text-slate-950 font-bold text-[10px]">
            Copy Details
          </button>
        </div>
        <div class="font-mono font-bold text-xs text-textMain break-all select-all pt-1">${addressOrId}</div>
        <p class="text-[11px] text-textMuted">${helperText}</p>
      `;
    }

    window.copyText = function(txt) {
      const ta = document.createElement('textarea');
      ta.value = txt;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      ta.remove();
    };

    window.updateWithdrawPlaceholder = function() {
      const m = document.getElementById('with-method').value;
      const inp = document.getElementById('with-destination');
      if (m === 'USDT') inp.placeholder = 'e.g. 0xYourBep20WalletAddress...';
      else if (m === 'PhonePe' || m === 'GPay') inp.placeholder = 'e.g. yourname@ybl or 9876543210@okaxis';
      else if (m === 'Neteller') inp.placeholder = 'e.g. yourneteller@email.com or Neteller ID';
      else inp.placeholder = 'Account Number, IFSC Code & Account Holder Name';
    };

    window.submitDepositRequest = async function(e) {
      e.preventDefault();
      const u = currentUser();
      if (!u) return;
      const amount = parseFloat(document.getElementById('dep-amount').value);
      const ref = document.getElementById('dep-ref').value.trim();

      const txId = `tx_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
      const txObj = {
        id: txId,
        type: 'deposit',
        userId: u.id,
        userName: u.name,
        userIdentifier: u.identifier,
        method: session.selectedDepositMethod,
        amount,
        reference: ref,
        status: 'pending',
        createdAt: Date.now()
      };

      state.transactions[txId] = txObj;
      await sbUpsert(TABLES.transactions, txId, txObj);
      await pushUserNotification(u.id, 'Deposit Submitted', `Deposit request for $${amount} via ${session.selectedDepositMethod} is pending approval.`);

      e.target.reset();
      renderClientTransactions();
      updateAdminKPIs();
    };

    window.submitWithdrawRequest = async function(e) {
      e.preventDefault();
      const u = currentUser();
      if (!u) return;

      const method = document.getElementById('with-method').value;
      const amount = parseFloat(document.getElementById('with-amount').value);
      const destination = document.getElementById('with-destination').value.trim();
      const limit = Number(state.settings.kycThreshold || 200);

      if (amount > Number(u.realBalance || 0)) return;

      if (amount >= limit && u.kycStatus !== 'verified') {
        switchClientView('kyc');
        return;
      }

      u.realBalance = Number(u.realBalance) - amount;
      const txId = `tx_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
      const txObj = {
        id: txId,
        type: 'withdraw',
        userId: u.id,
        userName: u.name,
        userIdentifier: u.identifier,
        method,
        amount,
        reference: destination,
        status: 'pending',
        createdAt: Date.now()
      };

      state.transactions[txId] = txObj;
      await sbUpsert(TABLES.users, u.id, u);
      await sbUpsert(TABLES.transactions, txId, txObj);
      await pushUserNotification(u.id, 'Withdrawal Requested', `Withdrawal request for $${amount} via ${method} is under review.`);

      e.target.reset();
      onUsersUpdated();
      renderClientTransactions();
    };

    function renderClientTransactions() {
      const container = document.getElementById('client-tx-history');
      if (!container || !session.userId) return;
      const list = Object.values(state.transactions)
        .filter(t => t.userId === session.userId)
        .sort((a, b) => b.createdAt - a.createdAt);

      if (!list.length) {
        container.innerHTML = `<div class="text-textMuted py-4 text-center">No deposits or withdrawals recorded yet.</div>`;
        return;
      }
      container.innerHTML = list.map(t => {
        const symBadge = PAYMENT_SYMBOLS[t.method]?.badge || '';
        const badgeCls = t.status === 'approved'
          ? 'bg-emerald-500/20 text-upGreen'
          : t.status === 'rejected'
          ? 'bg-red-500/20 text-red-400'
          : 'bg-yellow-500/20 text-yellow-300';
        return `
          <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-2xl bg-elevatedBg border border-lineBorder">
            <div>
              <span class="font-extrabold uppercase ${t.type === 'deposit' ? 'text-upGreen' : 'text-red-400'}">${t.type}</span>
              <span class="font-bold text-textMain ml-1.5">${formatMoney(t.amount, 'INR')} (${formatMoney(t.amount, 'USD')})</span>
              <span class="inline-flex items-center gap-1 text-textMuted ml-1.5">${symBadge} ${t.method}</span>
              <div class="text-[11px] font-mono text-textMuted mt-0.5">Ref: ${t.reference}</div>
            </div>
            <span class="px-2.5 py-1 rounded-full font-extrabold uppercase text-[10px] ${badgeCls}">${t.status}</span>
          </div>
        `;
      }).join('');
    }

    window.submitClientKyc = async function(e) {
      e.preventDefault();
      const u = currentUser();
      if (!u) return;
      const fullName = document.getElementById('kyc-fullname').value.trim();
      const docType = document.getElementById('kyc-doctype').value;
      const docNum = document.getElementById('kyc-docnum').value.trim();
      const frontName = document.getElementById('kyc-front-file').files[0]?.name || 'front_id_uploaded.jpg';
      const selfieName = document.getElementById('kyc-selfie-file').files[0]?.name || 'selfie_id_uploaded.jpg';

      u.kycStatus = 'pending';
      u.kycData = { fullName, docType, docNum, frontName, selfieName, submittedAt: Date.now() };

      await sbUpsert(TABLES.users, u.id, u);
      await pushUserNotification(u.id, 'KYC Submitted', 'Your identity verification documents have been submitted for review.');
      onUsersUpdated();
    };

    window.submitSupportTicket = async function(e) {
      e.preventDefault();
      const u = currentUser();
      if (!u) return;
      const subject = document.getElementById('ticket-subject').value.trim();
      const message = document.getElementById('ticket-message').value.trim();
      await createTicketRecord(u, subject, message);
      e.target.reset();
    };

    window.submitBlockedAppeal = async function() {
      const u = currentUser();
      const msg = document.getElementById('blocked-appeal-msg').value.trim();
      if (!u || !msg) return;
      await createTicketRecord(u, 'Account Suspension Appeal', msg);
      document.getElementById('blocked-appeal-msg').value = '';
    };

    async function createTicketRecord(user, subject, message) {
      const id = `tkt_${Date.now()}_${Math.random().toString(36).slice(2, 5)}`;
      const tkt = {
        id,
        userId: user.id,
        userName: user.name,
        userIdentifier: user.identifier,
        subject,
        message,
        adminReply: '',
        status: 'open',
        createdAt: Date.now()
      };
      state.tickets[id] = tkt;
      await sbUpsert(TABLES.tickets, id, tkt);
      await pushUserNotification(user.id, 'Ticket Created', `Support ticket "${subject}" has been sent.`);
      renderClientTickets();
      updateAdminKPIs();
    }

    function renderClientTickets() {
      const box = document.getElementById('client-tickets-list');
      if (!box || !session.userId) return;
      const list = Object.values(state.tickets)
        .filter(t => t.userId === session.userId)
        .sort((a, b) => b.createdAt - a.createdAt);

      if (!list.length) {
        box.innerHTML = `<div class="text-textMuted text-center py-4">No support tickets submitted yet.</div>`;
        return;
      }
      box.innerHTML = list.map(t => `
        <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder space-y-1.5">
          <div class="flex justify-between items-center">
            <span class="font-extrabold text-textMain">${t.subject}</span>
            <span class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase bg-emerald-500/15 text-upGreen">${t.status}</span>
          </div>
          <p class="text-textMuted">${t.message}</p>
          ${t.adminReply ? `<div class="p-2.5 rounded-xl bg-cardBg border border-emerald-500/30 text-textMain mt-1"><span class="font-bold text-upGreen">Admin Reply:</span> ${t.adminReply}</div>` : ''}
        </div>
      `).join('');
    }

    // -------------------- REAL TRADING CANDLESTICK ENGINE & SIGNAL ENGINE --------------------
    const priceHistory = {};
    function initPriceHistoryForAssets() {
      Object.keys(state.settings.assets).forEach(sym => {
        if (priceHistory[sym]) return;
        const base = state.settings.assets[sym].price;
        const arr = [];
        let p = base;
        for (let i = 0; i < 65; i++) {
          const open = p;
          const change = (Math.random() - 0.49) * 0.0022;
          const close = open * (1 + change);
          const high = Math.max(open, close) * (1 + Math.random() * 0.0012);
          const low = Math.min(open, close) * (1 - Math.random() * 0.0012);
          arr.push({ price: close, open, close, high, low, time: Date.now() - (65 - i) * 3000 });
          p = close;
        }
        priceHistory[sym] = arr;
      });
    }
    initPriceHistoryForAssets();

    window.filterMarketCategory = function(cat) {
      session.marketCategory = cat;
      document.querySelectorAll('.mcat-btn').forEach(b => {
        const bCat = b.dataset.mcat;
        const active = bCat === cat;
        if (bCat === 'FOREX') {
          b.className = active
            ? 'mcat-btn btn-3d-forex flex-1 sm:flex-none px-3 py-1.5 rounded-xl ring-2 ring-sky-300'
            : 'mcat-btn btn-3d-forex flex-1 sm:flex-none px-3 py-1.5 rounded-xl opacity-90';
        } else {
          b.className = active
            ? 'mcat-btn btn-3d-shine flex-1 sm:flex-none px-2.5 py-1.5 rounded-xl bg-upGreen text-slate-950'
            : 'mcat-btn flex-1 sm:flex-none px-2.5 py-1.5 rounded-xl bg-emerald-950/60 text-emerald-300';
        }
      });
      renderAssetSelector();
    };

    function renderAssetSelector() {
      const bar = document.getElementById('asset-selector-bar');
      if (!bar) return;
      const assets = Object.values(state.settings.assets).filter(a => {
        if (!a.active) return false;
        if (session.marketCategory === 'ALL') return true;
        return (a.category || 'FOREX') === session.marketCategory;
      });

      bar.innerHTML = assets.map(a => {
        const active = a.name === session.selectedAsset;
        const isForex = (a.category || 'FOREX') === 'FOREX';
        const tag = a.category === 'INDIAN' ? '🇮🇳 ' : '⚡ ';

        let btnStyle = 'bg-cardBg border-lineBorder text-textMain hover:border-emerald-500/40';
        if (active) {
          btnStyle = isForex ? 'btn-3d-forex rounded-2xl' : 'btn-3d-shine bg-upGreen text-slate-950 border-emerald-400';
        } else if (isForex) {
          btnStyle = 'btn-3d-forex opacity-85 hover:opacity-100';
        }

        return `
          <button onclick="selectTradingAsset('${a.name}')"
            class="px-3 py-1.5 rounded-2xl border text-[11px] font-extrabold shrink-0 flex items-center gap-1.5 ${btnStyle}">
            <span>${tag}${a.name}</span>
            <span class="px-1.5 py-0.5 rounded text-[9px] ${active && !isForex ? 'bg-slate-950/20 text-slate-950' : 'bg-white/15 text-white'}">${a.payout}%</span>
          </button>
        `;
      }).join('');
      updateProfitPreview();
    }

    window.selectTradingAsset = function(sym) {
      session.selectedAsset = sym;
      renderAssetSelector();
      updateLiveTradingSignal();
      drawChart();
    };

    // STRONG BUY = GREEN COLOUR, STRONG SELL = RED COLOUR
    function updateLiveTradingSignal() {
      const sym = session.selectedAsset;
      const hist = priceHistory[sym];
      if (!hist || hist.length < 15) return;
      const recent = hist.slice(-14);
      let gains = 0, losses = 0;
      for (let i = 1; i < recent.length; i++) {
        const diff = recent[i].close - recent[i - 1].close;
        if (diff >= 0) gains += diff; else losses += Math.abs(diff);
      }
      const rs = losses === 0 ? 100 : gains / losses;
      const rsi = Math.min(92, Math.max(18, 100 - (100 / (1 + rs))));
      const isBuy = rsi >= 48;
      const conf = Math.floor(84 + (Math.abs(rsi - 50) / 50) * 13);

      const container = document.getElementById('live-signal-container');
      const dot = document.getElementById('live-signal-dot');
      const badge = document.getElementById('live-signal-badge');
      const rsiEl = document.getElementById('signal-rsi-val');
      const trendEl = document.getElementById('signal-trend-val');

      if (isBuy) {
        if (container) container.className = 'bg-cardBg border border-emerald-500/50 rounded-2xl px-3.5 py-2 flex flex-wrap items-center justify-between gap-2 shadow transition-colors';
        if (dot) dot.className = 'w-2.5 h-2.5 rounded-full bg-upGreen';
        if (badge) {
          badge.className = 'btn-3d-shine px-3 py-0.5 rounded-lg bg-upGreen text-slate-950 font-black text-[11px]';
          badge.textContent = `▲ STRONG BUY • HIGHER (${conf}%)`;
        }
        if (rsiEl) { rsiEl.textContent = rsi.toFixed(1); rsiEl.className = 'text-upGreen font-bold'; }
        if (trendEl) { trendEl.textContent = 'BULLISH'; trendEl.className = 'text-upGreen font-bold'; }
      } else {
        if (container) container.className = 'bg-cardBg border border-red-500/50 rounded-2xl px-3.5 py-2 flex flex-wrap items-center justify-between gap-2 shadow transition-colors';
        if (dot) dot.className = 'w-2.5 h-2.5 rounded-full bg-red-500';
        if (badge) {
          badge.className = 'btn-3d-red px-3 py-0.5 rounded-lg font-black text-[11px]';
          badge.textContent = `▼ STRONG SELL • LOWER (${conf}%)`;
        }
        if (rsiEl) { rsiEl.textContent = rsi.toFixed(1); rsiEl.className = 'text-red-400 font-bold'; }
        if (trendEl) { trendEl.textContent = 'BEARISH'; trendEl.className = 'text-red-400 font-bold'; }
      }
    }

    window.setChartType = function(t) {
      session.chartType = t;
      document.getElementById('btn-chart-candle').className = t === 'candle' ? 'btn-3d-shine px-2.5 py-1 rounded-lg bg-upGreen text-slate-950 font-bold text-[10px]' : 'px-2.5 py-1 rounded-lg bg-emerald-950/60 text-emerald-300 font-bold text-[10px]';
      document.getElementById('btn-chart-area').className = t === 'area' ? 'btn-3d-shine px-2.5 py-1 rounded-lg bg-upGreen text-slate-950 font-bold text-[10px]' : 'px-2.5 py-1 rounded-lg bg-emerald-950/60 text-emerald-300 font-bold text-[10px]';
      drawChart();
    };

    window.toggleIndicator = function() {
      session.showSma = !session.showSma;
      document.getElementById('btn-ind-sma').className = session.showSma ? 'btn-3d-shine px-2.5 py-1 rounded-lg bg-upGreen text-slate-950 font-bold text-[10px]' : 'px-2.5 py-1 rounded-lg bg-emerald-950/60 text-emerald-300 font-bold text-[10px]';
      drawChart();
    };

    window.adjustTradeAmount = function(delta) {
      const inp = document.getElementById('trade-amount-input');
      inp.value = Math.max(1, (parseFloat(inp.value) || 0) + delta);
      updateProfitPreview();
    };

    window.setTradeAmount = function(val) {
      document.getElementById('trade-amount-input').value = val;
      updateProfitPreview();
    };

    window.setTradeDuration = function(sec) {
      session.tradeDuration = sec;
      document.querySelectorAll('.dur-btn').forEach(b => {
        const active = Number(b.dataset.dur) === sec;
        b.className = active
          ? 'dur-btn btn-3d-shine py-2 rounded-xl bg-upGreen text-slate-950 text-xs font-mono font-extrabold'
          : 'dur-btn py-2 rounded-xl bg-emerald-950/60 text-emerald-300 border border-emerald-500/20 text-xs font-mono font-bold';
      });
    };

    window.updateProfitPreview = function() {
      const asset = state.settings.assets[session.selectedAsset];
      const amt = parseFloat(document.getElementById('trade-amount-input')?.value) || 0;
      const payout = asset ? asset.payout : 90;
      const totalUsd = amt + (amt * payout / 100);
      document.getElementById('profit-pct-label').textContent = `${payout}%`;
      document.getElementById('projected-payout-val').textContent = formatMoney(totalUsd, session.displayCurrency);
      document.getElementById('projected-payout-sub').textContent = session.displayCurrency === 'INR'
        ? `${formatMoney(totalUsd, 'USD')} USD`
        : `${formatMoney(totalUsd, 'INR')} INR`;
      if (asset) {
        document.getElementById('chart-asset-title').textContent = asset.category === 'INDIAN' ? `🇮🇳 ${asset.name}` : `⚡ ${asset.name}`;
        document.getElementById('chart-payout-badge').textContent = `+${asset.payout}%`;
      }
    };

    window.executeTrade = async function(direction) {
      const u = currentUser();
      if (!u) return;
      const amount = parseFloat(document.getElementById('trade-amount-input').value);
      if (!amount || amount <= 0) return;

      const balKey = session.accountType === 'demo' ? 'demoBalance' : 'realBalance';
      if (amount > Number(u[balKey] || 0)) return;

      u[balKey] = Number(u[balKey]) - amount;
      await sbUpsert(TABLES.users, u.id, u);
      onUsersUpdated();

      const asset = state.settings.assets[session.selectedAsset];
      const hist = priceHistory[session.selectedAsset];
      const entryPrice = hist[hist.length - 1].close;

      const trade = {
        id: `tr_${Date.now()}`,
        asset: session.selectedAsset,
        direction,
        amount,
        payout: asset.payout,
        entryPrice,
        accountType: session.accountType,
        expiresAt: Date.now() + session.tradeDuration * 1000
      };
      session.activeTrades.push(trade);
      renderClientTrades();
    };

    function renderClientTrades() {
      const box = document.getElementById('client-trades-list');
      document.getElementById('active-trades-count').textContent = session.activeTrades.length;
      if (!box) return;
      const combined = [...session.activeTrades.map(t => ({ ...t, status: 'open' })), ...session.tradeHistory.slice(0, 6)];
      if (!combined.length) {
        box.innerHTML = `<div class="text-textMuted text-center py-2.5">Tap BUY / UP (Green) or SELL / DOWN (Red) to place a trade.</div>`;
        return;
      }
      box.innerHTML = combined.map(t => {
        if (t.status === 'open') {
          const left = Math.max(0, Math.ceil((t.expiresAt - Date.now()) / 1000));
          const dirCls = t.direction === 'UP' ? 'bg-upGreen/20 text-upGreen' : 'bg-red-500/20 text-red-400';
          return `
            <div class="flex items-center justify-between p-2.5 rounded-2xl bg-elevatedBg border border-lineBorder">
              <div class="flex items-center gap-2">
                <span class="px-2 py-0.5 rounded font-black ${dirCls}">${t.direction}</span>
                <span class="font-bold text-textMain">${t.asset}</span>
                <span class="font-mono text-yellow-400">${formatMoney(t.amount)}</span>
              </div>
              <span class="font-mono font-extrabold text-yellow-400">${left}s</span>
            </div>
          `;
        }
        return `
          <div class="flex items-center justify-between p-2.5 rounded-2xl bg-elevatedBg border border-lineBorder opacity-85">
            <div class="flex items-center gap-2">
              <span class="px-2 py-0.5 rounded font-bold ${t.won ? 'bg-upGreen/20 text-upGreen' : 'bg-red-500/20 text-red-400'}">${t.won ? 'WON' : 'LOST'}</span>
              <span class="font-bold text-textMain">${t.asset} (${t.direction})</span>
            </div>
            <span class="font-mono font-extrabold ${t.won ? 'text-upGreen' : 'text-red-400'}">${t.won ? `+${formatMoney(t.returnAmt)}` : `-${formatMoney(t.amount)}`}</span>
          </div>
        `;
      }).join('');
    }

    function resizeTradingCanvas() {
      const wrap = document.getElementById('chart-wrapper');
      const canvas = document.getElementById('trading-canvas');
      if (!wrap || !canvas) return;
      canvas.width = wrap.clientWidth;
      canvas.height = wrap.clientHeight;
      drawChart();
    }
    window.addEventListener('resize', resizeTradingCanvas);

    // REAL TRADING CANDLESTICK CHART RENDERER WITH YELLOW LIVE PRICE LINE & TAG
    function drawChart() {
      const canvas = document.getElementById('trading-canvas');
      if (!canvas || canvas.width === 0) return;
      const ctx = canvas.getContext('2d');
      const w = canvas.width;
      const h = canvas.height;
      const sym = session.selectedAsset;
      const asset = state.settings.assets[sym];
      const data = priceHistory[sym] || [];
      if (!data.length || !asset) return;

      ctx.clearRect(0, 0, w, h);

      const highs = data.map(d => d.high);
      const lows = data.map(d => d.low);
      const minP = Math.min(...lows) * 0.9997;
      const maxP = Math.max(...highs) * 1.0003;
      const range = maxP - minP || 0.0001;
      const padRight = 76;
      const plotW = w - padRight;

      const getY = (p) => h - 22 - ((p - minP) / range) * (h - 44);
      const getX = (i) => (i / (data.length - 1)) * (plotW - 16) + 8;

      ctx.strokeStyle = isLightMode ? 'rgba(15,23,42,0.08)' : 'rgba(255,255,255,0.06)';
      ctx.lineWidth = 1;
      for (let g = 1; g <= 5; g++) {
        const gy = (h / 6) * g;
        ctx.beginPath(); ctx.moveTo(0, gy); ctx.lineTo(plotW, gy); ctx.stroke();
        const gPrice = maxP - (g / 6) * range;
        ctx.fillStyle = isLightMode ? '#64748b' : '#94a3b8';
        ctx.font = '10px JetBrains Mono';
        ctx.fillText(gPrice.toFixed(asset.decimals), plotW + 6, gy + 3);
      }
      for (let vx = 50; vx < plotW; vx += 70) {
        ctx.beginPath(); ctx.moveTo(vx, 0); ctx.lineTo(vx, h); ctx.stroke();
      }

      if (session.chartType === 'candle') {
        const cw = Math.max(4, (plotW / data.length) * 0.64);
        data.forEach((d, i) => {
          const x = getX(i);
          const yOpen = getY(d.open);
          const yClose = getY(d.close);
          const yHigh = getY(d.high);
          const yLow = getY(d.low);
          const up = d.close >= d.open;

          const candleColor = up ? '#00c878' : '#ff3b5c';
          ctx.strokeStyle = candleColor;
          ctx.fillStyle = candleColor;
          ctx.lineWidth = 1.4;

          ctx.beginPath();
          ctx.moveTo(x, yHigh);
          ctx.lineTo(x, yLow);
          ctx.stroke();

          const bodyTop = Math.min(yOpen, yClose);
          const bodyH = Math.max(2.5, Math.abs(yClose - yOpen));
          ctx.fillRect(x - cw / 2, bodyTop, cw, bodyH);
        });
      } else {
        const grad = ctx.createLinearGradient(0, 0, 0, h);
        grad.addColorStop(0, 'rgba(0, 200, 120, 0.36)');
        grad.addColorStop(1, 'rgba(0, 200, 120, 0.0)');

        ctx.beginPath();
        data.forEach((d, i) => {
          const x = getX(i), y = getY(d.close);
          if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        });
        ctx.strokeStyle = '#00c878';
        ctx.lineWidth = 2.6;
        ctx.stroke();

        ctx.lineTo(plotW, h);
        ctx.lineTo(0, h);
        ctx.closePath();
        ctx.fillStyle = grad;
        ctx.fill();
      }

      if (session.showSma) {
        ctx.beginPath();
        data.forEach((d, i) => {
          if (i < 14) return;
          const slice = data.slice(i - 14, i).reduce((s, v) => s + v.close, 0) / 14;
          const x = getX(i), y = getY(slice);
          if (i === 14) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        });
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 2;
        ctx.stroke();
      }

      session.activeTrades.filter(t => t.asset === sym).forEach(t => {
        const ty = getY(t.entryPrice);
        ctx.setLineDash([4, 4]);
        ctx.strokeStyle = t.direction === 'UP' ? '#00c878' : '#ff3b5c';
        ctx.lineWidth = 1.5;
        ctx.beginPath(); ctx.moveTo(0, ty); ctx.lineTo(plotW, ty); ctx.stroke();
        ctx.setLineDash([]);
      });

      const last = data[data.length - 1];
      const ly = getY(last.close);
      ctx.setLineDash([4, 3]);
      ctx.strokeStyle = '#facc15';
      ctx.lineWidth = 1.4;
      ctx.beginPath(); ctx.moveTo(0, ly); ctx.lineTo(plotW, ly); ctx.stroke();
      ctx.setLineDash([]);

      ctx.fillStyle = '#facc15';
      ctx.beginPath(); ctx.arc(plotW, ly, 4.5, 0, Math.PI * 2); ctx.fill();
      ctx.fillRect(plotW + 2, ly - 10, padRight - 4, 20);
      ctx.fillStyle = '#090d16';
      ctx.font = 'bold 10px JetBrains Mono';
      ctx.fillText(last.close.toFixed(asset.decimals), plotW + 5, ly + 3.5);
    }

    let tickCounter = 0;
    setInterval(async () => {
      tickCounter++;
      const createNewCandle = (tickCounter % 5 === 0);
      const bias = state.settings.marketBias || 'normal';
      const driftMap = { normal: 0, bullish: 0.00028, bearish: -0.00028, volatile: 0 };
      const volMap = { normal: 0.0009, bullish: 0.0009, bearish: 0.0009, volatile: 0.0024 };

      Object.keys(state.settings.assets).forEach(sym => {
        const asset = state.settings.assets[sym];
        const hist = priceHistory[sym];
        const lastCandle = hist[hist.length - 1];
        const delta = driftMap[bias] + (Math.random() - 0.5) * volMap[bias];
        const nextPrice = Math.max(0.0001, lastCandle.close * (1 + delta));
        asset.price = nextPrice;

        if (createNewCandle) {
          hist.push({
            price: nextPrice,
            open: lastCandle.close,
            close: nextPrice,
            high: Math.max(lastCandle.close, nextPrice),
            low: Math.min(lastCandle.close, nextPrice),
            time: Date.now()
          });
          if (hist.length > 75) hist.shift();
        } else {
          lastCandle.close = nextPrice;
          lastCandle.price = nextPrice;
          if (nextPrice > lastCandle.high) lastCandle.high = nextPrice;
          if (nextPrice < lastCandle.low) lastCandle.low = nextPrice;
        }
      });

      const curAsset = state.settings.assets[session.selectedAsset];
      const priceBadge = document.getElementById('chart-live-price');
      if (curAsset && priceBadge) {
        priceBadge.textContent = curAsset.price.toFixed(curAsset.decimals);
      }

      const now = Date.now();
      let settledAny = false;
      const remaining = [];
      for (const t of session.activeTrades) {
        if (now >= t.expiresAt) {
          settledAny = true;
          const closePrice = state.settings.assets[t.asset].price;
          const won = t.direction === 'UP' ? closePrice > t.entryPrice : closePrice < t.entryPrice;
          const returnAmt = won ? t.amount + (t.amount * t.payout / 100) : 0;
          session.tradeHistory.unshift({ ...t, status: 'closed', won, returnAmt });

          const u = currentUser();
          if (u) {
            if (won) {
              const balKey = t.accountType === 'demo' ? 'demoBalance' : 'realBalance';
              u[balKey] = Number(u[balKey]) + returnAmt;
              await sbUpsert(TABLES.users, u.id, u);
              onUsersUpdated();
            }
            await pushUserNotification(
              u.id,
              won ? 'Trade Won' : 'Trade Closed',
              `${t.asset} (${t.direction}): ${won ? `Won +$${returnAmt.toFixed(2)}` : `Lost -$${t.amount.toFixed(2)}`}`
            );
          }
        } else {
          remaining.push(t);
        }
      }
      session.activeTrades = remaining;
      if (session.activeTrades.length > 0 || settledAny) renderClientTrades();
      if (session.role === 'client') {
        updateLiveTradingSignal();
        drawChart();
      }
    }, 700);

    // -------------------- ADMIN PANEL ACTIONS & RENDERERS --------------------
    window.switchAdminTab = function(tab) {
      ['dashboard', 'users', 'finance', 'kyc', 'admins', 'settings', 'helpdesk'].forEach(t => {
        document.getElementById(`admin-tab-${t}`).classList.toggle('hidden', t !== tab);
      });
      document.querySelectorAll('.atab-btn').forEach(btn => {
        const active = btn.dataset.atab === tab;
        btn.className = active
          ? 'atab-btn px-3.5 py-2 rounded-xl bg-upGreen text-slate-950 shrink-0'
          : 'atab-btn px-3.5 py-2 rounded-xl bg-emerald-950/60 text-emerald-300 shrink-0';
      });
      refreshAllAdminViews();
    };

    function refreshAllAdminViews() {
      updateAdminKPIs();
      renderAdminAssets();
      renderAdminUsers();
      renderAdminFinance();
      renderAdminKyc();
      renderAdminAccounts();
      renderAdminTickets();
    }

    function updateAdminKPIs() {
      const users = Object.values(state.users);
      const txs = Object.values(state.transactions);
      const tkts = Object.values(state.tickets);

      document.getElementById('kpi-total-users').textContent = users.length;
      const totalReal = users.reduce((s, u) => s + Number(u.realBalance || 0), 0);
      document.getElementById('kpi-total-real').textContent = `${formatMoney(totalReal, 'INR', true)} / $${totalReal.toFixed(0)}`;
      document.getElementById('kpi-pending-dep').textContent = txs.filter(t => t.type === 'deposit' && t.status === 'pending').length;
      document.getElementById('kpi-pending-with').textContent = txs.filter(t => t.type === 'withdraw' && t.status === 'pending').length;
      document.getElementById('kpi-pending-kyc').textContent = users.filter(u => u.kycStatus === 'pending').length;
      document.getElementById('kpi-open-tickets').textContent = tkts.filter(t => t.status === 'open').length;
    }

    function renderAdminAssets() {
      const grid = document.getElementById('admin-assets-grid');
      if (!grid) return;
      grid.innerHTML = Object.values(state.settings.assets).map(a => `
        <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder space-y-2 text-xs">
          <div class="flex items-center justify-between font-extrabold">
            <span>${a.category === 'INDIAN' ? '🇮🇳 ' : '⚡ '}${a.name}</span>
            <span class="text-upGreen">${a.payout}%</span>
          </div>
          <div class="flex items-center gap-1.5">
            <input type="number" min="50" max="98" value="${a.payout}" onchange="updateAssetPayout('${a.name}', this.value)"
              class="w-full px-2.5 py-1 rounded-lg bg-cardBg border border-lineBorder font-mono text-textMain" />
          </div>
        </div>
      `).join('');
    }

    window.updateAssetPayout = async function(sym, val) {
      state.settings.assets[sym].payout = Number(val);
      await sbUpsert(TABLES.settings, 'main', state.settings);
    };

    window.updateMarketBias = async function(bias) {
      state.settings.marketBias = bias;
      await sbUpsert(TABLES.settings, 'main', state.settings);
    };

    window.renderAdminUsers = function() {
      const box = document.getElementById('admin-users-list');
      if (!box) return;
      const q = (document.getElementById('admin-user-search')?.value || '').toLowerCase();
      const users = Object.values(state.users).filter(u =>
        u.name.toLowerCase().includes(q) || u.identifier.toLowerCase().includes(q) || u.id.includes(q)
      );

      if (!users.length) {
        box.innerHTML = `<div class="text-xs text-textMuted py-6 text-center">No registered users yet.</div>`;
        return;
      }

      box.innerHTML = users.map(u => `
        <div class="p-4 rounded-2xl bg-elevatedBg border ${u.blocked ? 'border-red-500/60' : 'border-lineBorder'} flex flex-col lg:flex-row lg:items-center justify-between gap-3 text-xs">
          <div class="space-y-1">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-extrabold text-sm text-textMain">${u.name}</span>
              <span class="font-mono text-textMuted">(${u.identifier})</span>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase ${u.blocked ? 'bg-red-500/20 text-red-400' : 'bg-upGreen/15 text-upGreen'}">
                ${u.blocked ? 'BLOCKED' : 'ACTIVE'}
              </span>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase bg-emerald-500/15 text-emerald-300">
                KYC: ${u.kycStatus || 'unverified'}
              </span>
            </div>
            <div class="text-textMuted">
              Real: <span class="font-mono font-extrabold text-upGreen">${formatMoney(u.realBalance || 0, 'INR')} / ${formatMoney(u.realBalance || 0, 'USD')}</span> |
              Demo: <span class="font-mono">${formatMoney(u.demoBalance || 0, 'USD')}</span> |
              Pass: <span class="font-mono text-textMain">${u.password}</span>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            ${isCurrentUserSuperAdmin() ? `
              <button onclick="adminCreditReal('${u.id}', 100)" class="btn-3d-shine px-2.5 py-1.5 rounded-xl bg-upGreen text-slate-950 font-extrabold">
                +$100 (₹8,400) Real
              </button>
            ` : ''}
            <button onclick="adminResetUserPassword('${u.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-600 text-white font-bold">
              Reset Password
            </button>
            <button onclick="adminToggleBlockUser('${u.id}')" class="px-2.5 py-1.5 rounded-xl ${u.blocked ? 'bg-upGreen text-slate-950' : 'bg-red-600 text-white'} font-extrabold">
              ${u.blocked ? 'Unblock User' : 'Block User'}
            </button>
          </div>
        </div>
      `).join('');
    };

    window.adminCreditReal = async function(uid, amt) {
      if (!isCurrentUserSuperAdmin()) return;
      const u = state.users[uid];
      if (!u) return;
      u.realBalance = Number(u.realBalance || 0) + amt;
      await sbUpsert(TABLES.users, uid, u);
      await pushUserNotification(uid, 'Balance Credited', `+$${amt} has been credited to your Real account.`);
      onUsersUpdated();
    };

    window.adminToggleBlockUser = async function(uid) {
      const u = state.users[uid];
      if (!u) return;
      u.blocked = !u.blocked;
      await sbUpsert(TABLES.users, uid, u);
      onUsersUpdated();
    };

    window.adminResetUserPassword = async function(uid) {
      const u = state.users[uid];
      if (!u) return;
      const newPass = `QT${Math.floor(100000 + Math.random() * 900000)}`;
      u.password = newPass;
      await sbUpsert(TABLES.users, uid, u);
      renderAdminUsers();
    };

    function renderAdminFinance() {
      const box = document.getElementById('admin-finance-list');
      const permPill = document.getElementById('finance-permission-pill');
      const canApprove = isCurrentUserSuperAdmin();

      if (permPill) {
        permPill.textContent = canApprove
          ? 'SUPER ADMIN: Approval Unlocked'
          : 'SUB-ADMIN: View Only (Super Admin Required)';
      }

      if (!box) return;
      const list = Object.values(state.transactions).sort((a, b) => b.createdAt - a.createdAt);
      if (!list.length) {
        box.innerHTML = `<div class="text-xs text-textMuted text-center py-6">No deposit or withdrawal requests yet.</div>`;
        return;
      }
      box.innerHTML = list.map(t => {
        const symBadge = PAYMENT_SYMBOLS[t.method]?.badge || '';
        return `
          <div class="p-4 rounded-2xl bg-elevatedBg border border-lineBorder flex flex-wrap items-center justify-between gap-3 text-xs">
            <div class="space-y-1">
              <div class="flex items-center gap-2">
                <span class="px-2 py-0.5 rounded font-black uppercase ${t.type === 'deposit' ? 'bg-upGreen/15 text-upGreen' : 'bg-red-500/20 text-red-400'}">${t.type}</span>
                <span class="font-mono font-black text-sm text-textMain">${formatMoney(t.amount, 'INR')} / ${formatMoney(t.amount, 'USD')}</span>
                <span class="inline-flex items-center gap-1 font-bold text-textMuted">${symBadge} ${t.method}</span>
              </div>
              <div class="text-textMain font-semibold">User: ${t.userName} (${t.userIdentifier})</div>
              <div class="font-mono text-textMuted">Ref / UTR / TxHash: <span class="text-textMain select-all">${t.reference}</span></div>
            </div>

            <div class="flex items-center gap-2">
              ${t.status === 'pending' ? (
                canApprove ? `
                  <button onclick="processFinanceTx('${t.id}', 'approved')" class="btn-3d-shine px-3.5 py-2 rounded-xl bg-upGreen text-slate-950 font-extrabold">Approve</button>
                  <button onclick="processFinanceTx('${t.id}', 'rejected')" class="btn-3d-red px-3.5 py-2 rounded-xl font-extrabold">Reject</button>
                ` : `
                  <span class="px-3 py-1.5 rounded-xl bg-emerald-950 text-emerald-300 border border-emerald-500/30 font-bold text-[11px]">
                    Locked (Super Admin Only)
                  </span>
                `
              ) : `
                <span class="px-3 py-1 rounded-full font-extrabold uppercase ${t.status === 'approved' ? 'bg-upGreen/15 text-upGreen' : 'bg-red-500/20 text-red-400'}">${t.status}</span>
              `}
            </div>
          </div>
        `;
      }).join('');
    }

    window.processFinanceTx = async function(txId, decision) {
      if (!isCurrentUserSuperAdmin()) return;
      const tx = state.transactions[txId];
      if (!tx || tx.status !== 'pending') return;
      tx.status = decision;
      const u = state.users[tx.userId];

      if (u) {
        if (tx.type === 'deposit' && decision === 'approved') {
          u.realBalance = Number(u.realBalance || 0) + Number(tx.amount);
          await sbUpsert(TABLES.users, u.id, u);
        } else if (tx.type === 'withdraw' && decision === 'rejected') {
          u.realBalance = Number(u.realBalance || 0) + Number(tx.amount);
          await sbUpsert(TABLES.users, u.id, u);
        }
        await pushUserNotification(
          u.id,
          `${tx.type === 'deposit' ? 'Deposit' : 'Withdrawal'} ${decision.toUpperCase()}`,
          `Your ${tx.type} request for $${tx.amount} (${tx.method}) is ${decision}.`
        );
      }

      await sbUpsert(TABLES.transactions, txId, tx);
      onUsersUpdated();
      renderAdminFinance();
    };

    function renderAdminKyc() {
      const box = document.getElementById('admin-kyc-list');
      if (!box) return;
      const kycUsers = Object.values(state.users).filter(u => u.kycStatus && u.kycStatus !== 'unverified');
      if (!kycUsers.length) {
        box.innerHTML = `<div class="text-xs text-textMuted text-center py-6">No KYC submissions yet.</div>`;
        return;
      }
      box.innerHTML = kycUsers.map(u => `
        <div class="p-4 rounded-2xl bg-elevatedBg border border-lineBorder flex flex-wrap items-center justify-between gap-3 text-xs">
          <div class="space-y-1">
            <div class="font-extrabold text-sm text-textMain">${u.kycData?.fullName || u.name} <span class="text-textMuted font-normal">(${u.identifier})</span></div>
            <div class="text-textMuted">Doc: <strong class="text-textMain">${u.kycData?.docType || 'ID'}</strong> | Number: <span class="font-mono text-textMain">${u.kycData?.docNum || '---'}</span></div>
            <div class="text-[11px] text-textMuted">Files: ${u.kycData?.frontName || 'Front'} &bull; ${u.kycData?.selfieName || 'Selfie'}</div>
          </div>
          <div class="flex items-center gap-2">
            ${u.kycStatus === 'pending' ? `
              <button onclick="decideUserKyc('${u.id}', 'verified')" class="btn-3d-shine px-3.5 py-2 rounded-xl bg-upGreen text-slate-950 font-extrabold">Approve KYC</button>
              <button onclick="decideUserKyc('${u.id}', 'rejected')" class="btn-3d-red px-3.5 py-2 rounded-xl font-extrabold">Reject</button>
            ` : `
              <span class="px-3 py-1 rounded-full font-extrabold uppercase bg-upGreen/15 text-upGreen">${u.kycStatus}</span>
            `}
          </div>
        </div>
      `).join('');
    }

    window.decideUserKyc = async function(uid, status) {
      const u = state.users[uid];
      if (!u) return;
      u.kycStatus = status;
      await sbUpsert(TABLES.users, uid, u);
      await pushUserNotification(uid, 'KYC Status Updated', `Your KYC verification status is now ${status.toUpperCase()}.`);
      onUsersUpdated();
    };

    window.saveKycThreshold = async function() {
      const val = Number(document.getElementById('admin-kyc-limit-input').value) || 200;
      state.settings.kycThreshold = val;
      await sbUpsert(TABLES.settings, 'main', state.settings);
      applySystemSettingsToUI();
    };

    window.createNewAdminAccount = async function(e) {
      e.preventDefault();
      if (!isCurrentUserSuperAdmin()) return;
      const name = document.getElementById('new-admin-name').value.trim();
      const id = document.getElementById('new-admin-id').value.trim();
      const password = document.getElementById('new-admin-pass').value;
      const role = document.getElementById('new-admin-role').value;

      const adm = { id, name, password, role, createdAt: Date.now() };
      state.admins[id] = adm;
      await sbUpsert(TABLES.admins, id, adm);
      e.target.reset();
      renderAdminAccounts();
    };

    function renderAdminAccounts() {
      const box = document.getElementById('admin-accounts-list');
      if (!box) return;
      const canRemove = isCurrentUserSuperAdmin();
      const list = Object.values(state.admins);
      box.innerHTML = list.map(a => `
        <div class="p-3.5 rounded-2xl bg-elevatedBg border border-lineBorder flex items-center justify-between text-xs">
          <div>
            <div class="font-extrabold text-textMain">${a.name} <span class="px-2 py-0.5 rounded bg-upGreen/15 text-upGreen text-[10px] ml-1">${a.role}</span></div>
            <div class="text-textMuted font-mono mt-0.5">Login ID: ${a.id}</div>
          </div>
          ${a.id !== 'admin' ? (
            canRemove
              ? `<button onclick="deleteAdminAccount('${a.id}')" class="btn-3d-red px-3 py-1.5 rounded-xl font-extrabold">Remove Admin</button>`
              : `<span class="text-[10px] font-bold text-textMuted">Super Admin Only</span>`
          ) : `<span class="text-[10px] font-bold text-upGreen">Primary Super Admin</span>`}
        </div>
      `).join('');
    }

    window.deleteAdminAccount = async function(id) {
      if (!isCurrentUserSuperAdmin()) return;
      if (id === 'admin') return;
      delete state.admins[id];
      await sbDelete(TABLES.admins, id);
      renderAdminAccounts();
    };

    window.saveBrandTitle = async function() {
      const val = document.getElementById('set-brand-title').value.trim() || 'Quick Trade';
      state.settings.brandTitle = val;
      await sbUpsert(TABLES.settings, 'main', state.settings);
      applySystemSettingsToUI();
    };

    window.toggleMaintenanceMode = async function() {
      state.settings.maintenanceMode = !state.settings.maintenanceMode;
      await sbUpsert(TABLES.settings, 'main', state.settings);
      applySystemSettingsToUI();
    };

    window.saveMaintenanceMessage = async function() {
      const msg = document.getElementById('set-maintenance-msg').value.trim();
      state.settings.maintenanceMsg = msg;
      await sbUpsert(TABLES.settings, 'main', state.settings);
      applySystemSettingsToUI();
    };

    window.savePaymentGateways = async function(e) {
      e.preventDefault();
      state.settings.upiId = document.getElementById('set-upi-id').value.trim();
      state.settings.gpayId = document.getElementById('set-gpay-id').value.trim();
      state.settings.bep20Address = document.getElementById('set-bep20-addr').value.trim();
      state.settings.netellerId = document.getElementById('set-neteller-id').value.trim();
      state.settings.bankDetails = document.getElementById('set-bank-details').value.trim();
      await sbUpsert(TABLES.settings, 'main', state.settings);
      renderDepositGatewayBox();
    };

    function renderAdminTickets() {
      const box = document.getElementById('admin-tickets-list');
      if (!box) return;
      const list = Object.values(state.tickets).sort((a, b) => b.createdAt - a.createdAt);
      if (!list.length) {
        box.innerHTML = `<div class="text-xs text-textMuted text-center py-6">No support tickets from users yet.</div>`;
        return;
      }
      box.innerHTML = list.map(t => `
        <div class="p-4 rounded-2xl bg-elevatedBg border border-lineBorder space-y-2 text-xs">
          <div class="flex justify-between items-center">
            <span class="font-extrabold text-textMain">${t.subject} — <span class="text-upGreen">${t.userName}</span> (${t.userIdentifier})</span>
            <span class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase bg-upGreen/15 text-upGreen">${t.status}</span>
          </div>
          <p class="text-textMuted">${t.message}</p>
          <div class="flex gap-2 pt-1">
            <input id="reply-inp-${t.id}" type="text" value="${t.adminReply || ''}" placeholder="Write admin reply to user..."
              class="flex-1 px-3 py-1.5 rounded-xl bg-cardBg border border-lineBorder text-xs text-textMain" />
            <button onclick="sendAdminTicketReply('${t.id}')" class="btn-3d-shine px-3.5 py-1.5 rounded-xl bg-upGreen text-slate-950 font-extrabold">Reply</button>
          </div>
        </div>
      `).join('');
    }

    window.sendAdminTicketReply = async function(tktId) {
      const reply = document.getElementById(`reply-inp-${tktId}`).value.trim();
      if (!reply) return;
      const t = state.tickets[tktId];
      if (!t) return;
      t.adminReply = reply;
      t.status = 'answered';
      await sbUpsert(TABLES.tickets, tktId, t);
      await pushUserNotification(t.userId, `Support Reply: ${t.subject}`, reply);
      renderAdminTickets();
      updateAdminKPIs();
    };

    // -------------------- DYNAMIC MOBILE APP MANIFEST --------------------
    function injectMobileAppManifest() {
      const manifest = {
        name: 'Quick Trade Mobile App',
        short_name: 'Quick Trade',
        start_url: window.location.href,
        display: 'standalone',
        background_color: '#070b14',
        theme_color: '#00c878',
        icons: [
          {
            src: 'data:image/svg+xml;utf8,' + encodeURIComponent(LOGO_3D_SVG),
            sizes: '512x512',
            type: 'image/svg+xml'
          }
        ]
      };
      const link = document.createElement('link');
      link.rel = 'manifest';
      link.href = 'data:application/manifest+json;charset=utf-8,' + encodeURIComponent(JSON.stringify(manifest));
      document.head.appendChild(link);
    }

    // Boot Sequence
    window.addEventListener('DOMContentLoaded', () => {
      injectMobileAppManifest();
      renderAllLogos();
      updateThemeUI();
      applySystemSettingsToUI();
      updateLiveTradingSignal();
      initSupabaseDatabase();
    });
  </script>
</body>
</html>
