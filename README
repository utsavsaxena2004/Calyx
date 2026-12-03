<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Calyx — Living Botanical Typography</title>
  <meta name="description" content="Interactive botanical typography studio where every letter sprouts natural flowers, swaying stems, wind gusts, and visiting butterflies.">
  <meta name="author" content="Utsav Saxena">
  <meta name="theme-color" content="#F3EEE4" id="ftThemeMeta">

  <!-- Open Graph / Social Share Preview -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="Calyx — Living Botanical Typography">
  <meta property="og:description" content="Type anything and watch it bloom into living botanical art. Export crisp PNGs, vector SVGs, and up to 4K 60fps videos.">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Calyx — Living Botanical Typography">
  <meta name="twitter:description" content="Type anything and watch it bloom into living botanical art.">

  <!-- Inline SVG Botanical Favicon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Ccircle cx='16' cy='16' r='15' fill='%23111111'/%3E%3Cpath d='M16 6 C21 11 22 18 16 25 C10 18 11 11 16 6 Z' fill='%23FF3B1F'/%3E%3Ccircle cx='16' cy='16' r='3' fill='%23F3EEE4'/%3E%3C/svg%3E">

  <!-- Google Fonts: Curated Botanical Display Fonts + DM Mono for Studio UI -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Cormorant+Garamond:ital,wght@0,600;1,600;1,700&family=DM+Mono:wght@400;500&family=Pinyon+Script&family=Playfair+Display:ital,wght@0,700;1,600&family=Syne:wght@700&display=swap" rel="stylesheet">

  <style>
    /* ==========================================================================
       Calyx — Adaptive Liquid Glassmorphism & Theme Variables
       ========================================================================== */
    :root {
      --ft-bg: #F3EEE4;
      --ft-ink: #111111;
      --ft-muted: rgba(17, 17, 17, 0.56);
      --ft-accent: #FF3B1F;
      --ft-stem: #1C2B8F;
      --ft-glass-bg: rgba(255, 252, 246, 0.58);
      --ft-glass-grad: linear-gradient(135deg, rgba(255, 255, 255, 0.72), rgba(255, 255, 255, 0.34));
      --ft-glass-capsule: rgba(17, 17, 17, 0.045);
      --ft-glass-border: rgba(17, 17, 17, 0.12);
      --ft-glass-highlight: rgba(255, 255, 255, 0.75);
      --ft-glass-shadow: 0 18px 46px rgba(17, 17, 17, 0.10), inset 0 1px 0 rgba(255, 255, 255, 0.75);
      --ft-btn-hover: rgba(17, 17, 17, 0.08);
      --ft-active-bg: #111111;
      --ft-active-fg: #F3EEE4;
      --ft-pop-bg: rgba(252, 249, 243, 0.80);
      --ft-green: #16A34A;
      --ft-red: #DC2626;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      overscroll-behavior: none;
      background: var(--ft-bg);
      color: var(--ft-ink);
      font-family: 'DM Mono', ui-monospace, SFMono-Regular, monospace;
      transition: background-color 0.45s cubic-bezier(0.22, 1, 0.36, 1), color 0.35s ease;
      -webkit-font-smoothing: antialiased;
    }

    .ft-app {
      position: fixed;
      left: 0;
      right: 0;
      top: var(--ft-vtop, 0px);
      width: 100%;
      height: var(--ft-vh, 100dvh);
      overflow: hidden;
      cursor: text;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    /* Full-bleed live botanical canvas */
    .ft-canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    /* Hidden input proxy for desktop focus & mobile predictive keyboards */
    .ft-proxy {
      position: fixed;
      left: -9999px;
      top: 0;
      width: 1px;
      height: 1px;
      opacity: 0;
      border: 0;
      padding: 0;
      margin: 0;
      outline: none;
      font-size: 16px;
      background: transparent;
      color: transparent;
      caret-color: transparent;
      pointer-events: none;
    }

    /* Empty-state gentle prompt */
    .ft-empty {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, calc(-50% + 72px));
      font-size: 12px;
      letter-spacing: 0.08em;
      color: var(--ft-muted);
      pointer-events: none;
      transition: opacity 0.45s ease, transform 0.45s ease;
      text-align: center;
      white-space: nowrap;
    }

    .ft-empty.is-hidden {
      opacity: 0;
      transform: translate(-50%, calc(-50% + 84px));
    }

    /* ==========================================================================
       Top Header: Brand Mark, Key Hints, Secret Vault, Connect & Random Quote
       ========================================================================== */
    .ft-header {
      position: absolute;
      top: calc(16px + env(safe-area-inset-top));
      left: calc(22px + env(safe-area-inset-left));
      right: calc(22px + env(safe-area-inset-right));
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 16px;
      pointer-events: none;
      z-index: 25;
    }

    /* Top-left Calyx Brand Mark + Meaning Subtitle */
    .ft-brand {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 3px;
      padding: 6px 2px;
      color: var(--ft-ink);
      pointer-events: auto;
    }

    .ft-brand-top {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      font-size: 13px;
      font-weight: 500;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      opacity: 0.90;
    }

    .ft-brand-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--ft-accent);
      box-shadow: 0 0 12px var(--ft-accent);
      transition: background-color 0.35s ease, box-shadow 0.35s ease;
      flex-shrink: 0;
    }

    .ft-brand-sub {
      padding-left: 18px;
      font-size: 9.5px;
      letter-spacing: 0.02em;
      line-height: 1.35;
      color: var(--ft-muted);
      opacity: 0.88;
      max-width: 250px;
    }

    /* Live Total Views Glass Pill under Calyx Brand */
    .ft-views-pill {
      margin-top: 6px;
      margin-left: 16px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px 4px 9px;
      border-radius: 999px;
      font-family: 'DM Mono', monospace;
      font-size: 10.5px;
      letter-spacing: 0.03em;
      color: var(--ft-ink);
      cursor: pointer;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.25s ease, border-color 0.25s ease;
    }

    .ft-views-pill:hover {
      transform: translateY(-1px);
      border-color: var(--ft-accent);
    }

    .ft-views-icon {
      opacity: 0.72;
      flex-shrink: 0;
    }

    .ft-views-num {
      font-weight: 500;
      font-variant-numeric: tabular-nums;
    }

    .ft-views-label {
      color: var(--ft-muted);
      font-size: 10px;
    }

    .ft-views-delta {
      font-size: 9.5px;
      font-weight: 500;
      color: var(--ft-accent);
      opacity: 0;
      transform: translateY(3px);
      transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .ft-views-delta.is-pop {
      opacity: 1;
      transform: translateY(0);
    }

    /* Subtle top-center keyboard hints */
    .ft-hints {
      display: flex;
      align-items: center;
      gap: 14px;
      padding-top: 7px;
      font-size: 11px;
      letter-spacing: 0.03em;
      color: var(--ft-muted);
    }

    .ft-hint-item {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .ft-kbd {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 2px 6px;
      border-radius: 6px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      font-size: 10px;
      color: var(--ft-ink);
      opacity: 0.8;
    }

    /* Top-right Glassmorphic Stack: Vault + Connect Bar + Quote Card */
    .ft-top-right {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 8px;
      pointer-events: auto;
      position: relative;
    }

    .ft-connect-row {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* Shared Liquid Glass Surface Mixin */
    .ft-glass {
      background: var(--ft-glass-grad), var(--ft-glass-bg);
      backdrop-filter: blur(28px) saturate(1.85);
      -webkit-backdrop-filter: blur(28px) saturate(1.85);
      border: 1px solid var(--ft-glass-border);
      box-shadow: var(--ft-glass-shadow);
    }

    /* Secret Treasure Vault Trigger Button (Left of Connect Icons) */
    .ft-vault-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 38px;
      height: 38px;
      border-radius: 999px;
      color: var(--ft-ink);
      cursor: pointer;
      padding: 0;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.2s ease, border-color 0.25s ease, color 0.25s ease, box-shadow 0.25s ease;
    }

    .ft-vault-btn:hover {
      transform: translateY(-1px) scale(1.05);
    }

    .ft-vault-btn.is-active {
      border-color: var(--ft-accent);
    }

    .ft-vault-btn.is-unlocked {
      color: var(--ft-green);
      border-color: rgba(22, 163, 74, 0.55);
      box-shadow: 0 0 18px rgba(22, 163, 74, 0.26), inset 0 1px 0 rgba(255, 255, 255, 0.65);
    }

    .ft-vault-dot {
      position: absolute;
      top: 5px;
      right: 5px;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--ft-accent);
      box-shadow: 0 0 8px var(--ft-accent);
      transition: background-color 0.3s ease, box-shadow 0.3s ease;
    }

    .ft-vault-btn.is-unlocked .ft-vault-dot {
      background: var(--ft-green);
      box-shadow: 0 0 10px var(--ft-green);
    }

    /* Connect Bar Pill */
    .ft-connect-bar {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 5px 4px 7px;
      border-radius: 999px;
    }

    .ft-icon-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      border-radius: 999px;
      color: var(--ft-ink);
      opacity: 0.78;
      text-decoration: none;
      transition: opacity 0.2s ease, background-color 0.2s ease, transform 0.2s ease;
    }

    .ft-icon-link:hover {
      opacity: 1;
      background: var(--ft-btn-hover);
      transform: translateY(-1px);
    }

    .ft-avatar-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      margin-left: 2px;
      border-radius: 999px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      font-weight: 500;
      letter-spacing: 0.04em;
      cursor: pointer;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s ease;
    }

    .ft-avatar-btn:hover {
      transform: scale(1.07);
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
    }

    /* Random Quote Card Pill underneath Connect Bar */
    .ft-quote-pill {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      max-width: 330px;
      padding: 7px 10px 7px 13px;
      border-radius: 16px;
      color: var(--ft-ink);
      font-size: 11px;
      line-height: 1.45;
      transition: opacity 0.3s ease;
    }

    .ft-quote-text {
      font-family: 'Cormorant Garamond', 'Playfair Display', Georgia, serif;
      font-style: italic;
      font-weight: 600;
      font-size: 13.5px;
      letter-spacing: 0.01em;
      color: var(--ft-ink);
      opacity: 0.92;
      transition: opacity 0.25s ease;
    }

    .ft-quote-refresh {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 24px;
      height: 24px;
      flex-shrink: 0;
      border-radius: 999px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      opacity: 0.72;
      cursor: pointer;
      padding: 0;
      transition: opacity 0.2s ease, transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.2s ease;
    }

    .ft-quote-refresh:hover {
      opacity: 1;
      background: var(--ft-btn-hover);
      transform: rotate(150deg);
    }

    /* ==========================================================================
       Top-Right Popovers: Creator Profile Card & Secret Treasure Vault
       ========================================================================== */
    .ft-top-popover {
      position: absolute;
      top: 46px;
      right: 0;
      width: 310px;
      border-radius: 22px;
      padding: 16px;
      background: var(--ft-glass-grad), var(--ft-pop-bg);
      backdrop-filter: blur(32px) saturate(1.9);
      -webkit-backdrop-filter: blur(32px) saturate(1.9);
      border: 1px solid var(--ft-glass-border);
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.22), inset 0 1px 0 var(--ft-glass-highlight);
      color: var(--ft-ink);
      z-index: 40;
      opacity: 0;
      transform: translateY(-8px) scale(0.97);
      pointer-events: none;
      transition: opacity 0.24s ease, transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      cursor: default;
    }

    .ft-top-popover.is-open {
      opacity: 1;
      transform: translateY(0) scale(1);
      pointer-events: auto;
    }

    /* Creator Profile Card */
    .ft-profile-head {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }

    .ft-profile-avatar-lg {
      width: 42px;
      height: 42px;
      border-radius: 999px;
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.06em;
      flex-shrink: 0;
    }

    .ft-profile-name {
      font-family: 'Playfair Display', Georgia, serif;
      font-weight: 700;
      font-size: 17px;
      line-height: 1.2;
    }

    .ft-profile-role {
      font-size: 10.5px;
      color: var(--ft-muted);
      margin-top: 2px;
    }

    .ft-profile-links {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 7px;
      margin-bottom: 12px;
    }

    .ft-profile-link {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 7px 10px;
      border-radius: 12px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      font-size: 11px;
      text-decoration: none;
      transition: background-color 0.2s ease, transform 0.2s ease;
    }

    .ft-profile-link:hover {
      background: var(--ft-btn-hover);
      transform: translateY(-1px);
    }

    /* Expandable "Spill Some Tea" Dedication Drawer */
    .ft-tea-btn {
      width: 100%;
      padding: 9px 12px;
      border-radius: 14px;
      border: 1px dashed var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      text-align: center;
      transition: background-color 0.2s ease, border-color 0.2s ease, transform 0.2s ease;
    }

    .ft-tea-btn:hover {
      background: var(--ft-btn-hover);
      border-color: var(--ft-accent);
      transform: translateY(-1px);
    }

    .ft-tea-drawer {
      max-height: 0;
      overflow: hidden;
      opacity: 0;
      transition: max-height 0.55s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease, margin-top 0.4s ease;
    }

    .ft-tea-drawer.is-expanded {
      max-height: 240px;
      opacity: 1;
      margin-top: 12px;
    }

    .ft-tea-inner {
      padding: 13px 14px;
      border-radius: 16px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .ft-tea-intro {
      font-size: 10.5px;
      letter-spacing: 0.04em;
      color: var(--ft-muted);
      min-height: 15px;
    }

    .ft-tea-names {
      display: flex;
      flex-direction: column;
      gap: 4px;
      margin-top: 2px;
      font-family: 'Cormorant Garamond', 'Playfair Display', Georgia, serif;
      font-style: italic;
      font-weight: 700;
      font-size: 19px;
      line-height: 1.28;
      letter-spacing: 0.03em;
      color: var(--ft-ink);
      text-shadow: 0 0 18px rgba(255, 59, 31, 0.22);
    }

    .ft-tea-cursor {
      display: inline-block;
      width: 1.5px;
      height: 15px;
      background: var(--ft-accent);
      margin-left: 3px;
      vertical-align: -2px;
      animation: ftBlink 0.9s steps(2, start) infinite;
    }

    @keyframes ftBlink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* Secret Treasure Vault Popover */
    .ft-vault-pop {
      width: 326px;
    }

    .ft-vault-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .ft-vault-heading {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 11px;
      font-weight: 500;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }

    .ft-vault-badge {
      font-size: 10px;
      padding: 3px 8px;
      border-radius: 999px;
      background: var(--ft-glass-capsule);
      border: 1px solid var(--ft-glass-border);
      color: var(--ft-muted);
    }

    .ft-vault-badge.is-unlocked {
      color: var(--ft-green);
      border-color: rgba(22, 163, 74, 0.45);
      background: rgba(22, 163, 74, 0.10);
    }

    .ft-lock-card {
      padding: 11px 12px;
      border-radius: 15px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      margin-bottom: 10px;
      transition: border-color 0.25s ease, background-color 0.25s ease;
    }

    .ft-lock-card:last-child {
      margin-bottom: 0;
    }

    .ft-lock-card.is-unlocked {
      border-color: rgba(22, 163, 74, 0.50);
      background: rgba(22, 163, 74, 0.08);
    }

    .ft-lock-card.is-shake {
      border-color: rgba(220, 38, 38, 0.55);
      animation: ftShake 0.42s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
    }

    @keyframes ftShake {
      10%, 90% { transform: translateX(-2px); }
      20%, 80% { transform: translateX(3px); }
      30%, 50%, 70% { transform: translateX(-4px); }
      40%, 60% { transform: translateX(4px); }
    }

    .ft-lock-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }

    .ft-lock-q {
      font-size: 11.5px;
      font-weight: 500;
      color: var(--ft-ink);
    }

    .ft-lock-state {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 24px;
      height: 24px;
      border-radius: 999px;
      background: var(--ft-glass-capsule);
      color: var(--ft-muted);
      flex-shrink: 0;
      transition: background-color 0.25s ease, color 0.25s ease, box-shadow 0.25s ease;
    }

    .ft-lock-card.is-unlocked .ft-lock-state {
      background: rgba(22, 163, 74, 0.18);
      color: var(--ft-green);
      box-shadow: 0 0 12px rgba(22, 163, 74, 0.35);
    }

    .ft-lock-row {
      display: flex;
      gap: 6px;
    }

    .ft-lock-input {
      flex: 1;
      min-width: 0;
      padding: 7px 10px;
      border-radius: 10px;
      border: 1px solid var(--ft-glass-border);
      background: rgba(128, 128, 128, 0.08);
      color: var(--ft-ink);
      font-family: 'DM Mono', monospace;
      font-size: 11.5px;
      outline: none;
      user-select: text;
      -webkit-user-select: text;
      transition: border-color 0.2s ease;
    }

    .ft-lock-input:focus {
      border-color: var(--ft-accent);
    }

    .ft-lock-try {
      padding: 7px 11px;
      border-radius: 10px;
      border: 0;
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      transition: opacity 0.2s ease, transform 0.15s ease;
    }

    .ft-lock-try:hover {
      opacity: 0.88;
      transform: translateY(-1px);
    }

    .ft-lock-msg {
      margin-top: 6px;
      font-size: 10.5px;
      min-height: 14px;
      color: var(--ft-muted);
      line-height: 1.35;
    }

    .ft-lock-msg.is-error {
      color: var(--ft-red);
    }

    .ft-lock-msg.is-ok {
      color: var(--ft-green);
      font-weight: 500;
    }

    /* ==========================================================================
       Top-Center Toast (Never Overlaps Bottom Dock or Popovers)
       ========================================================================== */
    .ft-toast {
      position: fixed;
      top: calc(56px + env(safe-area-inset-top));
      left: 50%;
      transform: translate(-50%, -10px);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 11.5px;
      letter-spacing: 0.03em;
      color: var(--ft-ink);
      opacity: 0;
      pointer-events: none;
      z-index: 60;
      white-space: nowrap;
      transition: opacity 0.25s ease, transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .ft-toast.is-visible {
      opacity: 1;
      transform: translate(-50%, 0);
    }

    /* ==========================================================================
       Bottom Liquid Glassmorphism Utility Dock & Floating Popovers
       ========================================================================== */
    .ft-dock-wrap {
      position: absolute;
      left: 0;
      right: 0;
      bottom: calc(18px + env(safe-area-inset-bottom));
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 0 14px;
      pointer-events: none;
      z-index: 30;
    }

    .ft-dock {
      pointer-events: auto;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 8px;
      max-width: min(1240px, calc(100vw - 24px));
      padding: 7px 10px;
      border-radius: 28px;
      cursor: default;
    }

    .ft-capsule {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px;
      border-radius: 999px;
      background: var(--ft-glass-capsule);
      border: 1px solid var(--ft-glass-border);
      flex-wrap: wrap;
    }

    .ft-sep {
      width: 1px;
      height: 20px;
      background: var(--ft-glass-border);
      flex-shrink: 0;
    }

    /* Species & Action Pills */
    .ft-mode-pill,
    .ft-act-btn {
      border: 0;
      border-radius: 999px;
      padding: 6px 11px;
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.02em;
      background: transparent;
      color: var(--ft-ink);
      opacity: 0.78;
      cursor: pointer;
      white-space: nowrap;
      transition: background-color 0.2s ease, color 0.2s ease, opacity 0.2s ease, transform 0.16s ease;
    }

    .ft-mode-pill:hover,
    .ft-act-btn:hover {
      opacity: 1;
      background: var(--ft-btn-hover);
    }

    .ft-mode-pill.is-active,
    .ft-act-btn.is-active {
      opacity: 1;
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
    }

    .ft-act-btn:disabled {
      opacity: 0.45;
      cursor: default;
    }

    /* Color Mode Toggle & Pick Button inside Color Bar */
    .ft-color-badge {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      border: 0;
      border-radius: 999px;
      padding: 5px 10px;
      background: transparent;
      color: var(--ft-ink);
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      transition: background-color 0.2s ease;
    }

    .ft-color-badge:hover {
      background: var(--ft-btn-hover);
    }

    .ft-rainbow-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: conic-gradient(#E11D48, #F59E0B, #10B981, #3B82F6, #EC4899, #E11D48);
      flex-shrink: 0;
    }

    .ft-pick-btn {
      border: 0;
      border-radius: 999px;
      padding: 5px 11px;
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      transition: opacity 0.2s ease, transform 0.16s ease;
    }

    .ft-pick-btn:hover {
      opacity: 0.88;
      transform: translateY(-1px);
    }

    /* Circular Theme & Flower Color Swatches */
    .ft-swatch {
      width: 22px;
      height: 22px;
      padding: 0;
      border-radius: 999px;
      border: 1.5px solid transparent;
      background: transparent;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .ft-swatch:hover {
      transform: scale(1.14);
    }

    .ft-swatch.is-active {
      border-color: var(--ft-ink);
      transform: scale(1.12);
    }

    .ft-swatch-dot {
      width: 10px;
      height: 10px;
      border-radius: 999px;
      display: block;
      pointer-events: none;
    }

    .ft-swatch-mix {
      width: 14px;
      height: 14px;
      border-radius: 999px;
      background: conic-gradient(#E11D48, #F59E0B, #3B82F6, #EC4899, #E11D48);
      display: block;
      pointer-events: none;
    }

    /* Floating Popovers Above Dock (Bouquet Picker, Font Mood, Video Studio) */
    .ft-pop {
      pointer-events: none;
      opacity: 0;
      transform: translateY(10px) scale(0.97);
      display: none;
      width: min(460px, calc(100vw - 28px));
      padding: 14px 16px;
      border-radius: 22px;
      background: var(--ft-glass-grad), var(--ft-pop-bg);
      backdrop-filter: blur(32px) saturate(1.9);
      -webkit-backdrop-filter: blur(32px) saturate(1.9);
      border: 1px solid var(--ft-glass-border);
      box-shadow: 0 22px 54px rgba(0, 0, 0, 0.18), inset 0 1px 0 var(--ft-glass-highlight);
      color: var(--ft-ink);
      cursor: default;
      transition: opacity 0.22s ease, transform 0.26s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .ft-pop.is-open {
      display: block;
      opacity: 1;
      transform: translateY(0) scale(1);
      pointer-events: auto;
    }

    .ft-pop-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 11px;
    }

    .ft-pop-title {
      font-size: 10.5px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--ft-muted);
    }

    .ft-pop-mini-btn {
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      border-radius: 999px;
      padding: 4px 10px;
      font-family: 'DM Mono', monospace;
      font-size: 10.5px;
      cursor: pointer;
      transition: background-color 0.2s ease;
    }

    .ft-pop-mini-btn:hover {
      background: var(--ft-btn-hover);
    }

    /* Bouquet Picker Grid */
    .ft-bouquet-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
    }

    .ft-flower-chip {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 8px 10px;
      border-radius: 13px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-muted);
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      transition: background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease, transform 0.16s ease;
    }

    .ft-flower-chip:hover {
      transform: translateY(-1px);
    }

    .ft-flower-chip.is-on {
      color: var(--ft-ink);
      border-color: var(--ft-ink);
      background: var(--ft-btn-hover);
    }

    .ft-chip-left {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      min-width: 0;
    }

    .ft-chip-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    /* Font Mood Switcher Grid */
    .ft-font-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }

    .ft-font-card {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 2px;
      padding: 9px 12px;
      border-radius: 14px;
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      cursor: pointer;
      text-align: left;
      transition: border-color 0.2s ease, background-color 0.2s ease, transform 0.16s ease;
    }

    .ft-font-card:hover {
      background: var(--ft-btn-hover);
      transform: translateY(-1px);
    }

    .ft-font-card.is-active {
      border-color: var(--ft-ink);
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
    }

    .ft-font-sample {
      font-size: 19px;
      line-height: 1.25;
    }

    .ft-font-meta {
      font-family: 'DM Mono', monospace;
      font-size: 10px;
      opacity: 0.72;
    }

    /* Video Export Studio Popover */
    .ft-video-grid {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .ft-video-row {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .ft-video-label {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 10.5px;
      color: var(--ft-muted);
    }

    .ft-video-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .ft-video-pill {
      border: 1px solid var(--ft-glass-border);
      background: var(--ft-glass-capsule);
      color: var(--ft-ink);
      border-radius: 999px;
      padding: 6px 11px;
      font-family: 'DM Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
    }

    .ft-video-pill.is-active {
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      border-color: var(--ft-active-bg);
    }

    .ft-range {
      width: 100%;
      accent-color: var(--ft-accent);
      cursor: pointer;
    }

    .ft-video-spec {
      font-size: 10.5px;
      color: var(--ft-muted);
      padding: 7px 10px;
      border-radius: 12px;
      background: var(--ft-glass-capsule);
      border: 1px solid var(--ft-glass-border);
      display: flex;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .ft-video-go {
      width: 100%;
      padding: 10px 14px;
      border: 0;
      border-radius: 999px;
      background: var(--ft-active-bg);
      color: var(--ft-active-fg);
      font-family: 'DM Mono', monospace;
      font-size: 12px;
      font-weight: 500;
      cursor: pointer;
      transition: opacity 0.2s ease, transform 0.16s ease;
    }

    .ft-video-go:hover:not(:disabled) {
      opacity: 0.9;
      transform: translateY(-1px);
    }

    .ft-video-go:disabled {
      opacity: 0.55;
      cursor: default;
    }

    /* ==========================================================================
       Responsive Layouts
       ========================================================================== */
    @media (max-width: 960px) {
      .ft-hints {
        display: none;
      }
      .ft-sep {
        display: none;
      }
    }

    @media (max-width: 640px) {
      .ft-header {
        top: calc(10px + env(safe-area-inset-top));
        left: calc(12px + env(safe-area-inset-left));
        right: calc(12px + env(safe-area-inset-right));
      }
      .ft-brand-sub {
        font-size: 8.5px;
        max-width: 145px;
      }
      .ft-views-pill {
        margin-left: 0;
        padding: 3px 8px;
        font-size: 9.5px;
      }
      .ft-quote-pill {
        max-width: 220px;
        padding: 6px 8px 6px 10px;
      }
      .ft-quote-text {
        font-size: 12px;
      }
      .ft-top-popover {
        width: min(300px, calc(100vw - 24px));
      }
      .ft-dock-wrap {
        bottom: calc(10px + env(safe-area-inset-bottom));
        padding: 0 8px;
      }
      .ft-dock {
        padding: 6px 7px;
        gap: 6px;
        border-radius: 22px;
      }
      .ft-mode-pill,
      .ft-act-btn {
        padding: 5px 8px;
        font-size: 10.5px;
      }
      .ft-bouquet-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .ft-font-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="ft-app" id="ftApp">
    <!-- Full-screen Botanical Canvas -->
    <canvas class="ft-canvas" id="ftCanvas"></canvas>

    <!-- Hidden Input Proxy for Keyboard & Mobile IME -->
    <input
      class="ft-proxy"
      id="ftProxy"
      type="text"
      aria-label="Type to bloom letters"
      autocapitalize="off"
      autocomplete="off"
      autocorrect="off"
      spellcheck="false"
    >

    <!-- Gentle Empty State Prompt -->
    <div class="ft-empty is-hidden" id="ftEmpty">type anything to bloom</div>

    <!-- Top-Center Toast -->
    <div class="ft-toast ft-glass" id="ftToast" role="status" aria-live="polite"></div>

    <!-- Top Header: Brand, Hints, Secret Vault, Connect Icons & Random Quote -->
    <header class="ft-header">
      <div class="ft-brand">
        <div class="ft-brand-top">
          <span class="ft-brand-dot" aria-hidden="true"></span>
          <span>Calyx</span>
        </div>
        <span class="ft-brand-sub">the bud that holds a flower before it blooms</span>
        <button
          type="button"
          class="ft-views-pill ft-glass"
          id="ftViewsPill"
          title="Total site views (+1 on every visit or refresh)"
          aria-label="Total site views"
        >
          <svg class="ft-views-icon" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7-10-7-10-7Z"></path>
            <circle cx="12" cy="12" r="3"></circle>
          </svg>
          <span class="ft-views-num" id="ftViewsNum">—</span>
          <span class="ft-views-label" id="ftViewsLabel">views</span>
          <span class="ft-views-delta" id="ftViewsDelta" aria-hidden="true">+1</span>
        </button>
      </div>

      <div class="ft-hints" aria-hidden="true">
        <span class="ft-hint-item"><span class="ft-kbd">Type</span> sprout</span>
        <span class="ft-hint-item"><span class="ft-kbd">Space</span> new cluster</span>
        <span class="ft-hint-item"><span class="ft-kbd">⌫</span> wither</span>
        <span class="ft-hint-item"><span class="ft-kbd">Enter</span> clear</span>
      </div>

      <div class="ft-top-right" id="ftTopRight">
        <div class="ft-connect-row">
          <!-- Secret Treasure Vault Button (Left of Connect Icons) -->
          <button
            type="button"
            class="ft-vault-btn ft-glass"
            id="ftVaultBtn"
            title="Secret Treasure Vault"
            aria-label="Open Secret Treasure Vault"
            aria-expanded="false"
          >
            <svg id="ftVaultIcon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <rect x="3" y="11" width="18" height="11" rx="3"></rect>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
            </svg>
            <span class="ft-vault-dot" aria-hidden="true"></span>
          </button>

          <!-- Creator Connect Icons + Profile Avatar -->
          <div class="ft-connect-bar ft-glass">
            <a class="ft-icon-link" href="mailto:utsavsaxena2004@gmail.com" title="Gmail — utsavsaxena2004@gmail.com" aria-label="Email Utsav Saxena">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
                <rect x="2" y="4" width="20" height="16" rx="3"></rect>
                <path d="m22 7-10 6L2 7"></path>
              </svg>
            </a>
            <a class="ft-icon-link" href="https://www.linkedin.com/in/utsavsaxena2004/" target="_blank" rel="noopener noreferrer" title="LinkedIn" aria-label="Utsav Saxena on LinkedIn">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
                <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-4 0v7h-4v-7a6 6 0 0 1 6-6z"></path>
                <rect x="2" y="9" width="4" height="12"></rect>
                <circle cx="4" cy="4" r="2"></circle>
              </svg>
            </a>
            <a class="ft-icon-link" href="https://github.com/utsavsaxena2004" target="_blank" rel="noopener noreferrer" title="GitHub" aria-label="Utsav Saxena on GitHub">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
                <path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"></path>
                <path d="M9 18c-4.51 2-5-2-7-2"></path>
              </svg>
            </a>
            <a class="ft-icon-link" href="https://leetcode.com/u/utsavsaxena2004/" target="_blank" rel="noopener noreferrer" title="LeetCode" aria-label="Utsav Saxena on LeetCode">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M16.5 4.5 9.5 11.5a4.5 4.5 0 1 0 6.36 6.36l2.14-2.14"></path>
                <path d="M13 12h7"></path>
              </svg>
            </a>
            <button type="button" class="ft-avatar-btn" id="ftProfileBtn" title="Creator Profile" aria-label="Open Creator Profile" aria-expanded="false">US</button>
          </div>
        </div>

        <!-- Random Quote Pill underneath Connect Bar -->
        <div class="ft-quote-pill ft-glass" id="ftQuotePill">
          <span class="ft-quote-text" id="ftQuoteText"></span>
          <button type="button" class="ft-quote-refresh" id="ftQuoteRefresh" title="New quote" aria-label="Show another quote">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 12a9 9 0 1 1-2.64-6.36"></path>
              <polyline points="21 3 21 9 15 9"></polyline>
            </svg>
          </button>
        </div>

        <!-- Secret Treasure Vault Popover -->
        <div class="ft-top-popover ft-vault-pop" id="ftVaultPop" role="dialog" aria-label="Secret Treasure Vault">
          <div class="ft-vault-title">
            <span class="ft-vault-heading">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="11" width="18" height="11" rx="2"></rect>
                <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
              </svg>
              Secret Vault
            </span>
            <span class="ft-vault-badge" id="ftVaultBadge">0 / 2 unlocked</span>
          </div>

          <!-- Lock 1: Intentionally Uncrackable -->
          <div class="ft-lock-card" id="ftLock1">
            <div class="ft-lock-head">
              <span class="ft-lock-q">1. Utsav loves who?</span>
              <span class="ft-lock-state" aria-hidden="true">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="4" y="11" width="16" height="10" rx="2"></rect>
                  <path d="M8 11V7a4 4 0 0 1 8 0v4"></path>
                </svg>
              </span>
            </div>
            <div class="ft-lock-row">
              <input type="text" class="ft-lock-input" id="ftKey1" placeholder="Enter secret key…" autocomplete="off" spellcheck="false">
              <button type="button" class="ft-lock-try" id="ftTry1">Unlock</button>
            </div>
            <div class="ft-lock-msg" id="ftMsg1">Guess the key to unlock this chest.</div>
          </div>

          <!-- Lock 2: Unlocks with "biryani" -->
          <div class="ft-lock-card" id="ftLock2">
            <div class="ft-lock-head">
              <span class="ft-lock-q">2. Utsav loves to eat what?</span>
              <span class="ft-lock-state" id="ftLock2Icon" aria-hidden="true">
                <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="4" y="11" width="16" height="10" rx="2"></rect>
                  <path d="M8 11V7a4 4 0 0 1 8 0v4"></path>
                </svg>
              </span>
            </div>
            <div class="ft-lock-row" id="ftLock2Row">
              <input type="text" class="ft-lock-input" id="ftKey2" placeholder="Enter secret key…" autocomplete="off" spellcheck="false">
              <button type="button" class="ft-lock-try" id="ftTry2">Unlock</button>
            </div>
            <div class="ft-lock-msg" id="ftMsg2">Hint: royal, spiced, unbeatable.</div>
          </div>
        </div>

        <!-- Creator Profile Popover + Expandable Dedication Drawer -->
        <div class="ft-top-popover" id="ftProfilePop" role="dialog" aria-label="Creator Profile">
          <div class="ft-profile-head">
            <div class="ft-profile-avatar-lg">US</div>
            <div>
              <div class="ft-profile-name">Utsav Saxena</div>
              <div class="ft-profile-role">Creator of Calyx</div>
            </div>
          </div>

          <div class="ft-profile-links">
            <a class="ft-profile-link" href="mailto:utsavsaxena2004@gmail.com">
              <span>Gmail</span>
            </a>
            <a class="ft-profile-link" href="https://www.linkedin.com/in/utsavsaxena2004/" target="_blank" rel="noopener noreferrer">
              <span>LinkedIn</span>
            </a>
            <a class="ft-profile-link" href="https://github.com/utsavsaxena2004" target="_blank" rel="noopener noreferrer">
              <span>GitHub</span>
            </a>
            <a class="ft-profile-link" href="https://leetcode.com/u/utsavsaxena2004/" target="_blank" rel="noopener noreferrer">
              <span>LeetCode</span>
            </a>
          </div>

          <button type="button" class="ft-tea-btn" id="ftTeaBtn">
            I should probably shut up before I spill out some tea
          </button>

          <div class="ft-tea-drawer" id="ftTeaDrawer" aria-live="polite">
            <div class="ft-tea-inner">
              <div class="ft-tea-intro" id="ftTeaIntro"></div>
              <div class="ft-tea-names" id="ftTeaNames"></div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <!-- Bottom Floating Popovers + Liquid Glassmorphism Studio Dock -->
    <div class="ft-dock-wrap">
      <!-- Custom Bouquet Picker Popover -->
      <div class="ft-pop" id="ftBouquetPop" role="dialog" aria-label="Customize bouquet flowers"></div>

      <!-- Font Mood Switcher Popover -->
      <div class="ft-pop" id="ftFontPop" role="dialog" aria-label="Choose display font"></div>

      <!-- High-Definition MP4 Export Studio Popover -->
      <div class="ft-pop" id="ftVideoPop" role="dialog" aria-label="MP4 video export studio"></div>

      <!-- Main Liquid Glassmorphism Utility Toolbar -->
      <nav class="ft-dock ft-glass" id="ftDock" aria-label="Calyx studio controls">
        <!-- Flower Species Selector -->
        <div class="ft-capsule" id="ftSpeciesBar"></div>

        <span class="ft-sep" aria-hidden="true"></span>

        <!-- Dynamic Color Swatches / Bouquet Picker Trigger -->
        <div class="ft-capsule" id="ftColorBar"></div>

        <span class="ft-sep" aria-hidden="true"></span>

        <!-- 9 Curated Canvas Themes -->
        <div class="ft-capsule" id="ftThemeBar"></div>

        <span class="ft-sep" aria-hidden="true"></span>

        <!-- Studio Utilities & Exports -->
        <div class="ft-capsule" id="ftActionBar">
          <button type="button" class="ft-act-btn" id="ftFontBtn" title="Switch typography mood">Font</button>
          <button type="button" class="ft-act-btn" id="ftGustBtn" title="Send a slow meadow breeze">Gust</button>
          <button type="button" class="ft-act-btn" id="ftRegrowBtn" title="Regenerate fresh botanical arrangement">Regrow</button>
          <button type="button" class="ft-act-btn" id="ftClearBtn" title="Clear canvas (Enter)">Clear</button>
          <button type="button" class="ft-act-btn" id="ftShareBtn" title="Copy shareable living bloom link">Share</button>
          <button type="button" class="ft-act-btn" id="ftPngBtn" title="Save crisp 2x PNG (Ctrl/Cmd+S)">PNG</button>
          <button type="button" class="ft-act-btn" id="ftSvgBtn" title="Save vector SVG (Ctrl/Cmd+Shift+S)">SVG</button>
          <button type="button" class="ft-act-btn" id="ftVideoBtn" title="Open HD / 4K MP4 Recording Studio">MP4</button>
        </div>
      </nav>
    </div>
  </div>

  <script>
    (() => {
      'use strict';

      /* =========================================================================
         1. CONFIGURATION: CREATOR PROFILE, QUOTES, FONTS, SPECIES, THEMES
         ========================================================================= */
      const CREATOR_PROFILE = {
        name: 'Utsav Saxena',
        initials: 'US',
        role: 'Creator of Calyx',
        gmail: 'utsavsaxena2004@gmail.com',
        linkedin: 'https://www.linkedin.com/in/utsavsaxena2004/',
        github: 'https://github.com/utsavsaxena2004',
        leetcode: 'https://leetcode.com/u/utsavsaxena2004/'
      };

      // Hybrid Global + Local View Counter Configuration
      const VIEW_COUNTER_CONFIG = {
        endpoint: 'https://api.counterapi.dev/v1/calyx-utsavsaxena2004/views/up',
        cacheKey: 'calyx_views_global_cache',
        localKey: 'calyx_views_local_count',
        timeoutMs: 4000
      };

      // Random Inspiration Quotes shown underneath the top-right connect bar
      const INSPIRATION_QUOTES = [
        "No gng it's beyond love , more powerful",
        "happy again cause someones pretty eyes putting smile on my face",
        "i did'nt even sneeze why did u bless me"
      ];

      // Dreamy "Spill Some Tea" Dedication Drawer Content
      const TEA_DEDICATION = {
        intro: 'this project is dedicated to 4 people',
        names: ['Festival', 'A______', 'I_____', 'C_____']
      };

      const LOCK1_REJECTS = [
        'Wrong key. Some secrets stay locked forever.',
        'Nope — nice try though.',
        'Not even close. This vault has no key.',
        'Locked tight. Keep guessing if you want.',
        'Access denied. Ask Utsav in person.'
      ];

      // Performance guard & spoiler-free dual digest for Secret Vault Lock 2
      const MAX_CHARS = 85;
      const VAULT_KEY2_DIGEST = [90403800, 176747718];

      // 5 Display Font Moods (synced across live canvas, PNG, SVG & MP4)
      const FONT_MOODS = [
        { id: 'editorial',   label: 'Editorial',    name: 'Playfair Display',   family: '"Playfair Display", Georgia, serif',   weight: '700', style: 'normal', scale: 1.00 },
        { id: 'poetic',      label: 'Poetic',       name: 'Cormorant Garamond', family: '"Cormorant Garamond", Georgia, serif', weight: '700', style: 'italic', scale: 1.12 },
        { id: 'modern',      label: 'Modern Bold',  name: 'Syne',               family: '"Syne", sans-serif',                   weight: '700', style: 'normal', scale: 0.92 },
        { id: 'calligraphy', label: 'Calligraphy',  name: 'Pinyon Script',      family: '"Pinyon Script", cursive',             weight: '400', style: 'normal', scale: 1.24 },
        { id: 'sculpted',    label: 'Sculpted',     name: 'Cinzel',             family: '"Cinzel", Georgia, serif',             weight: '700', style: 'normal', scale: 0.90 }
      ];

      // 6 Natural-Color Botanical Species
      const SPECIES = [
        {
          id: 'rose',
          label: 'Rose',
          dot: '#E11D48',
          colors: [
            { id: 'red',  name: 'Crimson Red', primary: '#D90429', inner: '#9B0622', accent: '#FFB3C1', center: '#7A0318' },
            { id: 'pink', name: 'Blush Pink',  primary: '#F472B6', inner: '#DB2777', accent: '#FCE7F3', center: '#BE185D' },
            { id: 'blue', name: 'Royal Blue',  primary: '#2563EB', inner: '#1D4ED8', accent: '#BFDBFE', center: '#1E3A8A' }
          ]
        },
        {
          id: 'lotus',
          label: 'Lotus',
          dot: '#EC4899',
          colors: [
            { id: 'pink',  name: 'Sacred Pink', primary: '#F472B6', inner: '#EC4899', accent: '#FDE047', center: '#F59E0B' },
            { id: 'white', name: 'Ivory White', primary: '#FFFDF7', inner: '#F1E9DA', accent: '#FBBF24', center: '#D97706' },
            { id: 'blue',  name: 'Nile Blue',   primary: '#60A5FA', inner: '#2563EB', accent: '#FDE047', center: '#F59E0B' }
          ]
        },
        {
          id: 'tulip',
          label: 'Tulip',
          dot: '#E11D48',
          colors: [
            { id: 'red',    name: 'Scarlet', primary: '#E11D48', inner: '#9F1239', accent: '#FDE047', center: '#1E1B4B' },
            { id: 'yellow', name: 'Sunbeam', primary: '#FACC15', inner: '#EAB308', accent: '#FEF9C3', center: '#B45309' },
            { id: 'purple', name: 'Velvet',  primary: '#9333EA', inner: '#6B21A8', accent: '#F3E8FF', center: '#3B0764' },
            { id: 'pink',   name: 'Coral',   primary: '#FB7185', inner: '#E11D48', accent: '#FFE4E6', center: '#881337' }
          ]
        },
        {
          id: 'spiderlily',
          label: 'Spider Lily',
          dot: '#EF4444',
          colors: [
            { id: 'crimson', name: 'Crimson Lycoris', primary: '#EF233C', inner: '#B91C1C', accent: '#FCA5A5', center: '#FDE047' },
            { id: 'white',   name: 'Moonlight White', primary: '#F8FAFC', inner: '#CBD5E1', accent: '#FEF08A', center: '#F59E0B' },
            { id: 'gold',    name: 'Golden Hurricane', primary: '#F59E0B', inner: '#D97706', accent: '#FEF08A', center: '#92400E' }
          ]
        },
        {
          id: 'sunflower',
          label: 'Sunflower',
          dot: '#F59E0B',
          colors: [
            { id: 'gold',   name: 'Sun Gold',     primary: '#FACC15', inner: '#F59E0B', accent: '#FEF08A', center: '#451A03' },
            { id: 'autumn', name: 'Autumn Rust',  primary: '#EA580C', inner: '#C2410C', accent: '#FDE047', center: '#2D1206' },
            { id: 'cream',  name: 'Vanilla Cream', primary: '#FEF3C7', inner: '#FDE68A', accent: '#FFFFFF', center: '#451A03' }
          ]
        },
        {
          id: 'sakura',
          label: 'Sakura',
          dot: '#F9A8D4',
          colors: [
            { id: 'pink',  name: 'Yoshino Pink',  primary: '#F9A8D4', inner: '#F472B6', accent: '#FCE7F3', center: '#DB2777' },
            { id: 'white', name: 'Snow Blossom',  primary: '#FFF7FA', inner: '#FBCFE8', accent: '#FDE047', center: '#EC4899' },
            { id: 'deep',  name: 'Kanzan Rose',   primary: '#EC4899', inner: '#BE185D', accent: '#FBCFE8', center: '#FDE047' }
          ]
        }
      ];

      const SPECIES_MAP = Object.fromEntries(SPECIES.map(s => [s.id, s]));

      // 9 Curated Themes (Warm Parchment -> Petal Blush -> Buttercup Cream -> Ultraviolet Dusk -> Midnight Indigo -> rest)
      const THEMES = [
        { id: 'warm-parchment',   name: 'Warm Parchment',   bg: '#F3EEE4', flower: '#FF3B1F', stem: '#1C2B8F', detail: '#FFD2C4', ink: '#111111', light: true,  forceThemeFlower: false },
        { id: 'petal-blush',      name: 'Petal Blush',      bg: '#FAD4D8', flower: '#C8102E', stem: '#274690', detail: '#FFE3E6', ink: '#1A1A1A', light: true,  forceThemeFlower: false },
        { id: 'buttercup-cream',  name: 'Buttercup Cream',  bg: '#FFE9A8', flower: '#E4002B', stem: '#0F5132', detail: '#FFC2C2', ink: '#1A1A1A', light: true,  forceThemeFlower: false },
        { id: 'ultraviolet-dusk', name: 'Ultraviolet Dusk', bg: '#140A1F', flower: '#E63CFF', stem: '#2FB8A6', detail: '#F9D1FF', ink: '#FFFFFF', light: false, forceThemeFlower: false },
        { id: 'midnight-indigo',  name: 'Midnight Indigo',  bg: '#0D1B4C', flower: '#FF5A4E', stem: '#9FB4FF', detail: '#FFD6CF', ink: '#FFFFFF', light: false, forceThemeFlower: false },
        { id: 'botanical-sage',   name: 'Botanical Sage',   bg: '#133A2A', flower: '#FFB7C5', stem: '#7FD18B', detail: '#FFFFFF', ink: '#F6F1E7', light: false, forceThemeFlower: false },
        { id: 'noir-cobalt',      name: 'Noir Cobalt',      bg: '#000000', flower: '#FF1400', stem: '#3257FF', detail: '#FFB4A8', ink: '#FFFFFF', light: false, forceThemeFlower: false },
        { id: 'vermilion-pop',    name: 'Vermilion Pop',    bg: '#FF1400', flower: '#FFF1E0', stem: '#0B0B0B', detail: '#FF1400', ink: '#000000', light: false, forceThemeFlower: true  },
        { id: 'ink-monochrome',   name: 'Ink Monochrome',   bg: '#000000', flower: '#F2F2F2', stem: '#6E6E6E', detail: '#000000', ink: '#FFFFFF', light: false, forceThemeFlower: true  }
      ];

      // High-Definition Video Recording Studio Presets
      const VIDEO_PRESETS = [
        { id: '1080p', label: '1080p HD', maxDim: 1920, bps: 18_000_000 },
        { id: '2k',    label: '2K QHD',   maxDim: 2560, bps: 28_000_000 },
        { id: '4k',    label: '4K UHD',   maxDim: 3840, bps: 48_000_000 }
      ];

      // 4 Realistic Butterfly Varieties
      const BUTTERFLY_TYPES = [
        { name: 'Monarch',     wingMain: '#F97316', wingEdge: '#18181B', spot: '#FEF3C7', body: '#18181B' },
        { name: 'Blue Morpho', wingMain: '#0EA5E9', wingEdge: '#0F172A', spot: '#E0F2FE', body: '#0F172A' },
        { name: 'Swallowtail', wingMain: '#FACC15', wingEdge: '#1C1917', spot: '#38BDF8', body: '#1C1917' },
        { name: 'Pearl White', wingMain: '#FAF8F5', wingEdge: '#52525B', spot: '#FDA4AF', body: '#27272A' }
      ];

      /* =========================================================================
         2. MATH, COLOR & GEOMETRY HELPERS
         ========================================================================= */
      const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));

      const easeOutCubic = t => {
        const u = clamp(t, 0, 1);
        return 1 - Math.pow(1 - u, 3);
      };

      const springOut = (tSec, damping = 6.2, freq = 10.5) => {
        if (tSec <= 0) return 0;
        return Math.max(0, 1 - Math.exp(-tSec * damping) * Math.cos(tSec * freq));
      };

      function mulberry32(seed) {
        let s = (seed | 0) || 1;
        return () => {
          s = (s + 0x6D2B79F5) | 0;
          let t = Math.imul(s ^ (s >>> 15), 1 | s);
          t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
      }

      function hexToRgb(hex) {
        const clean = String(hex || '#000000').replace('#', '');
        const full = clean.length === 3
          ? clean.split('').map(c => c + c).join('')
          : clean.padEnd(6, '0').slice(0, 6);
        const num = parseInt(full, 16);
        return [(num >> 16) & 255, (num >> 8) & 255, num & 255];
      }

      function mixHex(hexA, hexB, t) {
        const a = hexToRgb(hexA), b = hexToRgb(hexB), u = clamp(t, 0, 1);
        const r = Math.round(a[0] + (b[0] - a[0]) * u);
        const g = Math.round(a[1] + (b[1] - a[1]) * u);
        const bl = Math.round(a[2] + (b[2] - a[2]) * u);
        return '#' + [r, g, bl].map(v => v.toString(16).padStart(2, '0')).join('');
      }

      function rgbaStr(hex, alpha) {
        const [r, g, b] = hexToRgb(hex);
        return `rgba(${r}, ${g}, ${b}, ${clamp(alpha, 0, 1)})`;
      }

      function sampleCubic(a, b, c, d, n) {
        const pts = [];
        for (let i = 0; i <= n; i++) {
          const t = i / n, u = 1 - t;
          pts.push([
            u*u*u*a[0] + 3*u*u*t*b[0] + 3*u*t*t*c[0] + t*t*t*d[0],
            u*u*u*a[1] + 3*u*u*t*b[1] + 3*u*t*t*c[1] + t*t*t*d[1]
          ]);
        }
        return pts;
      }

      function samplePathAt(pts, u) {
        const n = pts.length;
        const i = clamp(Math.round(u * (n - 1)), 1, n - 2);
        return [pts[i], Math.atan2(pts[i + 1][1] - pts[i - 1][1], pts[i + 1][0] - pts[i - 1][0])];
      }

      function slicePolyline(pts, u0, u1) {
        const n = pts.length - 1;
        if (n < 1 || u1 <= u0) return [];
        const lerpAt = u => {
          const f = clamp(u, 0, 1) * n;
          const i = Math.min(n - 1, Math.floor(f));
          const t = f - i;
          return [
            pts[i][0] + (pts[i + 1][0] - pts[i][0]) * t,
            pts[i][1] + (pts[i + 1][1] - pts[i][1]) * t
          ];
        };
        const out = [lerpAt(u0)];
        for (let i = Math.floor(u0 * n) + 1; i < u1 * n; i++) out.push(pts[i]);
        out.push(lerpAt(u1));
        return out;
      }

      function verifyVaultKey(raw) {
        const s = String(raw || '').trim().toLowerCase();
        let h1 = 0, h2 = 0;
        for (let i = 0; i < s.length; i++) {
          const code = s.charCodeAt(i);
          h1 = (h1 * 31 + code) % 1000000007;
          h2 = (h2 * 131 + code) % 1000000009;
        }
        return h1 === VAULT_KEY2_DIGEST[0] && h2 === VAULT_KEY2_DIGEST[1];
      }

      /* =========================================================================
         3. UNIFIED CANVAS 2D & TRUE VECTOR SVG SURFACES
         ========================================================================= */
      function traceSmoothPath(ctx, pts, closed) {
        const n = pts.length;
        if (n < 2) return;
        const mid = (a, b) => [(a[0] + b[0]) * 0.5, (a[1] + b[1]) * 0.5];
        if (closed) {
          const s = mid(pts[n - 1], pts[0]);
          ctx.moveTo(s[0], s[1]);
          for (let i = 0; i < n; i++) {
            const q = mid(pts[i], pts[(i + 1) % n]);
            ctx.quadraticCurveTo(pts[i][0], pts[i][1], q[0], q[1]);
          }
          ctx.closePath();
        } else {
          ctx.moveTo(pts[0][0], pts[0][1]);
          for (let i = 1; i < n - 1; i++) {
            const q = mid(pts[i], pts[i + 1]);
            ctx.quadraticCurveTo(pts[i][0], pts[i][1], q[0], q[1]);
          }
          ctx.lineTo(pts[n - 1][0], pts[n - 1][1]);
        }
      }

      function createCanvasSurface(ctx) {
        return {
          fillPoly(pts, col, alpha = 1) {
            if (!pts || pts.length < 3 || alpha <= 0.005) return;
            ctx.save();
            if (alpha < 0.999) ctx.globalAlpha *= alpha;
            ctx.beginPath();
            traceSmoothPath(ctx, pts, true);
            ctx.fillStyle = col;
            ctx.fill();
            ctx.restore();
          },
          strokePoly(pts, col, w, alpha = 1) {
            if (!pts || pts.length < 2 || w <= 0.05 || alpha <= 0.005) return;
            ctx.save();
            if (alpha < 0.999) ctx.globalAlpha *= alpha;
            ctx.beginPath();
            traceSmoothPath(ctx, pts, false);
            ctx.strokeStyle = col;
            ctx.lineWidth = w;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.stroke();
            ctx.restore();
          },
          circle(x, y, r, col, alpha = 1) {
            if (r <= 0.15 || alpha <= 0.005) return;
            ctx.save();
            if (alpha < 0.999) ctx.globalAlpha *= alpha;
            ctx.beginPath();
            ctx.arc(x, y, r, 0, Math.PI * 2);
            ctx.fillStyle = col;
            ctx.fill();
            ctx.restore();
          },
          rect(x, y, w, h, col, alpha = 1) {
            if (alpha <= 0.005) return;
            ctx.save();
            if (alpha < 0.999) ctx.globalAlpha *= alpha;
            ctx.fillStyle = col;
            ctx.fillRect(x, y, w, h);
            ctx.restore();
          },
          glyph(ch, x, y, S, font, col, alpha = 1) {
            if (alpha <= 0.005) return;
            ctx.save();
            if (alpha < 0.999) ctx.globalAlpha *= alpha;
            ctx.font = `${font.style} ${font.weight} ${S}px ${font.family}`;
            ctx.textAlign = 'center';
            ctx.textBaseline = 'alphabetic';
            ctx.fillStyle = col;
            ctx.fillText(ch, x, y);
            ctx.restore();
          }
        };
      }

      function createSvgSurface(W, H, bg) {
        const parts = [];
        const f = n => Math.round(n * 100) / 100;
        const esc = s => String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
        const buildD = (pts, closed) => {
          let d = '';
          const rec = {
            moveTo(x, y) { d += `M${f(x)} ${f(y)}`; },
            lineTo(x, y) { d += `L${f(x)} ${f(y)}`; },
            quadraticCurveTo(a, b, x, y) { d += `Q${f(a)} ${f(b)} ${f(x)} ${f(y)}`; },
            closePath() { d += 'Z'; }
          };
          traceSmoothPath(rec, pts, closed);
          return d;
        };
        return {
          fillPoly(pts, col, alpha = 1) {
            if (!pts || pts.length < 3 || alpha <= 0.005) return;
            const op = alpha < 0.995 ? ` fill-opacity="${f(alpha)}"` : '';
            parts.push(`<path d="${buildD(pts, true)}" fill="${col}"${op}/>`);
          },
          strokePoly(pts, col, w, alpha = 1) {
            if (!pts || pts.length < 2 || w <= 0.05 || alpha <= 0.005) return;
            const op = alpha < 0.995 ? ` stroke-opacity="${f(alpha)}"` : '';
            parts.push(`<path d="${buildD(pts, false)}" fill="none" stroke="${col}" stroke-width="${f(w)}" stroke-linecap="round" stroke-linejoin="round"${op}/>`);
          },
          circle(x, y, r, col, alpha = 1) {
            if (r <= 0.15 || alpha <= 0.005) return;
            const op = alpha < 0.995 ? ` fill-opacity="${f(alpha)}"` : '';
            parts.push(`<circle cx="${f(x)}" cy="${f(y)}" r="${f(r)}" fill="${col}"${op}/>`);
          },
          rect() {},
          glyph(ch, x, y, S, font, col, alpha = 1) {
            if (alpha <= 0.005) return;
            const op = alpha < 0.995 ? ` fill-opacity="${f(alpha)}"` : '';
            parts.push(`<text x="${f(x)}" y="${f(y)}" text-anchor="middle" font-family="${esc(font.family)}" font-weight="${font.weight}" font-style="${font.style}" font-size="${f(S)}" fill="${col}"${op}>${esc(ch)}</text>`);
          },
          serialize() {
            const fontImport = `@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700&amp;family=Cormorant+Garamond:ital,wght@0,600;1,600;1,700&amp;family=Pinyon+Script&amp;family=Playfair+Display:ital,wght@0,700;1,600&amp;family=Syne:wght@700&amp;display=swap');`;
            return `<?xml version="1.0" encoding="UTF-8"?>\n<svg xmlns="http://www.w3.org/2000/svg" width="${f(W)}" height="${f(H)}" viewBox="0 0 ${f(W)} ${f(H)}"><defs><style>${fontImport}</style></defs><rect width="100%" height="100%" fill="${bg}"/>${parts.join('')}</svg>`;
          }
        };
      }

      /* =========================================================================
         4. PROCEDURAL BOTANICAL & BUTTERFLY ART ENGINE
         ========================================================================= */
      const FloraArt = {
        drawTaperedStem(surface, pts, u0, u1, col, baseWidth, alpha = 1) {
          const chunks = 3;
          for (let c = 0; c < chunks; c++) {
            const a = u0 + ((u1 - u0) * c) / chunks;
            const b = u0 + ((u1 - u0) * (c + 1)) / chunks;
            const seg = slicePolyline(pts, a, b);
            if (seg.length < 2) continue;
            const midU = (a + b) * 0.5;
            const w = Math.max(0.9, baseWidth * (1.14 - 0.52 * midU));
            surface.strokePoly(seg, col, w, alpha);
          }
        },

        drawLeaf(surface, bx, by, ang, len, bend, stemCol, veinCol, alpha = 1) {
          if (len < 1.2 || alpha <= 0.01) return;
          const ca = Math.cos(ang), sa = Math.sin(ang);
          const nx = -sa, ny = ca;
          const spine = u => {
            const b = Math.sin(Math.PI * u) * bend * 0.18 * len;
            return [bx + ca * u * len + nx * b, by + sa * u * len + ny * b];
          };
          const hw = u => len * 0.21 * Math.sin(Math.PI * Math.pow(u, 0.76));
          const steps = 10, left = [], right = [];
          for (let i = 1; i < steps; i++) {
            const u = i / steps, c = spine(u), w = hw(u);
            left.push([c[0] + nx * w, c[1] + ny * w]);
            right.push([c[0] - nx * w, c[1] - ny * w]);
          }
          surface.fillPoly([spine(0), ...left, spine(1), ...right.reverse()], stemCol, alpha);
          if (len > 9) {
            const rib = [];
            for (let i = 0; i <= 6; i++) rib.push(spine(0.08 + 0.74 * (i / 6)));
            surface.strokePoly(rib, veinCol, Math.max(0.75, len * 0.028), alpha * 0.72);
          }
        },

        makeProjector(cx, cy, R, rot, tilt) {
          const cr = Math.cos(rot), sr = Math.sin(rot);
          const tx = tilt ? tilt[0] : 0;
          const ty = tilt ? tilt[1] : 0;
          const tm = Math.hypot(tx, ty);
          const ux = tm > 0.001 ? tx / tm : 0;
          const uy = tm > 0.001 ? ty / tm : 0;
          const sq = -0.22 * tm;
          return (lx, ly, depth = 0) => {
            let dx = lx * cr - ly * sr;
            let dy = lx * sr + ly * cr;
            if (tm > 0.001) {
              const proj = (dx * ux + dy * uy) * sq;
              dx += proj * ux + tx * R * depth;
              dy += proj * uy + ty * R * depth;
            }
            return [cx + dx, cy + dy];
          };
        },

        drawFlower(surface, species, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha = 1) {
          if (R < 1.2 || ageSec <= 0 || alpha <= 0.01) return;
          switch (species) {
            case 'rose':       return this.drawRose(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            case 'lotus':      return this.drawLotus(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            case 'tulip':      return this.drawTulip(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            case 'spiderlily': return this.drawSpiderLily(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            case 'sunflower':  return this.drawSunflower(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            case 'sakura':     return this.drawSakura(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
            default:           return this.drawRose(surface, cx, cy, R, rot, meta, ageSec, palette, tilt, alpha);
          }
        },

        // 1. ROSE: Sculpted layered cupped petals with inner spiral heart
        drawRose(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          const rings = [
            { count: 5, rad: 0.72, rx: 0.56, ry: 0.46, delay: 0.00, col: pal.primary, depth: 0.05 },
            { count: 5, rad: 0.48, rx: 0.44, ry: 0.36, delay: 0.14, col: pal.inner,   depth: 0.14 },
            { count: 4, rad: 0.28, rx: 0.32, ry: 0.26, delay: 0.26, col: pal.primary, depth: 0.22 }
          ];
          rings.forEach((ring, ri) => {
            for (let i = 0; i < ring.count; i++) {
              const s = springOut(ageSec - ring.delay - i * 0.035, 6.2, 10.5);
              if (s <= 0.02) continue;
              const ang = (i / ring.count) * Math.PI * 2 + meta.ph1 + ri * 0.62;
              const ca = Math.cos(ang), sa = Math.sin(ang);
              const ox = ca * ring.rad * 0.55 * R * s;
              const oy = sa * ring.rad * 0.55 * R * s;
              const pts = [];
              for (let k = 0; k < 16; k++) {
                const th = (k / 16) * Math.PI * 2;
                const wav = 1 + 0.07 * Math.sin(th * 3 + meta.ph2 + i);
                const lx = Math.cos(th) * ring.rx * wav * R * s;
                const ly = Math.sin(th) * ring.ry * wav * R * s;
                pts.push(T(ox + lx * ca - ly * sa, oy + lx * sa + ly * ca, ring.depth));
              }
              surface.fillPoly(pts, ring.col, alpha);
            }
          });
          // Delicate spiral petal highlights
          const spFr = easeOutCubic((ageSec - 0.34) / 0.55);
          if (spFr > 0.04 && R > 5) {
            const sp = [];
            for (let i = 0; i <= 42; i++) {
              const u = (i / 42) * spFr;
              const th = meta.ph1 + u * Math.PI * 3.8;
              const rr = R * (0.08 + 0.48 * u);
              sp.push(T(Math.cos(th) * rr, Math.sin(th) * rr * 0.86, 0.28 - 0.16 * u));
            }
            surface.strokePoly(sp, pal.accent, Math.max(0.85, R * 0.042), alpha * 0.88);
          }
        },

        // 2. LOTUS: Pointed crown petals radiating symmetrically with golden stamen halo
        drawLotus(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          const petal = (angle, len, wid, s, depth) => {
            const ca = Math.cos(angle), sa = Math.sin(angle);
            const pts = [];
            for (let i = 0; i < 16; i++) {
              const th = (i / 16) * Math.PI * 2;
              const u = (1 - Math.cos(th)) * 0.5;
              const px = u * len * s;
              const py = Math.sin(th) * Math.pow(Math.sin(u * Math.PI), 0.55) * wid * s;
              pts.push(T(px * ca - py * sa, px * sa + py * ca + R * 0.26, depth));
            }
            return pts;
          };
          [-1.08, -0.54, 0, 0.54, 1.08].forEach((a, i) => {
            const s = springOut(ageSec - i * 0.045, 6.2, 10);
            if (s <= 0.02) return;
            const spread = a * (0.45 + 0.55 * clamp(s, 0, 1)) - Math.PI * 0.5;
            surface.fillPoly(petal(spread, R * 1.16, R * 0.36, s, 0.06), pal.inner, alpha);
          });
          [-0.46, 0, 0.46].forEach((a, i) => {
            const s = springOut(ageSec - 0.14 - i * 0.05, 6.5, 10.5);
            if (s <= 0.02) return;
            const spread = a * (0.5 + 0.5 * clamp(s, 0, 1)) - Math.PI * 0.5;
            surface.fillPoly(petal(spread, R * 1.04, R * 0.34, s, 0.16), pal.primary, alpha);
          });
          const cs = springOut(ageSec - 0.26, 7.0, 10);
          if (cs > 0.04) {
            const [gx, gy] = T(0, R * 0.06, 0.24);
            surface.circle(gx, gy, R * 0.16 * cs, pal.center, alpha);
            for (let k = -2; k <= 2; k++) {
              const ang = -Math.PI * 0.5 + k * 0.32;
              const p0 = T(0, R * 0.06, 0.24);
              const p1 = T(Math.cos(ang) * R * 0.44 * cs, R * 0.06 + Math.sin(ang) * R * 0.44 * cs, 0.28);
              surface.strokePoly([p0, p1], pal.accent, Math.max(0.8, R * 0.036), alpha);
              surface.circle(p1[0], p1[1], Math.max(1, R * 0.045 * cs), pal.accent, alpha);
            }
          }
        },

        // 3. TULIP: Sculpted goblet cup with overlapping cheek petals
        drawTulip(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          const lobes = [
            { ox: 0,     oy: -0.22, rx: 0.44, ry: 0.70, ang: 0,     col: pal.inner,   delay: 0.00, depth: 0.05 },
            { ox: -0.28, oy: -0.16, rx: 0.38, ry: 0.64, ang: -0.24, col: pal.primary, delay: 0.08, depth: 0.14 },
            { ox: 0.28,  oy: -0.16, rx: 0.38, ry: 0.64, ang: 0.24,  col: pal.primary, delay: 0.14, depth: 0.16 }
          ];
          lobes.forEach(l => {
            const s = springOut(ageSec - l.delay, 6.4, 10.5);
            if (s <= 0.02) return;
            const ca = Math.cos(l.ang), sa = Math.sin(l.ang);
            const pts = [];
            for (let k = 0; k < 18; k++) {
              const th = (k / 18) * Math.PI * 2;
              const taper = Math.sin(th) < 0 ? 0.84 : 1.04;
              const lx = Math.cos(th) * l.rx * taper * R * s;
              const ly = Math.sin(th) * l.ry * R * s;
              pts.push(T(l.ox * R * s + lx * ca - ly * sa, l.oy * R * s + lx * sa + ly * ca + R * 0.18, l.depth));
            }
            surface.fillPoly(pts, l.col, alpha);
          });
          const hs = easeOutCubic((ageSec - 0.22) / 0.36);
          if (hs > 0.05 && R > 9) {
            surface.strokePoly(
              [T(0, R * 0.38, 0.20), T(-R * 0.05, -R * 0.08 * hs, 0.22), T(0, -R * 0.56 * hs, 0.24)],
              pal.accent,
              Math.max(0.85, R * 0.044),
              alpha * 0.82
            );
          }
        },

        // 4. SPIDER LILY (Lycoris): Curving ribbon petals + long dramatic arching stamens
        drawSpiderLily(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          const petals = 6;
          for (let i = 0; i < petals; i++) {
            const s = springOut(ageSec - i * 0.04, 6.0, 9.8);
            if (s <= 0.02) continue;
            const ang = (i / petals) * Math.PI * 2 + meta.ph1;
            const curl = (i % 2 ? 1 : -1) * 0.55;
            const left = [], right = [];
            for (let k = 0; k <= 10; k++) {
              const u = k / 10;
              const a = ang + curl * u * u;
              const rr = u * R * 1.05 * s;
              const px = Math.cos(a) * rr, py = Math.sin(a) * rr;
              const nx = -Math.sin(a), ny = Math.cos(a);
              const w = R * 0.13 * Math.sin(u * Math.PI) * s;
              left.push(T(px + nx * w, py + ny * w, 0.08 + u * 0.06));
              right.push(T(px - nx * w, py - ny * w, 0.08 + u * 0.06));
            }
            surface.fillPoly([...left, ...right.reverse()], i % 2 === 0 ? pal.primary : pal.inner, alpha);
          }
          // Long sweeping stamens with bright golden pollen tips
          const sf = easeOutCubic((ageSec - 0.18) / 0.52);
          if (sf > 0.04) {
            const lw = Math.max(0.75, R * 0.03);
            for (let i = 0; i < 6; i++) {
              const ang = (i / 6) * Math.PI * 2 + meta.ph1 + 0.3;
              const sweep = (i % 2 ? -1 : 1) * 0.35;
              const pts = [];
              for (let k = 0; k <= 8; k++) {
                const u = (k / 8) * sf;
                const a = ang + sweep * u * u;
                const rr = u * R * 1.48;
                pts.push(T(Math.cos(a) * rr, Math.sin(a) * rr, 0.24));
              }
              surface.strokePoly(pts, pal.accent, lw, alpha * 0.9);
              const tip = pts[pts.length - 1];
              surface.circle(tip[0], tip[1], Math.max(1.2, R * 0.058 * sf), pal.center, alpha);
            }
            const [c0, c1] = T(0, 0, 0.26);
            surface.circle(c0, c1, R * 0.14 * sf, pal.primary, alpha);
          }
        },

        // 5. SUNFLOWER: Dense golden ray ring + textured dark seed disc
        drawSunflower(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          const rays = 14;
          for (let i = 0; i < rays; i++) {
            const s = springOut(ageSec - i * 0.022, 6.4, 10.8);
            if (s <= 0.02) continue;
            const ang = (i / rays) * Math.PI * 2 + meta.ph1;
            const ca = Math.cos(ang), sa = Math.sin(ang);
            const pts = [];
            for (let k = 0; k < 12; k++) {
              const th = (k / 12) * Math.PI * 2;
              const u = (1 - Math.cos(th)) * 0.5;
              const px = (0.34 + 0.72 * u) * R * s;
              const py = Math.sin(th) * Math.pow(Math.sin(u * Math.PI), 0.6) * 0.16 * R * s;
              pts.push(T(px * ca - py * sa, px * sa + py * ca, i % 2 ? 0.06 : 0.11));
            }
            surface.fillPoly(pts, i % 2 === 0 ? pal.primary : pal.inner, alpha);
          }
          const cs = springOut(ageSec - 0.18, 7.2, 10);
          if (cs > 0.04) {
            const [dx, dy] = T(0, 0, 0.22);
            surface.circle(dx, dy, R * 0.42 * cs, pal.center, alpha);
            if (R > 10) {
              for (let k = 0; k < 8; k++) {
                const a = (k / 8) * Math.PI * 2 + meta.ph2;
                const [sx, sy] = T(Math.cos(a) * R * 0.24 * cs, Math.sin(a) * R * 0.24 * cs, 0.25);
                surface.circle(sx, sy, Math.max(0.9, R * 0.042 * cs), pal.accent, alpha * 0.72);
              }
            }
          }
        },

        // 6. SAKURA: 5 heart-notched cherry blossom petals with fine glowing stamens
        drawSakura(surface, cx, cy, R, rot, meta, ageSec, pal, tilt, alpha) {
          const T = this.makeProjector(cx, cy, R, rot, tilt);
          for (let i = 0; i < 5; i++) {
            const s = springOut(ageSec - i * 0.048, 6.2, 10.2);
            if (s <= 0.02) continue;
            const ang = (i / 5) * Math.PI * 2 - Math.PI * 0.5 + meta.ph1 * 0.25;
            const ca = Math.cos(ang), sa = Math.sin(ang);
            const pts = [];
            for (let k = 0; k < 20; k++) {
              const th = (k / 20) * Math.PI * 2;
              const notch = 1 - 0.17 * Math.exp(-Math.pow(Math.sin(th * 0.5), 2) * 18);
              const px = (0.48 + 0.54 * Math.cos(th)) * notch * R * s;
              const py = Math.sin(th) * (0.35 + 0.14 * Math.max(0, Math.cos(th))) * R * s;
              pts.push(T(px * ca - py * sa, px * sa + py * ca, 0.10));
            }
            surface.fillPoly(pts, i % 2 === 0 ? pal.primary : pal.inner, alpha);
          }
          const cs = springOut(ageSec - 0.24, 7.0, 10);
          if (cs > 0.04) {
            const lw = Math.max(0.75, R * 0.032);
            for (let i = 0; i < 7; i++) {
              const a = (i / 7) * Math.PI * 2 + meta.ph2;
              const p0 = T(0, 0, 0.22);
              const p1 = T(Math.cos(a) * R * 0.36 * cs, Math.sin(a) * R * 0.36 * cs, 0.26);
              surface.strokePoly([p0, p1], pal.center, lw, alpha * 0.85);
              surface.circle(p1[0], p1[1], Math.max(1, R * 0.048 * cs), pal.accent, alpha);
            }
            const [c0, c1] = T(0, 0, 0.27);
            surface.circle(c0, c1, R * 0.12 * cs, pal.center, alpha);
          }
        },

        // Natural 2-pair-wing Butterfly with border rim & wing spots
        drawButterfly(surface, x, y, s, ang, wingOpen, style, alpha = 1) {
          const ca = Math.cos(ang), sa = Math.sin(ang);
          const T = (px, py) => [x + (px * ca - py * sa) * s, y + (px * sa + py * ca) * s];
          const wingPoly = (cx, cy, rx, ry, a, side, scale = 1) => {
            const pts = [], c = Math.cos(a), sn = Math.sin(a);
            const spread = 0.16 + 0.84 * clamp(wingOpen, 0, 1);
            for (let k = 0; k < 18; k++) {
              const th = (k / 18) * Math.PI * 2;
              const r = 1 + 0.08 * Math.sin(th * 3);
              const lx = Math.cos(th) * rx * r * scale;
              const ly = Math.sin(th) * ry * r * scale;
              pts.push(T(side * (cx + lx * c - ly * sn) * spread, cy + lx * sn + ly * c));
            }
            return pts;
          };
          for (const sd of [-1, 1]) {
            // Hindwing & forewing dark rim
            surface.fillPoly(wingPoly(0.44, 0.30, 0.38, 0.32, 0.45, sd, 1.06), style.wingEdge, alpha);
            surface.fillPoly(wingPoly(0.56, -0.32, 0.58, 0.38, -0.52, sd, 1.06), style.wingEdge, alpha);
            // Main iridescent wing color
            surface.fillPoly(wingPoly(0.43, 0.29, 0.31, 0.25, 0.45, sd, 1.0), style.wingMain, alpha);
            surface.fillPoly(wingPoly(0.54, -0.31, 0.49, 0.30, -0.52, sd, 1.0), style.wingMain, alpha);
            if (wingOpen > 0.32) {
              surface.fillPoly(wingPoly(0.66, -0.40, 0.12, 0.10, 0, sd, 1.0), style.spot, alpha * 0.92);
            }
          }
          const body = [];
          for (let k = 0; k < 14; k++) {
            const th = (k / 14) * Math.PI * 2;
            body.push(T(Math.cos(th) * 0.09, Math.sin(th) * 0.48));
          }
          surface.fillPoly(body, style.body, alpha);
          const lw = Math.max(0.8, s * 0.05);
          surface.strokePoly([T(0, -0.40), T(-0.15, -0.72), T(-0.24, -0.88)], style.body, lw, alpha);
          surface.strokePoly([T(0, -0.40), T(0.15, -0.72), T(0.24, -0.88)], style.body, lw, alpha);
        }
      };

      /* =========================================================================
         5. CALYX INTERACTIVE APPLICATION
         ========================================================================= */
      class CalyxApp {
        constructor() {
          // Core Viewport Elements
          this.appEl = document.getElementById('ftApp');
          this.canvas = document.getElementById('ftCanvas');
          this.ctx = this.canvas.getContext('2d');
          this.proxy = document.getElementById('ftProxy');
          this.emptyEl = document.getElementById('ftEmpty');
          this.toastEl = document.getElementById('ftToast');

          // Top-Right Secret Vault, Profile & Quotes Elements
          this.vaultBtn = document.getElementById('ftVaultBtn');
          this.vaultIcon = document.getElementById('ftVaultIcon');
          this.vaultPop = document.getElementById('ftVaultPop');
          this.vaultBadge = document.getElementById('ftVaultBadge');
          this.lock1El = document.getElementById('ftLock1');
          this.key1El = document.getElementById('ftKey1');
          this.try1Btn = document.getElementById('ftTry1');
          this.msg1El = document.getElementById('ftMsg1');
          this.lock2El = document.getElementById('ftLock2');
          this.lock2Icon = document.getElementById('ftLock2Icon');
          this.lock2Row = document.getElementById('ftLock2Row');
          this.key2El = document.getElementById('ftKey2');
          this.try2Btn = document.getElementById('ftTry2');
          this.msg2El = document.getElementById('ftMsg2');

          this.profileBtn = document.getElementById('ftProfileBtn');
          this.profilePop = document.getElementById('ftProfilePop');
          this.teaBtn = document.getElementById('ftTeaBtn');
          this.teaDrawer = document.getElementById('ftTeaDrawer');
          this.teaIntroEl = document.getElementById('ftTeaIntro');
          this.teaNamesEl = document.getElementById('ftTeaNames');
          this.quoteTextEl = document.getElementById('ftQuoteText');
          this.quoteRefreshBtn = document.getElementById('ftQuoteRefresh');

          // Live Total Views Counter Elements
          this.viewsPill = document.getElementById('ftViewsPill');
          this.viewsNumEl = document.getElementById('ftViewsNum');
          this.viewsLabelEl = document.getElementById('ftViewsLabel');
          this.viewsDeltaEl = document.getElementById('ftViewsDelta');
          this.viewCount = 0;
          this.viewSource = 'global';

          // Bottom Dock & Floating Popover Elements
          this.bouquetPop = document.getElementById('ftBouquetPop');
          this.fontPop = document.getElementById('ftFontPop');
          this.videoPop = document.getElementById('ftVideoPop');
          this.speciesBar = document.getElementById('ftSpeciesBar');
          this.colorBar = document.getElementById('ftColorBar');
          this.themeBar = document.getElementById('ftThemeBar');

          this.fontBtn = document.getElementById('ftFontBtn');
          this.gustBtn = document.getElementById('ftGustBtn');
          this.regrowBtn = document.getElementById('ftRegrowBtn');
          this.clearBtn = document.getElementById('ftClearBtn');
          this.shareBtn = document.getElementById('ftShareBtn');
          this.pngBtn = document.getElementById('ftPngBtn');
          this.svgBtn = document.getElementById('ftSvgBtn');
          this.videoBtn = document.getElementById('ftVideoBtn');
          this.themeMetaEl = document.getElementById('ftThemeMeta');

          // Botanical & UI State
          this.themeIndex = 0; // Warm Parchment default
          this.fontIndex = 0; // Editorial (Playfair Display Bold)
          this.speciesMode = 'bouquet';
          this.bouquetSelection = new Set(SPECIES.map(s => s.id));
          this.useThemeFlowerColors = false;
          this.speciesColorPrefs = {
            rose: 'mix',
            lotus: 'mix',
            tulip: 'mix',
            spiderlily: 'mix',
            sunflower: 'mix',
            sakura: 'mix'
          };

          // Popover & Vault State
          this.openPopover = null; // 'bouquet' | 'font' | 'video' | 'profile' | 'vault' | null
          this.teaExpanded = false;
          this.teaTimers = [];
          this.lock1Tries = 0;
          this.lock2Unlocked = false;
          this.quoteIndex = -1;

          // Video Export Studio Settings
          this.videoSettings = {
            resId: '1080p',
            fps: 60,
            duration: 6
          };
          this.isRecording = false;
          this.videoMime = typeof MediaRecorder !== 'undefined'
            ? [
                'video/mp4;codecs=avc1.640033',
                'video/mp4;codecs=avc1.64002A',
                'video/mp4;codecs=avc1.42E01E',
                'video/mp4',
                'video/webm;codecs=vp9',
                'video/webm;codecs=vp8',
                'video/webm'
              ].find(m => {
                try { return MediaRecorder.isTypeSupported(m); } catch (e) { return false; }
              }) || null
            : null;

          // Letters, Layout & Smooth Physics State
          this.SENT = String.fromCharCode(0x200b);
          this.letters = [];
          this.uid = 1;
          this.widthCache = {};
          this.W = window.innerWidth;
          this.H = window.innerHeight;
          this.dpr = Math.min(2, window.devicePixelRatio || 1);
          this.fontSizeCur = 120;
          this.fontSizeTarget = 120;
          this.caretX = this.W * 0.5;
          this.caretY = this.H * 0.5;
          this.caretTx = this.W * 0.5;
          this.caretTy = this.H * 0.5;
          this.wrapped = false;
          this.bootTime = performance.now();
          this.lastKeyTime = 0;
          this.lastFrameTime = performance.now();

          // Cursor Spring & Velocity Tracking
          this.pointer = { x: null, y: null, vx: 0, vy: 0, lastX: null, lastY: null, lastT: 0 };
          this.touchDevice = !!(window.matchMedia && matchMedia('(pointer: coarse)').matches);
          this.lastPointerType = 'mouse';
          this.composing = false;
          this.proxyVal = this.SENT;

          // Slow Rolling Wind Gusts, Pollen & Autonomous Butterflies
          this.gusts = [];
          this.nextAutoGustAt = performance.now() + 7500;
          this.pollen = [];
          this.butterflies = [];
          this.livePerches = [];
          this.nextButterflyAt = performance.now() + 3600;

          // Intro Demo & Shared Link Playback
          this.demoTimers = [];
          this.demoActive = false;

          this.init();
        }

        init() {
          if (this.proxy) this.proxy.value = this.SENT;

          // Apply any URL share parameters before rendering UI
          const sharedPhrase = this.parseShareParams();

          this.buildControls();
          this.applyTheme(this.themeIndex, true);
          this.showRandomQuote();
          this.initViewCounter();
          this.resize();
          this.seedAmbientPollen();
          this.bindEvents();

          // Re-measure font widths once Google Fonts finish loading
          if (document.fonts && document.fonts.ready) {
            document.fonts.ready.then(() => {
              this.widthCache = {};
              this.layoutLetters(false);
            }).catch(() => {});
          }

          this.startLoop();

          // Run shared living bloom or 3-phase hero intro
          if (sharedPhrase) {
            this.playSharedPhrase(sharedPhrase);
          } else {
            this.startHeroIntro();
          }

          if (!this.touchDevice && this.proxy) {
            setTimeout(() => this.focusTypingProxy(), 120);
          }
        }

        /* =====================================================================
           A. QUOTES, SECRET VAULT & CREATOR PROFILE DEDICATION
           ===================================================================== */
        showRandomQuote(forceDifferent = false) {
          if (!INSPIRATION_QUOTES.length) return;
          let next = Math.floor(Math.random() * INSPIRATION_QUOTES.length);
          if (forceDifferent && INSPIRATION_QUOTES.length > 1 && next === this.quoteIndex) {
            next = (this.quoteIndex + 1 + Math.floor(Math.random() * (INSPIRATION_QUOTES.length - 1))) % INSPIRATION_QUOTES.length;
          }
          this.quoteIndex = next;
          if (this.quoteTextEl) {
            this.quoteTextEl.style.opacity = '0';
            setTimeout(() => {
              this.quoteTextEl.textContent = `“${INSPIRATION_QUOTES[this.quoteIndex]}”`;
              this.quoteTextEl.style.opacity = '0.92';
            }, 130);
          }
        }

        // Safe storage helpers (prevents errors in strict sandboxed iframes)
        safeGetStorage(key) {
          try { return window.localStorage.getItem(key); } catch (e) { return null; }
        }

        safeSetStorage(key, value) {
          try { window.localStorage.setItem(key, String(value)); } catch (e) {}
        }

        formatViewCount(n) {
          const val = Math.max(0, Math.floor(Number(n) || 0));
          return val.toLocaleString('en-US');
        }

        animateViewCount(fromVal, toVal) {
          const start = Math.max(0, Math.floor(fromVal || 0));
          const end = Math.max(1, Math.floor(toVal || 1));
          const dur = 680;
          const t0 = performance.now();

          if (this.viewsLabelEl) {
            this.viewsLabelEl.textContent = end === 1 ? 'view' : 'views';
          }

          const tick = now => {
            const u = clamp((now - t0) / dur, 0, 1);
            const cur = Math.round(start + (end - start) * easeOutCubic(u));
            if (this.viewsNumEl) this.viewsNumEl.textContent = this.formatViewCount(cur);
            if (u < 1) {
              requestAnimationFrame(tick);
            } else if (this.viewsDeltaEl) {
              this.viewsDeltaEl.classList.add('is-pop');
              setTimeout(() => {
                if (this.viewsDeltaEl) this.viewsDeltaEl.classList.remove('is-pop');
              }, 2400);
            }
          };
          requestAnimationFrame(tick);
        }

        // Increments total views by +1 on every page load/refresh via global CounterAPI with local fallback
        async initViewCounter() {
          const cachedGlobal = parseInt(this.safeGetStorage(VIEW_COUNTER_CONFIG.cacheKey) || '0', 10) || 0;
          const localSaved = parseInt(this.safeGetStorage(VIEW_COUNTER_CONFIG.localKey) || '0', 10) || 0;
          const startDisplay = Math.max(cachedGlobal, localSaved);

          if (startDisplay > 0 && this.viewsNumEl) {
            this.viewsNumEl.textContent = this.formatViewCount(startDisplay);
          }

          let countedGlobally = false;
          try {
            const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
            const timer = ctrl ? setTimeout(() => ctrl.abort(), VIEW_COUNTER_CONFIG.timeoutMs) : null;
            const res = await fetch(VIEW_COUNTER_CONFIG.endpoint, {
              method: 'GET',
              cache: 'no-store',
              signal: ctrl ? ctrl.signal : undefined
            });
            if (timer) clearTimeout(timer);

            if (res.ok) {
              const data = await res.json();
              const nextCount = typeof data.count === 'number' ? data.count : parseInt(data.count, 10);
              if (Number.isFinite(nextCount) && nextCount > 0) {
                countedGlobally = true;
                this.viewSource = 'global';
                this.viewCount = nextCount;
                this.safeSetStorage(VIEW_COUNTER_CONFIG.cacheKey, nextCount);
                this.animateViewCount(Math.max(0, nextCount - Math.min(nextCount, 12)), nextCount);
              }
            }
          } catch (e) {
            // Fall through smoothly to local persistent counter when offline or in restricted previews
          }

          if (!countedGlobally) {
            this.viewSource = 'local';
            const nextLocal = Math.max(cachedGlobal, localSaved) + 1;
            this.viewCount = nextLocal;
            this.safeSetStorage(VIEW_COUNTER_CONFIG.localKey, nextLocal);
            this.animateViewCount(Math.max(0, nextLocal - 1), nextLocal);
          }
        }

        triggerLock1() {
          const val = (this.key1El.value || '').trim();
          this.lock1El.classList.remove('is-shake');
          void this.lock1El.offsetWidth;
          this.lock1El.classList.add('is-shake');
          const msg = !val
            ? 'Type a name to try the key.'
            : LOCK1_REJECTS[this.lock1Tries % LOCK1_REJECTS.length];
          if (val) this.lock1Tries++;
          this.msg1El.textContent = msg;
          this.msg1El.className = 'ft-lock-msg is-error';
          this.key1El.select();
        }

        triggerLock2() {
          if (this.lock2Unlocked) return;
          const raw = (this.key2El.value || '').trim();
          if (verifyVaultKey(raw)) {
            const label = raw.charAt(0).toUpperCase() + raw.slice(1).toLowerCase();
            this.lock2Unlocked = true;
            this.lock2El.classList.remove('is-shake');
            this.lock2El.classList.add('is-unlocked');
            this.lock2Row.style.display = 'none';
            this.msg2El.textContent = `Unlocked! ${label} supremacy confirmed.`;
            this.msg2El.className = 'ft-lock-msg is-ok';

            // Update card lock icon to glowing green checkmark
            this.lock2Icon.innerHTML = `<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>`;

            // Update top bar vault button to glowing green unlocked check-lock
            this.vaultBtn.classList.add('is-unlocked');
            this.vaultIcon.innerHTML = `<rect x="3" y="11" width="18" height="11" rx="3"></rect><path d="M7 11V7a5 5 0 0 1 9.9-1"></path><polyline points="9.5 16.5 11.5 18.5 15 15"></polyline>`;
            this.vaultBadge.textContent = '1 / 2 unlocked';
            this.vaultBadge.classList.add('is-unlocked');

            // Celebratory breeze + pollen burst
            this.triggerGust(performance.now(), 0.72);
            this.burstPollen(this.W * 0.5, this.H * 0.45, 24);
            this.showToast(`Vault unlocked · ${label} supremacy confirmed`);
          } else {
            this.lock2El.classList.remove('is-shake');
            void this.lock2El.offsetWidth;
            this.lock2El.classList.add('is-shake');
            this.msg2El.textContent = !raw ? 'Enter the delicious secret key.' : 'Nope! Think royal rice & spices…';
            this.msg2El.className = 'ft-lock-msg is-error';
            this.key2El.select();
          }
        }

        clearTeaTimers() {
          for (const t of this.teaTimers) clearTimeout(t);
          this.teaTimers = [];
        }

        toggleTeaReveal() {
          this.teaExpanded = !this.teaExpanded;
          this.clearTeaTimers();
          if (!this.teaExpanded) {
            this.teaDrawer.classList.remove('is-expanded');
            return;
          }
          this.teaDrawer.classList.add('is-expanded');
          this.teaIntroEl.textContent = '';
          this.teaNamesEl.innerHTML = '';

          // Smooth sequential typewriter animation for intro + 4 dedication names
          let delay = 180;
          const introText = TEA_DEDICATION.intro;
          for (let i = 1; i <= introText.length; i++) {
            const snap = introText.slice(0, i);
            this.teaTimers.push(setTimeout(() => {
              this.teaIntroEl.innerHTML = `${snap}<span class="ft-tea-cursor"></span>`;
            }, delay));
            delay += 34;
          }

          this.teaTimers.push(setTimeout(() => {
            this.teaIntroEl.textContent = introText;
          }, delay + 140));
          delay += 260;

          TEA_DEDICATION.names.forEach((name, idx) => {
            const lineEl = document.createElement('div');
            this.teaTimers.push(setTimeout(() => {
              this.teaNamesEl.appendChild(lineEl);
            }, delay));

            for (let c = 1; c <= name.length; c++) {
              const part = name.slice(0, c);
              const isLastCharOfAll = idx === TEA_DEDICATION.names.length - 1 && c === name.length;
              this.teaTimers.push(setTimeout(() => {
                lineEl.innerHTML = isLastCharOfAll
                  ? `${part}<span class="ft-tea-cursor"></span>`
                  : `${part}<span class="ft-tea-cursor"></span>`;
              }, delay));
              delay += 68;
            }
            if (idx < TEA_DEDICATION.names.length - 1) {
              this.teaTimers.push(setTimeout(() => {
                lineEl.textContent = name;
              }, delay + 90));
              delay += 210;
            }
          });
        }

        /* =====================================================================
           B. SHAREABLE LIVING BLOOM LINKS & 3-PHASE HERO INTRO
           ===================================================================== */
        parseShareParams() {
          try {
            const params = new URLSearchParams(window.location.search);
            const th = params.get('theme');
            if (th) {
              const idx = THEMES.findIndex(t => t.id === th);
              if (idx >= 0) this.themeIndex = idx;
            }
            const ft = params.get('font');
            if (ft) {
              const idx = FONT_MOODS.findIndex(f => f.id === ft);
              if (idx >= 0) this.fontIndex = idx;
            }
            const mode = params.get('mode');
            if (mode === 'bouquet' || SPECIES_MAP[mode]) {
              this.speciesMode = mode;
            }
            const mix = params.get('mix');
            if (mix) {
              const list = mix.split(',').filter(id => SPECIES_MAP[id]);
              if (list.length) this.bouquetSelection = new Set(list);
            }
            const col = params.get('col');
            if (col === 'theme') {
              this.useThemeFlowerColors = true;
            } else if (col && this.speciesMode !== 'bouquet') {
              this.speciesColorPrefs[this.speciesMode] = col;
            }
            const phrase = params.get('text');
            return phrase ? phrase.slice(0, 60) : null;
          } catch (e) {
            return null;
          }
        }

        copyShareLink() {
          const phrase = this.activePhrase();
          if (!phrase) {
            this.showToast('Type a word first to share a living bloom');
            return;
          }
          if (!/^https?:$/i.test(window.location.protocol)) {
            this.showToast('Deploy on Vercel or GitHub Pages to generate live share links');
            return;
          }
          try {
            const url = new URL(window.location.href);
            url.search = '';
            url.searchParams.set('text', phrase);
            url.searchParams.set('theme', this.currentTheme().id);
            url.searchParams.set('mode', this.speciesMode);
            url.searchParams.set('font', this.currentFont().id);
            if (this.speciesMode === 'bouquet') {
              if (this.bouquetSelection.size < SPECIES.length) {
                url.searchParams.set('mix', [...this.bouquetSelection].join(','));
              }
              if (this.useThemeFlowerColors) url.searchParams.set('col', 'theme');
            } else {
              const pref = this.speciesColorPrefs[this.speciesMode] || 'mix';
              if (this.useThemeFlowerColors) url.searchParams.set('col', 'theme');
              else if (pref !== 'mix') url.searchParams.set('col', pref);
            }

            const str = url.toString();
            const copyFallback = () => {
              const ta = document.createElement('textarea');
              ta.value = str;
              ta.style.position = 'fixed';
              ta.style.left = '-9999px';
              document.body.appendChild(ta);
              ta.select();
              try { document.execCommand('copy'); } catch (e) {}
              ta.remove();
            };

            if (navigator.clipboard && navigator.clipboard.writeText) {
              navigator.clipboard.writeText(str).catch(copyFallback);
            } else {
              copyFallback();
            }
            this.showToast('Living bloom link copied!');
          } catch (e) {
            this.showToast('Could not copy share link');
          }
        }

        stopDemo(clearCanvas = false) {
          if (!this.demoActive) return;
          this.demoActive = false;
          for (const t of this.demoTimers) clearTimeout(t);
          this.demoTimers = [];
          if (clearCanvas) {
            this.letters = [];
            this.layoutLetters(true);
            this.updateEmptyState();
          }
        }

        // 3-phase hero intro: type "bloom" -> erase -> type "love" -> erase -> blank canvas
        startHeroIntro() {
          this.stopDemo(true);
          this.demoActive = true;
          let t = 420;

          const scheduleWord = (word, withGust) => {
            for (let i = 0; i < word.length; i++) {
              const ch = word[i];
              this.demoTimers.push(setTimeout(() => {
                if (!this.demoActive) return;
                this.addChar(ch, performance.now());
              }, t));
              t += 155 + Math.floor(Math.random() * 55);
            }
            if (withGust) {
              this.demoTimers.push(setTimeout(() => {
                if (!this.demoActive) return;
                this.triggerGust(performance.now(), 0.72);
                this.spawnButterfly();
              }, t + 340));
            }
            // Hold to admire bloom
            t += 1750;
            // Smoothly wither letter by letter
            for (let i = 0; i < word.length; i++) {
              this.demoTimers.push(setTimeout(() => {
                if (!this.demoActive) return;
                this.witherLast(performance.now());
              }, t));
              t += 105;
            }
            t += 580;
          };

          scheduleWord('bloom', false);
          scheduleWord('love', true);

          this.demoTimers.push(setTimeout(() => {
            if (!this.demoActive) return;
            this.demoActive = false;
            this.letters = [];
            this.layoutLetters(true);
            this.updateEmptyState();
          }, t));
        }

        playSharedPhrase(phrase) {
          this.stopDemo(true);
          this.demoActive = true;
          let t = 380;
          for (const ch of phrase) {
            this.demoTimers.push(setTimeout(() => {
              if (!this.demoActive) return;
              this.addChar(ch, performance.now());
            }, t));
            t += ch === ' ' ? 170 : 120;
          }
          this.demoTimers.push(setTimeout(() => {
            if (!this.demoActive) return;
            this.demoActive = false;
            this.triggerGust(performance.now(), 0.65);
            this.spawnButterfly();
          }, t + 450));
        }

        /* =====================================================================
           C. UI CONSTRUCTION, POPOVERS & THEME APPLICATION
           ===================================================================== */
        currentTheme() {
          return THEMES[this.themeIndex] || THEMES[0];
        }

        currentFont() {
          return FONT_MOODS[this.fontIndex] || FONT_MOODS[0];
        }

        buildControls() {
          // 1. Species Pills (Bouquet + 6 Natural Species)
          this.speciesBar.innerHTML = '';
          const modeItems = [{ id: 'bouquet', label: 'Bouquet' }, ...SPECIES.map(s => ({ id: s.id, label: s.label }))];
          this.speciesBtns = modeItems.map(item => {
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'ft-mode-pill' + (this.speciesMode === item.id ? ' is-active' : '');
            btn.textContent = item.label;
            btn.dataset.species = item.id;
            btn.addEventListener('click', e => {
              e.stopPropagation();
              if (item.id === 'bouquet' && this.speciesMode === 'bouquet') {
                this.togglePopover('bouquet');
              } else {
                this.selectSpecies(item.id);
              }
            });
            this.speciesBar.appendChild(btn);
            return btn;
          });

          // 2. Theme Swatches (9 Curated Themes)
          this.themeBar.innerHTML = '';
          this.themeBtns = THEMES.map((th, idx) => {
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'ft-swatch' + (this.themeIndex === idx ? ' is-active' : '');
            btn.title = th.name;
            btn.setAttribute('aria-label', th.name);
            btn.style.background = th.bg;

            const dot = document.createElement('span');
            dot.className = 'ft-swatch-dot';
            dot.style.background = th.flower;
            btn.appendChild(dot);

            btn.addEventListener('click', e => {
              e.stopPropagation();
              this.applyTheme(idx, false);
              this.refocusIfDesktop();
            });
            this.themeBar.appendChild(btn);
            return btn;
          });

          this.renderColorBar();
          this.renderBouquetPopover();
          this.renderFontPopover();
          this.renderVideoPopover();
        }

        renderColorBar() {
          this.colorBar.innerHTML = '';
          if (this.speciesMode === 'bouquet') {
            const toggleBtn = document.createElement('button');
            toggleBtn.type = 'button';
            toggleBtn.className = 'ft-color-badge';
            toggleBtn.title = 'Switch between authentic natural flower colors and theme palette colors';
            toggleBtn.innerHTML = this.useThemeFlowerColors
              ? `<span class="ft-swatch-dot" style="background:${this.currentTheme().flower}"></span><span>Theme Palette</span>`
              : `<span class="ft-rainbow-dot"></span><span>Natural Colors</span>`;
            toggleBtn.addEventListener('click', e => {
              e.stopPropagation();
              this.useThemeFlowerColors = !this.useThemeFlowerColors;
              this.renderColorBar();
              this.showToast(this.useThemeFlowerColors ? 'Flower colors · Theme Palette' : 'Flower colors · Natural');
              this.refocusIfDesktop();
            });
            this.colorBar.appendChild(toggleBtn);

            const pickBtn = document.createElement('button');
            pickBtn.type = 'button';
            pickBtn.className = 'ft-pick-btn';
            pickBtn.textContent = `Pick (${this.bouquetSelection.size}/${SPECIES.length})`;
            pickBtn.title = 'Choose which flowers bloom in your Bouquet';
            pickBtn.addEventListener('click', e => {
              e.stopPropagation();
              this.togglePopover('bouquet');
            });
            this.colorBar.appendChild(pickBtn);
            return;
          }

          // Single-species natural color swatches + Theme Tint
          const sp = SPECIES_MAP[this.speciesMode];
          if (!sp) return;
          const activePref = this.useThemeFlowerColors ? 'theme' : (this.speciesColorPrefs[sp.id] || 'mix');

          // Natural Mix swatch
          const mixBtn = document.createElement('button');
          mixBtn.type = 'button';
          mixBtn.className = 'ft-swatch' + (activePref === 'mix' ? ' is-active' : '');
          mixBtn.title = `${sp.label} — Natural Mix`;
          mixBtn.innerHTML = `<span class="ft-swatch-mix"></span>`;
          mixBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.selectFlowerColor(sp.id, 'mix');
          });
          this.colorBar.appendChild(mixBtn);

          // Each authentic real-world color
          for (const col of sp.colors) {
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'ft-swatch' + (activePref === col.id ? ' is-active' : '');
            btn.title = `${sp.label} — ${col.name}`;
            btn.style.background = col.primary;
            btn.innerHTML = `<span class="ft-swatch-dot" style="background:${col.accent};width:7px;height:7px"></span>`;
            btn.addEventListener('click', e => {
              e.stopPropagation();
              this.selectFlowerColor(sp.id, col.id);
            });
            this.colorBar.appendChild(btn);
          }

          // Theme Tint swatch
          const thBtn = document.createElement('button');
          thBtn.type = 'button';
          thBtn.className = 'ft-swatch' + (activePref === 'theme' ? ' is-active' : '');
          thBtn.title = 'Match Active Theme Palette';
          thBtn.style.background = this.currentTheme().bg;
          thBtn.innerHTML = `<span class="ft-swatch-dot" style="background:${this.currentTheme().flower}"></span>`;
          thBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.useThemeFlowerColors = true;
            this.renderColorBar();
            this.showToast(`${sp.label} · Theme Palette`);
            this.refocusIfDesktop();
          });
          this.colorBar.appendChild(thBtn);
        }

        renderBouquetPopover() {
          const allSelected = this.bouquetSelection.size === SPECIES.length;
          this.bouquetPop.innerHTML = `
            <div class="ft-pop-head">
              <span class="ft-pop-title">Bouquet Flowers · ${this.bouquetSelection.size} Selected</span>
              <button type="button" class="ft-pop-mini-btn" id="ftSelectAllFlowers">${allSelected ? 'All Active' : 'Select All'}</button>
            </div>
            <div class="ft-bouquet-grid" id="ftBouquetGrid"></div>
          `;

          const grid = this.bouquetPop.querySelector('#ftBouquetGrid');
          for (const sp of SPECIES) {
            const isOn = this.bouquetSelection.has(sp.id);
            const chip = document.createElement('button');
            chip.type = 'button';
            chip.className = 'ft-flower-chip' + (isOn ? ' is-on' : '');
            chip.innerHTML = `
              <span class="ft-chip-left">
                <span class="ft-chip-dot" style="background:${sp.dot}"></span>
                <span>${sp.label}</span>
              </span>
              <span>${isOn ? '✓' : '+'}</span>
            `;
            chip.addEventListener('click', e => {
              e.stopPropagation();
              this.toggleBouquetSpecies(sp.id);
            });
            grid.appendChild(chip);
          }

          const allBtn = this.bouquetPop.querySelector('#ftSelectAllFlowers');
          allBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.bouquetSelection = new Set(SPECIES.map(s => s.id));
            this.morphActiveBlooms(true);
            this.renderColorBar();
            this.renderBouquetPopover();
            this.showToast('Bouquet · All 6 flowers active');
          });
        }

        renderFontPopover() {
          this.fontPop.innerHTML = `
            <div class="ft-pop-head">
              <span class="ft-pop-title">Display Typography</span>
              <span class="ft-pop-title">${this.currentFont().name}</span>
            </div>
            <div class="ft-font-grid" id="ftFontGrid"></div>
          `;
          const grid = this.fontPop.querySelector('#ftFontGrid');
          FONT_MOODS.forEach((fm, idx) => {
            const card = document.createElement('button');
            card.type = 'button';
            card.className = 'ft-font-card' + (this.fontIndex === idx ? ' is-active' : '');
            card.innerHTML = `
              <span class="ft-font-sample" style="font-family:${fm.family};font-weight:${fm.weight};font-style:${fm.style}">Bloom</span>
              <span class="ft-font-meta">${fm.label} · ${fm.name}</span>
            `;
            card.addEventListener('click', e => {
              e.stopPropagation();
              this.selectFont(idx);
            });
            grid.appendChild(card);
          });
        }

        renderVideoPopover() {
          const preset = VIDEO_PRESETS.find(p => p.id === this.videoSettings.resId) || VIDEO_PRESETS[0];
          const dims = this.computeExportDimensions(preset.maxDim);
          const ext = this.videoMime && this.videoMime.includes('mp4') ? 'MP4' : 'WebM';

          this.videoPop.innerHTML = `
            <div class="ft-pop-head">
              <span class="ft-pop-title">Video Recording Studio · Max 4K UHD @ 60fps</span>
              <span class="ft-pop-title">${ext}</span>
            </div>
            <div class="ft-video-grid">
              <div class="ft-video-row">
                <div class="ft-video-label"><span>Resolution</span><span>${dims.w} × ${dims.h} px</span></div>
                <div class="ft-video-pills" id="ftResPills"></div>
              </div>
              <div class="ft-video-row">
                <div class="ft-video-label"><span>Frame Rate</span><span>${this.videoSettings.fps} fps</span></div>
                <div class="ft-video-pills" id="ftFpsPills"></div>
              </div>
              <div class="ft-video-row">
                <div class="ft-video-label"><span>Clip Duration (3s – 20s)</span><span>${this.videoSettings.duration}s</span></div>
                <input type="range" min="3" max="20" step="1" value="${this.videoSettings.duration}" class="ft-range" id="ftDurRange">
                <div class="ft-video-pills" id="ftDurPills"></div>
              </div>
              <div class="ft-video-spec">
                <span>Output: ${dims.w}×${dims.h} · ${this.videoSettings.fps}fps</span>
                <span>Bitrate: ${Math.round(preset.bps / 1_000_000)} Mbps</span>
              </div>
              <button type="button" class="ft-video-go" id="ftStartRecBtn" ${this.isRecording || !this.videoMime ? 'disabled' : ''}>
                ${!this.videoMime ? 'Recording unsupported in this browser' : this.isRecording ? 'Recording…' : `Record ${this.videoSettings.duration}s ${preset.label} ${ext}`}
              </button>
            </div>
          `;

          const resWrap = this.videoPop.querySelector('#ftResPills');
          for (const p of VIDEO_PRESETS) {
            const b = document.createElement('button');
            b.type = 'button';
            b.className = 'ft-video-pill' + (this.videoSettings.resId === p.id ? ' is-active' : '');
            b.textContent = p.label;
            b.addEventListener('click', e => {
              e.stopPropagation();
              this.videoSettings.resId = p.id;
              this.renderVideoPopover();
            });
            resWrap.appendChild(b);
          }

          const fpsWrap = this.videoPop.querySelector('#ftFpsPills');
          for (const fps of [30, 60]) {
            const b = document.createElement('button');
            b.type = 'button';
            b.className = 'ft-video-pill' + (this.videoSettings.fps === fps ? ' is-active' : '');
            b.textContent = `${fps} fps`;
            b.addEventListener('click', e => {
              e.stopPropagation();
              this.videoSettings.fps = fps;
              this.renderVideoPopover();
            });
            fpsWrap.appendChild(b);
          }

          const durRange = this.videoPop.querySelector('#ftDurRange');
          durRange.addEventListener('input', e => {
            this.videoSettings.duration = parseInt(e.target.value, 10) || 6;
            this.renderVideoPopover();
          });

          const durWrap = this.videoPop.querySelector('#ftDurPills');
          for (const sec of [3, 6, 10, 15, 20]) {
            const b = document.createElement('button');
            b.type = 'button';
            b.className = 'ft-video-pill' + (this.videoSettings.duration === sec ? ' is-active' : '');
            b.textContent = `${sec}s`;
            b.addEventListener('click', e => {
              e.stopPropagation();
              this.videoSettings.duration = sec;
              this.renderVideoPopover();
            });
            durWrap.appendChild(b);
          }

          const startBtn = this.videoPop.querySelector('#ftStartRecBtn');
          startBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.exportVideo();
          });
        }

        togglePopover(name) {
          const next = this.openPopover === name ? null : name;
          this.closeAllPopovers();
          this.openPopover = next;
          if (!next) return;

          if (next === 'bouquet') {
            this.renderBouquetPopover();
            this.bouquetPop.classList.add('is-open');
          } else if (next === 'font') {
            this.renderFontPopover();
            this.fontPop.classList.add('is-open');
            this.fontBtn.classList.add('is-active');
          } else if (next === 'video') {
            this.renderVideoPopover();
            this.videoPop.classList.add('is-open');
            this.videoBtn.classList.add('is-active');
          } else if (next === 'profile') {
            this.profilePop.classList.add('is-open');
            this.profileBtn.setAttribute('aria-expanded', 'true');
          } else if (next === 'vault') {
            this.vaultPop.classList.add('is-open');
            this.vaultBtn.classList.add('is-active');
            this.vaultBtn.setAttribute('aria-expanded', 'true');
          }
        }

        closeAllPopovers() {
          this.openPopover = null;
          this.bouquetPop.classList.remove('is-open');
          this.fontPop.classList.remove('is-open');
          this.videoPop.classList.remove('is-open');
          this.profilePop.classList.remove('is-open');
          this.vaultPop.classList.remove('is-open');
          this.fontBtn.classList.remove('is-active');
          this.videoBtn.classList.remove('is-active');
          this.vaultBtn.classList.remove('is-active');
          this.profileBtn.setAttribute('aria-expanded', 'false');
          this.vaultBtn.setAttribute('aria-expanded', 'false');
        }

        applyTheme(index, silent = false) {
          this.themeIndex = clamp(index, 0, THEMES.length - 1);
          const th = this.currentTheme();
          const root = document.documentElement.style;
          const isLight = th.light;

          root.setProperty('--ft-bg', th.bg);
          root.setProperty('--ft-ink', th.ink);
          if (this.themeMetaEl) this.themeMetaEl.setAttribute('content', th.bg);
          root.setProperty('--ft-muted', rgbaStr(th.ink, isLight ? 0.56 : 0.62));
          root.setProperty('--ft-accent', th.flower);
          root.setProperty('--ft-stem', th.stem);
          root.setProperty('--ft-active-bg', th.ink);
          root.setProperty('--ft-active-fg', th.bg);

          if (th.id === 'vermilion-pop') {
            root.setProperty('--ft-glass-bg', 'rgba(255, 241, 224, 0.24)');
            root.setProperty('--ft-glass-grad', 'linear-gradient(135deg, rgba(255, 241, 224, 0.36), rgba(255, 241, 224, 0.14))');
            root.setProperty('--ft-glass-capsule', 'rgba(0, 0, 0, 0.08)');
            root.setProperty('--ft-glass-border', 'rgba(0, 0, 0, 0.18)');
            root.setProperty('--ft-glass-highlight', 'rgba(255, 241, 224, 0.55)');
            root.setProperty('--ft-glass-shadow', '0 18px 44px rgba(0, 0, 0, 0.16), inset 0 1px 0 rgba(255, 241, 224, 0.45)');
            root.setProperty('--ft-btn-hover', 'rgba(0, 0, 0, 0.11)');
            root.setProperty('--ft-pop-bg', 'rgba(255, 232, 214, 0.88)');
          } else if (isLight) {
            root.setProperty('--ft-glass-bg', 'rgba(255, 255, 255, 0.52)');
            root.setProperty('--ft-glass-grad', 'linear-gradient(135deg, rgba(255, 255, 255, 0.72), rgba(255, 255, 255, 0.30))');
            root.setProperty('--ft-glass-capsule', 'rgba(17, 17, 17, 0.045)');
            root.setProperty('--ft-glass-border', 'rgba(17, 17, 17, 0.12)');
            root.setProperty('--ft-glass-highlight', 'rgba(255, 255, 255, 0.80)');
            root.setProperty('--ft-glass-shadow', '0 18px 46px rgba(17, 17, 17, 0.10), inset 0 1px 0 rgba(255, 255, 255, 0.76)');
            root.setProperty('--ft-btn-hover', 'rgba(17, 17, 17, 0.08)');
            root.setProperty('--ft-pop-bg', 'rgba(255, 253, 248, 0.82)');
          } else {
            root.setProperty('--ft-glass-bg', 'rgba(20, 22, 30, 0.54)');
            root.setProperty('--ft-glass-grad', 'linear-gradient(135deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.03))');
            root.setProperty('--ft-glass-capsule', 'rgba(255, 255, 255, 0.06)');
            root.setProperty('--ft-glass-border', 'rgba(255, 255, 255, 0.14)');
            root.setProperty('--ft-glass-highlight', 'rgba(255, 255, 255, 0.22)');
            root.setProperty('--ft-glass-shadow', '0 22px 54px rgba(0, 0, 0, 0.42), inset 0 1px 0 rgba(255, 255, 255, 0.16)');
            root.setProperty('--ft-btn-hover', 'rgba(255, 255, 255, 0.11)');
            root.setProperty('--ft-pop-bg', 'rgba(16, 18, 26, 0.82)');
          }

          if (this.themeBtns) {
            this.themeBtns.forEach((b, i) => b.classList.toggle('is-active', i === this.themeIndex));
          }
          this.renderColorBar();
          if (!silent) this.showToast(`Theme · ${th.name}`);
        }

        selectSpecies(id) {
          const switchedToBouquet = id === 'bouquet' && this.speciesMode !== 'bouquet';
          this.speciesMode = id;
          this.speciesBtns.forEach(b => b.classList.toggle('is-active', b.dataset.species === id));
          if (id !== 'bouquet' && this.openPopover === 'bouquet') {
            this.closeAllPopovers();
          }
          this.morphActiveBlooms(switchedToBouquet);
          this.renderColorBar();
          const label = id === 'bouquet' ? `Bouquet (${this.bouquetSelection.size} flowers)` : SPECIES_MAP[id].label;
          this.showToast(label);
          this.refocusIfDesktop();
        }

        selectFlowerColor(speciesId, colorId) {
          this.useThemeFlowerColors = false;
          this.speciesColorPrefs[speciesId] = colorId;
          this.morphActiveBlooms();
          this.renderColorBar();
          const sp = SPECIES_MAP[speciesId];
          const cName = colorId === 'mix' ? 'Natural Mix' : (sp.colors.find(c => c.id === colorId)?.name || colorId);
          this.showToast(`${sp.label} · ${cName}`);
          this.refocusIfDesktop();
        }

        toggleBouquetSpecies(id) {
          if (this.bouquetSelection.has(id)) {
            if (this.bouquetSelection.size <= 1) {
              this.showToast('Keep at least 1 flower in your Bouquet');
              return;
            }
            this.bouquetSelection.delete(id);
          } else {
            this.bouquetSelection.add(id);
          }
          this.morphActiveBlooms();
          this.renderColorBar();
          this.renderBouquetPopover();
          this.showToast(`Bouquet · ${this.bouquetSelection.size} ${this.bouquetSelection.size === 1 ? 'flower' : 'flowers'} selected`);
        }

        selectFont(idx) {
          this.fontIndex = clamp(idx, 0, FONT_MOODS.length - 1);
          const fm = this.currentFont();
          this.widthCache = {};
          this.layoutLetters(false);
          this.renderFontPopover();
          this.showToast(`Font · ${fm.label}`);
          if (document.fonts && document.fonts.load) {
            document.fonts.load(`${fm.style} ${fm.weight} 100px ${fm.family}`).then(() => {
              if (this.currentFont().id === fm.id) {
                this.widthCache = {};
                this.layoutLetters(false);
              }
            }).catch(() => {});
          }
          this.refocusIfDesktop();
        }

        showToast(message) {
          this.toastEl.textContent = message;
          this.toastEl.classList.add('is-visible');
          clearTimeout(this._toastTimer);
          this._toastTimer = setTimeout(() => {
            this.toastEl.classList.remove('is-visible');
          }, 2100);
        }

        updateEmptyState() {
          const hasLive = this.letters.some(l => !l.dead && l.ch !== ' ');
          this.emptyEl.classList.toggle('is-hidden', hasLive || this.demoActive);
        }

        /* =====================================================================
           D. INPUT, EVENTS & RESPONSIVE RESIZE
           ===================================================================== */
        isTypingInUI(target) {
          if (!target) return false;
          if (target === this.proxy) return false;
          const tag = target.tagName;
          return tag === 'INPUT' || tag === 'TEXTAREA' || target.isContentEditable;
        }

        focusTypingProxy() {
          if (this.proxy && !this.isTypingInUI(document.activeElement)) {
            try { this.proxy.focus({ preventScroll: true }); } catch (e) {}
          }
        }

        refocusIfDesktop() {
          if (!this.touchDevice && this.lastPointerType === 'mouse' && !this.openPopover) {
            this.focusTypingProxy();
          }
        }

        bindEvents() {
          window.addEventListener('resize', () => this.resize());

          // Keep glass dock visible above mobile virtual keyboards
          if (window.visualViewport) {
            const syncViewport = () => {
              const vv = window.visualViewport;
              document.documentElement.style.setProperty('--ft-vh', `${Math.round(vv.height)}px`);
              document.documentElement.style.setProperty('--ft-vtop', `${Math.round(vv.offsetTop)}px`);
              this.resize();
            };
            window.visualViewport.addEventListener('resize', syncViewport);
            window.visualViewport.addEventListener('scroll', syncViewport);
            syncViewport();
          }

          // Pointer movement & brisk swipe velocity tracking
          window.addEventListener('pointermove', e => {
            const now = performance.now();
            if (this.pointer.lastX != null) {
              const dt = Math.max(8, now - this.pointer.lastT);
              const vx = (e.clientX - this.pointer.lastX) / dt;
              const vy = (e.clientY - this.pointer.lastY) / dt;
              this.pointer.vx = this.pointer.vx * 0.55 + vx * 0.45;
              this.pointer.vy = this.pointer.vy * 0.55 + vy * 0.45;
            }
            this.pointer.x = e.clientX;
            this.pointer.y = e.clientY;
            this.pointer.lastX = e.clientX;
            this.pointer.lastY = e.clientY;
            this.pointer.lastT = now;
          });

          const relaxPointer = () => {
            this.pointer.x = null;
            this.pointer.y = null;
            this.pointer.vx = 0;
            this.pointer.vy = 0;
          };
          document.addEventListener('pointerleave', relaxPointer);
          window.addEventListener('pointerup', e => {
            if (e.pointerType && e.pointerType !== 'mouse') relaxPointer();
          });

          // Canvas click: close popovers, invite butterfly, pollen puff, focus proxy
          this.appEl.addEventListener('pointerdown', e => {
            this.lastPointerType = e.pointerType || 'mouse';
            if (e.target === this.canvas) {
              if (this.openPopover) this.closeAllPopovers();
              this.burstPollen(e.clientX, e.clientY, 10);
              this.spawnButterfly(e.clientX, e.clientY);
              if (this.lastPointerType === 'mouse') this.focusTypingProxy();
            }
          });

          this.appEl.addEventListener('click', e => {
            if (e.target === this.canvas && this.lastPointerType !== 'mouse') {
              this.focusTypingProxy();
            }
          });

          // Keyboard typing handler
          window.addEventListener('keydown', e => {
            if (this.isTypingInUI(e.target)) return;

            if (e.metaKey || e.ctrlKey || e.altKey) {
              if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 's') {
                e.preventDefault();
                e.shiftKey ? this.exportSVG() : this.exportPNG();
              }
              return;
            }

            if (e.key === 'Escape' && this.openPopover) {
              e.preventDefault();
              this.closeAllPopovers();
              return;
            }

            if (e.target && e.target.tagName === 'BUTTON' && (e.key === 'Enter' || e.key === ' ')) return;

            const now = performance.now();
            if (e.key === 'Backspace') {
              e.preventDefault();
              this.markKeydown();
              if (this.demoActive) { this.stopDemo(true); return; }
              this.witherLast(now);
              return;
            }
            if (e.key === 'Enter') {
              e.preventDefault();
              this.markKeydown();
              this.stopDemo(false);
              this.letters = [];
              this.layoutLetters(true);
              this.updateEmptyState();
              return;
            }
            if (e.key.length !== 1) return;
            e.preventDefault();
            this.markKeydown();
            if (this.demoActive) this.stopDemo(true);
            if (this.openPopover) this.closeAllPopovers();
            this.addChar(e.key, now);
          });

          // Hidden mobile IME proxy input
          this.proxy.addEventListener('compositionstart', () => { this.composing = true; });
          this.proxy.addEventListener('compositionend', () => {
            this.composing = false;
            setTimeout(() => { if (!this.composing) this.diffProxyInput(); }, 0);
          });
          this.proxy.addEventListener('input', () => this.diffProxyInput());

          // Top-right Vault, Profile, Tea & Quote listeners
          this.vaultBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.togglePopover('vault');
          });
          this.vaultPop.addEventListener('click', e => e.stopPropagation());
          this.try1Btn.addEventListener('click', () => this.triggerLock1());
          this.try2Btn.addEventListener('click', () => this.triggerLock2());
          this.key1El.addEventListener('keydown', e => {
            e.stopPropagation();
            if (e.key === 'Enter') { e.preventDefault(); this.triggerLock1(); }
          });
          this.key2El.addEventListener('keydown', e => {
            e.stopPropagation();
            if (e.key === 'Enter') { e.preventDefault(); this.triggerLock2(); }
          });

          this.profileBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.togglePopover('profile');
          });
          this.profilePop.addEventListener('click', e => e.stopPropagation());
          this.teaBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.toggleTeaReveal();
          });

          this.quoteRefreshBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.showRandomQuote(true);
          });

          if (this.viewsPill) {
            this.viewsPill.addEventListener('click', e => {
              e.stopPropagation();
              const label = this.viewSource === 'global'
                ? `${this.formatViewCount(this.viewCount)} global views · +1 counted on every load`
                : `${this.formatViewCount(this.viewCount)} local preview views · syncs globally when deployed`;
              this.showToast(label);
              this.refocusIfDesktop();
            });
          }

          // Dock action buttons
          this.fontBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.togglePopover('font');
          });
          this.gustBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.triggerGust(performance.now(), 0.92);
            this.showToast('Slow meadow gust');
            this.refocusIfDesktop();
          });
          this.regrowBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.regrowGarden();
            this.refocusIfDesktop();
          });
          if (this.clearBtn) {
            this.clearBtn.addEventListener('click', e => {
              e.stopPropagation();
              this.stopDemo(false);
              this.letters = [];
              this.layoutLetters(true);
              this.updateEmptyState();
              this.showToast('Canvas cleared');
              this.refocusIfDesktop();
            });
          }
          this.shareBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.copyShareLink();
            this.refocusIfDesktop();
          });
          this.pngBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.exportPNG();
            this.refocusIfDesktop();
          });
          this.svgBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.exportSVG();
            this.refocusIfDesktop();
          });
          this.videoBtn.addEventListener('click', e => {
            e.stopPropagation();
            this.togglePopover('video');
          });

          // Prevent clicks inside popovers from falling through to canvas
          [this.bouquetPop, this.fontPop, this.videoPop].forEach(el => {
            el.addEventListener('click', e => e.stopPropagation());
          });
        }

        markKeydown() {
          this.lastKeyTime = performance.now();
          this._kd = true;
          setTimeout(() => { this._kd = false; }, 0);
        }

        diffProxyInput() {
          if (this._kd) {
            this.proxyVal = this.composing ? this.proxy.value : this.SENT;
            if (!this.composing) this.proxy.value = this.SENT;
            return;
          }
          const old = this.proxyVal == null ? this.SENT : this.proxyVal;
          const cur = this.proxy.value;
          let p = 0;
          while (p < old.length && p < cur.length && old[p] === cur[p]) p++;
          let dels = old.length - p;
          if (p === 0 && old[0] === this.SENT && old.length > 1) dels -= 1;

          const now = performance.now();
          this.lastKeyTime = now;
          if (this.demoActive && (dels > 0 || cur.slice(p).replace(this.SENT, '').length > 0)) {
            this.stopDemo(true);
          }
          for (let i = 0; i < dels; i++) this.witherLast(now);
          for (const ch of cur.slice(p)) {
            if (ch === this.SENT) continue;
            if (ch.charCodeAt(0) === 10) {
              this.letters = [];
              this.layoutLetters(true);
              this.updateEmptyState();
            } else {
              this.addChar(ch, now);
            }
          }
          if (this.composing) {
            this.proxyVal = cur;
          } else {
            this.proxy.value = this.SENT;
            this.proxyVal = this.SENT;
          }
        }

        resize() {
          const rect = this.canvas.getBoundingClientRect();
          if (!rect.width || !rect.height) return;
          this.W = rect.width;
          this.H = rect.height;
          this.dpr = Math.min(2, window.devicePixelRatio || 1);
          this.canvas.width = Math.round(this.W * this.dpr);
          this.canvas.height = Math.round(this.H * this.dpr);
          this.layoutLetters(true);
        }

        /* =====================================================================
           E. TYPOGRAPHY LAYOUT & PROCEDURAL BOTANICAL GENERATION
           ===================================================================== */
        measureUnitWidth(ch) {
          const font = this.currentFont();
          const key = `${font.id}:${ch}`;
          if (this.widthCache[key] != null) return this.widthCache[key];
          this.ctx.font = `${font.style} ${font.weight} 100px ${font.family}`;
          let w = this.ctx.measureText(ch).width / 100;
          if (ch === ' ') w = Math.max(w * 1.35, 0.34);
          return (this.widthCache[key] = w);
        }

        layoutLettersForRect(list, W, H, prevWrapped) {
          const font = this.currentFont();
          const maxW = W * 0.78;
          const baseS = Math.min(H * 0.25, W * 0.24) * font.scale;
          const lineHeight = 2.05;
          const widths = list.map(l => this.measureUnitWidth(l.ch));

          const words = [];
          let cur = null;
          list.forEach((l, i) => {
            if (l.ch === ' ') {
              if (cur) { words.push(cur); cur = null; }
              words.push({ sp: true, idx: [i] });
            } else {
              if (!cur) cur = { idx: [] };
              cur.idx.push(i);
            }
          });
          if (cur) words.push(cur);

          const lineW = (line, S) => {
            let end = line.length;
            while (end > 0 && list[line[end - 1]].ch === ' ') end--;
            let sum = 0;
            for (let k = 0; k < end; k++) sum += widths[line[k]];
            return sum * S;
          };

          const wrapAt = S => {
            const lines = [[]];
            let lw = 0;
            for (const w of words) {
              const ww = w.idx.reduce((s, i) => s + widths[i], 0) * S;
              if (!w.sp && lw > 0 && lw + ww > maxW) {
                lines.push([]);
                lw = 0;
              }
              lines[lines.length - 1].push(...w.idx);
              lw += ww;
            }
            return lines;
          };

          let lines = [list.map((_, i) => i)];
          const unitW = lineW(lines[0], 1);
          let S = unitW > 0 ? Math.min(baseS, maxW / unitW) : baseS;
          const hasMultiWords = words.filter(w => !w.sp).length > 1;
          let wrapped = hasMultiWords && (S < H * 0.11 || (prevWrapped && S < H * 0.145));

          if (wrapped) {
            let lo = H * 0.036, hi = H * 0.155;
            for (let k = 0; k < 20; k++) {
              const mid = (lo + hi) * 0.5;
              const ls = wrapAt(mid);
              const ok = ls.every(li => lineW(li, mid) <= maxW) && ls.length * lineHeight * mid <= H * 0.72;
              if (ok) lo = mid; else hi = mid;
            }
            S = lo;
            lines = wrapAt(S);
            if (lines.length < 2) wrapped = false;
          }

          const n = lines.length;
          const lh = lineHeight * S;
          const centerY = H * 0.48; // Slightly raised to clear glass dock gracefully

          lines.forEach((line, k) => {
            let x = W * 0.5 - lineW(line, S) * 0.5;
            const y = centerY + (k - (n - 1) * 0.5) * lh + 0.31 * S;
            line.forEach(idx => {
              const l = list[idx];
              const w = widths[idx] * S;
              l.tx = x + w * 0.5;
              l.ty = y;
              l.tw = w;
              l.line = k;
              x += w;
            });
          });

          return { S, wrapped };
        }

        layoutLetters(snap = false) {
          if (!this.W) return;
          const alive = this.letters.filter(l => !l.dead);
          const res = this.layoutLettersForRect(alive, this.W, this.H, this.wrapped);
          this.wrapped = res.wrapped;
          this.fontSizeTarget = res.S;

          alive.forEach(l => {
            if (l.x == null) { l.x = l.tx; l.y = l.ty; }
          });

          const last = alive[alive.length - 1];
          this.caretTx = last ? last.tx + last.tw * 0.5 + 0.07 * res.S : this.W * 0.5;
          this.caretTy = last ? last.ty - 0.31 * res.S : this.H * 0.48;

          if (snap || !this.fontSizeCur) {
            this.fontSizeCur = res.S;
            this.caretX = this.caretTx;
            this.caretY = this.caretTy;
            alive.forEach(l => { l.x = l.tx; l.y = l.ty; });
          }
        }

        pickSpeciesForBloom(r) {
          if (this.speciesMode !== 'bouquet') return this.speciesMode;
          const pool = [...this.bouquetSelection];
          if (!pool.length) return 'rose';
          return pool[Math.floor(r() * pool.length)];
        }

        pickColorIndexForSpecies(speciesId, r) {
          const sp = SPECIES_MAP[speciesId] || SPECIES[0];
          const pref = this.speciesColorPrefs[speciesId] || 'mix';
          if (this.speciesMode !== 'bouquet' && pref !== 'mix') {
            const idx = sp.colors.findIndex(c => c.id === pref);
            if (idx >= 0) return idx;
          }
          return Math.floor(r() * sp.colors.length);
        }

        resolveFlowerPalette(el, theme) {
          if (this.useThemeFlowerColors || theme.forceThemeFlower) {
            return {
              primary: theme.flower,
              inner: mixHex(theme.flower, theme.bg, 0.16),
              accent: theme.detail,
              center: theme.stem
            };
          }
          const sp = SPECIES_MAP[el.species] || SPECIES[0];
          return sp.colors[el.colorIdx % sp.colors.length] || sp.colors[0];
        }

        makeVinePath(base, dir, len, amp, waves, ph, bend, steps = 36) {
          const pts = [[base[0], base[1]]];
          const step = len / steps;
          let x = base[0], y = base[1];
          for (let i = 1; i <= steps; i++) {
            const u = i / steps;
            const ang = dir + bend * u + amp * Math.sin(u * Math.PI * waves + ph) * Math.min(1, u * 2.6);
            x += Math.cos(ang) * step;
            y += Math.sin(ang) * step;
            pts.push([x, y]);
          }
          return pts;
        }

        addTendrilCurl(pts, sign, rad) {
          const n = pts.length;
          const end = pts[n - 1];
          const ang = Math.atan2(end[1] - pts[n - 2][1], end[0] - pts[n - 2][0]);
          const cx = end[0] - Math.sin(ang) * sign * rad;
          const cy = end[1] + Math.cos(ang) * sign * rad;
          const a0 = Math.atan2(end[1] - cy, end[0] - cx);
          for (let i = 1; i <= 14; i++) {
            const u = i / 14;
            const th = a0 + sign * u * Math.PI * 1.65;
            const rr = rad * (1 - 0.52 * u);
            pts.push([cx + Math.cos(th) * rr, cy + Math.sin(th) * rr]);
          }
          return pts;
        }

        makeWeaveSegments(r, startLayer) {
          const cuts = [];
          const count = 1 + Math.floor(r() * 2.5);
          for (let i = 0; i < count; i++) cuts.push(0.18 + r() * 0.66);
          cuts.sort((a, b) => a - b);
          const segs = [];
          let u0 = 0, layer = startLayer;
          for (const c of cuts) {
            if (c <= u0 + 0.04) continue;
            segs.push({ u0, u1: c, layer });
            u0 = c;
            layer = 1 - layer;
          }
          segs.push({ u0, u1: 1, layer });
          return segs;
        }

        layerAt(segs, u) {
          for (const s of segs) if (u >= s.u0 && u <= s.u1) return s.layer;
          return segs[segs.length - 1].layer;
        }

        growShoot(r, elements, nextId, params, opts) {
          const tipType = opts.tip || (r() < params.bloomProb ? 'flower' : r() < 0.52 ? 'fan' : r() < 0.72 ? 'leaf' : 'curl');
          let pts = opts.pts || this.makeVinePath(
            opts.base,
            opts.dir,
            opts.len,
            (0.28 + r() * 0.42) * params.curvy,
            1 + r() * 1.5,
            r() * Math.PI * 2,
            (r() - 0.5) * 1.05,
            36
          );
          if (tipType === 'curl') pts = this.addTendrilCurl(pts, r() < 0.5 ? -1 : 1, 0.048 + r() * 0.045);

          const segs = this.makeWeaveSegments(r, opts.layer0 != null ? opts.layer0 : (r() < 0.5 ? 0 : 1));
          const dur = Math.max(460, (opts.len || 0.75) * 760);

          elements.push({
            t: 'stem',
            id: nextId(),
            pts,
            segs,
            d0: opts.d0,
            dur,
            thick: opts.depth ? 0.78 : 1.0
          });

          // Alternate veined leaves along the shoot
          const leafCount = Math.floor(r() * 2.7 * params.leafy);
          let side = r() < 0.5 ? -1 : 1;
          for (let i = 0; i < leafCount; i++) {
            const u = 0.24 + r() * 0.58;
            const [q, a] = samplePathAt(pts, u);
            side = -side;
            elements.push({
              t: 'leaf',
              id: nextId(),
              x: q[0],
              y: q[1],
              ang: a + side * (0.58 + r() * 0.44),
              len: (0.14 + r() * 0.19) * (opts.depth ? 0.82 : 1),
              bend: (r() - 0.5) * 1.1,
              layer: this.layerAt(segs, u),
              d0: opts.d0 + dur * u * 0.85
            });
          }

          const [tp, ta] = samplePathAt(pts, 1);
          const tipDelay = opts.d0 + dur * 0.76;
          const tipLayer = this.layerAt(segs, 1);

          if (tipType === 'flower') {
            const species = this.pickSpeciesForBloom(r);
            const colorIdx = this.pickColorIndexForSpecies(species, r);
            const R = (0.145 + r() * 0.135) * params.bloomScale * (opts.depth ? 0.78 : 1);
            const overGlyph = tp[1] > -0.74 && tp[1] < 0.04 && Math.abs(tp[0]) < params.w * 0.48;
            const layer = overGlyph ? (r() < 0.28 ? 1 : 0) : (r() < 0.65 ? 1 : tipLayer);

            elements.push({
              t: 'flower',
              id: nextId(),
              species,
              colorIdx,
              x: tp[0],
              y: tp[1],
              R,
              rot: (r() - 0.5) * 0.9,
              ph1: r() * Math.PI * 2,
              ph2: r() * Math.PI * 2,
              layer,
              d0: tipDelay,
              popAt: 0,
              tilt: [0, 0],
              spring: { x: 0, y: 0, vx: 0, vy: 0 }
            });

            // Occasional companion bud
            if (r() < 0.22) {
              const offsetAng = ta + (r() < 0.5 ? 1 : -1) * 1.25;
              const subSpecies = this.pickSpeciesForBloom(r);
              elements.push({
                t: 'flower',
                id: nextId(),
                species: subSpecies,
                colorIdx: this.pickColorIndexForSpecies(subSpecies, r),
                x: tp[0] + Math.cos(offsetAng) * R * 1.35,
                y: tp[1] + Math.sin(offsetAng) * R * 1.35,
                R: R * (0.62 + r() * 0.24),
                rot: (r() - 0.5) * 1.1,
                ph1: r() * Math.PI * 2,
                ph2: r() * Math.PI * 2,
                layer,
                d0: tipDelay + 140,
                popAt: 0,
                tilt: [0, 0],
                spring: { x: 0, y: 0, vx: 0, vy: 0 }
              });
            }
          } else if (tipType === 'fan') {
            const spread = 0.58 + r() * 0.3;
            for (let j = 0; j < 2; j++) {
              elements.push({
                t: 'leaf',
                id: nextId(),
                x: tp[0],
                y: tp[1],
                ang: ta + (j - 0.5) * spread,
                len: 0.19 + r() * 0.17,
                bend: (j - 0.5) * 0.75,
                layer: tipLayer,
                d0: tipDelay + j * 70
              });
            }
          } else if (tipType === 'leaf') {
            elements.push({
              t: 'leaf',
              id: nextId(),
              x: tp[0],
              y: tp[1],
              ang: ta + (r() - 0.5) * 0.3,
              len: 0.16 + r() * 0.15,
              bend: (r() - 0.5),
              layer: tipLayer,
              d0: tipDelay
            });
          }

          // Secondary branching shoot
          if (!opts.depth && r() < 0.32) {
            const u = 0.34 + r() * 0.36;
            const [q, a] = samplePathAt(pts, u);
            this.growShoot(r, elements, nextId, params, {
              base: q,
              dir: a + (r() < 0.5 ? -1 : 1) * (0.65 + r() * 0.45),
              len: (opts.len || 0.75) * (0.36 + r() * 0.22),
              d0: opts.d0 + dur * u,
              depth: 1,
              layer0: this.layerAt(segs, u)
            });
          }
        }

        wordParams(wordSeed) {
          const r = mulberry32(wordSeed * 13 + 7);
          return {
            bloomProb: 0.36 + r() * 0.28,
            leafy: 0.7 + r() * 0.65,
            lean: (r() - 0.5) * 0.5,
            bloomScale: 0.88 + r() * 0.38,
            curvy: 0.82 + r() * 0.5,
            bridgeProb: 0.5 + r() * 0.3,
            w: 0.5
          };
        }

        generateBotanicals(letter) {
          const seed = (letter.ws ^ Math.imul(letter.wi + 1, 2654435761)) + Math.floor(Math.random() * 1e6);
          const r = mulberry32(seed);
          const params = this.wordParams(letter.ws);
          const elements = [];
          let seq = 0;
          const nextId = () => letter.id * 100 + (seq++);
          const w = this.measureUnitWidth(letter.ch);
          const randX = () => (r() - 0.5) * w * 0.68;
          params.w = w;

          // Upward primary shoots
          const upCount = 1 + (r() < 0.46 ? 1 : 0);
          for (let i = 0; i < upCount; i++) {
            this.growShoot(r, elements, nextId, params, {
              base: [randX(), -r() * 0.28],
              dir: -Math.PI * 0.5 + params.lean * 0.45 + (r() - 0.5) * 0.66,
              len: 0.56 + r() * 0.46,
              d0: 45 + i * 140,
              tip: letter.wi === 0 && i === 0 ? 'flower' : null
            });
          }

          // Occasional cascading lower shoot
          if (r() < 0.38) {
            this.growShoot(r, elements, nextId, params, {
              base: [randX(), -0.08 - r() * 0.32],
              dir: Math.PI * 0.5 + (r() - 0.5) * 0.75,
              len: 0.34 + r() * 0.34,
              d0: 170
            });
          }

          // Graceful vine bridging from previous letter in same word
          if (letter.prev && r() < params.bridgeProb) {
            const px = -(this.measureUnitWidth(letter.prev.ch) + w) * 0.5;
            const a = [randX(), -0.06 - r() * 0.52];
            const b = [px + (r() - 0.5) * 0.22, -0.06 - r() * 0.52];
            const bulge = (r() < 0.55 ? -1 : 1) * (0.36 + r() * 0.38);
            const dx = b[0] - a[0];
            let pts = sampleCubic(
              a,
              [a[0] + dx * 0.18, a[1] + bulge],
              [b[0] - dx * 0.18, b[1] + bulge * 0.88],
              b,
              34
            );
            if (r() < 0.42) pts = pts.slice(0, Math.floor(pts.length * (0.72 + r() * 0.2)));
            this.growShoot(r, elements, nextId, params, {
              pts,
              len: Math.abs(dx) + Math.abs(bulge),
              d0: 95,
              tip: r() < 0.45 ? 'curl' : r() < 0.6 ? 'leaf' : 'flower'
            });
          }

          // Opening word curl on the left edge
          if (letter.wi === 0) {
            this.growShoot(r, elements, nextId, params, {
              base: [-w * 0.28, -0.14 - r() * 0.38],
              dir: Math.PI + (r() - 0.5) * 1.1,
              len: 0.42 + r() * 0.28,
              d0: 120,
              tip: 'curl'
            });
          }

          letter.els = elements;
          letter.endEls = null;

          // Trailing word-end tendril
          const tr = mulberry32(letter.id * 977 + Math.floor(Math.random() * 1e6));
          const tendList = [];
          this.growShoot(tr, tendList, () => letter.id * 100 + 90 + tendList.length, params, {
            base: [w * 0.24, -0.12 - tr() * 0.42],
            dir: (tr() - 0.5) * 1.25,
            len: 0.44 + tr() * 0.24,
            d0: 0,
            tip: 'curl',
            depth: 1
          });
          letter.tend = tendList.filter(e => e.t === 'stem').slice(0, 1);
        }

        generateWordEndFlourish(letter, relMs) {
          const r = mulberry32(letter.ws + letter.wi * 37 + Math.floor(Math.random() * 1e6));
          const params = this.wordParams(letter.ws);
          const elements = [];
          let seq = 55;
          const nextId = () => letter.id * 100 + (seq++);
          const w = this.measureUnitWidth(letter.ch);
          params.w = w;
          const count = 1 + Math.floor(r() * 2.2);
          for (let i = 0; i < count; i++) {
            const dir = -Math.PI * 0.5 + 0.55 + (i - (count - 1) * 0.5) * 0.85 + (r() - 0.5) * 0.38;
            this.growShoot(r, elements, nextId, params, {
              base: [(r() - 0.15) * w * 0.55, -r() * 0.46],
              dir,
              len: 0.38 + r() * 0.42,
              d0: relMs + 45 + i * 95,
              depth: 1,
              tip: i === 0 || r() < 0.55 ? 'flower' : 'fan'
            });
          }
          letter.endEls = elements;
        }

        addChar(ch, now) {
          const alive = this.letters.filter(l => !l.dead);
          if (alive.length >= MAX_CHARS) {
            if (!this._capWarnedAt || now - this._capWarnedAt > 2000) {
              this._capWarnedAt = now;
              this.showToast(`Max ${MAX_CHARS} characters reached — press Enter or Clear`);
            }
            return;
          }
          const last = alive[alive.length - 1];
          if (ch === ' ') {
            if (last && last.ch !== ' ') {
              last.cut = now;
              this.generateWordEndFlourish(last, now - last.birth);
            }
            this.letters.push({ ch: ' ', id: this.uid++, birth: now, els: [] });
            this.layoutLetters(false);
            this.updateEmptyState();
            return;
          }

          const sameWord = last && last.ch !== ' ';
          const letter = {
            ch,
            id: this.uid++,
            birth: now,
            tb: now,
            ws: sameWord ? last.ws : Math.floor(Math.random() * 1e9),
            wi: sameWord ? last.wi + 1 : 0,
            prev: sameWord ? last : null,
            lean: [0, 0],
            spring: { x: 0, y: 0, vx: 0, vy: 0 },
            windState: 0
          };
          this.generateBotanicals(letter);
          this.letters.push(letter);
          this.layoutLetters(false);
          this.updateEmptyState();
        }

        witherLast(now) {
          const alive = this.letters.filter(l => !l.dead);
          const last = alive[alive.length - 1];
          if (!last) return;
          last.dead = now;
          const prev = alive[alive.length - 2];
          if (prev && prev.ch !== ' ') {
            prev.cut = null;
            prev.endEls = null;
            prev.tb = now;
          }
          this.layoutLetters(false);
          this.updateEmptyState();
        }

        activePhrase() {
          return this.letters.filter(l => !l.dead).map(l => l.ch).join('').trim();
        }

        regrowGarden() {
          const now = performance.now();
          const alive = this.letters.filter(l => !l.dead);
          if (!alive.length) {
            this.showToast('Type a word to grow a fresh cluster');
            return;
          }
          let prev = null;
          for (const l of alive) {
            if (l.ch === ' ') { prev = l; continue; }
            const same = prev && prev.ch !== ' ';
            l.ws = same ? prev.ws : Math.floor(Math.random() * 1e9);
            l.wi = same ? prev.wi + 1 : 0;
            l.prev = same ? prev : null;
            l.birth = now;
            l.tb = now;
            l.cut = null;
            l.windState = 0;
            this.generateBotanicals(l);
            prev = l;
          }
          // Re-apply word-end flourishes before spaces
          for (let i = 0; i < alive.length - 1; i++) {
            if (alive[i].ch !== ' ' && alive[i + 1].ch === ' ') {
              alive[i].cut = now + 180;
              this.generateWordEndFlourish(alive[i], 180);
            }
          }
          this.showToast('Regrown with fresh blossoms');
        }

        morphActiveBlooms(forceRedistribute = false) {
          const now = performance.now();
          const r = mulberry32(Math.floor(now) ^ 0x51A7);
          for (const l of this.letters) {
            if (l.dead || !l.els) continue;
            const all = [...l.els, ...(l.endEls || [])];
            for (const el of all) {
              if (el.t !== 'flower') continue;
              if (this.speciesMode === 'bouquet') {
                if (forceRedistribute || !this.bouquetSelection.has(el.species)) {
                  el.species = this.pickSpeciesForBloom(r);
                  el.colorIdx = this.pickColorIndexForSpecies(el.species, r);
                  el.popAt = now;
                }
              } else {
                el.species = this.speciesMode;
                el.colorIdx = this.pickColorIndexForSpecies(el.species, r);
                el.popAt = now;
              }
            }
          }
        }

        /* =====================================================================
           F. SLOW ROLLING WIND GUSTS, POLLEN & AUTONOMOUS BUTTERFLIES
           ===================================================================== */
        triggerGust(now, strength = 0.85, customDur = null) {
          const dir = Math.random() < 0.8 ? 1 : -1;
          const dur = customDur || (5400 + Math.random() * 1400); // Slow rolling 5.4s–6.8s sweep
          const ribbons = [];
          const count = 3 + Math.floor(Math.random() * 2);
          for (let i = 0; i < count; i++) {
            ribbons.push({
              yNorm: 0.20 + i * 0.17 + (Math.random() - 0.5) * 0.08,
              amp: 14 + Math.random() * 16,
              len: 170 + Math.random() * 120,
              phase: Math.random() * Math.PI * 2,
              lag: i * 0.06
            });
          }
          this.gusts.push({ t0: now, dur, dir, strength, ribbons });
          if (this.gusts.length > 3) this.gusts.shift();
          this.nextAutoGustAt = now + 8500 + Math.random() * 6500;
        }

        sampleWindForceAt(xNorm, now) {
          let total = 0;
          for (const g of this.gusts) {
            const p = (now - g.t0) / g.dur;
            if (p < 0 || p > 1.25) continue;
            const front = g.dir > 0 ? (-0.28 + p * 1.56) : (1.28 - p * 1.56);
            const dist = (xNorm - front) * g.dir;
            // Broad smooth Gaussian swell + soft trailing exhale (zero jitter)
            let wave = 0;
            if (dist >= 0) {
              wave = Math.exp(-dist * dist * 10.5);
            } else {
              wave = Math.exp(dist * 3.1) * (0.72 + 0.28 * Math.cos(dist * 5.2));
            }
            const env = Math.sin(clamp(p, 0, 1) * Math.PI);
            total += wave * env * g.strength * g.dir;
          }
          return total;
        }

        drawWindRibbons(surface, now, W, H, inkCol) {
          for (const g of this.gusts) {
            const p = (now - g.t0) / g.dur;
            if (p < 0 || p > 1.05) continue;
            for (const rb of g.ribbons) {
              const rp = clamp((p - rb.lag) / (1 - rb.lag), 0, 1);
              if (rp <= 0 || rp >= 1) continue;
              const env = Math.sin(rp * Math.PI);
              const headX = g.dir > 0
                ? (-rb.len + rp * (W + rb.len * 2))
                : (W + rb.len - rp * (W + rb.len * 2));
              const baseY = rb.yNorm * H;
              const pts = [];
              for (let k = 0; k <= 16; k++) {
                const u = k / 16;
                const px = headX - g.dir * u * rb.len;
                const py = baseY + Math.sin(u * Math.PI * 1.8 + rb.phase + rp * 2.4) * rb.amp * env;
                pts.push([px, py]);
              }
              surface.strokePoly(pts, inkCol, 1.35, 0.13 * env * g.strength);
            }
          }
        }

        seedAmbientPollen() {
          this.pollen = [];
          for (let i = 0; i < 22; i++) {
            this.pollen.push({
              x: Math.random() * this.W,
              y: Math.random() * this.H,
              vx: (Math.random() - 0.5) * 0.015,
              vy: -0.006 - Math.random() * 0.012,
              r: 1.1 + Math.random() * 1.6,
              ph: Math.random() * Math.PI * 2,
              ambient: true,
              life: 1
            });
          }
        }

        burstPollen(x, y, count = 12) {
          for (let i = 0; i < count; i++) {
            const ang = Math.random() * Math.PI * 2;
            const sp = 0.04 + Math.random() * 0.12;
            this.pollen.push({
              x: x + (Math.random() - 0.5) * 14,
              y: y + (Math.random() - 0.5) * 14,
              vx: Math.cos(ang) * sp,
              vy: Math.sin(ang) * sp - 0.03,
              r: 1.4 + Math.random() * 2.1,
              ph: Math.random() * Math.PI * 2,
              ambient: false,
              life: 1
            });
          }
          if (this.pollen.length > 90) this.pollen.splice(22, this.pollen.length - 90);
        }

        stepAndDrawPollen(surface, now, dt, W, H, theme) {
          const pollenCol = theme.forceThemeFlower ? theme.flower : mixHex(theme.flower, '#FBBF24', 0.45);
          this.pollen = this.pollen.filter(m => {
            const wind = this.sampleWindForceAt(clamp(m.x / Math.max(1, W), 0, 1), now);
            m.x += (m.vx + wind * 0.14 + Math.sin(now * 0.0008 + m.ph) * 0.012) * dt;
            m.y += (m.vy + Math.cos(now * 0.0006 + m.ph) * 0.008) * dt;
            if (m.ambient) {
              if (m.x < -12) m.x = W + 12;
              if (m.x > W + 12) m.x = -12;
              if (m.y < -12) m.y = H + 12;
              if (m.y > H + 12) m.y = -12;
              const tw = 0.24 + 0.22 * Math.sin(now * 0.0016 + m.ph);
              surface.circle(m.x, m.y, m.r, pollenCol, tw);
              return true;
            }
            m.vx *= Math.pow(0.96, dt / 16);
            m.vy *= Math.pow(0.96, dt / 16);
            m.life -= dt * 0.00055;
            if (m.life <= 0) return false;
            surface.circle(m.x, m.y, m.r * (0.4 + 0.6 * m.life), pollenCol, m.life * 0.68);
            return true;
          });
        }

        spawnButterfly(targetX = null, targetY = null) {
          if (this.butterflies.length >= 4) {
            const oldest = this.butterflies.find(b => b.state !== 'leave');
            if (oldest) this.startleButterfly(oldest);
          }
          const taken = new Set(this.butterflies.filter(b => b.state !== 'leave').map(b => b.perchId));
          let best = null, bestDist = 1e9;
          for (const p of this.livePerches) {
            if (taken.has(p.id)) continue;
            const d = targetX != null ? Math.hypot(p.x - targetX, p.y - targetY) : Math.random() * 400;
            if (d < bestDist) { bestDist = d; best = p; }
          }
          const fromLeft = targetX != null ? targetX < this.W * 0.5 : Math.random() < 0.5;
          const style = BUTTERFLY_TYPES[Math.floor(Math.random() * BUTTERFLY_TYPES.length)];
          const size = clamp(this.fontSizeCur * 0.095, 10, 18);

          this.butterflies.push({
            x: fromLeft ? -45 : this.W + 45,
            y: (targetY != null ? targetY : this.H * (0.28 + Math.random() * 0.36)) + (Math.random() - 0.5) * 110,
            vx: fromLeft ? 0.10 : -0.10,
            vy: 0,
            state: best ? 'approach' : 'wander',
            perchId: best ? best.id : null,
            hx: targetX != null ? targetX : this.W * (0.35 + Math.random() * 0.3),
            hy: targetY != null ? targetY : this.H * 0.44,
            t0: performance.now(),
            sitAt: 0,
            sitDur: 4500 + Math.random() * 4500,
            seed: Math.random() * 100,
            angle: 0,
            wingOpen: 0.6,
            size,
            style
          });
        }

        startleButterfly(b) {
          b.state = 'leave';
          b.perchId = null;
          b.ex = b.x < this.W * 0.5 ? -80 : this.W + 80;
          b.ey = b.y - this.H * (0.22 + Math.random() * 0.18);
        }

        stepAndDrawButterflies(surface, now, dt, W, H) {
          const perchMap = new Map();
          for (const p of this.livePerches) perchMap.set(p.id, p);

          // Periodically invite a natural butterfly when flowers are blooming
          if (now > this.nextButterflyAt && this.livePerches.length > 0 && this.butterflies.length < 2) {
            this.spawnButterfly();
            this.nextButterflyAt = now + 7500 + Math.random() * 6500;
          }

          this.butterflies = this.butterflies.filter(b => {
            const t = (now - b.t0) * 0.001;
            const wind = this.sampleWindForceAt(clamp(b.x / Math.max(1, W), 0, 1), now);
            let tx = b.hx, ty = b.hy;

            if (b.state === 'approach' || b.state === 'sit') {
              const perch = perchMap.get(b.perchId);
              if (!perch) {
                this.startleButterfly(b);
              } else {
                tx = perch.x + perch.R * 0.06;
                ty = perch.y - perch.R * 0.48;
              }
            } else if (b.state === 'wander') {
              tx = b.hx + Math.sin(t * 0.95 + b.seed) * 75;
              ty = b.hy + Math.cos(t * 1.45 + b.seed) * 38;
              if (t > 4.2) this.startleButterfly(b);
            } else if (b.state === 'leave') {
              tx = b.ex;
              ty = b.ey;
            }

            if (b.state === 'sit') {
              b.x += (tx - b.x) * (1 - Math.exp(-dt / 90));
              b.y += (ty - b.y) * (1 - Math.exp(-dt / 90));
              b.angle *= 0.88;
              // Gentle meditative breathing wings while perched
              const pulse = Math.sin(now * 0.0012 + b.seed) > 0.78;
              b.wingOpen = pulse
                ? 0.25 + 0.72 * Math.abs(Math.cos(now * 0.006 + b.seed))
                : 0.28 + 0.14 * Math.sin(now * 0.0028 + b.seed);

              // Startle on brisk cursor swipe or strong wind gust
              const cursorNear = this.pointer.x != null && Math.hypot(this.pointer.x - b.x, this.pointer.y - b.y) < 62;
              const briskSwipe = Math.hypot(this.pointer.vx, this.pointer.vy) > 0.45;
              if ((cursorNear && briskSwipe) || Math.abs(wind) > 0.82 || now - b.sitAt > b.sitDur) {
                this.startleButterfly(b);
              }
            } else {
              const dx = tx - b.x, dy = ty - b.y;
              const d = Math.hypot(dx, dy) || 1;
              const maxSpeed = b.state === 'leave' ? 0.28 : Math.min(0.22, 0.045 + d * 0.00095);
              const flutterX = Math.cos(t * 3.1 + b.seed) * 0.045 + wind * 0.08;
              const flutterY = Math.sin(t * 4.6 + b.seed) * 0.055;
              const steer = 1 - Math.exp(-dt / 220);
              b.vx += ((dx / d) * maxSpeed + flutterX - b.vx) * steer;
              b.vy += ((dy / d) * maxSpeed + flutterY - b.vy) * steer;
              b.x += b.vx * dt;
              b.y += b.vy * dt + Math.sin(t * 8.5 + b.seed) * 0.35;
              const targetAngle = clamp(b.vx * 1.4, -0.45, 0.45);
              b.angle += (targetAngle - b.angle) * (1 - Math.exp(-dt / 140));
              b.wingOpen = 0.15 + 0.85 * Math.abs(Math.cos(t * 10.5 + b.seed));

              if (b.state === 'approach' && d < 7) {
                b.state = 'sit';
                b.sitAt = now;
              }
              if (b.state === 'leave' && (b.x < -70 || b.x > W + 70 || b.y < -70)) return false;
            }

            FloraArt.drawButterfly(surface, b.x, b.y, b.size, b.angle, b.wingOpen, b.style, 0.96);
            return true;
          });
        }

        /* =====================================================================
           G. MAIN RENDER PIPELINE (SHARED BY LIVE CANVAS, PNG, SVG & MP4)
           ===================================================================== */
        renderScene(surface, now, dt, opts) {
          const { W, H, letters, S, theme, font, showCaret, interactive, recordPerches } = opts;
          const alive = letters.filter(l => !l.dead);
          if (recordPerches) this.livePerches = [];

          // Smooth cursor lean, brisk swipe spring-damper, and low-pass wind inertia per letter
          for (const l of letters) {
            if (l.ch === ' ') continue;
            if (!l.lean) l.lean = [0, 0];
            if (!l.spring) l.spring = { x: 0, y: 0, vx: 0, vy: 0 };
            if (l.windState == null) l.windState = 0;

            const targetWind = this.sampleWindForceAt(clamp(l.x / Math.max(1, W), 0, 1), now);
            l.windState += (targetWind - l.windState) * (1 - Math.exp(-dt / 260));

            let ltx = 0, lty = 0;
            if (interactive && !l.dead && this.pointer.x != null) {
              const cx = l.x, cy = l.y - S * 0.55;
              const dx = this.pointer.x - cx, dy = this.pointer.y - cy;
              const d = Math.hypot(dx, dy);
              const reach = Math.max(240, S * 2.8);
              if (d < reach && d > 1) {
                const w = 1 - d / reach;
                const smooth = w * w * (3 - 2 * w);
                ltx = (dx / d) * smooth;
                lty = (dy / d) * smooth;

                // Brisk swipe impulse
                const swipeSpd = Math.hypot(this.pointer.vx, this.pointer.vy);
                if (swipeSpd > 0.35 && d < reach * 0.65) {
                  l.spring.vx += this.pointer.vx * smooth * 0.42;
                  l.spring.vy += this.pointer.vy * smooth * 0.22;
                  if (Math.random() < 0.08) this.burstPollen(this.pointer.x, this.pointer.y, 1);
                }
              }
            }
            const lk = 1 - Math.exp(-dt / 240);
            l.lean[0] += (ltx - l.lean[0]) * lk;
            l.lean[1] += (lty - l.lean[1]) * lk;

            // Damped harmonic spring recovery
            const sDt = Math.min(0.032, dt * 0.001);
            const stiff = 58, damp = 9.5;
            l.spring.vx += (-stiff * l.spring.x - damp * l.spring.vx) * sDt;
            l.spring.vy += (-stiff * l.spring.y - damp * l.spring.vy) * sDt;
            l.spring.x = clamp(l.spring.x + l.spring.vx * sDt, -0.45, 0.45);
            l.spring.y = clamp(l.spring.y + l.spring.vy * sDt, -0.30, 0.30);
          }

          // Slow meadow wind ribbons behind everything
          this.drawWindRibbons(surface, now, W, H, theme.ink);

          // Continuous silky point warp (gentle ambient sway + slow rolling gust + cursor lean + swipe spring)
          const warpPoint = (l, rawX, rawY) => {
            const hh = clamp((l.y - rawY) / Math.max(1, S), -0.35, 2.4);
            const flex = Math.max(0, hh);
            const quad = flex * flex * 0.42 + flex * 0.58;

            // Birth settle sway
            let birthX = 0, birthY = 0;
            const ageSec = (now - l.birth) * 0.001;
            if (ageSec > 0 && ageSec < 2.8) {
              const dmp = Math.exp(-ageSec * 2.1);
              const side = l.id % 2 ? 1 : -1;
              birthX = S * 0.042 * flex * dmp * Math.sin(ageSec * 6.5) * side;
              birthY = S * 0.018 * flex * dmp * Math.sin(ageSec * 6.5 + 1.1);
            }

            // Continuous zero-jitter meadow breeze + slow gust bow
            const tSec = now * 0.001;
            const ambientSway = Math.sin(tSec * 1.15 + l.x * 0.0045 + flex * 0.75) * 0.018;
            const gustPush = (l.windState || 0) * 0.14;
            const swayX = (ambientSway + gustPush) * S * quad;
            const gustDipY = Math.abs(l.windState || 0) * 0.026 * S * quad;

            // Cursor lean + swipe spring
            const leanX = (l.lean[0] * 0.085 + l.spring.x * 0.16) * S * quad;
            const leanY = (l.lean[1] * 0.042 + l.spring.y * 0.10) * S * quad;

            return [rawX + birthX + swayX + leanX, rawY + birthY + gustDipY + leanY];
          };

          const witherFactor = l => l.dead ? 1 - easeOutCubic((now - l.dead) / 360) : 1;

          const drawLayer = layer => {
            for (const l of letters) {
              if (l.ch === ' ' || !l.els) continue;
              const ageMs = now - l.birth;
              const wf = witherFactor(l);
              if (wf <= 0.005) continue;

              const drawElement = el => {
                if (el.t === 'stem') {
                  const fr = easeOutCubic((ageMs - el.d0) / el.dur) * wf;
                  if (fr <= 0.005) return;
                  const warped = el.pts.map(p => warpPoint(l, l.x + p[0] * S, l.y + p[1] * S));
                  for (const sg of el.segs) {
                    if (sg.layer !== layer) continue;
                    const endU = Math.min(sg.u1, fr);
                    if (endU <= sg.u0) continue;
                    FloraArt.drawTaperedStem(surface, warped, sg.u0, endU, theme.stem, S * 0.022 * (el.thick || 1), wf);
                  }
                } else if (el.layer === layer) {
                  if (el.t === 'leaf') {
                    const sc = springOut((ageMs - el.d0) * 0.001, 5.8, 9.5) * wf;
                    if (sc <= 0.01) return;
                    const pos = warpPoint(l, l.x + el.x * S, l.y + el.y * S);
                    const flutter = Math.sin(now * 0.0018 + el.id) * 0.05 + (l.windState || 0) * 0.24;
                    FloraArt.drawLeaf(surface, pos[0], pos[1], el.ang + flutter, el.len * S * sc, el.bend, theme.stem, theme.bg, wf);
                  } else if (el.t === 'flower') {
                    const fAgeMs = ageMs - el.d0;
                    if (fAgeMs < 0) return;
                    const pos = warpPoint(l, l.x + el.x * S, l.y + el.y * S);

                    // Smooth flower-head tilt toward cursor
                    let tx = 0, ty = 0;
                    if (interactive && this.pointer.x != null) {
                      const dx = this.pointer.x - pos[0], dy = this.pointer.y - pos[1];
                      const d = Math.hypot(dx, dy);
                      if (d < 280 && d > 1) {
                        const w = 1 - d / 280;
                        const sm = w * w * (3 - 2 * w) * Math.min(1, d / 36);
                        tx = (dx / d) * sm;
                        ty = (dy / d) * sm;
                      }
                    }
                    if (!el.tilt) el.tilt = [0, 0];
                    const tk = 1 - Math.exp(-dt / 190);
                    el.tilt[0] += (tx - el.tilt[0]) * tk;
                    el.tilt[1] += (ty - el.tilt[1]) * tk;

                    // Morph spring pop when changing species or color
                    let popScale = 1;
                    if (el.popAt && now - el.popAt < 900) {
                      popScale = 0.35 + 0.65 * springOut((now - el.popAt) * 0.001, 6.4, 11.5);
                    }

                    const radius = el.R * S * wf * popScale;
                    const windRot = (l.windState || 0) * 0.30 + Math.sin(now * 0.0014 + el.id) * 0.045;
                    const rot = el.rot + windRot + el.tilt[0] * 0.22;
                    const palette = this.resolveFlowerPalette(el, theme);

                    if (recordPerches && !l.dead && fAgeMs > 550) {
                      this.livePerches.push({ id: el.id, x: pos[0], y: pos[1], R: radius });
                    }
                    FloraArt.drawFlower(surface, el.species, pos[0], pos[1], radius, rot, el, fAgeMs * 0.001, palette, el.tilt, wf);
                  }
                }
              };

              l.els.forEach(drawElement);
              if (l.endEls) l.endEls.forEach(drawElement);

              // Trailing tendril on word end (with smooth cut recoil on spacebar)
              const idx = alive.indexOf(l);
              const next = idx >= 0 ? alive[idx + 1] : null;
              if (l.tend && (l.dead || !next || next.ch === ' ')) {
                let fr = easeOutCubic((now - l.tb - 150) / 520);
                if (l.cut != null) {
                  fr *= 1 - easeOutCubic((now - l.cut) / 200) * 0.38;
                }
                fr *= wf;
                if (fr > 0.01) {
                  for (const te of l.tend) {
                    const warped = te.pts.map(p => warpPoint(l, l.x + p[0] * S, l.y + p[1] * S));
                    for (const sg of te.segs) {
                      if (sg.layer !== layer) continue;
                      const endU = Math.min(sg.u1, fr);
                      if (endU <= sg.u0) continue;
                      FloraArt.drawTaperedStem(surface, warped, sg.u0, endU, theme.stem, S * 0.018, wf);
                    }
                  }
                }
              }
            }
          };

          // Back botanicals -> Typography -> Front botanicals
          drawLayer(0);
          for (const l of letters) {
            if (l.ch === ' ') continue;
            const wf = witherFactor(l);
            if (wf <= 0.02) continue;
            surface.glyph(l.ch, l.x, l.y, S, font, theme.ink, wf);
          }
          drawLayer(1);

          // Blinking caret
          if (showCaret) {
            const on = (now - this.lastKeyTime < 550) || (Math.floor(now / 540) % 2 === 0);
            const introAlpha = easeOutCubic((now - this.bootTime) / 600);
            if (on && introAlpha > 0.02) {
              const h = 0.78 * S * introAlpha;
              const w = Math.max(2, S * 0.026);
              surface.rect(this.caretX - w * 0.5, this.caretY - h * 0.5, w, h, theme.ink, 0.88);
            }
          }
        }

        startLoop() {
          const tick = now => {
            requestAnimationFrame(tick);
            const dt = Math.min(50, Math.max(4, now - this.lastFrameTime));
            this.lastFrameTime = now;

            // Smooth font size, caret & letter position easing
            const k = 1 - Math.exp(-dt / 95);
            this.fontSizeCur += (this.fontSizeTarget - this.fontSizeCur) * k;
            this.caretX += (this.caretTx - this.caretX) * k;
            this.caretY += (this.caretTy - this.caretY) * k;
            for (const l of this.letters) {
              if (!l.dead && l.tx != null) {
                l.x += (l.tx - l.x) * k;
                l.y += (l.ty - l.y) * k;
              }
            }
            this.letters = this.letters.filter(l => !(l.dead && now - l.dead > 400));

            // Decay pointer swipe velocity
            const vDecay = Math.pow(0.84, dt / 16);
            this.pointer.vx *= vDecay;
            this.pointer.vy *= vDecay;

            // Automatic gentle meadow gusts when letters exist
            this.gusts = this.gusts.filter(g => (now - g.t0) < g.dur * 1.25);
            if (now > this.nextAutoGustAt && this.letters.some(l => !l.dead && l.ch !== ' ')) {
              this.triggerGust(now, 0.65 + Math.random() * 0.28);
            }

            // Paint main viewport
            const theme = this.currentTheme();
            this.ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
            this.ctx.fillStyle = theme.bg;
            this.ctx.fillRect(0, 0, this.W, this.H);

            const surface = createCanvasSurface(this.ctx);
            this.renderScene(surface, now, dt, {
              W: this.W,
              H: this.H,
              letters: this.letters,
              S: this.fontSizeCur,
              theme,
              font: this.currentFont(),
              showCaret: true,
              interactive: true,
              recordPerches: true
            });
            this.stepAndDrawPollen(surface, now, dt, this.W, this.H, theme);
            this.stepAndDrawButterflies(surface, now, dt, this.W, this.H);
          };
          requestAnimationFrame(tick);
        }

        /* =====================================================================
           H. EXPORTS: 2x PNG, VECTOR SVG & HIGH-BITRATE 1080p/2K/4K MP4
           ===================================================================== */
        slugName() {
          const slug = this.activePhrase()
            .toLowerCase()
            .replace(/[^a-z0-9]+/g, '-')
            .replace(/^-|-$/g, '')
            .slice(0, 28);
          return slug ? `calyx-${slug}` : 'calyx-bloom';
        }

        downloadBlob(blob, filename) {
          const a = document.createElement('a');
          a.href = URL.createObjectURL(blob);
          a.download = filename;
          document.body.appendChild(a);
          a.click();
          a.remove();
          setTimeout(() => URL.revokeObjectURL(a.href), 5000);
        }

        exportPNG() {
          try {
            const scale = 2;
            const off = document.createElement('canvas');
            off.width = Math.round(this.W * scale);
            off.height = Math.round(this.H * scale);
            const g = off.getContext('2d');
            const theme = this.currentTheme();
            const now = performance.now();

            g.setTransform(scale, 0, 0, scale, 0, 0);
            g.fillStyle = theme.bg;
            g.fillRect(0, 0, this.W, this.H);

            const surface = createCanvasSurface(g);
            this.renderScene(surface, now, 16, {
              W: this.W,
              H: this.H,
              letters: this.letters,
              S: this.fontSizeCur,
              theme,
              font: this.currentFont(),
              showCaret: false,
              interactive: false,
              recordPerches: false
            });
            for (const b of this.butterflies) {
              FloraArt.drawButterfly(surface, b.x, b.y, b.size, b.angle, b.wingOpen, b.style, 0.96);
            }

            off.toBlob(blob => {
              if (blob) {
                this.downloadBlob(blob, `${this.slugName()}.png`);
                this.showToast('Saved crisp 2× PNG');
              }
            }, 'image/png');
          } catch (err) {
            this.showToast('PNG export failed');
          }
        }

        exportSVG() {
          try {
            const theme = this.currentTheme();
            const now = performance.now();
            const surface = createSvgSurface(this.W, this.H, theme.bg);
            this.renderScene(surface, now, 16, {
              W: this.W,
              H: this.H,
              letters: this.letters,
              S: this.fontSizeCur,
              theme,
              font: this.currentFont(),
              showCaret: false,
              interactive: false,
              recordPerches: false
            });
            for (const b of this.butterflies) {
              FloraArt.drawButterfly(surface, b.x, b.y, b.size, b.angle, b.wingOpen, b.style, 0.96);
            }
            const blob = new Blob([surface.serialize()], { type: 'image/svg+xml' });
            this.downloadBlob(blob, `${this.slugName()}.svg`);
            this.showToast('Saved vector SVG');
          } catch (err) {
            this.showToast('SVG export failed');
          }
        }

        computeExportDimensions(maxDim) {
          const aspect = this.W / Math.max(1, this.H);
          let w, h;
          if (aspect >= 1) {
            w = maxDim;
            h = Math.round(maxDim / aspect);
          } else {
            h = maxDim;
            w = Math.round(maxDim * aspect);
          }
          // Video encoders require strictly even pixel dimensions
          w = Math.max(2, w - (w % 2));
          h = Math.max(2, h - (h % 2));
          return { w, h };
        }

        async exportVideo() {
          if (this.isRecording || !this.videoMime) return;
          const phrase = this.activePhrase();
          if (!phrase) {
            this.showToast('Type a word first to record a video');
            return;
          }

          this.isRecording = true;
          this.renderVideoPopover();

          let savedGusts = null;
          let stream = null;

          try {
            const preset = VIDEO_PRESETS.find(p => p.id === this.videoSettings.resId) || VIDEO_PRESETS[0];
            const fps = this.videoSettings.fps;
            const durSec = this.videoSettings.duration;
            const totalMs = durSec * 1000;
            const { w: recW, h: recH } = this.computeExportDimensions(preset.maxDim);

            const off = document.createElement('canvas');
            off.width = recW;
            off.height = recH;
            const g = off.getContext('2d');
            const scaleX = recW / this.W;
            const scaleY = recH / this.H;

            // Clone active letters for clean animated bloom replay
            const cloneLetters = this.letters
              .filter(l => !l.dead)
              .map(l => ({
                ...l,
                x: l.tx,
                y: l.ty,
                lean: [0, 0],
                spring: { x: 0, y: 0, vx: 0, vy: 0 },
                windState: 0,
                els: (l.els || []).map(e => ({ ...e, tilt: [0, 0], popAt: 0 })),
                endEls: l.endEls ? l.endEls.map(e => ({ ...e, tilt: [0, 0], popAt: 0 })) : null
              }));

            const typingSpan = Math.min(totalMs * 0.42, Math.max(600, cloneLetters.length * 145));
            const stepMs = cloneLetters.length > 1 ? typingSpan / (cloneLetters.length - 1) : 0;
            cloneLetters.forEach((l, i) => {
              l.birth = 260 + i * stepMs;
              l.tb = l.birth;
              const isWordEnd = i < cloneLetters.length - 1 && cloneLetters[i + 1].ch === ' ';
              const cutRel = Math.max(120, stepMs);
              l.cut = isWordEnd ? (l.birth + cutRel) : null;
              // Re-time word-end flourishes so long typing pauses never hide them in the video
              if (l.endEls && l.endEls.length) {
                const minD0 = Math.min(...l.endEls.map(e => e.d0));
                const shift = (cutRel + 45) - minD0;
                for (const e of l.endEls) e.d0 = Math.max(0, e.d0 + shift);
              }
            });

            // Temporary dedicated gust & butterfly for the recording
            savedGusts = this.gusts;
            this.gusts = [];
            const gustStart = Math.round(totalMs * 0.34);
            this.triggerGust(gustStart, 0.85, Math.min(totalMs * 0.56, 5200));

            const flyStyle = BUTTERFLY_TYPES[Math.floor(Math.random() * BUTTERFLY_TYPES.length)];
            const flySize = clamp(this.fontSizeTarget * 0.095, 11, 18);

            stream = off.captureStream(fps);
            const track = stream.getVideoTracks()[0];
            const recorder = new MediaRecorder(stream, {
              mimeType: this.videoMime,
              videoBitsPerSecond: preset.bps
            });
            const chunks = [];
            recorder.ondataavailable = e => { if (e.data && e.data.size) chunks.push(e.data); };
            const stopped = new Promise(resolve => { recorder.onstop = resolve; });

            const surface = createCanvasSurface(g);
            const theme = this.currentTheme();
            const font = this.currentFont();
            const startBtn = this.videoPop.querySelector('#ftStartRecBtn');

            recorder.start();
            const startWall = performance.now();
            let lastRecT = 0;

            await new Promise(resolve => {
              const stepFrame = () => {
                const elapsed = performance.now() - startWall;
                const t = Math.min(elapsed, totalMs);
                const dt = Math.max(8, Math.min(40, t - lastRecT));
                lastRecT = t;

                g.setTransform(scaleX, 0, 0, scaleY, 0, 0);
                g.fillStyle = theme.bg;
                g.fillRect(0, 0, this.W, this.H);

                const visible = cloneLetters.filter(l => t >= l.birth);
                this.renderScene(surface, t, dt, {
                  W: this.W,
                  H: this.H,
                  letters: visible,
                  S: this.fontSizeTarget,
                  theme,
                  font,
                  showCaret: false,
                  interactive: false,
                  recordPerches: false
                });

                // Visiting butterfly arcing across the bloom
                const bu = clamp((t - totalMs * 0.25) / (totalMs * 0.68), 0, 1);
                if (bu > 0 && bu < 1) {
                  const bx = -40 + bu * (this.W + 80);
                  const by = this.H * 0.36 - Math.sin(bu * Math.PI) * this.H * 0.14 + Math.sin(bu * Math.PI * 5) * 14;
                  const wing = 0.2 + 0.8 * Math.abs(Math.cos(t * 0.011));
                  FloraArt.drawButterfly(surface, bx, by, flySize, 0.22, wing, flyStyle, 0.96);
                }

                if (track && typeof track.requestFrame === 'function') {
                  try { track.requestFrame(); } catch (e) {}
                }

                const pct = Math.min(100, Math.round((t / totalMs) * 100));
                if (startBtn) startBtn.textContent = `Recording ${pct}%…`;

                if (elapsed < totalMs) {
                  requestAnimationFrame(stepFrame);
                } else {
                  resolve();
                }
              };
              requestAnimationFrame(stepFrame);
            });

            recorder.stop();
            await stopped;

            const ext = this.videoMime.includes('mp4') ? 'mp4' : 'webm';
            const blob = new Blob(chunks, { type: this.videoMime.split(';')[0] });
            this.downloadBlob(blob, `${this.slugName()}-${preset.id}-${fps}fps.${ext}`);
            this.showToast(`Saved ${preset.label} ${ext.toUpperCase()} (${durSec}s · ${fps}fps)`);
          } catch (err) {
            this.showToast('Video recording failed — try 1080p');
          } finally {
            if (savedGusts) this.gusts = savedGusts;
            if (stream) stream.getTracks().forEach(tr => tr.stop());
            this.isRecording = false;
            this.renderVideoPopover();
          }
        }
      }

      // Boot Calyx when DOM is ready
      window.addEventListener('DOMContentLoaded', () => {
        new CalyxApp();
      });
    })();
  </script>
</body>
</html>
