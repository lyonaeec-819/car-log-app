[index.html](https://github.com/user-attachments/files/35813786/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="私人车志" />
  <meta name="theme-color" content="#0b0d11" />
  <link rel="manifest" href="./manifest.json" />
  <title>私人车辆志</title>
  <style>
    :root {
      --bg: #0b0d11;
      --surface: #141820;
      --surface-2: #1c222d;
      --border: rgba(255, 255, 255, 0.08);
      --border-strong: rgba(255, 255, 255, 0.16);
      --text: #f3f5f8;
      --text-muted: #8e98a8;
      --text-soft: #5f697a;
      --accent: #d4af6a;
      --accent-soft: rgba(212, 175, 106, 0.14);
      --green: #34c759;
      --green-soft: rgba(52, 199, 89, 0.14);
      --blue: #5aa9ff;
      --blue-soft: rgba(90, 169, 255, 0.14);
      --amber: #f5a623;
      --amber-soft: rgba(245, 166, 35, 0.15);
      --red: #ff5c5c;
      --red-soft: rgba(255, 92, 92, 0.15);
      --purple: #b482ff;
      --radius: 18px;
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    body.light {
      --bg: #f4f5f7;
      --surface: #ffffff;
      --surface-2: #f1f3f6;
      --border: rgba(15, 23, 42, 0.08);
      --border-strong: rgba(15, 23, 42, 0.15);
      --text: #111827;
      --text-muted: #64748b;
      --text-soft: #94a3b8;
      --accent: #9a7432;
      --accent-soft: rgba(154, 116, 50, 0.12);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Hiragino Sans GB", sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      font-variant-numeric: tabular-nums;
      padding-bottom: calc(82px + var(--safe-bottom));
    }

    /* Privacy Gate */
    .gate-screen {
      min-height: 100vh; display: none; align-items: center; justify-content: center; padding: 20px;
    }
    .gate-screen.show { display: flex; }
    .gate-card {
      width: 100%; max-width: 420px; background: var(--surface);
      border: 1px solid var(--border); border-radius: 22px; padding: 28px 22px;
    }
    .gate-card h1 { font-size: 19px; font-weight: 700; margin-bottom: 6px; }
    .gate-card p { font-size: 13px; color: var(--text-muted); margin-bottom: 18px; }

    /* Topbar */
    .topbar {
      position: sticky; top: 0; z-index: 40;
      backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
      background: rgba(11, 13, 17, 0.84);
      border-bottom: 1px solid var(--border);
    }
    body.light .topbar { background: rgba(244, 245, 247, 0.88); }
    .topbar-inner {
      max-width: 1040px; margin: 0 auto; padding: 12px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
    }
    .brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .brand-title { font-size: 16px; font-weight: 700; letter-spacing: 0.3px; }
    .sync-chip {
      font-size: 11.5px; color: var(--text-muted);
      display: inline-flex; align-items: center; gap: 6px;
      background: var(--surface); border: 1px solid var(--border);
      padding: 4px 10px; border-radius: 999px; cursor: pointer;
    }
    .dot { width: 6px; height: 6px; border-radius: 50%; background: var(--text-soft); }
    .dot.ok { background: var(--green); }
    .dot.syncing { background: var(--amber); animation: pulse 1s infinite; }
    .dot.err { background: var(--red); }
    @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.3; } }

    .icon-action {
      width: 34px; height: 34px; border-radius: 10px;
      border: 1px solid var(--border); background: var(--surface);
      color: var(--text); cursor: pointer; display: grid; place-items: center; font-size: 15px;
    }

    /* Main Container */
    .container {
      max-width: 1040px; margin: 0 auto; padding: 16px;
      display: grid; grid-template-columns: 360px minmax(0, 1fr); gap: 20px; align-items: start;
    }

    /* Vehicle Photo Hero */
    .car-column { position: sticky; top: 72px; }
    .car-hero {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--radius); overflow: hidden;
    }
    .car-photo-wrap {
      position: relative; width: 100%; aspect-ratio: 16 / 10.5;
      background: #07080b; overflow: hidden; cursor: zoom-in;
      display: flex; align-items: center; justify-content: center;
    }
    .car-photo {
      width: 100%; height: 100%; object-fit: cover; object-position: center 55%; display: block;
    }
    .car-photo-empty { text-align: center; padding: 20px; color: var(--text-muted); font-size: 13px; }
    .car-photo-scrim {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(11, 13, 17, 0.9) 0%, rgba(11, 13, 17, 0.14) 44%, transparent 72%);
      pointer-events: none;
    }
    .car-caption {
      position: absolute; bottom: 14px; left: 16px; right: 16px;
    }
    .car-name { color: #fff; font-size: 17px; font-weight: 700; letter-spacing: 0.3px; }
    .plates { display: flex; align-items: center; gap: 7px; margin-top: 6px; flex-wrap: wrap; }
    .plate-hk {
      background: #f8fafc; color: #0f172a;
      border-radius: 5px; padding: 2px 9px; font-weight: 800; font-size: 13px; letter-spacing: 1px;
    }
    .plate-gd {
      background: rgba(12, 15, 22, 0.92); color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.65);
      border-radius: 5px; padding: 2px 9px; font-weight: 700; font-size: 12.5px; letter-spacing: 0.6px;
    }

    /* Single Clean Status Strip */
    .car-status-strip {
      padding: 12px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      font-size: 12.5px; color: var(--text-muted);
    }
    .car-status-strip strong { color: var(--text); font-weight: 600; }
    .stay-banner {
      padding: 10px 16px;
      background: var(--blue-soft);
      border-top: 1px solid var(--border);
      font-size: 12.5px; color: var(--blue);
      display: none; align-items: center; justify-content: space-between; gap: 8px;
    }
    .stay-banner.warn { background: var(--amber-soft); color: var(--amber); }
    .stay-banner.danger { background: var(--red-soft); color: var(--red); }

    /* Workspace */
    .workspace { display: flex; flex-direction: column; gap: 14px; min-width: 0; }
    .mode-bar { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
    .segmented {
      display: inline-flex; background: var(--surface); border: 1px solid var(--border);
      border-radius: 12px; padding: 3px; gap: 3px;
    }
    .seg-btn {
      border: none; background: transparent; color: var(--text-muted);
      padding: 7px 20px; border-radius: 9px; font-size: 14px; font-weight: 600; cursor: pointer;
    }
    .seg-btn.active { background: var(--surface-2); color: var(--text); }

    /* Buttons */
    .btn {
      appearance: none; border: 1px solid var(--border);
      background: var(--surface-2); color: var(--text);
      padding: 8px 14px; border-radius: 10px; font-size: 13px; font-weight: 500;
      cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      white-space: nowrap;
    }
    .btn-primary { background: var(--accent); border-color: transparent; color: #121418; font-weight: 650; }
    .btn-sm { padding: 6px 11px; font-size: 12px; }
    .btn-danger { color: var(--red); background: var(--red-soft); border-color: transparent; }
    .btn-full { width: 100%; }

    /* Clean Sheet */
    .sheet {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--radius); overflow: hidden;
    }

    /* Annual Header */
    .year-header {
      padding: 14px 16px; border-bottom: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
    }
    .year-nav { display: flex; align-items: center; gap: 10px; }
    .year-arrow {
      width: 30px; height: 30px; border-radius: 8px;
      border: 1px solid var(--border); background: var(--surface-2);
      color: var(--text); cursor: pointer; font-size: 15px; display: grid; place-items: center;
    }
    .year-title { font-size: 16.5px; font-weight: 700; }
    .year-range { font-size: 11.5px; color: var(--text-muted); }
    .year-progress {
      font-size: 12px; font-weight: 650; color: var(--accent);
      background: var(--accent-soft); padding: 4px 11px; border-radius: 999px; white-space: nowrap;
    }

    /* Clean List Rows */
    .list-row {
      padding: 15px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      border-bottom: 1px solid var(--border);
      cursor: pointer; transition: background 0.14s ease;
    }
    .list-row:last-child { border-bottom: none; }
    .list-row:hover { background: rgba(255, 255, 255, 0.025); }
    body.light .list-row:hover { background: rgba(15, 23, 42, 0.025); }

    .group-block { border-bottom: 1px solid var(--border); }
    .group-block:last-child { border-bottom: none; }
    .group-head { padding: 14px 16px 8px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
    .sub-rows { padding: 0 16px 10px 44px; display: flex; flex-direction: column; }
    .sub-row {
      position: relative; padding: 10px 10px 10px 14px; border-radius: 10px;
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      cursor: pointer; transition: background 0.14s ease;
    }
    .sub-row::before {
      content: ''; position: absolute; left: 0; top: 8px; bottom: 8px; width: 2px;
      background: var(--border-strong); border-radius: 2px;
    }
    .sub-row:hover { background: rgba(255, 255, 255, 0.035); }
    body.light .sub-row:hover { background: rgba(15, 23, 42, 0.035); }

    .row-left { display: flex; align-items: center; gap: 12px; min-width: 0; }
    .status-ring {
      width: 22px; height: 22px; border-radius: 50%; flex-shrink: 0;
      border: 1.8px solid var(--text-soft); display: grid; place-items: center;
      font-size: 12px; font-weight: 700; color: transparent;
    }
    .status-ring.sm { width: 18px; height: 18px; font-size: 10.5px; }
    .status-ring.done { background: var(--green-soft); border-color: var(--green); color: var(--green); }
    .status-ring.partial { background: var(--amber-soft); border-color: var(--amber); color: var(--amber); font-size: 10px; }

    .row-content { min-width: 0; }
    .row-title { font-size: 14.5px; font-weight: 600; color: var(--text); display: flex; align-items: center; gap: 7px; flex-wrap: wrap; }
    .row-sub {
      font-size: 12px; color: var(--text-muted); margin-top: 2px;
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    }
    .row-right { flex-shrink: 0; text-align: right; }
    .row-action-text {
      font-size: 12px; font-weight: 600; color: var(--accent);
      padding: 5px 11px; border-radius: 8px; background: var(--accent-soft);
    }
    .row-date { font-size: 12.5px; font-weight: 600; color: var(--green); }
    .row-by { font-size: 11px; color: var(--text-soft); margin-top: 1px; }

    .mini-badge {
      font-size: 11px; font-weight: 600; padding: 1px 7px; border-radius: 999px;
    }
    .badge-blue { background: var(--blue-soft); color: var(--blue); }
    .badge-amber { background: var(--amber-soft); color: var(--amber); }
    .badge-red { background: var(--red-soft); color: var(--red); }
    .badge-green { background: var(--green-soft); color: var(--green); }

    .sheet-footer { padding: 12px 16px; border-top: 1px solid var(--border); text-align: center; }
    .text-link-btn { background: none; border: none; color: var(--text-muted); font-size: 13px; cursor: pointer; padding: 4px 10px; }
    .text-link-btn:hover { color: var(--accent); }

    /* Daily Toolbar */
    .daily-toolbar {
      padding: 12px 16px; border-bottom: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
    }
    .filter-tabs { display: flex; gap: 4px; flex-wrap: wrap; }
    .ftab {
      border: none; background: transparent; color: var(--text-muted);
      padding: 5px 10px; border-radius: 999px; font-size: 12.5px; font-weight: 500; cursor: pointer;
    }
    .ftab.active { background: var(--accent-soft); color: var(--accent); font-weight: 650; }
    .year-select {
      background: var(--surface-2); border: 1px solid var(--border); color: var(--text);
      padding: 5px 9px; border-radius: 8px; font-size: 12px; outline: none;
    }

    .daily-dot { width: 9px; height: 9px; border-radius: 50%; flex-shrink: 0; }
    .dot-mainland { background: var(--blue); }
    .dot-return_hk { background: var(--green); }
    .dot-service  { background: var(--amber); }
    .dot-ignition { background: var(--green); }
    .dot-fuel_tire { background: var(--purple); }
    .dot-other_daily { background: var(--text-muted); }

    .empty-box { padding: 44px 20px; text-align: center; color: var(--text-muted); font-size: 13px; }

    /* Mobile Bottom Bar */
    .bottom-nav {
      display: none; position: fixed; bottom: 0; left: 0; right: 0; z-index: 60;
      background: rgba(15, 18, 24, 0.94);
      backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
      border-top: 1px solid var(--border);
      padding: 8px 16px calc(8px + var(--safe-bottom));
      grid-template-columns: 1fr auto 1fr; align-items: center; gap: 12px;
    }
    body.light .bottom-nav { background: rgba(255, 255, 255, 0.95); }
    .bnav-btn {
      border: none; background: transparent; color: var(--text-muted);
      display: flex; flex-direction: column; align-items: center; gap: 2px;
      font-size: 11.5px; font-weight: 500; cursor: pointer; padding: 4px 0;
    }
    .bnav-btn.active { color: var(--accent); font-weight: 700; }
    .bnav-ico { font-size: 18px; line-height: 1.1; }
    .bnav-add {
      height: 40px; padding: 0 22px; border-radius: 999px; border: none;
      background: var(--accent); color: #121418; font-size: 14px; font-weight: 700; cursor: pointer;
    }

    /* Modals */
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(0, 0, 0, 0.72);
      backdrop-filter: blur(6px); z-index: 100;
      display: none; align-items: flex-end; justify-content: center;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--surface); border-top: 1px solid var(--border-strong);
      border-radius: 22px 22px 0 0; width: 100%; max-width: 500px;
      max-height: 90vh; overflow-y: auto;
      padding: 20px 20px calc(22px + var(--safe-bottom));
    }
    @media (min-width: 640px) {
      .modal-backdrop { align-items: center; padding: 18px; }
      .modal { border: 1px solid var(--border-strong); border-radius: 22px; padding: 22px; }
    }
    .modal-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 16px; }
    .modal-head h3 { font-size: 16.5px; font-weight: 700; }
    .close-x {
      width: 30px; height: 30px; border-radius: 8px; border: none;
      background: var(--surface-2); color: var(--text-muted); cursor: pointer;
    }

    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .form-group { display: flex; flex-direction: column; gap: 5px; }
    .form-group.full { grid-column: 1 / -1; }
    .form-group label { font-size: 12px; color: var(--text-muted); }
    .form-control {
      background: var(--surface-2); border: 1px solid var(--border-strong); color: var(--text);
      padding: 10px 12px; border-radius: 10px; font-size: 14px; font-family: inherit;
      outline: none; width: 100%;
    }
    .form-control:focus { border-color: var(--accent); }
    textarea.form-control { min-height: 66px; resize: vertical; }
    .chip-row { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 4px; }
    .chip {
      border: 1px solid var(--border); background: var(--surface-2); color: var(--text-muted);
      padding: 4px 10px; border-radius: 999px; font-size: 11.5px; cursor: pointer;
    }
    .chip:hover { border-color: var(--accent); color: var(--accent); }

    .notice-box {
      background: var(--accent-soft); border: 1px solid rgba(212, 175, 106, 0.28);
      padding: 10px 12px; border-radius: 10px; font-size: 12px; color: var(--text);
      display: flex; align-items: center; gap: 8px;
    }
    .notice-blue {
      background: var(--blue-soft); border-color: rgba(90, 169, 255, 0.28); color: var(--blue);
    }

    .modal-foot {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      margin-top: 18px; padding-top: 14px; border-top: 1px solid var(--border);
    }

    .settings-block { padding: 14px 0; border-bottom: 1px solid var(--border); }
    .settings-block:last-of-type { border-bottom: none; }
    .settings-block h4 { font-size: 13.5px; font-weight: 700; margin-bottom: 10px; }

    /* Lightbox & Toast */
    .lightbox {
      position: fixed; inset: 0; background: rgba(0,0,0,0.94); z-index: 130;
      display: none; align-items: center; justify-content: center; padding: 16px; cursor: zoom-out;
    }
    .lightbox.open { display: flex; }
    .lightbox img { max-width: 96vw; max-height: 88vh; border-radius: 12px; }

    .toast {
      position: fixed; bottom: calc(86px + var(--safe-bottom)); left: 50%;
      transform: translateX(-50%) translateY(24px);
      background: #1c222d; color: #fff; border: 1px solid rgba(212, 175, 106, 0.4);
      padding: 9px 16px; border-radius: 999px; font-size: 13px; white-space: nowrap;
      opacity: 0; pointer-events: none; transition: all 0.22s ease; z-index: 150;
    }
    .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

    @media (max-width: 860px) {
      .container { grid-template-columns: 1fr; padding: 12px; gap: 12px; }
      .car-column { position: static; }
      .mode-bar { display: none; }
      .bottom-nav { display: grid; }
    }
    @media (max-width: 480px) {
      .form-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <!-- Privacy Gate (Only when hosted online & not yet unlocked) -->
  <div class="gate-screen" id="gateScreen">
    <div class="gate-card">
      <h1>私人车辆志 · 解锁</h1>
      <p>连接你的 GitHub 私有仓库以同步车辆照片、年志与日志。</p>
      <div class="form-group" style="margin-bottom:12px;">
        <label>粘贴分享配置码（第 2 位记录人）</label>
        <input type="text" class="form-control" id="gateShareCode" placeholder="粘贴车主发给你的配置码" />
      </div>
      <div class="form-group" style="margin-bottom:14px;">
        <label>你的称呼</label>
        <input type="text" class="form-control" id="gateRecorderName" placeholder="例如：车主 / 家人 / 司机" />
      </div>
      <button class="btn btn-primary btn-full" onclick="connectFromGateCode()" style="margin-bottom:14px;">连接私有仓库</button>

      <details>
        <summary style="font-size:12.5px; color:var(--accent); cursor:pointer;">首次手动填写 GitHub 私有仓库</summary>
        <div class="form-grid" style="margin-top:10px;">
          <div class="form-group full">
            <label>私有仓库（用户名/仓库名）</label>
            <input type="text" class="form-control" id="gateRepo" placeholder="yourname/car-log-private" />
          </div>
          <div class="form-group full">
            <label>Fine-Grained Token</label>
            <input type="password" class="form-control" id="gateToken" placeholder="github_pat_..." />
          </div>
        </div>
        <button class="btn btn-full" style="margin-top:10px;" onclick="connectFromGateManual()">保存并连接</button>
      </details>

      <div style="margin-top:16px; text-align:center;">
        <button class="text-link-btn" onclick="enterLocalDemoMode()">暂不联网，离线试用</button>
      </div>
    </div>
  </div>

  <!-- App Shell -->
  <div id="appShell" style="display:none;">
    <header class="topbar">
      <div class="topbar-inner">
        <div class="brand">
          <div class="brand-title" id="brandTitle">私人车辆志</div>
          <div class="sync-chip" onclick="syncNow()" title="点击立即同步">
            <span class="dot" id="syncDot"></span>
            <span id="syncText">本地预览</span>
          </div>
        </div>
        <button class="icon-action" onclick="openSettingsModal()" title="设置与云同步">⚙️</button>
      </div>
    </header>

    <main class="container">
      <!-- Vehicle Photo Hero -->
      <aside class="car-column">
        <section class="car-hero">
          <div class="car-photo-wrap" id="carPhotoWrap" title="点击查看大图">
            <img src="" alt="车辆照片" class="car-photo" id="carPhotoImg" style="display:none;" />
            <div class="car-photo-empty" id="carPhotoEmpty">
              <div>尚未上传车辆照片</div>
              <div style="font-size:11.5px; margin-top:4px;">点右上角 ⚙️ 上传至私有仓库</div>
            </div>
            <div class="car-photo-scrim"></div>
            <div class="car-caption">
              <div class="car-name" id="uiCarModel">我的座驾</div>
              <div class="plates">
                <span class="plate-hk" id="uiPlateHK" style="display:none;"></span>
                <span class="plate-gd" id="uiPlateGD" style="display:none;"></span>
              </div>
            </div>
          </div>

          <div class="car-status-strip">
            <span id="summaryLeft">上次点火：—</span>
            <span>记录人：<strong id="uiRecorderName">车主</strong></span>
          </div>

          <!-- Active Mainland 90-Day Stay Reminder Banner -->
          <div class="stay-banner" id="mainlandStayBanner">
            <span id="stayBannerText"></span>
            <button type="button" class="btn btn-sm" style="padding:4px 10px; font-weight:650; border-color:currentColor; color:inherit; background:transparent;" onclick="openReturnHKModal()">登记返港</button>
          </div>
        </section>
      </aside>

      <!-- Main Workspace: 2 Clean Categories -->
      <section class="workspace">
        <div class="mode-bar">
          <div class="segmented">
            <button class="seg-btn active" id="tabAnnual" onclick="switchTab('annual')">年志 · 每年必办</button>
            <button class="seg-btn" id="tabDaily" onclick="switchTab('daily')">日志 · 随手记录</button>
          </div>
          <button class="btn btn-primary" onclick="handlePrimaryAdd()">+ 记一笔</button>
        </div>

        <!-- 1. ANNUAL VIEW (Calendar Year Jan 1 - Dec 31) -->
        <div id="viewAnnual" class="sheet">
          <div class="year-header">
            <div class="year-nav">
              <button class="year-arrow" onclick="changeAnnualYear(-1)" title="上一年">‹</button>
              <div>
                <div class="year-title" id="annualYearLabel">2026 年志</div>
                <div class="year-range" id="annualYearRange">2026-01-01 至 2026-12-31</div>
              </div>
              <button class="year-arrow" onclick="changeAnnualYear(1)" title="下一年">›</button>
            </div>
            <div class="year-progress" id="annualProgress">0 / 8 已办</div>
          </div>

          <div id="annualList"></div>

          <div class="sheet-footer">
            <button class="text-link-btn" onclick="openAnnualModal('other_annual')">+ 添加本年度其他必办事项</button>
          </div>
        </div>

        <!-- 2. DAILY VIEW (Ad-hoc Events) -->
        <div id="viewDaily" class="sheet" style="display:none;">
          <div class="daily-toolbar">
            <div class="filter-tabs" id="dailyFilters"></div>
            <select class="year-select" id="dailyYearFilter"></select>
          </div>
          <div id="dailyList"></div>
        </div>
      </section>
    </main>

    <!-- Mobile Bottom Bar -->
    <nav class="bottom-nav">
      <button class="bnav-btn active" id="bnavAnnual" onclick="switchTab('annual')">
        <span class="bnav-ico">📅</span><span>年志</span>
      </button>
      <button class="bnav-add" onclick="handlePrimaryAdd()">＋ 记一笔</button>
      <button class="bnav-btn" id="bnavDaily" onclick="switchTab('daily')">
        <span class="bnav-ico">📝</span><span>日志</span>
      </button>
    </nav>
  </div>

  <!-- Annual Modal -->
  <div class="modal-backdrop" id="annualModal">
    <div class="modal">
      <div class="modal-head">
        <h3 id="annualModalTitle">登记年志</h3>
        <button class="close-x" onclick="closeModal('annualModal')">✕</button>
      </div>
      <form id="annualForm">
        <input type="hidden" id="annualId" />
        <div class="form-grid">
          <div class="form-group">
            <label>所属自然年度</label>
            <input type="number" class="form-control" id="annualYearInput" min="2015" max="2050" required />
          </div>
          <div class="form-group">
            <label>必办事项</label>
            <select class="form-control" id="annualCategory" required onchange="toggleAnnualDynamic()">
              <option value="approval_ext">办理批文延期</option>
              <option value="customs">海关车辆信息报备</option>
              <option value="border">边检报备（海关24h同步）</option>
              <option value="cn_insurance">年度保险 · 大陆保险</option>
              <option value="hk_insurance">年度保险 · 香港保险</option>
              <option value="hk_inspect">年审验车 · 香港年审</option>
              <option value="cn_inspect">年审验车 · 大陆验车</option>
              <option value="closed_road">办理禁区纸</option>
              <option value="company_annual">公司年审</option>
              <option value="driver_medical">驾驶员提交身体条件证明</option>
              <option value="other_annual">其他年度事项</option>
            </select>
          </div>

          <div class="form-group full" id="annualCustomTitleWrap" style="display:none;">
            <label>事项名称</label>
            <input type="text" class="form-control" id="annualTitle" placeholder="输入年度事项名称" />
          </div>

          <div class="form-group full" id="customsSyncWrap" style="display:none;">
            <label class="notice-box" style="cursor:pointer;">
              <input type="checkbox" id="annualSyncBorder" checked style="width:16px; height:16px; accent-color:var(--accent);" />
              <span>同时登记本年度「边检报备」（海关报完后 24 小时内自动同步）</span>
            </label>
          </div>

          <div class="form-group">
            <label>办理日期 *</label>
            <input type="date" class="form-control" id="annualDoneDate" required />
          </div>
          <div class="form-group">
            <label>本年截止日 / 有效至（选填）</label>
            <input type="date" class="form-control" id="annualDeadline" />
          </div>

          <div class="form-group">
            <label>费用（选填）</label>
            <input type="number" step="0.01" class="form-control" id="annualCost" placeholder="例如 3200" />
          </div>
          <div class="form-group">
            <label>币种</label>
            <select class="form-control" id="annualCurrency">
              <option value="HKD">HKD 港币</option>
              <option value="RMB">RMB 人民币</option>
            </select>
          </div>

          <div class="form-group full">
            <label>备注（选填：保单号、批文号、办理点等）</label>
            <textarea class="form-control" id="annualNote" placeholder="可留空"></textarea>
          </div>
        </div>
        <div class="modal-foot">
          <button type="button" class="btn btn-danger btn-sm" id="btnDeleteAnnual" style="display:none;" onclick="deleteCurrentAnnual()">删除</button>
          <div style="display:flex; gap:8px; margin-left:auto;">
            <button type="button" class="btn" onclick="closeModal('annualModal')">取消</button>
            <button type="submit" class="btn btn-primary">保存</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- Daily Modal -->
  <div class="modal-backdrop" id="dailyModal">
    <div class="modal">
      <div class="modal-head">
        <h3 id="dailyModalTitle">记一笔日志</h3>
        <button class="close-x" onclick="closeModal('dailyModal')">✕</button>
      </div>
      <form id="dailyForm">
        <input type="hidden" id="dailyId" />
        <div class="form-grid">
          <div class="form-group">
            <label>事件类型</label>
            <select class="form-control" id="dailyCategory" required onchange="updateDailyDynamicFields()">
              <option value="mainland">进入大陆（90天停留提醒）</option>
              <option value="return_hk">返回香港（结束本次大陆停留）</option>
              <option value="ignition">车辆点火启动</option>
              <option value="service">车辆维修</option>
              <option value="fuel_tire">加油 / 充气 / 充电</option>
              <option value="other_daily">其他日常记录</option>
            </select>
          </div>
          <div class="form-group">
            <label id="dailyDateLabel">发生日期</label>
            <input type="date" class="form-control" id="dailyDate" required />
          </div>

          <!-- Mainland (with 90-day limit) -->
          <div class="form-group full dyn-field dyn-mainland">
            <div class="notice-box notice-blue">
              粤港两地车单次进入大陆停留不超过 90 天，留空“返港日期”将自动开启停留倒计时提醒。
            </div>
          </div>
          <div class="form-group dyn-field dyn-mainland">
            <label>入境口岸</label>
            <input type="text" class="form-control" id="dailyPort" placeholder="如：深圳湾口岸" />
            <div class="chip-row">
              <button type="button" class="chip" onclick="setVal('dailyPort','深圳湾口岸')">深圳湾</button>
              <button type="button" class="chip" onclick="setVal('dailyPort','港珠澳大桥')">港珠澳</button>
              <button type="button" class="chip" onclick="setVal('dailyPort','皇岗口岸')">皇岗</button>
              <button type="button" class="chip" onclick="setVal('dailyPort','莲塘口岸')">莲塘</button>
            </div>
          </div>
          <div class="form-group dyn-field dyn-mainland">
            <label>返回香港日期（未返港留空）</label>
            <input type="date" class="form-control" id="dailyReturnDate" />
          </div>
          <div class="form-group full dyn-field dyn-mainland">
            <label>返港口岸（选填）</label>
            <input type="text" class="form-control" id="dailyReturnPort" placeholder="如与入境口岸相同可留空" />
          </div>

          <!-- Quick Return to HK -->
          <div class="form-group full dyn-field dyn-return_hk" style="display:none;">
            <div class="notice-box notice-blue" id="returnHkHint"></div>
          </div>
          <div class="form-group full dyn-field dyn-return_hk" style="display:none;">
            <label>返港口岸（选填）</label>
            <input type="text" class="form-control" id="dailyReturnHkPort" placeholder="如：深圳湾口岸" />
            <div class="chip-row">
              <button type="button" class="chip" onclick="setVal('dailyReturnHkPort','深圳湾口岸')">深圳湾</button>
              <button type="button" class="chip" onclick="setVal('dailyReturnHkPort','港珠澳大桥')">港珠澳</button>
              <button type="button" class="chip" onclick="setVal('dailyReturnHkPort','皇岗口岸')">皇岗</button>
              <button type="button" class="chip" onclick="setVal('dailyReturnHkPort','莲塘口岸')">莲塘</button>
            </div>
          </div>

          <!-- Ignition (duration + moved or stationary) -->
          <div class="form-group dyn-field dyn-ignition" style="display:none;">
            <label>启动时长（分钟）*</label>
            <input type="number" min="1" max="600" class="form-control" id="dailyDuration" placeholder="例如 15" />
            <div class="chip-row">
              <button type="button" class="chip" onclick="setVal('dailyDuration',10)">10分</button>
              <button type="button" class="chip" onclick="setVal('dailyDuration',15)">15分</button>
              <button type="button" class="chip" onclick="setVal('dailyDuration',20)">20分</button>
              <button type="button" class="chip" onclick="setVal('dailyDuration',30)">30分</button>
            </div>
          </div>
          <div class="form-group dyn-field dyn-ignition" style="display:none;">
            <label>是否移动</label>
            <select class="form-control" id="dailyMoved">
              <option value="原地未移动">原地热车（未移动）</option>
              <option value="车库内小幅移动">车库内小幅移动</option>
              <option value="开出上路行驶">开出上路行驶</option>
            </select>
          </div>
          <div class="form-group full dyn-field dyn-ignition" style="display:none;">
            <label>启动时间（选填）</label>
            <input type="time" class="form-control" id="dailyStartTime" />
          </div>

          <!-- Service / Repair -->
          <div class="form-group full dyn-field dyn-service" style="display:none;">
            <label>维修 / 保养内容</label>
            <input type="text" class="form-control" id="dailyServiceItem" placeholder="如：换机油机滤、更换电瓶、检修刹车" />
          </div>
          <div class="form-group dyn-field dyn-service" style="display:none;">
            <label>费用（选填）</label>
            <input type="number" step="0.01" class="form-control" id="dailyCost" placeholder="例如 2800" />
          </div>
          <div class="form-group dyn-field dyn-service" style="display:none;">
            <label>币种</label>
            <select class="form-control" id="dailyCurrency">
              <option value="HKD">HKD 港币</option>
              <option value="RMB">RMB 人民币</option>
            </select>
          </div>

          <!-- Fuel / Tire Air / Battery Charge -->
          <div class="form-group dyn-field dyn-fuel_tire" style="display:none;">
            <label>具体项目</label>
            <select class="form-control" id="dailyFuelTireType">
              <option value="车辆加油">车辆加油</option>
              <option value="轮胎充气">轮胎充气</option>
              <option value="蓄电池充电">蓄电池充电（维修店）</option>
              <option value="加油 + 轮胎充气">加油 + 轮胎充气</option>
              <option value="充电 + 轮胎充气">蓄电池充电 + 轮胎充气</option>
            </select>
          </div>
          <div class="form-group dyn-field dyn-fuel_tire" style="display:none;">
            <label>详情 / 门店 / 费用（选填）</label>
            <input type="text" class="form-control" id="dailyFuelTireDetail" placeholder="如：维修店电瓶充电 / 加满98# / 胎压2.5" />
          </div>

          <div class="form-group full">
            <label>当前里程 km（选填）</label>
            <input type="number" class="form-control" id="dailyMileage" placeholder="可留空" />
          </div>
          <div class="form-group full">
            <label>备注（选填）</label>
            <textarea class="form-control" id="dailyNote" placeholder="可留空"></textarea>
          </div>
        </div>
        <div class="modal-foot">
          <button type="button" class="btn btn-danger btn-sm" id="btnDeleteDaily" style="display:none;" onclick="deleteCurrentDaily()">删除</button>
          <div style="display:flex; gap:8px; margin-left:auto;">
            <button type="button" class="btn" onclick="closeModal('dailyModal')">取消</button>
            <button type="submit" class="btn btn-primary">保存</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- Settings Modal -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal">
      <div class="modal-head">
        <h3>设置与双人同步</h3>
        <button class="close-x" onclick="closeModal('settingsModal')">✕</button>
      </div>

      <div class="settings-block">
        <h4>记录人与外观</h4>
        <div class="form-grid">
          <div class="form-group">
            <label>当前记录人</label>
            <input type="text" class="form-control" id="setRecorder" placeholder="车主 / 家人 / 司机" />
          </div>
          <div class="form-group">
            <label>界面主题</label>
            <button type="button" class="btn" onclick="toggleTheme()">切换深色 / 浅色</button>
          </div>
        </div>
      </div>

      <div class="settings-block">
        <h4>GitHub 私有仓库同步</h4>
        <div class="form-grid">
          <div class="form-group full">
            <label>私有仓库（用户名/仓库名）</label>
            <input type="text" class="form-control" id="setRepo" placeholder="yourname/car-log-private" />
          </div>
          <div class="form-group full">
            <label>Fine-Grained Token（仅限该私有库 Contents 读写）</label>
            <input type="password" class="form-control" id="setToken" placeholder="github_pat_..." />
          </div>
        </div>
        <div style="display:flex; gap:8px; margin-top:10px; flex-wrap:wrap;">
          <button class="btn btn-primary btn-sm" onclick="saveSyncSettings()">保存并同步</button>
          <button class="btn btn-sm" onclick="copyShareCode()">复制第2人配置码</button>
          <button class="btn btn-sm" onclick="document.getElementById('photoUploadInput').click()">上传车辆照片</button>
          <input type="file" id="photoUploadInput" accept="image/*" style="display:none" />
        </div>
      </div>

      <div class="settings-block">
        <h4>车辆与车牌信息</h4>
        <div class="form-grid">
          <div class="form-group full">
            <label>车型</label>
            <input type="text" class="form-control" id="setModel" />
          </div>
          <div class="form-group">
            <label>香港车牌</label>
            <input type="text" class="form-control" id="setPlateHK" />
          </div>
          <div class="form-group">
            <label>大陆粤港牌</label>
            <input type="text" class="form-control" id="setPlateGD" />
          </div>
        </div>
        <button class="btn btn-sm" style="margin-top:10px;" onclick="saveVehicleInfo()">保存车辆信息</button>
      </div>

      <div class="settings-block">
        <h4>备份与导出</h4>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn btn-sm" onclick="exportJson()">导出 JSON</button>
          <button class="btn btn-sm" onclick="document.getElementById('fileImport').click()">导入 JSON</button>
          <button class="btn btn-sm" onclick="exportCsv()">导出 CSV</button>
          <button class="btn btn-sm btn-danger" onclick="disconnectSync()">清除本机密钥</button>
          <input type="file" id="fileImport" accept=".json" style="display:none" />
        </div>
      </div>
    </div>
  </div>

  <!-- Lightbox -->
  <div class="lightbox" id="lightbox" onclick="this.classList.remove('open')">
    <img src="" alt="车辆大图" id="lightboxImg" />
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const DATA_KEY = 'carlog_data_v3';
    const CONF_KEY = 'carlog_sync_conf_v2';
    const PHOTO_KEY = 'carlog_photo_cache_v2';
    const THEME_KEY = 'carlog_theme_v2';
    const IS_LOCAL_FILE = location.protocol === 'file:';

    // 每年必办事项（按自然年 1月1日 - 12月31日）
    const ANNUAL_ITEMS = [
      { key: 'approval_ext',   label: '办理批文延期', hint: '粤港两地牌批文续期' },
      { key: 'customs',        label: '海关车辆信息报备', hint: '报完后 24 小时内同步至边检' },
      { key: 'border',         label: '边检报备', hint: '随海关报备 24 小时内自动同步' },
      {
        key: 'insurance_group',
        label: '年度保险',
        children: [
          { key: 'cn_insurance', label: '大陆保险', hint: '内地交强险与商业险' },
          { key: 'hk_insurance', label: '香港保险', hint: '香港车辆年度保险' }
        ]
      },
      {
        key: 'inspect_group',
        label: '年审验车',
        children: [
          { key: 'hk_inspect', label: '香港年审', hint: '香港年度验车与牌费' },
          { key: 'cn_inspect', label: '大陆验车', hint: '内地检测站年度上线检验' }
        ]
      },
      { key: 'closed_road',    label: '办理禁区纸', hint: '封闭道路通行许可证续期' },
      { key: 'company_annual', label: '公司年审', hint: '持牌公司年度审核与续期' },
      { key: 'driver_medical', label: '驾驶员提交身体条件证明', hint: '每年 8月29日—9月29日 之间提交' }
    ];

    const CORE_KEYS = ANNUAL_ITEMS.flatMap(x => x.children ? x.children.map(c => c.key) : [x.key]);
    const ANNUAL_MAP = {
      ...Object.fromEntries(ANNUAL_ITEMS.flatMap(x => x.children ? x.children.map(c => [c.key, { ...c, label: `${x.label} · ${c.label}` }]) : [[x.key, x]])),
      other_annual: { key: 'other_annual', label: '其他年度事项' }
    };

    const DAILY_CATS = {
      mainland:    { label: '进入大陆', short: '进大陆' },
      return_hk:   { label: '返回香港', short: '返港' },
      ignition:    { label: '点火启动', short: '点火' },
      service:     { label: '车辆维修', short: '维修' },
      fuel_tire:   { label: '加油/充气/充电', short: '加油/充气/充电' },
      other_daily: { label: '其他日常', short: '其他' }
    };

    let syncConf = { repo: '', token: '', recorder: '车主', offlineAllowed: false };
    let state = {
      vehicle: { model: '', plateHK: '', plateGD: '' },
      annual: [],
      daily: [],
      deletedIds: []
    };

    let activeTab = 'annual';
    let selectedYear = new Date().getFullYear();
    let dailyFilter = 'all';
    let dailyYear = 'all';
    let isSyncing = false;

    function todayStr() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
    }

    function addDaysStr(dateStr, days) {
      const d = new Date(dateStr + 'T00:00:00');
      d.setDate(d.getDate() + days);
      return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
    }

    function daysBetween(a, b) {
      return Math.round((new Date(b + 'T00:00:00') - new Date(a + 'T00:00:00')) / 86400000);
    }

    function getRecordYear(item) {
      if (item.year) return Number(item.year);
      if (item.doneDate) return Number(item.doneDate.slice(0, 4));
      return new Date().getFullYear();
    }

    function uid() {
      return Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => el.classList.remove('show'), 2400);
    }

    function setSyncStatus(mode, text) {
      document.getElementById('syncDot').className = 'dot ' + (mode || '');
      document.getElementById('syncText').textContent = text;
    }

    function loadLocal() {
      try {
        syncConf = { repo: '', token: '', recorder: '车主', offlineAllowed: false, ...JSON.parse(localStorage.getItem(CONF_KEY) || '{}') };
      } catch {}
      try {
        const d = JSON.parse(localStorage.getItem(DATA_KEY) || localStorage.getItem('carlog_data_v2') || 'null');
        if (d) {
          state = {
            vehicle: {
              model: (d.vehicle && d.vehicle.model) ? d.vehicle.model : '',
              plateHK: (d.vehicle && d.vehicle.plateHK) ? d.vehicle.plateHK : '',
              plateGD: (d.vehicle && d.vehicle.plateGD) ? d.vehicle.plateGD : ''
            },
            annual: Array.isArray(d.annual) ? d.annual : [],
            daily: Array.isArray(d.daily) ? d.daily : [],
            deletedIds: Array.isArray(d.deletedIds) ? d.deletedIds : []
          };
        }
      } catch {}
      if (localStorage.getItem(THEME_KEY) === 'light') document.body.classList.add('light');
    }

    function saveLocal() {
      localStorage.setItem(DATA_KEY, JSON.stringify(state));
      localStorage.setItem(CONF_KEY, JSON.stringify(syncConf));
    }

    function hasCloudConfig() { return Boolean(syncConf.repo && syncConf.token); }

    function toBase64Utf8(str) {
      let bin = '';
      new TextEncoder().encode(str).forEach(b => bin += String.fromCharCode(b));
      return btoa(bin);
    }
    function fromBase64Utf8(b64) {
      const bin = atob(b64.replace(/\n/g, ''));
      return new TextDecoder().decode(Uint8Array.from(bin, c => c.charCodeAt(0)));
    }

    async function ghFetch(path, options = {}) {
      return fetch(`https://api.github.com/repos/${syncConf.repo}/contents/${path}`, {
        ...options,
        headers: {
          'Authorization': `Bearer ${syncConf.token}`,
          'Accept': 'application/vnd.github+json',
          'Content-Type': 'application/json',
          ...(options.headers || {})
        }
      });
    }

    function mergeList(localList, remoteList, deletedSet) {
      const map = new Map();
      [...remoteList, ...localList].forEach(item => {
        if (!item || !item.id || deletedSet.has(item.id)) return;
        const prev = map.get(item.id);
        if (!prev || (item.updatedAt || 0) >= (prev.updatedAt || 0)) map.set(item.id, item);
      });
      return Array.from(map.values());
    }

    async function pullAndMerge(pushAfter = false) {
      if (!hasCloudConfig()) {
        setSyncStatus('', IS_LOCAL_FILE ? '本地预览' : '离线');
        return false;
      }
      if (isSyncing) return false;
      isSyncing = true;
      setSyncStatus('syncing', '同步中');

      try {
        let remoteSha = null, remoteData = null;
        const res = await ghFetch(`data.json?t=${Date.now()}`);
        if (res.status === 200) {
          const json = await res.json();
          remoteSha = json.sha;
          remoteData = JSON.parse(fromBase64Utf8(json.content));
        } else if (res.status !== 404) {
          throw new Error(`HTTP ${res.status}`);
        }

        if (remoteData) {
          const deletedSet = new Set([...(state.deletedIds || []), ...(remoteData.deletedIds || [])]);
          state.annual = mergeList(state.annual, remoteData.annual || [], deletedSet);
          state.daily = mergeList(state.daily, remoteData.daily || [], deletedSet);
          state.deletedIds = Array.from(deletedSet).slice(-200);
          if (remoteData.vehicle && !pushAfter) state.vehicle = { ...state.vehicle, ...remoteData.vehicle };
        }

        if (pushAfter || !remoteData) {
          const body = {
            message: `Update by ${syncConf.recorder || '用户'}`,
            content: toBase64Utf8(JSON.stringify(state, null, 2))
          };
          if (remoteSha) body.sha = remoteSha;
          const putRes = await ghFetch('data.json', { method: 'PUT', body: JSON.stringify(body) });
          if (putRes.status === 409) { isSyncing = false; return await pullAndMerge(true); }
          if (!putRes.ok) throw new Error(`HTTP ${putRes.status}`);
        }

        saveLocal();
        renderAll();
        const now = new Date();
        setSyncStatus('ok', `已同步 ${String(now.getHours()).padStart(2,'0')}:${String(now.getMinutes()).padStart(2,'0')}`);
        isSyncing = false;
        return true;
      } catch (err) {
        setSyncStatus('err', '同步失败');
        showToast('同步失败：' + err.message);
        isSyncing = false;
        return false;
      }
    }

    async function loadPrivatePhoto() {
      const cached = localStorage.getItem(PHOTO_KEY);
      if (cached) applyPhotoSrc(cached);
      if (hasCloudConfig()) {
        try {
          const res = await ghFetch(`car.jpg?t=${Date.now()}`);
          if (res.status === 200) {
            const json = await res.json();
            if (json.content) {
              const dataUrl = 'data:image/jpeg;base64,' + json.content.replace(/\n/g, '');
              applyPhotoSrc(dataUrl);
              try { localStorage.setItem(PHOTO_KEY, dataUrl); } catch {}
              return;
            }
          }
        } catch {}
      }
      if (!cached && IS_LOCAL_FILE) applyPhotoSrc('./35373.JPG');
    }

    function applyPhotoSrc(src) {
      const img = document.getElementById('carPhotoImg');
      const empty = document.getElementById('carPhotoEmpty');
      img.onload = () => { img.style.display = 'block'; empty.style.display = 'none'; };
      img.onerror = () => { img.style.display = 'none'; empty.style.display = 'block'; };
      img.src = src;
      document.getElementById('lightboxImg').src = src;
    }

    async function uploadPhotoToPrivateRepo(file) {
      const dataUrl = await compressImage(file, 1500, 0.84);
      applyPhotoSrc(dataUrl);
      try { localStorage.setItem(PHOTO_KEY, dataUrl); } catch {}
      if (!hasCloudConfig()) return showToast('已更新本机照片');
      setSyncStatus('syncing', '上传照片');
      try {
        let sha = null;
        const check = await ghFetch('car.jpg');
        if (check.status === 200) sha = (await check.json()).sha;
        const body = { message: 'Update car photo', content: dataUrl.split(',')[1] };
        if (sha) body.sha = sha;
        const putRes = await ghFetch('car.jpg', { method: 'PUT', body: JSON.stringify(body) });
        if (!putRes.ok) throw new Error(`HTTP ${putRes.status}`);
        setSyncStatus('ok', '照片已同步');
        showToast('车辆照片已同步至私有仓库');
      } catch (err) {
        setSyncStatus('err', '上传失败');
        showToast('照片上传失败：' + err.message);
      }
    }

    function compressImage(file, maxW, quality) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = e => {
          const img = new Image();
          img.onload = () => {
            const scale = Math.min(1, maxW / img.width);
            const c = document.createElement('canvas');
            c.width = Math.round(img.width * scale);
            c.height = Math.round(img.height * scale);
            c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
            resolve(c.toDataURL('image/jpeg', quality));
          };
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    /* Boot & Gate */
    function initBoot() {
      loadLocal();
      const showApp = IS_LOCAL_FILE || hasCloudConfig() || syncConf.offlineAllowed;
      document.getElementById('gateScreen').classList.toggle('show', !showApp);
      document.getElementById('appShell').style.display = showApp ? 'block' : 'none';
      if (showApp) {
        renderAll();
        loadPrivatePhoto();
        if (hasCloudConfig()) pullAndMerge(false);
        else setSyncStatus('', IS_LOCAL_FILE ? '本地预览' : '离线');
      }
    }

    async function connectFromGateCode() {
      const code = document.getElementById('gateShareCode').value.trim();
      const rec = document.getElementById('gateRecorderName').value.trim() || '家人';
      if (!code) return alert('请粘贴配置码');
      try {
        const p = JSON.parse(fromBase64Utf8(code));
        if (!p.repo || !p.token) throw new Error();
        syncConf = { ...syncConf, repo: p.repo, token: p.token, recorder: rec };
        saveLocal();
        document.getElementById('gateScreen').classList.remove('show');
        document.getElementById('appShell').style.display = 'block';
        renderAll();
        await Promise.all([pullAndMerge(false), loadPrivatePhoto()]);
        showToast(`已连接，欢迎 ${rec}`);
      } catch { alert('配置码无效'); }
    }

    async function connectFromGateManual() {
      const repo = document.getElementById('gateRepo').value.trim();
      const token = document.getElementById('gateToken').value.trim();
      const rec = document.getElementById('gateRecorderName').value.trim() || '车主';
      if (!repo.includes('/') || !token) return alert('请填写完整的仓库名与 Token');
      syncConf = { ...syncConf, repo, token, recorder: rec };
      saveLocal();
      document.getElementById('gateScreen').classList.remove('show');
      document.getElementById('appShell').style.display = 'block';
      renderAll();
      await Promise.all([pullAndMerge(false), loadPrivatePhoto()]);
    }

    function enterLocalDemoMode() {
      syncConf.offlineAllowed = true;
      saveLocal();
      initBoot();
    }

    /* Navigation */
    function switchTab(tab) {
      activeTab = tab;
      document.getElementById('tabAnnual').classList.toggle('active', tab === 'annual');
      document.getElementById('tabDaily').classList.toggle('active', tab === 'daily');
      document.getElementById('bnavAnnual').classList.toggle('active', tab === 'annual');
      document.getElementById('bnavDaily').classList.toggle('active', tab === 'daily');
      document.getElementById('viewAnnual').style.display = tab === 'annual' ? 'block' : 'none';
      document.getElementById('viewDaily').style.display = tab === 'daily' ? 'block' : 'none';
    }

    function changeAnnualYear(delta) {
      selectedYear += delta;
      renderAnnual();
    }

    function handlePrimaryAdd() {
      if (activeTab === 'annual') openAnnualModal('approval_ext');
      else openDailyModal('ignition');
    }

    /* Renderers */
    function renderAll() {
      document.getElementById('uiCarModel').textContent = state.vehicle.model || '我的座驾';
      const hkEl = document.getElementById('uiPlateHK');
      const gdEl = document.getElementById('uiPlateGD');
      hkEl.textContent = state.vehicle.plateHK || '';
      hkEl.style.display = state.vehicle.plateHK ? 'inline-block' : 'none';
      gdEl.textContent = state.vehicle.plateGD || '';
      gdEl.style.display = state.vehicle.plateGD ? 'inline-block' : 'none';
      document.getElementById('brandTitle').textContent = state.vehicle.plateHK ? `${state.vehicle.plateHK} · 车志` : '私人车辆志';
      document.title = state.vehicle.plateHK ? `${state.vehicle.plateHK} 车辆志` : '私人车辆志';
      document.getElementById('uiRecorderName').textContent = syncConf.recorder || '车主';

      const today = todayStr();

      // Last ignition summary
      const ignitions = state.daily.filter(x => x.category === 'ignition')
        .sort((a, b) => (b.date + (b.startTime || '')).localeCompare(a.date + (a.startTime || '')));
      const sumLeft = document.getElementById('summaryLeft');
      if (ignitions.length > 0) {
        const last = ignitions[0];
        const ago = daysBetween(last.date, today);
        const agoTxt = ago === 0 ? '今天' : ago > 0 ? `${ago}天前` : last.date;
        sumLeft.innerHTML = `上次点火：<strong>${agoTxt}</strong>${last.duration ? `（${last.duration}分钟）` : ''}`;
      } else {
        sumLeft.innerHTML = `上次点火：<strong>暂无记录</strong>`;
      }

      // Active Mainland 3-month stay check
      const activeStay = state.daily
        .filter(x => x.category === 'mainland' && !x.returnDate)
        .sort((a, b) => (b.date || '').localeCompare(a.date || ''))[0];
      const banner = document.getElementById('mainlandStayBanner');
      if (activeStay && activeStay.date) {
        const limitDate = addDaysStr(activeStay.date, 90);
        const stayed = Math.max(1, daysBetween(activeStay.date, today) + 1);
        const leftDays = daysBetween(today, limitDate);
        banner.style.display = 'flex';
        banner.className = 'stay-banner' + (leftDays < 0 ? ' danger' : leftDays <= 14 ? ' warn' : '');
        document.getElementById('stayBannerText').textContent = leftDays < 0
          ? `⚠️ 已在大陆停留 ${stayed} 天（已超 90 天期限 ${Math.abs(leftDays)} 天）`
          : `在大陆第 ${stayed} 天 · 须于 ${limitDate} 前返港（剩 ${leftDays} 天）`;
      } else {
        banner.style.display = 'none';
      }

      renderAnnual();
      renderDaily();
    }

    function renderAnnual() {
      document.getElementById('annualYearLabel').textContent = `${selectedYear} 年志`;
      document.getElementById('annualYearRange').textContent = `${selectedYear}-01-01 至 ${selectedYear}-12-31`;

      const yearRecords = state.annual.filter(x => getRecordYear(x) === selectedYear);
      let doneCore = 0;

      const findLatest = key => yearRecords
        .filter(x => x.category === key)
        .sort((a, b) => (b.doneDate || '').localeCompare(a.doneDate || ''))[0];

      const coreHtml = ANNUAL_ITEMS.map(item => {
        if (item.children) {
          const childStates = item.children.map(c => ({ ...c, rec: findLatest(c.key) }));
          const doneCount = childStates.filter(c => c.rec).length;
          const allDone = doneCount === childStates.length;
          if (allDone) doneCore++;
          const ringCls = allDone ? 'done' : doneCount > 0 ? 'partial' : '';
          const ringText = allDone ? '✓' : doneCount > 0 ? '·' : '';
          const badgeCls = allDone ? 'badge-green' : doneCount > 0 ? 'badge-amber' : '';
          const badgeHtml = doneCount > 0
            ? `<span class="mini-badge ${badgeCls}">${doneCount} / ${childStates.length} 已办</span>`
            : `<span style="font-size:12px; color:var(--text-soft);">0 / ${childStates.length}</span>`;

          const subHtml = childStates.map(c => {
            if (c.rec) {
              const metaParts = [];
              if (c.rec.cost) metaParts.push(`${c.rec.currency || 'HKD'} ${c.rec.cost}`);
              if (c.rec.deadline) metaParts.push(`有效至 ${c.rec.deadline}`);
              if (c.rec.note) metaParts.push(c.rec.note);
              return `
                <div class="sub-row" onclick="editAnnual('${c.rec.id}')">
                  <div class="row-left">
                    <div class="status-ring sm done">✓</div>
                    <div class="row-content">
                      <div class="row-title" style="font-size:13.5px;">${c.label}</div>
                      <div class="row-sub">${escapeHtml(metaParts.join(' · ') || '本年度已办理')}</div>
                    </div>
                  </div>
                  <div class="row-right">
                    <div class="row-date">${(c.rec.doneDate || '').slice(5)}</div>
                    ${c.rec.recordedBy ? `<div class="row-by">${escapeHtml(c.rec.recordedBy)}</div>` : ''}
                  </div>
                </div>
              `;
            }
            return `
              <div class="sub-row" onclick="openAnnualModal('${c.key}')">
                <div class="row-left">
                  <div class="status-ring sm"></div>
                  <div class="row-content">
                    <div class="row-title" style="font-size:13.5px;">${c.label}</div>
                    <div class="row-sub">${c.hint}</div>
                  </div>
                </div>
                <div class="row-right">
                  <span class="row-action-text">登记</span>
                </div>
              </div>
            `;
          }).join('');

          return `
            <div class="group-block">
              <div class="group-head">
                <div class="row-left">
                  <div class="status-ring ${ringCls}">${ringText}</div>
                  <div class="row-title">${item.label}</div>
                </div>
                <div class="row-right">${badgeHtml}</div>
              </div>
              <div class="sub-rows">${subHtml}</div>
            </div>
          `;
        }

        const rec = findLatest(item.key);
        if (rec) doneCore++;

        if (rec) {
          const metaParts = [];
          if (rec.cost) metaParts.push(`${rec.currency || 'HKD'} ${rec.cost}`);
          if (rec.deadline) metaParts.push(`有效至 ${rec.deadline}`);
          if (rec.note) metaParts.push(rec.note);
          return `
            <div class="list-row" onclick="editAnnual('${rec.id}')">
              <div class="row-left">
                <div class="status-ring done">✓</div>
                <div class="row-content">
                  <div class="row-title">${item.label}</div>
                  <div class="row-sub">${escapeHtml(metaParts.join(' · ') || '本年度已办理')}</div>
                </div>
              </div>
              <div class="row-right">
                <div class="row-date">${(rec.doneDate || '').slice(5)}</div>
                ${rec.recordedBy ? `<div class="row-by">${escapeHtml(rec.recordedBy)}</div>` : ''}
              </div>
            </div>
          `;
        } else {
          return `
            <div class="list-row" onclick="openAnnualModal('${item.key}')">
              <div class="row-left">
                <div class="status-ring"></div>
                <div class="row-content">
                  <div class="row-title">${item.label}</div>
                  <div class="row-sub">${item.hint || `${selectedYear} 年待办理`}</div>
                </div>
              </div>
              <div class="row-right">
                <span class="row-action-text">登记</span>
              </div>
            </div>
          `;
        }
      }).join('');

      const extras = yearRecords
        .filter(x => !CORE_KEYS.includes(x.category))
        .sort((a, b) => (b.doneDate || '').localeCompare(a.doneDate || ''));

      const extraHtml = extras.map(rec => {
        const metaParts = [];
        if (rec.cost) metaParts.push(`${rec.currency || 'HKD'} ${rec.cost}`);
        if (rec.note) metaParts.push(rec.note);
        return `
          <div class="list-row" onclick="editAnnual('${rec.id}')">
            <div class="row-left">
              <div class="status-ring done">✓</div>
              <div class="row-content">
                <div class="row-title">${escapeHtml(rec.title || '其他年度事项')}</div>
                <div class="row-sub">${escapeHtml(metaParts.join(' · ') || '已登记')}</div>
              </div>
            </div>
            <div class="row-right">
              <div class="row-date">${(rec.doneDate || '').slice(5)}</div>
              ${rec.recordedBy ? `<div class="row-by">${escapeHtml(rec.recordedBy)}</div>` : ''}
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('annualProgress').textContent = `${doneCore} / ${ANNUAL_ITEMS.length} 已办`;
      document.getElementById('annualList').innerHTML = coreHtml + extraHtml;
    }

    function renderDaily() {
      const filters = [
        { key: 'all', label: '全部' },
        { key: 'mainland', label: '进大陆' },
        { key: 'ignition', label: '点火' },
        { key: 'service', label: '维修' },
        { key: 'fuel_tire', label: '加油/充气/充电' }
      ];
      document.getElementById('dailyFilters').innerHTML = filters.map(f =>
        `<button class="ftab ${dailyFilter === f.key ? 'active' : ''}" onclick="dailyFilter='${f.key}';renderDaily()">${f.label}</button>`
      ).join('');

      const years = [...new Set(state.daily.map(x => (x.date || '').slice(0, 4)).filter(Boolean))].sort((a, b) => b.localeCompare(a));
      const ys = document.getElementById('dailyYearFilter');
      ys.innerHTML = `<option value="all">全部年份</option>` + years.map(y => `<option value="${y}">${y}年</option>`).join('');
      ys.value = years.includes(dailyYear) ? dailyYear : 'all';

      const list = state.daily
        .filter(x => dailyFilter === 'all' || x.category === dailyFilter)
        .filter(x => dailyYear === 'all' || (x.date || '').startsWith(dailyYear))
        .sort((a, b) => (b.date + (b.startTime || '')).localeCompare(a.date + (a.startTime || '')));

      const container = document.getElementById('dailyList');
      if (list.length === 0) {
        container.innerHTML = `<div class="empty-box">暂无日志记录，有发生时点「记一笔」即可</div>`;
        return;
      }

      const today = todayStr();
      container.innerHTML = list.map(item => {
        let title = (DAILY_CATS[item.category] || DAILY_CATS.other_daily).label;
        let badge = '';
        const subs = [];

        if (item.category === 'mainland') {
          title = item.port ? `进入大陆 · ${item.port}` : '进入大陆';
          const limitDate = addDaysStr(item.date, 90);
          if (item.returnDate) {
            const stayed = Math.max(1, daysBetween(item.date, item.returnDate) + 1);
            badge = `<span class="mini-badge badge-green">已返港 · 停${stayed}天</span>`;
            subs.push(`返港 ${item.returnDate}${item.returnPort ? ' · ' + item.returnPort : ''}`);
          } else {
            const left = daysBetween(today, limitDate);
            const cls = left < 0 ? 'badge-red' : left <= 14 ? 'badge-amber' : 'badge-blue';
            badge = `<span class="mini-badge ${cls}">${left < 0 ? `超期${Math.abs(left)}天` : `停留中 · 剩${left}天`}</span>`;
            subs.push(`90天期限至 ${limitDate}`);
          }
        } else if (item.category === 'return_hk') {
          title = item.returnPort ? `返回香港 · ${item.returnPort}` : '返回香港';
        } else if (item.category === 'ignition') {
          title = item.duration ? `点火启动 · ${item.duration}分钟` : '点火启动';
          if (item.moved) badge = `<span class="mini-badge badge-green">${escapeHtml(item.moved)}</span>`;
          if (item.startTime) subs.push(item.startTime);
        } else if (item.category === 'service') {
          title = item.serviceItem || '车辆维修';
          if (item.cost) subs.push(`${item.currency || 'HKD'} ${item.cost}`);
        } else if (item.category === 'fuel_tire') {
          title = item.fuelTireType || '加油 / 充气 / 充电';
          if (item.fuelTireDetail) subs.push(item.fuelTireDetail);
        }

        if (item.mileage) subs.push(`${Number(item.mileage).toLocaleString()} km`);
        if (item.note) subs.push(item.note);

        return `
          <div class="list-row" onclick="editDaily('${item.id}')">
            <div class="row-left">
              <span class="daily-dot dot-${item.category}"></span>
              <div class="row-content">
                <div class="row-title">${escapeHtml(title)} ${badge}</div>
                <div class="row-sub">${escapeHtml(subs.join(' · ') || '已记录')}</div>
              </div>
            </div>
            <div class="row-right">
              <div class="row-date" style="color:var(--text);">${item.date}</div>
              ${item.recordedBy ? `<div class="row-by">${escapeHtml(item.recordedBy)}</div>` : ''}
            </div>
          </div>
        `;
      }).join('');
    }

    /* Modals & CRUD */
    function openModal(id) { document.getElementById(id).classList.add('open'); }
    function closeModal(id) { document.getElementById(id).classList.remove('open'); }
    function setVal(id, val) { document.getElementById(id).value = val; }

    function toggleAnnualDynamic(isEdit = false) {
      const cat = document.getElementById('annualCategory').value;
      document.getElementById('customsSyncWrap').style.display = (cat === 'customs' && !isEdit) ? 'block' : 'none';
      document.getElementById('annualCustomTitleWrap').style.display = (cat === 'other_annual') ? 'flex' : 'none';
    }

    function openAnnualModal(cat = 'approval_ext') {
      document.getElementById('annualForm').reset();
      document.getElementById('annualId').value = '';
      document.getElementById('annualModalTitle').textContent = `登记 ${selectedYear} 年志`;
      document.getElementById('annualYearInput').value = selectedYear;
      document.getElementById('annualCategory').value = cat;
      const t = todayStr();
      document.getElementById('annualDoneDate').value = t.startsWith(String(selectedYear)) ? t : `${selectedYear}-01-01`;
      if (cat === 'driver_medical') document.getElementById('annualDeadline').value = `${selectedYear}-09-29`;
      document.getElementById('annualSyncBorder').checked = true;
      document.getElementById('btnDeleteAnnual').style.display = 'none';
      toggleAnnualDynamic(false);
      openModal('annualModal');
    }

    function editAnnual(id) {
      const item = state.annual.find(x => x.id === id);
      if (!item) return;
      document.getElementById('annualId').value = item.id;
      document.getElementById('annualModalTitle').textContent = '编辑年志';
      document.getElementById('annualYearInput').value = getRecordYear(item);
      document.getElementById('annualCategory').value = item.category;
      document.getElementById('annualTitle').value = item.title || '';
      document.getElementById('annualDoneDate').value = item.doneDate || '';
      document.getElementById('annualDeadline').value = item.deadline || item.dueDate || '';
      document.getElementById('annualCost').value = item.cost || '';
      document.getElementById('annualCurrency').value = item.currency || 'HKD';
      document.getElementById('annualNote').value = item.note || '';
      document.getElementById('btnDeleteAnnual').style.display = 'inline-flex';
      toggleAnnualDynamic(true);
      openModal('annualModal');
    }

    async function deleteCurrentAnnual() {
      const id = document.getElementById('annualId').value;
      if (!id || !confirm('确定删除这条年志记录吗？')) return;
      state.annual = state.annual.filter(x => x.id !== id);
      state.deletedIds.push(id);
      saveLocal(); renderAll(); closeModal('annualModal');
      if (hasCloudConfig()) await pullAndMerge(true);
      showToast('已删除');
    }

    document.getElementById('annualForm').addEventListener('submit', async e => {
      e.preventDefault();
      const isEdit = Boolean(document.getElementById('annualId').value);
      const id = document.getElementById('annualId').value || uid();
      const yr = Number(document.getElementById('annualYearInput').value) || selectedYear;
      const nowTs = Date.now();
      const cat = document.getElementById('annualCategory').value;
      const rec = {
        id,
        year: yr,
        category: cat,
        title: document.getElementById('annualTitle').value.trim(),
        doneDate: document.getElementById('annualDoneDate').value,
        deadline: document.getElementById('annualDeadline').value,
        cost: document.getElementById('annualCost').value,
        currency: document.getElementById('annualCurrency').value,
        note: document.getElementById('annualNote').value.trim(),
        recordedBy: syncConf.recorder || '车主',
        updatedAt: nowTs
      };
      const idx = state.annual.findIndex(x => x.id === id);
      if (idx >= 0) state.annual[idx] = rec; else state.annual.push(rec);

      let syncedBorder = false;
      if (!isEdit && cat === 'customs' && document.getElementById('annualSyncBorder').checked) {
        const existingBorder = state.annual.find(x => x.category === 'border' && getRecordYear(x) === yr);
        const borderRec = {
          id: existingBorder ? existingBorder.id : uid(),
          year: yr,
          category: 'border',
          title: '',
          doneDate: rec.doneDate,
          deadline: rec.deadline,
          cost: '',
          currency: rec.currency,
          note: '随年度海关报备 24 小时内自动同步',
          recordedBy: rec.recordedBy,
          updatedAt: nowTs + 1
        };
        if (existingBorder) state.annual[state.annual.findIndex(x => x.id === existingBorder.id)] = borderRec;
        else state.annual.push(borderRec);
        syncedBorder = true;
      }

      selectedYear = yr;
      saveLocal(); renderAll(); closeModal('annualModal'); switchTab('annual');
      if (hasCloudConfig()) await pullAndMerge(true);
      showToast(syncedBorder ? '海关报备已保存，并已同步登记边检报备' : '年志已保存');
    });

    function openDailyModal(cat = 'ignition') {
      document.getElementById('dailyForm').reset();
      document.getElementById('dailyId').value = '';
      document.getElementById('dailyModalTitle').textContent = '记一笔日志';
      document.getElementById('dailyCategory').value = cat;
      document.getElementById('dailyDate').value = todayStr();
      const now = new Date();
      document.getElementById('dailyStartTime').value = `${String(now.getHours()).padStart(2,'0')}:${String(now.getMinutes()).padStart(2,'0')}`;
      document.getElementById('btnDeleteDaily').style.display = 'none';
      updateDailyDynamicFields();
      openModal('dailyModal');
    }

    function getActiveMainlandTrip() {
      return state.daily
        .filter(x => x.category === 'mainland' && !x.returnDate)
        .sort((a, b) => (b.date || '').localeCompare(a.date || ''))[0];
    }

    function openReturnHKModal() {
      const active = getActiveMainlandTrip();
      if (!active) return openDailyModal('return_hk');
      editDaily(active.id);
      document.getElementById('dailyModalTitle').textContent = '登记返回香港';
      document.getElementById('dailyReturnDate').value = todayStr();
    }

    function editDaily(id) {
      const item = state.daily.find(x => x.id === id);
      if (!item) return;
      document.getElementById('dailyId').value = item.id;
      document.getElementById('dailyModalTitle').textContent = '编辑日志';
      document.getElementById('dailyCategory').value = item.category;
      document.getElementById('dailyDate').value = item.date || '';
      document.getElementById('dailyPort').value = item.port || '';
      document.getElementById('dailyReturnDate').value = item.returnDate || '';
      document.getElementById('dailyReturnPort').value = item.returnPort || '';
      document.getElementById('dailyReturnHkPort').value = item.returnPort || '';
      document.getElementById('dailyDuration').value = item.duration || '';
      document.getElementById('dailyMoved').value = item.moved || '原地未移动';
      document.getElementById('dailyStartTime').value = item.startTime || '';
      document.getElementById('dailyServiceItem').value = item.serviceItem || '';
      document.getElementById('dailyCost').value = item.cost || '';
      document.getElementById('dailyCurrency').value = item.currency || 'HKD';
      document.getElementById('dailyFuelTireType').value = item.fuelTireType || '车辆加油';
      document.getElementById('dailyFuelTireDetail').value = item.fuelTireDetail || '';
      document.getElementById('dailyMileage').value = item.mileage || '';
      document.getElementById('dailyNote').value = item.note || '';
      document.getElementById('btnDeleteDaily').style.display = 'inline-flex';
      updateDailyDynamicFields();
      openModal('dailyModal');
    }

    async function deleteCurrentDaily() {
      const id = document.getElementById('dailyId').value;
      if (!id || !confirm('确定删除这条日志吗？')) return;
      state.daily = state.daily.filter(x => x.id !== id);
      state.deletedIds.push(id);
      saveLocal(); renderAll(); closeModal('dailyModal');
      if (hasCloudConfig()) await pullAndMerge(true);
      showToast('已删除');
    }

    function updateDailyDynamicFields() {
      const cat = document.getElementById('dailyCategory').value;
      document.querySelectorAll('.dyn-field').forEach(el => el.style.display = 'none');
      document.querySelectorAll('.dyn-' + cat).forEach(el => el.style.display = 'flex');
      document.getElementById('dailyDuration').required = (cat === 'ignition');
      document.getElementById('dailyDateLabel').textContent = cat === 'return_hk' ? '返回香港日期' : (cat === 'mainland' ? '入境大陆日期' : '发生日期');
      if (cat === 'return_hk') {
        const active = getActiveMainlandTrip();
        const hintEl = document.getElementById('returnHkHint');
        hintEl.textContent = active
          ? `将自动关联 ${active.date} 入境${active.port ? '（' + active.port + '）' : ''}的行程，保存后结束本次 90 天停留倒计时。`
          : '当前没有进行中的大陆停留行程，保存将记录一条单独的返港日志。';
      }
    }

    document.getElementById('dailyForm').addEventListener('submit', async e => {
      e.preventDefault();
      const existingId = document.getElementById('dailyId').value;
      const cat = document.getElementById('dailyCategory').value;
      const dateVal = document.getElementById('dailyDate').value;
      const mileageVal = document.getElementById('dailyMileage').value;
      const noteVal = document.getElementById('dailyNote').value.trim();

      if (!existingId && cat === 'return_hk') {
        const active = getActiveMainlandTrip();
        if (active) {
          const rPort = document.getElementById('dailyReturnHkPort').value.trim();
          active.returnDate = dateVal;
          if (rPort) active.returnPort = rPort;
          if (mileageVal) active.mileage = mileageVal;
          if (noteVal) active.note = active.note ? `${active.note}；返港：${noteVal}` : noteVal;
          active.recordedBy = syncConf.recorder || '车主';
          active.updatedAt = Date.now();
          saveLocal(); renderAll(); closeModal('dailyModal'); switchTab('daily');
          if (hasCloudConfig()) await pullAndMerge(true);
          showToast('已登记返港，本次大陆停留已结束');
          return;
        }
      }

      const id = existingId || uid();
      const rec = {
        id,
        category: cat,
        date: dateVal,
        port: document.getElementById('dailyPort').value.trim(),
        returnDate: document.getElementById('dailyReturnDate').value,
        returnPort: cat === 'return_hk' ? document.getElementById('dailyReturnHkPort').value.trim() : document.getElementById('dailyReturnPort').value.trim(),
        duration: document.getElementById('dailyDuration').value,
        moved: document.getElementById('dailyMoved').value,
        startTime: document.getElementById('dailyStartTime').value,
        serviceItem: document.getElementById('dailyServiceItem').value.trim(),
        cost: document.getElementById('dailyCost').value,
        currency: document.getElementById('dailyCurrency').value,
        fuelTireType: document.getElementById('dailyFuelTireType').value,
        fuelTireDetail: document.getElementById('dailyFuelTireDetail').value.trim(),
        mileage: mileageVal,
        note: noteVal,
        recordedBy: syncConf.recorder || '车主',
        updatedAt: Date.now()
      };
      const idx = state.daily.findIndex(x => x.id === id);
      if (idx >= 0) state.daily[idx] = rec; else state.daily.push(rec);
      saveLocal(); renderAll(); closeModal('dailyModal'); switchTab('daily');
      if (hasCloudConfig()) await pullAndMerge(true);
      showToast('日志已保存');
    });

    /* Settings Actions */
    function openSettingsModal() {
      document.getElementById('setRecorder').value = syncConf.recorder || '';
      document.getElementById('setRepo').value = syncConf.repo || '';
      document.getElementById('setToken').value = syncConf.token || '';
      document.getElementById('setModel').value = state.vehicle.model || '';
      document.getElementById('setPlateHK').value = state.vehicle.plateHK || '';
      document.getElementById('setPlateGD').value = state.vehicle.plateGD || '';
      openModal('settingsModal');
    }

    async function saveSyncSettings() {
      syncConf.recorder = document.getElementById('setRecorder').value.trim() || '车主';
      syncConf.repo = document.getElementById('setRepo').value.trim();
      syncConf.token = document.getElementById('setToken').value.trim();
      saveLocal(); renderAll();
      if (hasCloudConfig()) {
        const ok = await pullAndMerge(true);
        await loadPrivatePhoto();
        if (ok) showToast('同步配置已保存');
      } else {
        showToast('已保存本机设置');
      }
    }

    async function saveVehicleInfo() {
      state.vehicle = {
        model: document.getElementById('setModel').value.trim(),
        plateHK: document.getElementById('setPlateHK').value.trim(),
        plateGD: document.getElementById('setPlateGD').value.trim()
      };
      saveLocal(); renderAll();
      if (hasCloudConfig()) await pullAndMerge(true);
      showToast('车辆信息已更新');
    }

    function copyShareCode() {
      const repo = document.getElementById('setRepo').value.trim() || syncConf.repo;
      const token = document.getElementById('setToken').value.trim() || syncConf.token;
      if (!repo || !token) return alert('请先保存私有仓库与 Token');
      const code = toBase64Utf8(JSON.stringify({ repo, token }));
      navigator.clipboard.writeText(code).then(() => showToast('已复制第2人配置码')).catch(() => prompt('请复制配置码：', code));
    }

    function disconnectSync() {
      if (!confirm('清除本机同步密钥与缓存（不影响云端数据）？')) return;
      localStorage.removeItem(CONF_KEY);
      localStorage.removeItem(PHOTO_KEY);
      location.reload();
    }

    async function syncNow() {
      if (!hasCloudConfig()) { openSettingsModal(); return; }
      const ok = await pullAndMerge(false);
      await loadPrivatePhoto();
      if (ok) showToast('已同步最新数据');
    }

    /* Export / Import */
    function exportJson() {
      const prefix = (state.vehicle.plateHK || '车志').replace(/\s+/g, '');
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' }));
      a.download = `${prefix}_备份_${todayStr()}.json`;
      a.click();
    }

    function exportCsv() {
      const prefix = (state.vehicle.plateHK || '车志').replace(/\s+/g, '');
      const rows = [['分类','年度/日期','事项','详情','费用','记录人','备注']];
      state.annual.forEach(x => rows.push(['年志', `${getRecordYear(x)}年 (${x.doneDate||''})`, (ANNUAL_MAP[x.category]||{}).label || x.title || '', x.deadline ? `有效至${x.deadline}` : '', x.cost ? `${x.cost} ${x.currency||''}` : '', x.recordedBy||'', x.note||'']));
      state.daily.forEach(x => {
        const info = x.category==='mainland' ? `${x.port||''} ${x.returnDate ? '返港:'+x.returnDate + (x.returnPort ? ' '+x.returnPort : '') : '停留中'}`.trim()
          : x.category==='return_hk' ? (x.returnPort || '返回香港')
          : x.category==='ignition' ? `启动${x.duration||''}分钟 ${x.moved||''}`.trim()
          : x.category==='service' ? (x.serviceItem||'')
          : `${x.fuelTireType||''} ${x.fuelTireDetail||''}`.trim();
        rows.push(['日志', x.date||'', (DAILY_CATS[x.category]||{}).label||'', info, x.cost ? `${x.cost} ${x.currency||''}` : '', x.recordedBy||'', x.note||'']);
      });
      const csv = '\uFEFF' + rows.map(r => r.map(v => `"${String(v).replace(/"/g,'""')}"`).join(',')).join('\n');
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
      a.download = `${prefix}_明细_${todayStr()}.csv`;
      a.click();
    }

    document.getElementById('fileImport').addEventListener('change', async e => {
      const f = e.target.files[0]; if (!f) return;
      const r = new FileReader();
      r.onload = async ev => {
        try {
          const d = JSON.parse(ev.target.result);
          if (!Array.isArray(d.annual) || !Array.isArray(d.daily)) throw new Error();
          state = { vehicle: d.vehicle || state.vehicle, annual: d.annual, daily: d.daily, deletedIds: d.deletedIds || [] };
          saveLocal(); renderAll();
          if (hasCloudConfig()) await pullAndMerge(true);
          showToast('备份已导入');
        } catch { alert('JSON 格式无效'); }
      };
      r.readAsText(f);
      e.target.value = '';
    });

    document.getElementById('photoUploadInput').addEventListener('change', e => {
      const f = e.target.files[0];
      if (f) uploadPhotoToPrivateRepo(f);
      e.target.value = '';
    });

    document.getElementById('carPhotoWrap').addEventListener('click', () => {
      if (document.getElementById('carPhotoImg').style.display !== 'none') document.getElementById('lightbox').classList.add('open');
    });

    document.getElementById('dailyYearFilter').addEventListener('change', e => { dailyYear = e.target.value; renderDaily(); });
    document.querySelectorAll('.modal-backdrop').forEach(bg => bg.addEventListener('click', e => { if (e.target === bg) bg.classList.remove('open'); }));

    function toggleTheme() {
      document.body.classList.toggle('light');
      localStorage.setItem(THEME_KEY, document.body.classList.contains('light') ? 'light' : 'dark');
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, s => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[s]));
    }

    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible' && hasCloudConfig()) pullAndMerge(false);
    });

    initBoot();
  </script>
</body>
</html>
