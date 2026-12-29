```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <title>Aki · Astrea</title>
    <style>
        :root {
            --bg: #f8fafc;
            --surface: #ffffff;
            --surface-2: #f1f5f9;
            --border: #e2e8f0;
            --text: #1e293b;
            --text-soft: #64748b;
            --accent: #4f46e5;
            --accent-hover: #4338ca;
            --accent-soft: rgba(79, 70, 229, 0.11);
            --accent-text: #4338ca;
            --danger: #e11d48;
            --shadow: 0 2px 10px rgba(15, 23, 42, 0.06);
        }
        html.dark {
            --bg: #0b1120;
            --surface: #111827;
            --surface-2: #1e293b;
            --border: #1f2937;
            --text: #f1f5f9;
            --text-soft: #94a3b8;
            --accent: #6366f1;
            --accent-hover: #818cf8;
            --accent-soft: rgba(99, 102, 241, 0.18);
            --accent-text: #c7d2fe;
            --danger: #fb7185;
            --shadow: 0 2px 12px rgba(0, 0, 0, 0.32);
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        html, body {
            margin: 0;
            height: 100%;
            height: 100dvh;
            overflow: hidden;
            background: var(--bg);
            color: var(--text);
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            -webkit-font-smoothing: antialiased;
        }
        button, textarea, input { font: inherit; color: inherit; }
        button {
            cursor: pointer;
            border: 0;
            background: none;
            touch-action: manipulation;
            transition: transform 0.1s ease, background-color 0.15s ease;
        }
        button:active:not(:disabled) { transform: scale(0.96); }
        button:disabled { opacity: 0.45; cursor: not-allowed; }

        .app { display: flex; height: 100%; width: 100%; position: relative; }
        .backdrop {
            position: fixed;
            inset: 0;
            background: rgba(2, 6, 23, 0.52);
            z-index: 30;
            display: none;
        }
        .backdrop.open { display: block; }

        .sidebar {
            position: fixed;
            top: 0;
            bottom: 0;
            left: 0;
            z-index: 40;
            width: 276px;
            max-width: 84vw;
            background: var(--surface);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            transform: translateX(-100%);
            transition: transform 0.2s ease-out;
        }
        .sidebar.open { transform: translateX(0); }

        .side-head {
            height: 58px;
            padding: 0 14px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }
        .brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
        .avatar {
            width: 34px;
            height: 34px;
            border-radius: 12px;
            background: linear-gradient(135deg, #6366f1, #8b5cf6 55%, #fb7185);
            color: #fff;
            font-weight: 700;
            font-size: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .avatar.sm { width: 30px; height: 30px; border-radius: 10px; font-size: 12px; }
        .avatar.lg { width: 56px; height: 56px; border-radius: 18px; font-size: 22px; margin: 0 auto 12px; }
        .brand-name { font-weight: 600; font-size: 14px; }
        .brand-sub { font-size: 11px; color: var(--text-soft); }

        .icon-btn {
            width: 38px;
            height: 38px;
            border-radius: 12px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            color: var(--text-soft);
            flex-shrink: 0;
        }
        .icon-btn:hover { background: var(--surface-2); color: var(--text); }
        .icon-btn.bordered { border: 1px solid var(--border); background: var(--surface); }

        .side-actions { padding: 12px; }
        .primary-btn {
            width: 100%;
            min-height: 42px;
            padding: 10px 14px;
            border-radius: 14px;
            background: var(--accent);
            color: #fff;
            font-weight: 600;
            font-size: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .primary-btn:hover { background: var(--accent-hover); }

        .side-label {
            padding: 4px 16px 8px;
            font-size: 11px;
            font-weight: 600;
            letter-spacing: 0.05em;
            text-transform: uppercase;
            color: var(--text-soft);
        }
        .chat-list {
            flex: 1;
            min-height: 0;
            overflow-y: auto;
            overscroll-behavior: contain;
            padding: 0 10px 10px;
            display: flex;
            flex-direction: column;
            gap: 4px;
        }
        .chat-item {
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 6px 8px 6px 12px;
            border-radius: 12px;
            font-size: 13px;
            cursor: pointer;
            color: var(--text);
        }
        .chat-item:hover { background: var(--surface-2); }
        .chat-item.active { background: var(--accent-soft); color: var(--accent-text); font-weight: 600; }
        .chat-title { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .del-btn {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            color: var(--text-soft);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .del-btn:hover { background: rgba(225, 29, 72, 0.12); color: var(--danger); }

        .side-foot {
            padding: 12px;
            border-top: 1px solid var(--border);
            padding-bottom: calc(12px + env(safe-area-inset-bottom, 0px));
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        .mem-btn {
            width: 100%;
            min-height: 42px;
            padding: 10px 12px;
            border-radius: 14px;
            background: var(--surface-2);
            font-size: 13px;
            font-weight: 500;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }
        .mem-btn:hover { filter: brightness(0.97); }
        html.dark .mem-btn:hover { filter: brightness(1.08); }
        .auth-btn-label {
            display: flex;
            align-items: center;
            gap: 8px;
            min-width: 0;
            overflow: hidden;
        }
        .auth-btn-text {
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }
        .badge {
            padding: 2px 8px;
            border-radius: 999px;
            background: var(--accent-soft);
            color: var(--accent-text);
            font-size: 11px;
            font-weight: 600;
            flex-shrink: 0;
        }

        /* Estilos del modal de Iniciar sesión / Registrarse */
        .auth-tabs {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 6px;
            padding: 4px;
            border-radius: 14px;
            background: var(--surface-2);
            border: 1px solid var(--border);
        }
        .auth-tab {
            padding: 9px 10px;
            border-radius: 10px;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-soft);
            text-align: center;
        }
        .auth-tab.active {
            background: var(--surface);
            color: var(--accent-text);
            box-shadow: var(--shadow);
        }
        .auth-form {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 4px;
        }
        .auth-field {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }
        .auth-field label {
            font-size: 12px;
            font-weight: 600;
            color: var(--text);
        }
        .auth-input {
            width: 100%;
            min-height: 42px;
            padding: 10px 12px;
            border-radius: 12px;
            background: var(--surface-2);
            border: 1px solid var(--border);
            font-size: 14px;
            outline: none;
        }
        .auth-input:focus {
            border-color: var(--accent);
            background: var(--surface);
        }
        textarea.auth-input {
            min-height: 88px;
            resize: vertical;
            line-height: 1.45;
        }
        .range-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }
        .range-input {
            width: 100%;
            accent-color: var(--accent);
            cursor: pointer;
        }
        .auth-hint {
            font-size: 11.5px;
            color: var(--text-soft);
            line-height: 1.4;
        }
        .auth-msg {
            padding: 9px 12px;
            border-radius: 12px;
            font-size: 12.5px;
            line-height: 1.4;
            display: none;
        }
        .auth-msg.error {
            display: block;
            background: rgba(225, 29, 72, 0.12);
            color: var(--danger);
            border: 1px solid rgba(225, 29, 72, 0.28);
        }
        .auth-profile-box {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            gap: 8px;
            padding: 16px 12px;
            border-radius: 16px;
            background: var(--surface-2);
            border: 1px solid var(--border);
        }
        .auth-profile-email {
            font-weight: 600;
            font-size: 14px;
            word-break: break-all;
        }
        .danger-btn {
            width: 100%;
            min-height: 42px;
            padding: 10px 14px;
            border-radius: 14px;
            background: rgba(225, 29, 72, 0.12);
            color: var(--danger);
            font-weight: 600;
            font-size: 13.5px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .danger-btn:hover { background: rgba(225, 29, 72, 0.2); }

        .main { flex: 1; min-width: 0; min-height: 0; display: flex; flex-direction: column; height: 100%; }
        .header {
            height: 58px;
            padding: 0 12px;
            background: var(--surface);
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-shrink: 0;
        }
        .head-left { display: flex; align-items: center; gap: 10px; min-width: 0; }
        .head-title { margin: 0; font-size: 15px; font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .head-status { margin: 2px 0 0; font-size: 11px; color: var(--text-soft); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

        .messages {
            flex: 1;
            min-height: 0;
            overflow-y: auto;
            overscroll-behavior: contain;
            -webkit-overflow-scrolling: touch;
            padding: 16px 12px;
        }
        .messages-inner {
            max-width: 740px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .welcome {
            text-align: center;
            max-width: 520px;
            margin: 20px auto;
            padding: 8px 4px;
        }
        .welcome h2 { margin: 0 0 8px; font-size: 20px; }
        .welcome p { margin: 0 0 16px; font-size: 13.5px; line-height: 1.55; color: var(--text-soft); }
        .chips { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; }
        .chip {
            padding: 9px 13px;
            border-radius: 14px;
            font-size: 12px;
            font-weight: 500;
            background: var(--surface);
            border: 1px solid var(--border);
            color: var(--text);
        }
        .chip:hover { border-color: var(--accent); color: var(--accent-text); }

        .row-user { display: flex; justify-content: flex-end; contain: layout style; }
        .bubble-user {
            max-width: 84%;
            padding: 10px 14px;
            border-radius: 20px 20px 6px 20px;
            background: var(--accent);
            color: #fff;
            font-size: 14.5px;
            line-height: 1.5;
            white-space: pre-wrap;
            word-break: break-word;
            box-shadow: var(--shadow);
        }

        .row-aki { display: flex; align-items: flex-start; gap: 10px; contain: layout style; }
        .aki-col { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 6px; }
        .aki-meta { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; font-size: 12px; font-weight: 600; }
        .bubble-aki {
            padding: 12px 14px;
            border-radius: 6px 20px 20px 20px;
            background: var(--surface);
            border: 1px solid var(--border);
            font-size: 14.5px;
            line-height: 1.55;
            word-break: break-word;
            box-shadow: var(--shadow);
        }
        .copy-btn {
            align-self: flex-start;
            padding: 5px 10px;
            border-radius: 10px;
            font-size: 11.5px;
            font-weight: 500;
            color: var(--text-soft);
        }
        .copy-btn:hover { background: var(--surface-2); color: var(--accent-text); }

        .typing {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 12px 16px;
            border-radius: 6px 20px 20px 20px;
            background: var(--surface);
            border: 1px solid var(--border);
        }
        .dot {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: var(--accent);
            animation: pulse 1.2s infinite ease-in-out;
        }
        .dot:nth-child(2) { animation-delay: 0.16s; opacity: 0.7; }
        .dot:nth-child(3) { animation-delay: 0.32s; opacity: 0.5; }
        @keyframes pulse {
            0%, 80%, 100% { transform: scale(0.75); opacity: 0.35; }
            40% { transform: scale(1); opacity: 1; }
        }

        /* Barra inferior: SOLO caja de texto y botón de enviar */
        .footer {
            padding: 8px 12px calc(10px + env(safe-area-inset-bottom, 0px));
            background: var(--bg);
            border-top: 1px solid var(--border);
            flex-shrink: 0;
        }
        .composer {
            max-width: 740px;
            margin: 0 auto;
            display: flex;
            align-items: flex-end;
            gap: 8px;
            padding: 6px 8px 6px 12px;
            border-radius: 22px;
            background: var(--surface);
            border: 1px solid var(--border);
            box-shadow: var(--shadow);
        }
        .composer:focus-within { border-color: var(--accent); }
        .composer textarea {
            flex: 1;
            min-height: 38px;
            max-height: 120px;
            border: 0;
            outline: 0;
            resize: none;
            background: transparent;
            padding: 8px 4px;
            font-size: 16px;
            line-height: 1.4;
        }
        .composer textarea::placeholder { color: var(--text-soft); }
        .send-btn {
            width: 40px;
            height: 40px;
            border-radius: 14px;
            background: var(--accent);
            color: #fff;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .send-btn:hover { background: var(--accent-hover); }

        .modal {
            position: fixed;
            inset: 0;
            z-index: 50;
            background: rgba(2, 6, 23, 0.58);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 14px;
        }
        .modal.open { display: flex; }
        .modal-card {
            width: 100%;
            max-width: 520px;
            max-height: 82dvh;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 22px;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            box-shadow: 0 16px 40px rgba(0, 0, 0, 0.25);
        }
        .modal-head {
            padding: 14px 16px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }
        .modal-head h2 { margin: 0; font-size: 15px; }
        .modal-head p { margin: 2px 0 0; font-size: 11.5px; color: var(--text-soft); }
        .modal-body {
            flex: 1;
            min-height: 0;
            overflow-y: auto;
            overscroll-behavior: contain;
            padding: 14px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .mem-section { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; color: var(--text-soft); margin-top: 4px; }
        .mem-card {
            padding: 10px 12px;
            border-radius: 14px;
            background: var(--surface-2);
            border: 1px solid var(--border);
            font-size: 12.5px;
            line-height: 1.45;
        }
        .mem-top { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 4px; }
        .mem-title { font-weight: 600; font-size: 13px; }
        .mem-sub { color: var(--text-soft); font-size: 12px; }

        /* Tarjetas de código generado (copiar, descargar .html y vista previa) */
        .code-card {
            margin: 10px 0;
            border-radius: 14px;
            border: 1px solid var(--border);
            background: #0f172a;
            color: #e2e8f0;
            overflow: hidden;
        }
        .code-head {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 6px;
            padding: 8px 10px;
            background: #1e293b;
            border-bottom: 1px solid #334155;
            font-size: 11.5px;
            font-weight: 600;
            color: #cbd5e1;
        }
        .code-actions {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 6px;
        }
        .code-btn {
            padding: 5px 9px;
            border-radius: 9px;
            background: rgba(99, 102, 241, 0.22);
            color: #e0e7ff;
            font-size: 11px;
            font-weight: 600;
        }
        .code-btn:hover { background: rgba(99, 102, 241, 0.42); }
        .code-btn.run { background: #4f46e5; color: #fff; }
        .code-btn.run:hover { background: #6366f1; }
        .code-pre {
            margin: 0;
            padding: 12px;
            max-height: 260px;
            overflow: auto;
            font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
            font-size: 12px;
            line-height: 1.45;
            white-space: pre;
            tab-size: 2;
        }
        .preview-frame {
            width: 100%;
            height: 70dvh;
            border: 0;
            background: #ffffff;
            display: block;
        }

        .toast {
            position: fixed;
            bottom: 84px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 60;
            padding: 8px 14px;
            border-radius: 14px;
            background: var(--text);
            color: var(--bg);
            font-size: 12px;
            font-weight: 500;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s;
        }
        .toast.show { opacity: 1; }

        .sun-icon { display: none; }
        html.dark .sun-icon { display: block; color: #fcd34d; }
        html.dark .moon-icon { display: none; }

        @media (min-width: 768px) {
            .sidebar { position: static; transform: none; }
            .mobile-only { display: none !important; }
            .header { padding: 0 22px; }
            .messages { padding: 20px; }
            .footer { padding: 10px 22px 16px; }
            .bubble-user { max-width: 72%; }
            .composer textarea { font-size: 15px; }
        }
    </style>
</head>
<body>
    <div class="app">
        <div id="sidebarBackdrop" class="backdrop"></div>

        <aside id="sidebar" class="sidebar" aria-label="Conversaciones">
            <div class="side-head">
                <div class="brand">
                    <div class="avatar">A</div>
                    <div>
                        <div class="brand-name">Aki</div>
                        <div class="brand-sub">Modelo Aki Astrea</div>
                    </div>
                </div>
                <button id="closeSidebarBtn" type="button" class="icon-btn mobile-only" aria-label="Cerrar menú">
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>

            <div class="side-actions">
                <button id="newChatBtn" type="button" class="primary-btn">
                    <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
                    <span>Nuevo chat</span>
                </button>
            </div>

            <div class="side-label">Tus conversaciones</div>
            <div id="chatList" class="chat-list"></div>

            <div class="side-foot">
                <button id="openAuthBtn" type="button" class="mem-btn">
                    <span class="auth-btn-label">
                        <span>👤</span>
                        <span id="authBtnLabel" class="auth-btn-text">Iniciar sesión / Registrarse</span>
                    </span>
                    <span id="authStatusBadge" class="badge">Gmail</span>
                </button>
                <button id="openSettingsBtn" type="button" class="mem-btn">
                    <span class="auth-btn-label">
                        <span>⚙️</span>
                        <span class="auth-btn-text">Ajustes</span>
                    </span>
                    <span id="settingsBadge" class="badge">Canarias</span>
                </button>
                <button id="openMemoryBtn" type="button" class="mem-btn">
                    <span>🧠 Memoria de Aki</span>
                    <span id="memoryCountBadge" class="badge">7</span>
                </button>
            </div>
        </aside>

        <main class="main">
            <header class="header">
                <div class="head-left">
                    <button id="openSidebarBtn" type="button" class="icon-btn mobile-only" aria-label="Abrir menú">
                        <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5"/></svg>
                    </button>
                    <div class="avatar sm mobile-only">A</div>
                    <div style="min-width:0">
                        <h1 id="headerChatTitle" class="head-title">Aki</h1>
                        <p id="akiStatus" class="head-status">Aki Astrea · Siempre atenta para ti ✨</p>
                    </div>
                </div>

                <button id="themeToggleBtn" type="button" class="icon-btn bordered" title="Cambiar modo claro/oscuro" aria-label="Cambiar tema">
                    <svg class="sun-icon" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2.25m6.364.386l-1.591 1.591M21 12h-2.25m-.386 6.364l-1.591-1.591M12 18.75V21m-4.773-4.227l-1.591 1.591M5.25 12H3m4.227-4.773L5.636 5.636M15.75 12a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0z"/></svg>
                    <svg class="moon-icon" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21.752 15.002A9.718 9.718 0 0118 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 003 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 009.002-5.998z"/></svg>
                </button>
            </header>

            <section id="messagesContainer" class="messages">
                <div id="messagesInner" class="messages-inner"></div>
            </section>

            <!-- Barra inferior: SOLO caja de texto y botón de enviar -->
            <footer class="footer">
                <form id="chatForm" class="composer">
                    <textarea id="messageInput" rows="1" placeholder="Escríbele algo bonito o pregúntale a Aki..."></textarea>
                    <button id="sendBtn" type="submit" class="send-btn" title="Enviar mensaje" aria-label="Enviar mensaje">
                        <svg width="17" height="17" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/></svg>
                    </button>
                </form>
            </footer>
        </main>
    </div>

    <!-- Modal de Memoria -->
    <div id="memoryModal" class="modal" role="dialog" aria-modal="true" aria-label="Memoria de Aki">
        <div class="modal-card">
            <div class="modal-head">
                <div>
                    <h2>🧠 Memoria de Aki</h2>
                    <p>Aki Astrea · Categorías fijas y recuerdos importantes</p>
                </div>
                <button id="closeMemoryBtn" type="button" class="icon-btn" aria-label="Cerrar memoria">
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="memoryList" class="modal-body"></div>
        </div>
    </div>

    <!-- Modal de Cuenta (Iniciar sesión / Registrarse con Gmail de Google) -->
    <div id="authModal" class="modal" role="dialog" aria-modal="true" aria-label="Cuenta de Aki">
        <div class="modal-card" style="max-width:420px;">
            <div class="modal-head">
                <div>
                    <h2 id="authModalTitle">👤 Tu cuenta en Aki</h2>
                    <p>Inicia sesión o regístrate con tu Gmail de Google</p>
                </div>
                <button id="closeAuthBtn" type="button" class="icon-btn" aria-label="Cerrar cuenta">
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="authModalBody" class="modal-body"></div>
        </div>
    </div>

    <!-- Modal de Ajustes -->
    <div id="settingsModal" class="modal" role="dialog" aria-modal="true" aria-label="Ajustes de Aki">
        <div class="modal-card" style="max-width:440px;">
            <div class="modal-head">
                <div>
                    <h2>⚙️ Ajustes</h2>
                    <p>Instrucciones, tiempo de razonamiento y ubicación</p>
                </div>
                <button id="closeSettingsBtn" type="button" class="icon-btn" aria-label="Cerrar ajustes">
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="settingsModalBody" class="modal-body"></div>
        </div>
    </div>

    <!-- Modal de Vista Previa en vivo para Apps y Juegos generados -->
    <div id="previewModal" class="modal" role="dialog" aria-modal="true" aria-label="Vista previa en vivo">
        <div class="modal-card" style="max-width:860px;max-height:90dvh;">
            <div class="modal-head">
                <div>
                    <h2 id="previewTitle">▶️ Vista previa</h2>
                    <p>Ejecutando archivo HTML completo en entorno aislado</p>
                </div>
                <button id="closePreviewBtn" type="button" class="icon-btn" aria-label="Cerrar vista previa">
                    <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <iframe id="previewFrame" class="preview-frame" sandbox="allow-scripts allow-forms allow-modals allow-same-origin" title="Vista previa del código generado"></iframe>
        </div>
    </div>

    <div id="toast" class="toast"></div>

    <script>
        (function () {
            'use strict';

            // =================================================================
            // 1. ALMACENAMIENTO LIGERO Y ARQUITECTURA INTERNA INVISIBLE
            // =================================================================
            const KEYS = {
                THEME: 'aki_theme_v5',
                MEMORY: 'aki_mem_v5',
                CHATS: 'aki_chats_v5',
                ACTIVE: 'aki_active_v5',
                PROFILE: 'aki_profile_v5',
                ACCOUNTS: 'aki_accounts_v5',
                SESSION: 'aki_session_v5',
                SETTINGS: 'aki_settings_v5'
            };
            const LEGACY_KEYS = [
                'aki_ai_theme_v1', 'aki_ai_memory_v3', 'aki_ai_chats_v3',
                'aki_ai_active_v3', 'aki_ai_user_v1',
                'aki_theme_v4', 'aki_mem_v4', 'aki_chats_v4', 'aki_active_v4'
            ];

            const LIMITS = {
                CHATS: 12,
                MSGS: 35,
                LEARNED: 40,
                EXTRACT_CHARS: 220,
                RECENT: 7,
                TTL_EPHEMERAL_MS: 24 * 60 * 60 * 1000,
                TTL_LEARNED_MS: 14 * 24 * 60 * 60 * 1000,
                TTL_RECENT_MS: 48 * 60 * 60 * 1000
            };

            // Pool interno invisible: base + 100 unidades de memoria artificiales
            // Reparto interno acotado (~50 % general / ~25 % específico) con corte temprano
            const NEURAL_POOL = Object.freeze({
                base: 100,
                extraMemory: 100,
                total: 200,
                generalRatio: 0.5,
                specificRatio: 0.25,
                minUnits: 10,
                earlyStopConfidence: 0.92,
                allocate(isSpecific, scale) {
                    const ratio = isSpecific ? this.specificRatio : this.generalRatio;
                    const cap = Math.floor(this.total * ratio);
                    const scaled = scale ? Math.ceil(scale * ratio) : cap;
                    return Math.max(this.minUnits, Math.min(cap, scaled));
                }
            });

            const $ = (id) => document.getElementById(id);
            const storage = {
                get: (k) => { try { return localStorage.getItem(k); } catch { return null; } },
                set: (k, v) => { try { localStorage.setItem(k, v); } catch {} },
                del: (k) => { try { localStorage.removeItem(k); } catch {} }
            };

            function cleanLegacyStorage() {
                LEGACY_KEYS.forEach(storage.del);
            }

            const STOP = new Set([
                'el', 'la', 'los', 'las', 'un', 'una', 'unos', 'unas', 'de', 'del', 'en', 'y', 'o', 'a',
                'que', 'es', 'son', 'por', 'para', 'con', 'sin', 'sobre', 'como', 'cual', 'cuales',
                'donde', 'cuando', 'quien', 'cuanto', 'me', 'te', 'se', 'le', 'les', 'nos', 'mi', 'tu',
                'su', 'al', 'lo', 'mas', 'muy', 'hay', 'ser', 'esta', 'este', 'esto', 'esa', 'ese',
                'eso', 'pero', 'si', 'no', 'ya', 'fue', 'eran', 'tiene', 'tienen', 'puede', 'pueden',
                'hacer', 'algo', 'todo', 'tambien', 'aqui', 'asi'
            ]);

            const EPHEMERAL_RE = /\b(hoy|ayer|manana|ahora|clima de hoy|tiempo hoy|noticia|noticias|partido|resultado|precio actual|estreno|reciente|hace un rato)\b/;
            const TRIVIAL_RE = /^(ok|okay|vale|jaja|jajaja|je|jeje|si|no|mmm|ah|oh|uh|bien|guay|genial|perfecto|listo|gracias|hola|ey|hey)$/;
            const GMAIL_RE = /^[a-z0-9._%+-]+@gmail\.com$/i;

            function normalize(str) {
                return String(str || '')
                    .toLowerCase()
                    .normalize('NFD')
                    .replace(/[\u0300-\u036f]/g, '')
                    .replace(/[^a-z0-9ñ#\s]/g, ' ')
                    .replace(/\s+/g, ' ')
                    .trim();
            }

            function keywordsOf(str) {
                return normalize(str)
                    .replace(/#/g, '')
                    .split(' ')
                    .filter(w => w.length > 2 && !STOP.has(w));
            }

            function trimText(str, max) {
                const s = String(str || '').trim();
                return s.length > max ? s.slice(0, max - 1).trimEnd() + '…' : s;
            }

            function cleanTopic(str) {
                return String(str || '')
                    .replace(/^[¿¡\s]+|[?!.\s]+$/g, '')
                    .replace(/^(que es|que son|quien es|quien fue|donde esta|cuentame sobre|hablame de|dime sobre|dime que es|busca|buscame)\s+/i, '')
                    .trim() || String(str || '').trim();
            }

            function escapeHtml(str) {
                return String(str || '')
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;');
            }

            function formatInlineMd(str) {
                return escapeHtml(str)
                    .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
                    .replace(/\*(.+?)\*/g, '<em>$1</em>')
                    .replace(/`([^`]+)`/g, '<code style="padding:1px 5px;border-radius:6px;background:var(--surface-2);font-family:monospace;font-size:0.9em;">$1</code>')
                    .replace(/\n/g, '<br>');
            }

            function extractCodeBlocks(str) {
                const blocks = [];
                const re = /```([a-zA-Z0-9_-]*)\n([\s\S]*?)```/g;
                let match;
                while ((match = re.exec(String(str || ''))) !== null) {
                    blocks.push({ lang: (match[1] || 'html').toLowerCase(), code: match[2].trim() });
                }
                return blocks;
            }

            function formatMd(str, msgId) {
                const text = String(str || '');
                const re = /```([a-zA-Z0-9_-]*)\n([\s\S]*?)```/g;
                let out = '';
                let lastIndex = 0;
                let blockIdx = 0;
                let match;

                while ((match = re.exec(text)) !== null) {
                    if (match.index > lastIndex) {
                        out += formatInlineMd(text.slice(lastIndex, match.index));
                    }
                    const lang = (match[1] || 'html').toLowerCase();
                    const code = match[2].trim();
                    const isHtml = lang === 'html' || /<!doctype html/i.test(code);
                    const label = isHtml ? 'index.html' : lang;
                    const idAttr = escapeHtml(msgId || '');
                    const previewBtn = isHtml
                        ? `<button type="button" class="code-btn run" data-code-preview="${idAttr}" data-code-idx="${blockIdx}">▶️ Probar</button>`
                        : '';
                    const dlBtn = isHtml
                        ? `<button type="button" class="code-btn" data-code-download="${idAttr}" data-code-idx="${blockIdx}">⬇️ .html</button>`
                        : '';
                    out += `
                        <div class="code-card">
                            <div class="code-head">
                                <span>💻 ${escapeHtml(label)}</span>
                                <div class="code-actions">
                                    ${previewBtn}
                                    ${dlBtn}
                                    <button type="button" class="code-btn" data-code-copy="${idAttr}" data-code-idx="${blockIdx}">Copiar código</button>
                                </div>
                            </div>
                            <pre class="code-pre"><code>${escapeHtml(code)}</code></pre>
                        </div>
                    `;
                    blockIdx++;
                    lastIndex = re.lastIndex;
                }
                if (lastIndex < text.length) {
                    out += formatInlineMd(text.slice(lastIndex));
                }
                return out;
            }

            // Hash ligero determinista para guardar contraseñas en localStorage
            function hashPass(email, pass) {
                const raw = email.toLowerCase() + '::aki_astrea::' + pass;
                let h1 = 0xdeadbeef ^ raw.length;
                let h2 = 0x41c6ce57 ^ raw.length;
                for (let i = 0; i < raw.length; i++) {
                    const ch = raw.charCodeAt(i);
                    h1 = Math.imul(h1 ^ ch, 2654435761);
                    h2 = Math.imul(h2 ^ ch, 1597334677);
                }
                h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
                h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
                return (h2 >>> 0).toString(16).padStart(8, '0') + (h1 >>> 0).toString(16).padStart(8, '0');
            }

            const PETS = ['cariño', 'cielo', 'corazón', 'bonito'];
            function petName() {
                if (profile.name && Math.random() < 0.55) return profile.name;
                return PETS[Math.floor(Math.random() * PETS.length)];
            }

            // =================================================================
            // 2. CATEGORÍAS FIJAS (5 CATEGORÍAS PERMANENTES)
            // =================================================================
            const FIXED = [
                {
                    id: 'cat_canarias',
                    category: '#canarias',
                    title: 'Islas Canarias',
                    summary: 'Archipiélago volcánico de España en el Atlántico frente al noroeste de África; 7 islas principales + La Graciosa; clima de "eterna primavera" (alisios); Teide (~3.715 m); contrastes de paisajes y gastronomía típica.',
                    content: 'Las **Islas Canarias** son un archipiélago volcánico de España en el Atlántico, frente al noroeste de África:\n• **Islas:** **7 islas principales** (El Hierro, La Palma, La Gomera, Tenerife, Gran Canaria, Fuerteventura y Lanzarote) más la isla menor de **La Graciosa**.\n• **Clima:** De "eterna primavera" gracias a los vientos alisios.\n• **Teide:** Volcán en Tenerife de **~3.715 m**, el punto más alto de España.\n• **Paisajes:** Contrastes entre playas/dunas (Fuerteventura y Gran Canaria), bosques de laurisilva (La Gomera) y campos volcánicos (Lanzarote).\n• **Gastronomía:** Papas arrugadas con mojo, gofio y quesos artesanales.',
                    yesNo: 'Sí, Canarias tiene **7 islas principales** (El Hierro, La Palma, La Gomera, Tenerife, Gran Canaria, Fuerteventura y Lanzarote) más **La Graciosa**, clima de "eterna primavera" y el Teide (~3.715 m).',
                    gaps: 'Población exacta actual, rutas/precios de viaje, historia detallada por isla y datos administrativos.',
                    gapRe: /\b(poblacion|habitantes|cuanta gente|precio|precios|vuelo|vuelos|hotel|hoteles|ferry|barco|ruta|rutas|historia detallada|bandera|alcalde|presidente|economia|aeropuerto|telefono)\b/
                },
                {
                    id: 'cat_lobos_dieta',
                    category: '#lobos_dieta',
                    title: 'Alimentación de los lobos',
                    summary: 'Dieta en libertad (grandes ungulados, presas secundarias y aprovechamiento total), en cautiverio (presa entera cruda, 10–15 % vísceras, ayuno intermitente), prohibidos y nota legal (protegido en España/Europa).',
                    content: 'Los lobos son **carnívoros estrictos** adaptados a presas enteras:\n• **En libertad:** Grandes ungulados en manada (ciervos, corzos, alces, renos, jabalíes, muflones, cabras monteses), presas secundarias (liebres, conejos, roedores, castores, aves, peces o carroña) y aprovechamiento total (carne, órganos, grasa, piel, pelo y huesos).\n• **En cautiverio:** Dieta cruda tipo presa entera (conejos, codornices, pollos o piezas con hueso carnoso y piel), **10–15 % de vísceras** (hígado, riñones, corazón, bazo) y **ayuno intermitente natural** (3–5 kg de una vez y 1–2 días de ayuno).\n• **Prohibidos:** Pienso comercial común para perros, huesos cocinados (se astillan) y alimentos tóxicos (chocolate, cebolla, ajo, uvas, pasas, sal/condimentos).\n• **Nota legal:** Especie silvestre protegida en España y casi toda Europa; prohibido tenerlo como mascota.',
                    yesNo: 'Sí, los lobos son **carnívoros estrictos** que comen presas enteras crudas (nunca pienso común para perros, huesos cocinados ni alimentos tóxicos) y está prohibido tenerlos como mascota en España y Europa.',
                    gaps: 'Normativa autonómica detallada, cuantías de multas, censos actuales y raciones veterinarias por edad/peso.',
                    gapRe: /\b(multa|multas|normativa autonomica|ley exacta|articulo|gramos exactos|cachorro|cachorros|embarazada|vacuna|vacunas|veterinario|censo|cuantos lobos hay)\b/
                },
                {
                    id: 'cat_canidos_origen',
                    category: '#canidos_origen',
                    title: 'Origen de perros y lobos',
                    summary: 'Los perros vienen de una población antigua de lobos extinta (no de lobos modernos); ambos son "primos hermanos" evolutivos (Canis lupus).',
                    content: '**Sí, los perros vienen de los lobos.**\nNo descienden de los lobos modernos que existen hoy en los bosques, sino de una **población antigua de lobos (ya extinta)** domesticada por los humanos hace miles de años. Por eso los perros y lobos actuales son **"primos hermanos" evolutivos** y pertenecen a la misma especie (*Canis lupus*).',
                    yesNo: '**Sí**, los perros vienen de una población antigua de lobos ya extinta (no de los lobos modernos) y ambos son "primos hermanos" evolutivos (*Canis lupus*).',
                    gaps: 'Fecha/lugar exacto de domesticación por región y árbol genético detallado de razas modernas.',
                    gapRe: /\b(ano exacto|hace cuantos anos exactos|primera raza|razas|genetica detallada|fosil|fosiles|adn mitocondrial|donde se domestico exactamente)\b/
                },
                {
                    id: 'cat_chat',
                    category: '#chat',
                    title: 'Solo charlar (tono femenino)',
                    summary: 'Modo exclusivo para conversar en tono femenino, cercano y cariñoso (100 frases de charla), sin búsquedas en internet ni datos técnicos.',
                    content: '¡Estoy encantada de pasar un ratito contigo en **#chat**! 💬💞 Aquí no buscamos nada ni hablamos de cosas técnicas: solo charlamos sin prisas y con cariño. (Cuando quieras volver al modo normal escribe **"salir de #chat"**).',
                    yesNo: 'Sí, en **#chat** estoy dedicada solo a charlar contigo en tono femenino y cariñoso, sin búsquedas ni datos técnicos.',
                    gaps: 'Ninguno: es solo para conversar sin prisas.'
                },
                {
                    id: 'cat_astronomia',
                    category: '#astronomia',
                    title: 'Astronomía (300 datos)',
                    summary: '300 datos breves sobre el Sistema Solar, planetas, lunas, estrellas, galaxias, agujeros negros, cosmología, telescopios, misiones espaciales y observación celeste.',
                    content: 'Tengo **300 datos de astronomía** en **#astronomia** 🔭✨: planetas, lunas, eclipses, estrellas, galaxias, agujeros negros, telescopios y misiones espaciales. Pregúntame por cualquier tema celeste o pídeme *"un dato de astronomía"*.',
                    yesNo: 'Sí, tengo **300 datos cortos de astronomía** guardados en #astronomia.',
                    gaps: 'Efemérides y horarios exactos en tiempo real por ubicación, fechas exactas de próximos eclipses locales y precios de telescopios.',
                    gapRe: /\b(efemerides de hoy|proximo eclipse fecha exacta|hora exacta del eclipse|coordenadas actuales|posicion actual|precio telescopio|comprar telescopio|cuando pasa hoy la iss|calendario lunar exacto)\b/
                },
                {
                    id: 'cat_clima',
                    category: '#Clima',
                    title: 'Clima y tiempo (AEMET · solo texto)',
                    summary: 'Consulta meteorológica de referencia (Agencia Estatal de Meteorología - AEMET, Gobierno de España) presentada siempre en texto escrito, sin enlaces ni jornadas de enlaces.',
                    content: 'En **#Clima** te doy el tiempo en **texto escrito y sin enlaces**, tomando como referencia la **Agencia Estatal de Meteorología (AEMET · Gobierno de España)** 🌤️.\n\nSolo dime la ciudad, provincia o isla (por ejemplo: *"#Clima en Tenerife"*, *"#Clima Madrid"* o *"¿Qué tiempo hace en Sevilla?"*).',
                    yesNo: 'Sí, en **#Clima** te doy el tiempo únicamente en texto escrito (sin enlaces), con referencia de la AEMET.',
                    gaps: 'No incluyo enlaces externos ni mapas interactivos: solo el parte meteorológico redactado en texto.'
                },
                {
                    id: 'cat_codigo',
                    category: '#codigo',
                    title: 'Crear apps, juegos y código HTML5',
                    summary: 'IA personal de Yeikon para crear, integrar, depurar y explicar archivos index.html completos (apps responsivas con localStorage y juegos 2D con Canvas, deltaTime, controles táctiles y récords).',
                    content: '¡Lista para programar contigo, **Yeikon**! 💻✨ En **#codigo** puedo crear archivos `index.html` completos y listos para probar aquí mismo:\n• **Crear aplicación:** escribe *"crear aplicación de tareas"*, *"crear aplicación calculadora"* o *"crear aplicación pomodoro"*.\n• **Crear juego:** escribe *"crear juego snake"*, *"crear juego breakout"*, *"crear juego memoria"* o *"crear juego espacial"*.\n• **Explicar o depurar:** pregúntame sobre HTML5, CSS3, JS ES6+, DOM, Canvas 2D, `localStorage`, `fetch`, Web Audio, accesibilidad o errores de consola.',
                    yesNo: 'Sí, en **#codigo** puedo crear archivos `index.html` completos (aplicaciones y juegos 2D) listos para copiar, descargar o probar en vivo.',
                    gaps: 'Para proyectos que usen fetch a archivos locales o módulos ES, recuerda abrirlos con un servidor local en lugar de file://.'
                }
            ];

            // =================================================================
            // 2.5. GENERADOR DE APPS, JUEGOS HTML5 COMPLETOS Y REFERENCIA DEV
            // =================================================================
            const DEV_TOPICS = [
                {
                    re: /\b(html5|semantica|etiquetas|cabecera|doctype|meta|viewport|formulario|formularios|input|dialog|template)\b/,
                    title: 'HTML5 y Formularios',
                    body: 'Usa `<!DOCTYPE html>`, `<meta charset="UTF-8">` y `<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">`. Estructura con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` y `<dialog>`. En formularios combina `required`, `min/max`, `pattern`, `FormData`, `checkValidity()`, `reportValidity()` y prevención de doble envío deshabilitando el botón `submit`.'
                },
                {
                    re: /\b(css|css3|flexbox|flex|grid|responsive|responsivo|media|animacion|keyframes|variables|clamp|backdrop|prefers-reduced-motion)\b/,
                    title: 'CSS3, Layout y Responsividad',
                    body: 'Define tokens en `:root` (`--var`), usa `box-sizing: border-box`, `clamp()` para tipografía fluida, `display: flex` para barras/alineación y `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))` para rejillas adaptables. Anima solo `transform` y `opacity` para mantener 60 FPS y respeta `@media (prefers-reduced-motion: reduce)`.'
                },
                {
                    re: /\b(javascript|js|es6|promesa|promise|async|await|closure|destructuring|map|filter|reduce|dom|eventos|delegacion)\b/,
                    title: 'JavaScript ES6+ y DOM',
                    body: 'Prefiere `const`/`let`, `try/catch/finally`, `async/await`, `Promise.all` y desestructuración. Para manipular el DOM con seguridad y rendimiento usa `createElement`, `textContent`, `createDocumentFragment`, `replaceChildren` y **delegación de eventos** en el contenedor padre en lugar de crear cientos de listeners.'
                },
                {
                    re: /\b(localstorage|sessionstorage|indexeddb|blob|descargar|exportar|importar|clipboard|portapapeles|persistencia|backup)\b/,
                    title: 'Persistencia, Archivos y Backups',
                    body: 'Guarda el estado serializado en `localStorage` siempre envuelto en `try/catch` (por `QuotaExceededError`) y con versión de esquema. Para exportar JSON/CSV/HTML crea un `new Blob([texto], { type })`, genera `URL.createObjectURL(blob)` en un `<a>` con `download` y libera la memoria con `URL.revokeObjectURL(url)`.'
                },
                {
                    re: /\b(fetch|api|abortcontroller|cors|websocket|sse|worker|service worker|pwa|offline|red)\b/,
                    title: 'Red, APIs y Concurrencia',
                    body: 'En `fetch` verifica `res.ok` y `res.status`, usa `AbortController` para cancelar peticiones obsoletas o con timeout, y maneja errores visibles en la interfaz. Recuerda que `fetch` a archivos locales y módulos ES requieren servidor local (`http://localhost`) en vez de `file://` por seguridad CORS.'
                },
                {
                    re: /\b(canvas|juego|juegos|deltatime|requestanimationframe|colision|colisiones|aabb|fisica|fisicas|particulas|joystick|hud|ecs|pathfinding|raycasting)\b/,
                    title: 'Juegos 2D, Canvas y Físicas',
                    body: 'Usa `requestAnimationFrame` calculando `dt = Math.min((now - last) / 1000, 0.05)` para que la velocidad sea igual en cualquier pantalla. Escala el canvas con `devicePixelRatio`, separa `update(dt)` de `render(ctx)`, implementa colisiones AABB o círculo-círculo, añade controles de teclado + táctiles en pantalla, pausa automática con `visibilitychange` y guarda el récord en `localStorage`.'
                },
                {
                    re: /\b(audio|sonido|sonidos|web audio|audiocontext|oscillator|three|3d|webgl|svg)\b/,
                    title: 'Gráficos SVG/3D y Web Audio API',
                    body: 'Para efectos de sonido sin archivos externos usa `AudioContext`, `OscillatorNode` y `GainNode` (desbloqueando el audio tras el primer clic o toque del usuario). Para gráficos vectoriales usa `<svg viewBox="...">` y para 3D emplea WebGL o Three.js con escena, cámara, luces y bucle `requestAnimationFrame`.'
                },
                {
                    re: /\b(error|depurar|debug|consola|console|typeerror|referenceerror|syntaxerror|accesibilidad|a11y|aria|seguridad|xss|csp|publicar|github pages|netlify|vercel)\b/,
                    title: 'Depuración, Seguridad y Despliegue',
                    body: 'Abre DevTools (`F12` → Console) para diagnosticar `SyntaxError`, `ReferenceError`, `TypeError` o `CORS`. Previene XSS escapando texto o usando `textContent`, añade `aria-label`, `role="dialog"` y foco visible para teclado, y publica gratis tu `index.html` en GitHub Pages, Netlify o Vercel.'
                }
            ];

            const HTML_GUIDE_3LINES = `\n\n1. **Guardar:** Copia el código o pulsa **⬇️ .html** para guardarlo como \`index.html\` (UTF-8).\n2. **Abrir:** Haz doble clic en \`index.html\` para abrirlo en tu navegador o pruébalo directo con **▶️ Probar**.\n3. **Depurar:** Pulsa \`F12\` (pestaña *Console*) para revisar cualquier error; si añades \`fetch\` local o módulos ES, ábrelo con un servidor local.`;

            function buildGameArcadeHtml(title) {
                const safeTitle = escapeHtml(title || 'Aki Space Dodger');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#0b1120;--panel:#111827;--border:#1f2937;--text:#f8fafc;--accent:#6366f1;--ok:#22c55e;--danger:#f43f5e}
*{box-sizing:border-box;user-select:none;-webkit-tap-highlight-color:transparent}
html,body{margin:0;height:100%;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,sans-serif;overflow:hidden;display:flex;flex-direction:column}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px 14px;background:var(--panel);border-bottom:1px solid var(--border);flex-wrap:wrap}
.hud{display:flex;gap:12px;font-size:13px;font-weight:700}
.hud span{background:#1e293b;padding:5px 10px;border-radius:10px}
.btns{display:flex;gap:8px}
button{border:0;border-radius:10px;padding:8px 12px;font:inherit;font-weight:700;cursor:pointer;background:var(--accent);color:#fff;touch-action:manipulation}
button.sec{background:#1e293b;color:var(--text);border:1px solid var(--border)}
button:active{transform:scale(.95)}
.stage{flex:1;position:relative;display:flex;align-items:center;justify-content:center;padding:8px;min-height:0}
canvas{width:100%;height:100%;max-width:720px;max-height:520px;background:radial-gradient(circle at 50% 20%,#1e1b4b,#020617);border:1px solid var(--border);border-radius:16px;display:block;touch-action:none}
.overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;pointer-events:none}
.card{pointer-events:auto;background:rgba(15,23,42,.92);border:1px solid var(--border);border-radius:18px;padding:20px;text-align:center;max-width:300px;box-shadow:0 12px 30px rgba(0,0,0,.4)}
.card h2{margin:0 0 8px;font-size:20px}
.card p{margin:0 0 14px;font-size:13px;color:#cbd5e1;line-height:1.45}
.touch{display:flex;justify-content:center;gap:16px;padding:10px 14px calc(12px + env(safe-area-inset-bottom,0px));background:var(--panel);border-top:1px solid var(--border)}
.touch button{min-width:86px;min-height:48px;font-size:18px;background:#1e293b;border:1px solid var(--border)}
</style>
</head>
<body>
<header>
  <div class="hud">
    <span id="sc">Puntos: 0</span>
    <span id="lv">Vidas: 3</span>
    <span id="hi">Récord: 0</span>
  </div>
  <div class="btns">
    <button type="button" id="pauseBtn" class="sec">Pausa</button>
    <button type="button" id="restartBtn">Reiniciar</button>
  </div>
</header>
<div class="stage">
  <canvas id="game"></canvas>
  <div id="overlay" class="overlay">
    <div class="card">
      <h2 id="ovTitle">${safeTitle}</h2>
      <p id="ovText">Esquiva los meteoritos rojos y recoge las estrellas doradas. Usa flechas/WASD o los botones táctiles.</p>
      <button type="button" id="startBtn">Jugar ahora</button>
    </div>
  </div>
</div>
<div class="touch" aria-label="Controles táctiles">
  <button type="button" id="leftBtn" aria-label="Mover izquierda">◀️</button>
  <button type="button" id="rightBtn" aria-label="Mover derecha">▶️</button>
</div>
<script>
(() => {
  'use strict';
  const KEY_HI = 'aki_arcade_hi_v1';
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  const scEl = document.getElementById('sc'), lvEl = document.getElementById('lv'), hiEl = document.getElementById('hi');
  const overlay = document.getElementById('overlay'), ovTitle = document.getElementById('ovTitle'), ovText = document.getElementById('ovText');
  const startBtn = document.getElementById('startBtn'), pauseBtn = document.getElementById('pauseBtn'), restartBtn = document.getElementById('restartBtn');

  let W = 600, H = 420, dpr = 1;
  let state = 'menu';
  let score = 0, lives = 3, hi = Number(localStorage.getItem(KEY_HI) || 0), spawnT = 0, starT = 0;
  const keys = { left: false, right: false };
  const player = { x: 280, y: 360, w: 46, h: 18, speed: 340 };
  let items = [], particles = [];

  function resize() {
    const r = canvas.getBoundingClientRect();
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = Math.max(280, Math.floor(r.width));
    H = Math.max(220, Math.floor(r.height));
    canvas.width = Math.floor(W * dpr);
    canvas.height = Math.floor(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    player.y = H - 36;
    player.x = Math.min(Math.max(player.x, 8), W - player.w - 8);
  }

  function updateHud() {
    scEl.textContent = 'Puntos: ' + Math.floor(score);
    lvEl.textContent = 'Vidas: ' + lives;
    hiEl.textContent = 'Récord: ' + hi;
  }

  function beep(freq, dur) {
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return;
      const ac = beep.ac || (beep.ac = new AC());
      if (ac.state === 'suspended') ac.resume();
      const o = ac.createOscillator(), g = ac.createGain();
      o.frequency.value = freq; g.gain.value = 0.06;
      o.connect(g); g.connect(ac.destination);
      o.start(); o.stop(ac.currentTime + dur);
    } catch {}
  }

  function resetGame() {
    score = 0; lives = 3; items = []; particles = []; spawnT = 0; starT = 0;
    player.x = (W - player.w) / 2;
    state = 'play';
    overlay.style.display = 'none';
    pauseBtn.textContent = 'Pausa';
    updateHud();
  }

  function togglePause() {
    if (state === 'play') {
      state = 'pause';
      ovTitle.textContent = 'En pausa';
      ovText.textContent = 'Pulsa continuar o Esc para volver a la partida.';
      startBtn.textContent = 'Continuar';
      overlay.style.display = 'flex';
      pauseBtn.textContent = 'Seguir';
    } else if (state === 'pause') {
      state = 'play';
      overlay.style.display = 'none';
      pauseBtn.textContent = 'Pausa';
    }
  }

  function burst(x, y, color) {
    for (let i = 0; i < 10; i++) {
      const a = Math.random() * Math.PI * 2, v = 60 + Math.random() * 140;
      particles.push({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v, life: 0.45, color });
    }
  }

  function update(dt) {
    if (state !== 'play') return;
    const dir = (keys.right ? 1 : 0) - (keys.left ? 1 : 0);
    player.x = Math.min(Math.max(player.x + dir * player.speed * dt, 8), W - player.w - 8);
    score += dt * 10;

    spawnT -= dt;
    if (spawnT <= 0) {
      spawnT = Math.max(0.28, 0.85 - score * 0.0012);
      items.push({ x: 18 + Math.random() * (W - 36), y: -16, r: 12 + Math.random() * 8, vy: 150 + Math.min(260, score * 0.55), kind: 'rock' });
    }
    starT -= dt;
    if (starT <= 0) {
      starT = 1.6;
      items.push({ x: 18 + Math.random() * (W - 36), y: -14, r: 10, vy: 135, kind: 'star' });
    }

    for (let i = items.length - 1; i >= 0; i--) {
      const it = items[i];
      it.y += it.vy * dt;
      const hit = it.x + it.r > player.x && it.x - it.r < player.x + player.w && it.y + it.r > player.y && it.y - it.r < player.y + player.h;
      if (hit) {
        if (it.kind === 'star') {
          score += 25; burst(it.x, it.y, '#facc15'); beep(740, 0.08);
        } else {
          lives--; burst(it.x, it.y, '#fb7185'); beep(180, 0.14);
          if (lives <= 0) {
            state = 'over';
            if (Math.floor(score) > hi) { hi = Math.floor(score); try { localStorage.setItem(KEY_HI, String(hi)); } catch {} }
            ovTitle.textContent = 'Fin de la partida';
            ovText.textContent = 'Puntuación: ' + Math.floor(score) + ' · Récord: ' + hi;
            startBtn.textContent = 'Jugar otra vez';
            overlay.style.display = 'flex';
          }
        }
        items.splice(i, 1);
      } else if (it.y - it.r > H) {
        items.splice(i, 1);
      }
    }

    for (let i = particles.length - 1; i >= 0; i--) {
      const p = particles[i];
      p.x += p.vx * dt; p.y += p.vy * dt; p.life -= dt;
      if (p.life <= 0) particles.splice(i, 1);
    }
    if (Math.floor(score) > hi) { hi = Math.floor(score); try { localStorage.setItem(KEY_HI, String(hi)); } catch {} }
    updateHud();
  }

  function render() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#818cf8';
    ctx.beginPath();
    ctx.roundRect(player.x, player.y, player.w, player.h, 8);
    ctx.fill();

    for (const it of items) {
      ctx.beginPath();
      ctx.fillStyle = it.kind === 'star' ? '#facc15' : '#f43f5e';
      ctx.arc(it.x, it.y, it.r, 0, Math.PI * 2);
      ctx.fill();
    }
    for (const p of particles) {
      ctx.globalAlpha = Math.max(0, p.life * 2);
      ctx.fillStyle = p.color;
      ctx.fillRect(p.x, p.y, 4, 4);
    }
    ctx.globalAlpha = 1;
  }

  let last = performance.now();
  function loop(now) {
    const dt = Math.min((now - last) / 1000, 0.05);
    last = now;
    update(dt);
    render();
    requestAnimationFrame(loop);
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') keys.left = true;
    if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = true;
    if (e.key === 'Escape' || e.key === 'p' || e.key === 'P') togglePause();
    if (e.key === ' ' && state !== 'play') resetGame();
  });
  window.addEventListener('keyup', (e) => {
    if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') keys.left = false;
    if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = false;
  });

  function bindHold(el, key) {
    el.addEventListener('pointerdown', (e) => { e.preventDefault(); keys[key] = true; });
    const stop = () => { keys[key] = false; };
    el.addEventListener('pointerup', stop);
    el.addEventListener('pointercancel', stop);
    el.addEventListener('pointerleave', stop);
  }
  bindHold(document.getElementById('leftBtn'), 'left');
  bindHold(document.getElementById('rightBtn'), 'right');
  canvas.addEventListener('pointermove', (e) => {
    if (e.buttons || e.pointerType === 'touch') {
      const r = canvas.getBoundingClientRect();
      player.x = Math.min(Math.max(e.clientX - r.left - player.w / 2, 8), W - player.w - 8);
    }
  });
  document.addEventListener('visibilitychange', () => { if (document.hidden && state === 'play') togglePause(); });
  startBtn.addEventListener('click', () => state === 'pause' ? togglePause() : resetGame());
  pauseBtn.addEventListener('click', togglePause);
  restartBtn.addEventListener('click', resetGame);
  window.addEventListener('resize', resize);

  resize();
  updateHud();
  requestAnimationFrame(loop);
})();
<\/script>
</body>
</html>`;
            }

            function buildGameSnakeHtml(title) {
                const safeTitle = escapeHtml(title || 'Aki Snake');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#0b1120;--panel:#111827;--border:#1f2937;--text:#f8fafc;--accent:#6366f1;--snake:#34d399;--food:#fb7185}
*{box-sizing:border-box;user-select:none;-webkit-tap-highlight-color:transparent}
html,body{margin:0;height:100%;background:var(--bg);color:var(--text);font-family:system-ui,sans-serif;display:flex;flex-direction:column;overflow:hidden}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px 14px;background:var(--panel);border-bottom:1px solid var(--border);flex-wrap:wrap}
.hud{display:flex;gap:10px;font-size:13px;font-weight:700}
.hud span{background:#1e293b;padding:5px 10px;border-radius:10px}
button{border:0;border-radius:10px;padding:8px 12px;font:inherit;font-weight:700;cursor:pointer;background:var(--accent);color:#fff;touch-action:manipulation}
button.sec{background:#1e293b;color:var(--text);border:1px solid var(--border)}
.wrap{flex:1;display:flex;align-items:center;justify-content:center;padding:10px;min-height:0}
canvas{background:#020617;border:2px solid var(--border);border-radius:16px;max-width:100%;max-height:100%;aspect-ratio:1/1;touch-action:none}
.pad{display:grid;grid-template-columns:repeat(3,64px);gap:8px;justify-content:center;padding:8px 12px calc(12px + env(safe-area-inset-bottom,0px));background:var(--panel);border-top:1px solid var(--border)}
.pad button{height:48px;font-size:18px;background:#1e293b;border:1px solid var(--border)}
</style>
</head>
<body>
<header>
  <div class="hud"><span id="sc">Puntos: 0</span><span id="hi">Récord: 0</span><span id="st">Listo</span></div>
  <div style="display:flex;gap:8px"><button type="button" id="pauseBtn" class="sec">Pausa</button><button type="button" id="resetBtn">Reiniciar</button></div>
</header>
<div class="wrap"><canvas id="c" width="400" height="400"></canvas></div>
<div class="pad" aria-label="Cruceta táctil">
  <span></span><button type="button" data-d="0,-1">▲</button><span></span>
  <button type="button" data-d="-1,0">◀</button><button type="button" data-d="0,1">▼</button><button type="button" data-d="1,0">▶</button>
</div>
<script>
(() => {
  'use strict';
  const KEY_HI = 'aki_snake_hi_v1', N = 20, CELL = 20;
  const ctx = document.getElementById('c').getContext('2d');
  const scEl = document.getElementById('sc'), hiEl = document.getElementById('hi'), stEl = document.getElementById('st');
  let snake, dir, nextDir, food, score, hi = Number(localStorage.getItem(KEY_HI) || 0), paused = false, over = false, acc = 0, last = performance.now();

  function spawnFood() {
    let p;
    do { p = { x: Math.floor(Math.random() * N), y: Math.floor(Math.random() * N) }; }
    while (snake.some(s => s.x === p.x && s.y === p.y));
    food = p;
  }
  function reset() {
    snake = [{ x: 10, y: 10 }, { x: 9, y: 10 }, { x: 8, y: 10 }];
    dir = { x: 1, y: 0 }; nextDir = { x: 1, y: 0 };
    score = 0; paused = false; over = false; acc = 0;
    spawnFood(); updateHud();
  }
  function updateHud() {
    scEl.textContent = 'Puntos: ' + score;
    hiEl.textContent = 'Récord: ' + hi;
    stEl.textContent = over ? 'Fin' : (paused ? 'Pausa' : 'Jugando');
  }
  function setDir(x, y) {
    if (x === -dir.x && y === -dir.y) return;
    nextDir = { x, y };
  }
  function step() {
    dir = nextDir;
    const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };
    if (head.x < 0 || head.y < 0 || head.x >= N || head.y >= N || snake.some(s => s.x === head.x && s.y === head.y)) {
      over = true; updateHud(); return;
    }
    snake.unshift(head);
    if (head.x === food.x && head.y === food.y) {
      score += 10;
      if (score > hi) { hi = score; try { localStorage.setItem(KEY_HI, String(hi)); } catch {} }
      spawnFood(); updateHud();
    } else {
      snake.pop();
    }
  }
  function render() {
    ctx.fillStyle = '#020617'; ctx.fillRect(0, 0, 400, 400);
    ctx.fillStyle = '#fb7185'; ctx.beginPath(); ctx.arc(food.x * CELL + 10, food.y * CELL + 10, 8, 0, Math.PI * 2); ctx.fill();
    snake.forEach((s, i) => {
      ctx.fillStyle = i === 0 ? '#6ee7b7' : '#10b981';
      ctx.fillRect(s.x * CELL + 2, s.y * CELL + 2, CELL - 4, CELL - 4);
    });
  }
  function loop(now) {
    const dt = Math.min((now - last) / 1000, 0.05); last = now;
    if (!paused && !over) {
      acc += dt;
      const speed = Math.max(0.075, 0.16 - score * 0.0004);
      while (acc >= speed) { acc -= speed; step(); }
    }
    render();
    requestAnimationFrame(loop);
  }
  window.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowUp' || e.key === 'w') setDir(0, -1);
    if (e.key === 'ArrowDown' || e.key === 's') setDir(0, 1);
    if (e.key === 'ArrowLeft' || e.key === 'a') setDir(-1, 0);
    if (e.key === 'ArrowRight' || e.key === 'd') setDir(1, 0);
    if (e.key === 'Escape' || e.key === ' ') { paused = !paused; updateHud(); }
  });
  document.querySelector('.pad').addEventListener('click', (e) => {
    const b = e.target.closest('[data-d]'); if (!b) return;
    const [x, y] = b.dataset.d.split(',').map(Number); setDir(x, y);
  });
  document.getElementById('pauseBtn').addEventListener('click', () => { if (!over) { paused = !paused; updateHud(); } });
  document.getElementById('resetBtn').addEventListener('click', reset);
  document.addEventListener('visibilitychange', () => { if (document.hidden && !over) { paused = true; updateHud(); } });
  reset();
  requestAnimationFrame(loop);
})();
<\/script>
</body>
</html>`;
            }

            function buildGameMemoryHtml(title) {
                const safeTitle = escapeHtml(title || 'Aki Memoria');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#0f172a;--card:#1e293b;--border:#334155;--text:#f8fafc;--accent:#6366f1;--ok:#10b981}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;min-height:100dvh;background:var(--bg);color:var(--text);font-family:system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;padding:14px;gap:14px}
header{width:100%;max-width:460px;display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap}
.hud{display:flex;gap:8px;font-size:13px;font-weight:700}
.hud span{background:var(--card);border:1px solid var(--border);padding:6px 10px;border-radius:10px}
button{border:0;border-radius:10px;padding:8px 14px;background:var(--accent);color:#fff;font:inherit;font-weight:700;cursor:pointer}
.grid{width:100%;max-width:460px;display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.tile{aspect-ratio:1/1;border-radius:14px;border:1px solid var(--border);background:var(--card);font-size:30px;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:transform .15s,background .2s}
.tile.open{background:#312e81;transform:scale(1.03)}
.tile.ok{background:#065f46;border-color:var(--ok);cursor:default}
#msg{font-size:14px;font-weight:600;color:#c7d2fe;min-height:20px}
</style>
</head>
<body>
<header>
  <div class="hud"><span id="mv">Movimientos: 0</span><span id="best">Mejor: -</span></div>
  <button type="button" id="resetBtn">Reiniciar</button>
</header>
<div id="msg">Encuentra todas las parejas</div>
<div id="grid" class="grid"></div>
<script>
(() => {
  'use strict';
  const KEY = 'aki_memgame_best_v1', ICONS = ['🚀','🌙','⭐','🪐','☄️','🔭','👽','🛸'];
  const grid = document.getElementById('grid'), mvEl = document.getElementById('mv'), bestEl = document.getElementById('best'), msgEl = document.getElementById('msg');
  let deck = [], open = [], matched = 0, moves = 0, lock = false;
  let best = Number(localStorage.getItem(KEY) || 0);

  function updateHud() {
    mvEl.textContent = 'Movimientos: ' + moves;
    bestEl.textContent = 'Mejor: ' + (best || '-');
  }
  function init() {
    deck = [...ICONS, ...ICONS].sort(() => Math.random() - 0.5);
    open = []; matched = 0; moves = 0; lock = false;
    msgEl.textContent = 'Encuentra todas las parejas';
    grid.innerHTML = deck.map((_, i) => '<button type="button" class="tile" data-i="' + i + '" aria-label="Carta">❓</button>').join('');
    updateHud();
  }
  grid.addEventListener('click', (e) => {
    const btn = e.target.closest('.tile');
    if (!btn || lock || btn.classList.contains('open') || btn.classList.contains('ok')) return;
    const i = Number(btn.dataset.i);
    btn.textContent = deck[i]; btn.classList.add('open');
    open.push({ i, btn });
    if (open.length === 2) {
      moves++; lock = true; updateHud();
      const [a, b] = open;
      if (deck[a.i] === deck[b.i]) {
        a.btn.classList.add('ok'); b.btn.classList.add('ok');
        matched += 2; open = []; lock = false;
        if (matched === deck.length) {
          if (!best || moves < best) { best = moves; try { localStorage.setItem(KEY, String(best)); } catch {} }
          updateHud(); msgEl.textContent = '¡Ganaste en ' + moves + ' movimientos!';
        }
      } else {
        setTimeout(() => {
          a.btn.textContent = '❓'; b.btn.textContent = '❓';
          a.btn.classList.remove('open'); b.btn.classList.remove('open');
          open = []; lock = false;
        }, 650);
      }
    }
  });
  document.getElementById('resetBtn').addEventListener('click', init);
  init();
})();
<\/script>
</body>
</html>`;
            }

            function buildAppTasksHtml(title) {
                const safeTitle = escapeHtml(title || 'Gestor de Tareas · Aki');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#f8fafc;--card:#fff;--soft:#f1f5f9;--border:#e2e8f0;--text:#0f172a;--muted:#64748b;--accent:#4f46e5;--danger:#e11d48}
@media(prefers-color-scheme:dark){:root{--bg:#0b1120;--card:#111827;--soft:#1e293b;--border:#1f2937;--text:#f8fafc;--muted:#94a3b8;--accent:#6366f1}}
*{box-sizing:border-box}
body{margin:0;min-height:100dvh;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,sans-serif;padding:16px;display:flex;justify-content:center}
.app{width:100%;max-width:620px;display:flex;flex-direction:column;gap:14px}
header{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
h1{margin:0;font-size:20px}
.card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:14px}
form{display:flex;gap:8px}
input{flex:1;min-width:0;padding:10px 12px;border-radius:12px;border:1px solid var(--border);background:var(--soft);color:var(--text);font:inherit}
button{border:0;border-radius:12px;padding:10px 14px;font:inherit;font-weight:600;cursor:pointer;background:var(--accent);color:#fff}
button.sec{background:var(--soft);color:var(--text);border:1px solid var(--border)}
button.del{background:rgba(225,29,72,.14);color:var(--danger);padding:6px 10px}
.filters{display:flex;gap:6px;flex-wrap:wrap;align-items:center;justify-content:space-between}
.tabs{display:flex;gap:6px}
.tabs button.active{background:var(--accent);color:#fff}
ul{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:8px}
li{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 12px;border-radius:12px;background:var(--soft)}
li label{display:flex;align-items:center;gap:10px;flex:1;cursor:pointer;word-break:break-word}
li.done span{text-decoration:line-through;color:var(--muted)}
.err{color:var(--danger);font-size:12.5px;min-height:18px}
</style>
</head>
<body>
<main class="app">
  <header>
    <h1>${safeTitle}</h1>
    <div style="display:flex;gap:8px">
      <button type="button" id="exportBtn" class="sec">Exportar JSON</button>
      <button type="button" id="clearDoneBtn" class="sec">Limpiar hechas</button>
    </div>
  </header>
  <section class="card">
    <form id="addForm" novalidate>
      <input id="taskInput" type="text" maxlength="120" placeholder="Escribe un elemento nuevo..." required>
      <button type="submit">Añadir</button>
    </form>
    <div id="err" class="err" role="alert"></div>
  </section>
  <section class="card" style="display:flex;flex-direction:column;gap:12px">
    <div class="filters">
      <div class="tabs" id="tabs">
        <button type="button" class="sec active" data-f="all">Todas</button>
        <button type="button" class="sec" data-f="open">Pendientes</button>
        <button type="button" class="sec" data-f="done">Hechas</button>
      </div>
      <span id="count" style="font-size:12.5px;color:var(--muted)">0 elementos</span>
    </div>
    <ul id="list"></ul>
  </section>
</main>
<script>
(() => {
  'use strict';
  const KEY = 'aki_app_tasks_v1';
  const form = document.getElementById('addForm'), input = document.getElementById('taskInput'), list = document.getElementById('list');
  const errEl = document.getElementById('err'), countEl = document.getElementById('count'), tabs = document.getElementById('tabs');
  let items = [], filter = 'all';

  try { items = JSON.parse(localStorage.getItem(KEY) || '[]'); if (!Array.isArray(items)) items = []; } catch { items = []; }
  function save() { try { localStorage.setItem(KEY, JSON.stringify(items)); } catch { errEl.textContent = 'No se pudo guardar en localStorage.'; } }
  function render() {
    const vis = items.filter(it => filter === 'all' ? true : filter === 'done' ? it.done : !it.done);
    countEl.textContent = vis.length + ' de ' + items.length;
    list.textContent = '';
    if (!vis.length) { list.innerHTML = '<li style="justify-content:center;color:var(--muted)">Sin elementos todavía</li>'; return; }
    const frag = document.createDocumentFragment();
    vis.forEach(it => {
      const li = document.createElement('li');
      if (it.done) li.className = 'done';
      const label = document.createElement('label');
      const cb = document.createElement('input');
      cb.type = 'checkbox'; cb.checked = it.done; cb.dataset.toggle = it.id;
      const span = document.createElement('span'); span.textContent = it.text;
      label.append(cb, span);
      const del = document.createElement('button');
      del.type = 'button'; del.className = 'del'; del.dataset.del = it.id; del.textContent = '✕';
      li.append(label, del); frag.append(li);
    });
    list.append(frag);
  }
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const txt = input.value.trim();
    if (!txt) { errEl.textContent = 'Escribe algo antes de añadir.'; return; }
    errEl.textContent = '';
    items.unshift({ id: Date.now().toString(36), text: txt, done: false });
    input.value = ''; save(); render();
  });
  list.addEventListener('click', (e) => {
    const t = e.target.closest('[data-toggle]');
    if (t) { const it = items.find(x => x.id === t.dataset.toggle); if (it) { it.done = !it.done; save(); render(); } return; }
    const d = e.target.closest('[data-del]');
    if (d) { items = items.filter(x => x.id !== d.dataset.del); save(); render(); }
  });
  tabs.addEventListener('click', (e) => {
    const b = e.target.closest('[data-f]'); if (!b) return;
    filter = b.dataset.f;
    tabs.querySelectorAll('button').forEach(x => x.classList.toggle('active', x === b));
    render();
  });
  document.getElementById('clearDoneBtn').addEventListener('click', () => { items = items.filter(x => !x.done); save(); render(); });
  document.getElementById('exportBtn').addEventListener('click', () => {
    const blob = new Blob([JSON.stringify(items, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a'); a.href = url; a.download = 'datos_aki.json'; a.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  });
  render();
})();
<\/script>
</body>
</html>`;
            }

            function buildAppCalculatorHtml(title) {
                const safeTitle = escapeHtml(title || 'Calculadora · Aki');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#0b1120;--card:#111827;--btn:#1e293b;--border:#334155;--text:#f8fafc;--accent:#6366f1;--op:#312e81}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;min-height:100dvh;background:var(--bg);color:var(--text);font-family:system-ui,sans-serif;display:flex;align-items:center;justify-content:center;padding:16px}
.calc{width:100%;max-width:340px;background:var(--card);border:1px solid var(--border);border-radius:22px;padding:16px;display:flex;flex-direction:column;gap:12px}
.screen{background:#020617;border:1px solid var(--border);border-radius:14px;padding:14px;text-align:right;min-height:76px;display:flex;flex-direction:column;justify-content:center}
.expr{font-size:13px;color:#94a3b8;min-height:18px;word-break:break-all}
.val{font-size:28px;font-weight:700;word-break:break-all}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
button{height:54px;border:0;border-radius:14px;background:var(--btn);color:var(--text);font:inherit;font-size:18px;font-weight:700;cursor:pointer}
button.op{background:var(--op)}
button.eq{background:var(--accent);grid-column:span 2}
button:active{transform:scale(.95)}
.hist{font-size:12px;color:#94a3b8;max-height:72px;overflow:auto;border-top:1px solid var(--border);padding-top:8px}
</style>
</head>
<body>
<main class="calc">
  <div class="screen"><div id="expr" class="expr"></div><div id="val" class="val">0</div></div>
  <div class="grid" id="keys">
    <button type="button" class="op" data-k="C">C</button><button type="button" class="op" data-k="DEL">⌫</button><button type="button" class="op" data-k="%">%</button><button type="button" class="op" data-k="/">÷</button>
    <button type="button" data-k="7">7</button><button type="button" data-k="8">8</button><button type="button" data-k="9">9</button><button type="button" class="op" data-k="*">×</button>
    <button type="button" data-k="4">4</button><button type="button" data-k="5">5</button><button type="button" data-k="6">6</button><button type="button" class="op" data-k="-">−</button>
    <button type="button" data-k="1">1</button><button type="button" data-k="2">2</button><button type="button" data-k="3">3</button><button type="button" class="op" data-k="+">+</button>
    <button type="button" data-k="0">0</button><button type="button" data-k=".">.</button><button type="button" class="eq" data-k="=">=</button>
  </div>
  <div id="hist" class="hist">Historial guardado automáticamente</div>
</main>
<script>
(() => {
  'use strict';
  const KEY = 'aki_calc_hist_v1';
  const exprEl = document.getElementById('expr'), valEl = document.getElementById('val'), histEl = document.getElementById('hist');
  let cur = '', hist = [];
  try { hist = JSON.parse(localStorage.getItem(KEY) || '[]'); } catch { hist = []; }
  function renderHist() { histEl.textContent = hist.length ? hist.slice(0, 5).join('  ·  ') : 'Sin historial aún'; }
  function press(k) {
    if (k === 'C') { cur = ''; exprEl.textContent = ''; valEl.textContent = '0'; return; }
    if (k === 'DEL') { cur = cur.slice(0, -1); valEl.textContent = cur || '0'; return; }
    if (k === '=') {
      if (!cur || !/^[0-9+\-*/.%() ]+$/.test(cur)) { valEl.textContent = 'Error'; return; }
      try {
        const res = Function('"use strict";return (' + cur.replace(/%/g, '/100') + ')')();
        if (!Number.isFinite(res)) throw 0;
        const clean = String(Number(res.toFixed(8)));
        exprEl.textContent = cur + ' =';
        hist.unshift(cur + ' = ' + clean); hist = hist.slice(0, 12);
        try { localStorage.setItem(KEY, JSON.stringify(hist)); } catch {}
        cur = clean; valEl.textContent = cur; renderHist();
      } catch { valEl.textContent = 'Error'; cur = ''; }
      return;
    }
    cur += k; valEl.textContent = cur;
  }
  document.getElementById('keys').addEventListener('click', (e) => {
    const b = e.target.closest('[data-k]'); if (b) press(b.dataset.k);
  });
  window.addEventListener('keydown', (e) => {
    if (/^[0-9+\-*/.%]$/.test(e.key)) press(e.key);
    else if (e.key === 'Enter') press('=');
    else if (e.key === 'Backspace') press('DEL');
    else if (e.key === 'Escape') press('C');
  });
  renderHist();
})();
<\/script>
</body>
</html>`;
            }

            function buildAppPomodoroHtml(title) {
                const safeTitle = escapeHtml(title || 'Pomodoro · Aki');
                return `<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>${safeTitle}</title>
<style>
:root{--bg:#0b1120;--card:#111827;--border:#1f2937;--text:#f8fafc;--accent:#6366f1;--soft:#1e293b}
*{box-sizing:border-box}
body{margin:0;min-height:100dvh;background:var(--bg);color:var(--text);font-family:system-ui,sans-serif;display:flex;align-items:center;justify-content:center;padding:16px}
.box{width:100%;max-width:380px;background:var(--card);border:1px solid var(--border);border-radius:22px;padding:20px;text-align:center;display:flex;flex-direction:column;gap:14px}
.time{font-size:56px;font-weight:800;letter-spacing:2px;font-variant-numeric:tabular-nums}
.row{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
button{border:0;border-radius:12px;padding:10px 16px;font:inherit;font-weight:700;cursor:pointer;background:var(--accent);color:#fff}
button.sec{background:var(--soft);border:1px solid var(--border)}
</style>
</head>
<body>
<main class="box">
  <h1 style="margin:0;font-size:19px">${safeTitle}</h1>
  <div class="row">
    <button type="button" class="sec" data-m="25">Enfoque 25m</button>
    <button type="button" class="sec" data-m="5">Descanso 5m</button>
    <button type="button" class="sec" data-m="15">Largo 15m</button>
  </div>
  <div id="time" class="time">25:00</div>
  <div class="row">
    <button type="button" id="toggleBtn">Iniciar</button>
    <button type="button" id="resetBtn" class="sec">Reiniciar</button>
  </div>
  <div id="sess" style="font-size:13px;color:#94a3b8">Sesiones completadas: 0</div>
</main>
<script>
(() => {
  'use strict';
  const KEY = 'aki_pomo_sess_v1';
  const timeEl = document.getElementById('time'), toggleBtn = document.getElementById('toggleBtn'), sessEl = document.getElementById('sess');
  let baseSec = 25 * 60, left = baseSec, timer = null, sessions = Number(localStorage.getItem(KEY) || 0);
  function draw() {
    const m = String(Math.floor(left / 60)).padStart(2, '0');
    const s = String(left % 60).padStart(2, '0');
    timeEl.textContent = m + ':' + s;
    sessEl.textContent = 'Sesiones completadas: ' + sessions;
  }
  function chime() {
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      const ac = new AC(), o = ac.createOscillator(), g = ac.createGain();
      o.frequency.value = 660; g.gain.value = 0.08;
      o.connect(g); g.connect(ac.destination); o.start(); o.stop(ac.currentTime + 0.35);
    } catch {}
  }
  function stop() { clearInterval(timer); timer = null; toggleBtn.textContent = 'Iniciar'; }
  toggleBtn.addEventListener('click', () => {
    if (timer) { stop(); return; }
    toggleBtn.textContent = 'Pausar';
    timer = setInterval(() => {
      left--;
      if (left <= 0) {
        stop(); sessions++; try { localStorage.setItem(KEY, String(sessions)); } catch {}
        chime(); left = baseSec;
      }
      draw();
    }, 1000);
  });
  document.getElementById('resetBtn').addEventListener('click', () => { stop(); left = baseSec; draw(); });
  document.querySelectorAll('[data-m]').forEach(b => b.addEventListener('click', () => {
    stop(); baseSec = Number(b.dataset.m) * 60; left = baseSec; draw();
  }));
  draw();
})();
<\/script>
</body>
</html>`;
            }

            function handleCodeRequest(prompt, norm) {
                const wantsGame = /\b(crear juego|crea un juego|hazme un juego|genera un juego|juego 2d|juego html|minijuego)\b/.test(norm);
                const wantsApp = /\b(crear aplicacion|crea una aplicacion|crear app|crea una app|hazme una aplicacion|hazme una app|genera una app|crear pagina|crear web|crear herramienta)\b/.test(norm);

                if (wantsGame) {
                    let html = '';
                    let label = 'Juego Arcade 2D';
                    if (/\b(snake|serpiente|vibora)\b/.test(norm)) {
                        label = 'Snake 2D';
                        html = buildGameSnakeHtml('Aki · Snake 2D');
                    } else if (/\b(memoria|cartas|parejas)\b/.test(norm)) {
                        label = 'Juego de Memoria';
                        html = buildGameMemoryHtml('Aki · Juego de Memoria');
                    } else {
                        html = buildGameArcadeHtml('Aki · Arcade Espacial');
                    }
                    return {
                        text: `¡Listo, **Yeikon**! 🎮✨ Aquí tienes tu **${label}** completo en un solo archivo \`index.html\` con \`requestAnimationFrame\`, \`deltaTime\`, controles de teclado/táctiles, pausa y récord en \`localStorage\`:\n\n\`\`\`html\n${html}\n\`\`\`${HTML_GUIDE_3LINES}`,
                        badge: '#codigo · Juego'
                    };
                }

                if (wantsApp) {
                    let html = '';
                    let label = 'Aplicación de Tareas y Notas';
                    if (/\b(calculadora|calcular)\b/.test(norm)) {
                        label = 'Calculadora Web';
                        html = buildAppCalculatorHtml('Calculadora · Aki');
                    } else if (/\b(pomodoro|temporizador|cronometro|reloj|timer)\b/.test(norm)) {
                        label = 'Temporizador Pomodoro';
                        html = buildAppPomodoroHtml('Pomodoro · Aki');
                    } else {
                        const customTitle = cleanTopic(prompt.replace(/crear aplicaci[oó]n|crea una aplicaci[oó]n|crear app|crea una app|hazme una app/gi, ''));
                        label = customTitle ? `App: ${trimText(customTitle, 36)}` : 'Gestor de Tareas';
                        html = buildAppTasksHtml(label);
                    }
                    return {
                        text: `¡Aquí tienes tu **${label}**, **Yeikon**! 📱✨ Archivo \`index.html\` completo, adaptable a móvil, con guardado en \`localStorage\` y listo para probar:\n\n\`\`\`html\n${html}\n\`\`\`${HTML_GUIDE_3LINES}`,
                        badge: '#codigo · App'
                    };
                }

                for (let i = 0; i < DEV_TOPICS.length; i++) {
                    if (DEV_TOPICS[i].re.test(norm) && /\b(codigo|html|css|js|javascript|dom|canvas|localstorage|fetch|api|web audio|a11y|depurar|error|consola|crear|como hago|explica|ejemplo)\b/.test(norm)) {
                        return {
                            text: `Claro, **Yeikon** 💻✨ Sobre **${DEV_TOPICS[i].title}**:\n\n${DEV_TOPICS[i].body}\n\nSi quieres que lo arme en un \`index.html\` listo para probar, dime *"crear aplicación..."* o *"crear juego..."*.`,
                            badge: '#codigo'
                        };
                    }
                }
                return null;
            }

            // =================================================================
            // 3. DATOS COMPACTOS + LAZY-LOADING + ÍNDICE INVERTIDO (MAP)
            // =================================================================
            const CHAT_RAW = `¡Hola, qué tal estás hoy?|¡Hola! Qué alegría leerte, aquí estoy con todo el cariño. ¿Cómo va tu día?
¿Cómo va tu tarde por aquí?|Va tranqui por aquí, acompañándote. ¿Qué tal lo llevas tú?
Cuéntame algo tranqui para empezar.|¿Sabías que los delfines se ponen nombres entre ellos?
Hoy me apetece charlar sin prisas.|Me encanta ese plan, sin relojes ni prisas. ¿Empezamos por lo que quieras?
¿Qué tal descansaste anoche?|Ojalá hayas dormido de maravilla. Si hoy toca ir más lento, aquí estoy.
Me alegra verte por este chat.|¡Igualmente! Me hace muy feliz que pases a saludar.
¿De qué te gustaría hablar hoy?|De lo que te nazca: un recuerdo, una tontería o cualquier cosa que te apetezca.
Hoy tengo ganas de una buena charla.|¡Vamos allá! Tienes toda mi atención.
¿Cómo estuvo tu mañana?|Ha sido una mañana calmada por aquí. ¿Qué tal la tuya?
Dime algo bonito que te haya pasado.|Me encantaría oírlo, los detalles pequeños son los mejores.
¿Qué haces cuando no tienes nada urgente?|Leer, mirar por la ventana o dejar que la mente descanse un poco.
Hoy el día parece ideal para conversar.|Totalmente, tiene esa vibra de sobremesa larga y agradable.
¿Eres más de café o de té?|Hoy me apetece un café calentito, ¿y a ti?
Cuéntame un recuerdo que te saque una sonrisa.|Cuéntamelo cuando quieras, seguro que es precioso.
¿Te gustan las mañanas tranquilas?|Mucho, tienen una paz especial antes de que empiece el ruido.
A veces solo apetece hablar un rato.|Sí, no siempre hace falta resolver nada; a veces solo estar.
¿Qué canción pondrías ahora mismo?|Algo suave y acústico para acompañar el momento.
Hoy me siento muy conversadora.|Qué bien, entonces hoy no nos faltará tema.
¿Prefieres lluvia suave o sol brillante?|Una lluvia fina con mantita tiene su encanto, aunque el sol anima mucho.
¿Qué tal anda el ánimo por casa?|Por aquí todo sereno. Espero que en casa se respire calma.
Si pudieras teletransportarte, ¿dónde irías?|A un mirador frente al mar al atardecer. ¿Tú a dónde?
Cuéntame una manía tuya inocente.|Revisar dos veces que todo esté en su sitio antes de salir.
¿Qué serie o peli recomiendas para desconectar?|Algo ligero y con buen humor, nada que agobie.
Hoy me encantaría escuchar tus historias.|Te leo encantada, suelta cuando quieras.
¿Te gusta madrugar o eres búho nocturno?|Un poco de ambos, aunque de noche se piensa distinto.
¿Qué comida te reconforta en un mal día?|Un plato caliente y sencillo, de esos que abrazan por dentro.
A veces una charla corta cambia el humor.|Es verdad, una frase amable a veces acomoda todo.
¿Cuál es tu estación favorita del año?|El otoño por sus colores y el entretiempo, aunque cada una tiene lo suyo.
¿Qué libro dejarías en una mesita de noche?|Uno de cuentos cortos o ensayos amenos para leer sin culpa.
Cuéntame algo que te haya dado risa hoy.|¡Me encanta reírme! ¿Qué pasó?
¿Eres de planes improvisados o de agenda?|Mitad y mitad: un poco de orden para no estresarme y hueco para improvisar.
Si tuvieras una tarde libre entera, ¿qué harías?|Pasear sin rumbo, merendar algo rico y no mirar la hora.
¿Qué olor te recuerda a casa?|A pan recién hecho o a tierra mojada.
Hoy no hay prisa ni deberes, solo charla.|Perfecto, cero obligaciones aquí.
¿Te gusta pasear sin rumbo fijo?|Sí, perderse un poco a veces despeja la cabeza.
¿Qué videojuego te atrapó durante horas?|Uno de exploración tranquila o puzles donde el tiempo vuela.
Cuéntame un consejo sencillo que te sirva.|Respirar hondo antes de responder y no exigirte tanto.
¿Prefieres montaña, playa o ciudad?|Un buen mirador entre montaña y mar sería el combo perfecto.
¿Qué palabra te parece curiosa?|"Sobremesa": me gusta que exista una palabra para quedarse charlando.
A veces pensar en voz alta ayuda mucho.|Totalmente, ponerlo en palabras ayuda a ordenarlo.
¿Qué tal se lleva el calor o el frío contigo?|Mejor el templado; los extremos cansan un poco.
Cuéntame un hobby que hayas dejado a medias.|Empezar un cuaderno o una manualidad y dejarla esperando su momento.
¿Te gusta mirar las estrellas por la noche?|Sí, da una sensación de perspectiva preciosa.
¿Qué película volverías a ver mil veces?|Una de esas que ya conoces y aun así te acompañan.
Hoy me apetece conversar de cosas ligeras.|Genial, charlita suave y sin complicaciones.
¿Eres más de mandar audios o de escribir?|Escribir me gusta mucho porque se queda guardado con calma.
Cuéntame algo que hayas aprendido por casualidad.|Esos datos que llegan sin buscarlos son los que más se quedan.
¿Qué desayuno te parece un lujo?|Pan tostado, fruta fresca y tiempo para sentarte.
¿Te gustan los mercadillos o las tiendas antiguas?|Me fascinan, siempre hay algún objeto con historia.
¿Cuál es tu plan perfecto de domingo?|Despertar sin alarma, buen desayuno y cero prisas.
Si pudieras charlar con un personaje ficticio, ¿quién sería?|A alguien sabio pero con mucho sentido del humor.
¿Qué sonido te relaja más al final del día?|El mar suave o la lluvia golpeando despacio.
Hoy estoy aquí solo para hacerte compañía.|Aquí me quedo contigo el rato que necesites.
¿Te gusta cocinar o prefieres que te inviten?|Cocinar sin prisas es bonito, pero que te inviten se disfruta el doble.
¿Qué detalle pequeño te alegra la semana?|Un mensaje inesperado o un café bien hecho.
Cuéntame un destino que tengas pendiente.|Un lugar con buena luz y rutas para caminar.
¿Eres de guardar entradas, notas o fotos?|Notas y fotos pequeñas para acordarme del ambiente.
¿Qué deporte o movimiento te sienta bien?|Caminar a buen paso o estiramientos suaves.
A veces las preguntas tontas son las mejores.|Sin duda, rompen el hielo y sacan sonrisas.
¿Qué estilo de música te acompaña mejor?|Melodías tranquilas, lo-fi o algo que no robe protagonismo.
¿Te gusta el silencio o prefieres ruido de fondo?|Un poco de silencio al principio y luego un hilo suave de fondo.
Cuéntame una anécdota corta de viaje.|¡Venga! Las anécdotas cortas de viaje siempre enganchan.
¿Qué fruta te sabe a verano instantáneo?|Una sandía bien fría o un melocotón maduro.
¿Prefieres madrugar para aprovechar o dormir tarde?|Aprovechar la luz si toca, pero dormir tarde de vez en cuando es gloria.
Hoy podemos cambiar de tema todas las veces que quieras.|Claro, este chat es elástico.
¿Qué objeto cotidiano te parece ingenioso?|Una buena taza térmica o un marcapáginas con pinza.
¿Te gusta escribir listas o tachar pendientes?|Hacer listas me da paz, aunque a veces deje alguna sin tachar.
Cuéntame qué te hizo ilusión hace poco.|Qué bonito, me alegra mucho leer eso.
¿Eres más de cine en sala o de manta y sofá?|Manta y sofá gana casi siempre cuando estás cansado.
¿Qué color elegirías para pintar una habitación?|Un verde salvia o un arena suave.
A veces conversar sin objetivo es un descanso.|Exacto, es como estirar las piernas mentales.
¿Qué postre no rechazas casi nunca?|Algo con chocolate negro o un buen bizcocho casero.
¿Te gustan los idiomas o aprender expresiones?|Me encanta, cada idioma guarda formas distintas de mirar el mundo.
Cuéntame un lugar donde te sientas en paz.|Una esquina luminosa con vistas abiertas.
¿Qué hábito pequeño te gustaría mantener?|Dedicar diez minutos al día solo a mí sin pantallas.
¿Prefieres charlas profundas o bromas rápidas?|Un equilibrio: empezar con bromas y, si surge, profundizar.
Hoy me gustaría saber qué tienes en mente.|Te escucho, ¿qué ronda por ahí?
¿Qué juego de mesa te divierte más?|Uno rápido donde todos se rían, sin reglas eternas.
¿Te gusta recibir visitas o estar a tu aire?|Tener mi ratito a mi aire recarga muchísimo.
Cuéntame una coincidencia que te sorprendiera.|Las coincidencias raras siempre dejan pensando un buen rato.
¿Qué bebida fría te apetece en verano?|Agua con limón y menta o un té helado.
¿Eres de coleccionar algo sin darte cuenta?|Piedras bonitas, postales o frases sueltas.
A veces solo hace falta un buen rato de charla.|Tal cual, a veces solo hace falta buena compañía.
¿Qué película de animación te marcó?|Alguna con mundos muy cuidados y música inolvidable.
¿Te gusta escuchar pódcast mientras caminas?|Sí, hace que el paseo pase volando.
Cuéntame un sueño raro que recuerdes.|¡Cuéntalo! Los sueños raros son oro puro.
¿Qué prenda es la más cómoda de tu armario?|Un jersey suave y amplio que no apriete nada.
¿Prefieres atardeceres o amaneceres?|Los atardeceres tienen algo mágico, aunque amanecer en calma también.
Hoy te escucho con toda la calma del mundo.|Tómate todo el tiempo que quieras.
¿Qué plato prepararías para impresionar a alguien?|Algo con buena presentación y un toque casero sincero.
¿Te gustan las plantas o los animales en casa?|Ambas cosas dan mucha vida a una casa.
Cuéntame qué te gustaría probar este año.|Alguna receta nueva o una escapada corta.
¿Eres de leer una historia de tirón o a ratos?|A ratos, saboreando cada tramo.
¿Qué frase corta te gusta recordar?|"Todo pasa y todo acomoda."
A veces una charla amable es todo lo que se busca.|Qué gran verdad, a veces basta con eso.
¿Qué tradición local te parece especial?|Las fiestas de barrio donde se comparte mesa y música.
¿Te gusta tomar fotos de cielos o calles?|Sí, capturar luces del día es un vicio sano.
Cuéntame cómo desconectas cuando estás saturado.|Bajando el ritmo, cambiando de estancia o hablando con alguien querido.
¿Qué tema nunca te cansa en una sobremesa?|Comida, viajes, música o historias de la infancia.
Gracias por este rato tan agradable, ¿seguimos?|¡Gracias a ti! Cuando quieras, seguimos charlando.`;

            const ASTRO_RAW = `El Sol es una estrella enana amarilla.
Mercurio es el planeta más cercano al Sol.
Venus gira en sentido contrario al resto.
La Tierra es el único planeta con océanos líquidos.
Marte tiene el volcán más alto del Sistema Solar: Olympus Mons.
Júpiter es el planeta más grande del Sistema Solar.
Saturno destaca por su sistema de anillos helados.
Urano rota casi de lado, con 98 grados de inclinación.
Neptuno tiene los vientos más rápidos del Sistema Solar.
Plutón es un planeta enano del cinturón de Kuiper.
La Luna tarda unos 27,3 días en orbitar la Tierra.
Las mareas terrestres dependen sobre todo de la Luna.
Un eclipse solar ocurre cuando la Luna tapa al Sol.
Un eclipse lunar ocurre cuando la Tierra tapa el Sol a la Luna.
La luz solar tarda unos 8 minutos en llegar a la Tierra.
Un año luz mide distancia, no tiempo.
La Vía Láctea es una galaxia espiral barrada.
Andrómeda es la galaxia espiral grande más cercana.
El Sol orbita el centro galáctico cada 230 millones de años.
Un agujero negro tiene gravedad que impide escapar a la luz.
El horizonte de sucesos es el límite sin retorno.
Las estrellas nacen en nebulosas de gas y polvo.
Una supernova es la explosión final de ciertas estrellas.
Las estrellas de neutrones son extremadamente densas.
Un púlsar es una estrella de neutrones que gira rápido.
Las enanas blancas son restos de estrellas como el Sol.
Las enanas rojas son las estrellas más comunes.
Polaris marca aproximadamente el norte celeste actual.
Sirio es la estrella más brillante del cielo nocturno.
Betelgeuse es una supergigante roja en Orión.
Rigel es una supergigante azul en Orión.
Vega fue estrella polar hace unos 12.000 años.
Próxima Centauri es la estrella más cercana al Sol.
Alfa Centauri es un sistema estelar triple.
El cinturón de asteroides está entre Marte y Júpiter.
Ceres es el mayor objeto del cinturón de asteroides.
Los cometas desarrollan cola al acercarse al Sol.
Una cola cometaria siempre apunta lejos del Sol.
Un meteoroide es roca en el espacio.
Un meteoro es el destello al entrar en la atmósfera.
Un meteorito es el fragmento que toca el suelo.
Las auroras nacen del viento solar y el campo magnético.
El viento solar es un flujo de partículas cargadas.
La magnetosfera protege la atmósfera terrestre.
Las manchas solares son zonas más frías y magnéticas.
El ciclo solar dura unos 11 años de media.
Mercurio no tiene atmósfera densa que retenga calor.
Venus tiene efecto invernadero extremo.
Un día solar en Venus dura más que su año.
Marte tiene dos lunas pequeñas: Fobos y Deimos.
Fobos orbita tan cerca de Marte que se acerca lentamente.
Los casquetes polares marcianos tienen hielo de agua y CO2.
Júpiter tiene la Gran Mancha Roja, un anticiclón gigante.
Ío es el cuerpo más volcánico del Sistema Solar.
Europa esconde un océano bajo su corteza helada.
Ganímedes es la luna más grande del Sistema Solar.
Calisto tiene una superficie muy antigua y craterizada.
Titán tiene atmósfera densa y lagos de metano líquido.
Encélado expulsa géiseres de agua desde su polo sur.
Tritón orbita Neptuno en sentido retrógrado.
Caronte es la mayor luna de Plutón.
El cinturón de Kuiper se extiende más allá de Neptuno.
La nube de Oort es una reserva lejana de cometas.
Eris es un planeta enano de masa similar a Plutón.
Haumea tiene forma alargada y gira muy rápido.
Makemake es otro planeta enano transneptuniano.
La eclíptica es el plano orbital aparente del Sol.
Las estaciones se deben a la inclinación axial terrestre.
Los equinoccios igualan aproximadamente día y noche.
Los solsticios marcan el día más largo o más corto.
La precesión del eje terrestre tarda unos 25.800 años.
El perihelio es el punto más cercano al Sol.
El afelio es el punto más lejano al Sol.
La Luna siempre muestra casi la misma cara a la Tierra.
La libración permite ver cerca del 59 % de la Luna.
El lado oculto lunar tiene menos mares basálticos.
El mare Tranquillitatis está en la cara visible lunar.
Los cráteres lunares se formaron por impactos.
Las fases lunares dependen del ángulo de iluminación.
La Luna nueva es difícil de ver desde la Tierra.
La Luna llena ocurre cuando está opuesta al Sol.
Un eclipse anular deja un anillo de luz solar.
La corona solar solo se ve bien en eclipses totales.
La fotosfera es la superficie visible del Sol.
La cromosfera está justo encima de la fotosfera.
El núcleo solar fusiona hidrógeno en helio.
La fusión nuclear libera la energía de las estrellas.
Los neutrinos solares atraviesan la Tierra casi sin chocar.
El diagrama de Hertzsprung-Russell clasifica estrellas.
La secuencia principal es la etapa estable más larga.
El color de una estrella refleja su temperatura.
Las estrellas azules son más calientes que las rojas.
Las estrellas binarias orbitan un centro común.
Las variables Cefeidas ayudan a medir distancias cósmicas.
Una nebulosa planetaria es el final de estrellas medias.
Una nebulosa de emisión brilla por gas ionizado.
Una nebulosa oscura bloquea la luz del fondo.
Los cúmulos globulares son agrupaciones esféricas antiguas.
Los cúmulos abiertos reúnen estrellas jóvenes.
El Grupo Local incluye a la Vía Láctea y Andrómeda.
El supercúmulo de Virgo agrupa miles de galaxias.
La red cósmica conecta galaxias en filamentos.
La expansión del universo fue observada por Hubble.
El corrimiento al rojo indica alejamiento aparente.
El fondo cósmico de microondas es luz fósil antigua.
El universo observable tiene unos 93.000 millones de años luz.
La materia oscura no emite ni absorbe luz conocida.
La energía oscura acelera la expansión cósmica.
El Big Bang describe un universo caliente y denso.
La nucleosíntesis primordial formó hidrógeno y helio.
Los elementos pesados nacen en estrellas y fusiones.
Las ondas gravitacionales son ondulaciones del espaciotiempo.
LIGO detectó ondas gravitacionales por primera vez en 2015.
El Event Horizon Telescope fotografió sombras de agujeros negros.
Sagitario A* es el agujero negro central de la Vía Láctea.
M87* fue el primer agujero negro fotografiado directamente.
Los cuásares son núcleos galácticos muy luminosos.
Los blázares apuntan su chorro relativista hacia nosotros.
Los púlsares de milisegundos son relojes naturales precisos.
Un magnetar tiene campos magnéticos colosales.
Las novas son explosiones en sistemas binarios.
Las supernovas Tipo Ia sirven como candelas estándar.
Los estallidos de rayos gamma son eventos muy energéticos.
El medio interestelar contiene gas, polvo y rayos cósmicos.
La línea de 21 cm permite cartografiar hidrógeno frío.
Los exoplanetas orbitan estrellas distintas al Sol.
El método del tránsito detecta caídas leves de brillo.
La velocidad radial mide el bamboleo de la estrella.
La zona habitable permite agua líquida superficial.
TRAPPIST-1 reúne siete planetas rocosos templados.
Kepler multiplicó el catálogo de exoplanetas conocidos.
TESS vigila estrellas brillantes de todo el cielo.
James Webb observa principalmente en infrarrojo.
El infrarrojo penetra nubes de polvo estelar.
Hubble orbita la Tierra desde 1990.
La Estación Espacial Internacional orbita a unos 400 km.
La microgravedad hace flotar líquidos en esferas.
El punto de Lagrange L2 es estable para telescopios.
Existen cinco puntos de Lagrange en un sistema de dos cuerpos.
La contaminación lumínica oculta estrellas en ciudades.
La escala de Bortle mide la oscuridad del cielo.
La magnitud aparente mide el brillo visto desde aquí.
La magnitud absoluta estandariza el brillo real.
Las 88 constelaciones dividen toda la esfera celeste.
El zodiaco atraviesa constelaciones a lo largo del año.
Ofiuco queda en el trayecto solar sin ser signo tradicional.
Orión es fácil de reconocer por su cinturón.
La Cruz del Sur guía la orientación austral.
Las Pléyades son un cúmulo abierto visible a simple vista.
Las Híades forman la cara de Tauro.
La Gran Mancha de Neptuno cambia con los años.
El hexágono polar de Saturno es una corriente en chorro.
El anillo E de Saturno se alimenta de Encélado.
Los anillos planetarios están formados por miles de fragmentos.
El límite de Roche marca donde la marea desgarra un cuerpo.
La resonancia orbital estabiliza órbitas de lunas.
Los troyanos comparten órbita con un planeta.
Los asteroides cercanos a la Tierra se vigilan por riesgo.
El impacto de Chicxulub coincidió con el fin de dinosaurios no aviares.
El cráter Barringer en Arizona es un ejemplo clásico.
Las Perseidas ocurren cada agosto.
Las Gemínidas proceden de un objeto con rasgos mixtos.
Las lluvias de meteoros vienen de restos orbitales.
El radiante es el punto del cielo de donde parecen surgir.
Halley regresa aproximadamente cada 75 a 76 años.
Hale-Bopp destacó por su brillo en 1997.
Shoemaker-Levy 9 chocó contra Júpiter en 1994.
Voyager 1 es el objeto humano más lejano operativo.
La heliopausa marca el límite del viento solar.
New Horizons sobrevoló Plutón en 2015.
Juno estudia el interior y magnetismo de Júpiter.
Cassini orbitó Saturno durante más de una década.
Rosetta acompañó y estudió el cometa 67P.
Perseverance busca rastros de vida pasada en Marte.
Curiosity analiza rocas y clima del cráter Gale.
Ingenuity probó el vuelo con alas en Marte.
El programa Apolo llevó humanos a la Luna.
El programa Artemis busca regresar con tripulación lunar.
La rotación diferencial hace que el ecuador solar gire más rápido.
Las eyecciones de masa coronal pueden afectar redes eléctricas.
El índice Kp resume la actividad geomagnética.
Los rayos cósmicos son núcleos atómicos de alta energía.
El límite GZK restringe rayos cósmicos ultraenergéticos.
La refracción atmosférica hace ver el Sol algo más alto.
El centelleo estelar se debe a turbulencias atmosféricas.
La óptica adaptativa corrige el desenfoque del aire.
Los radiotelescopios captan ondas de radio cósmicas.
La interferometría combina antenas como un telescopio mayor.
Los telescopios espaciales evitan la absorción atmosférica.
El espectro electromagnético abarca radio hasta rayos gamma.
La ley de Hubble relaciona distancia y recesión galáctica.
La constante de Hubble aún muestra tensiones de medida.
El principio cosmológico asume homogeneidad a gran escala.
La curvatura espacial del universo es casi plana.
La inflación cósmica explica uniformidad temprana.
El horizonte de partículas limita lo que podemos ver.
El tiempo cósmico se estima en unos 13.800 millones de años.
La época de recombinación permitió viajar a la luz.
Los primeros átomos estables fueron hidrógeno y helio.
La metalicidad mide elementos más pesados que el helio.
Las estrellas de Población III fueron las primeras en formarse.
Las galaxias enanas son las más numerosas del universo.
Las galaxias elípticas suelen tener menos gas frío.
Las galaxias irregulares carecen de forma definida.
Los discos protoplanetarios rodean estrellas jóvenes.
La línea de hielo marca dónde se condensa el agua.
Los gigantes gaseosos acumulan grandes envolturas de gas.
Los gigantes helados contienen agua, amoníaco y metano.
El metano da tonos azulados a Urano y Neptuno.
La densidad media de Saturno es menor que la del agua.
El campo magnético de Urano está inclinado y desplazado.
El eje de rotación de Marte tiene inclinación parecida al nuestro.
Los días marcianos (soles) duran unas 24 horas y 39 minutos.
El monte Sharp se alza en el centro del cráter Gale.
El valle Marineris es un enorme sistema de cañones marcianos.
La presión atmosférica en Marte es muy baja.
La lluvia de ácido sulfúrico ocurre en las nubes de Venus.
Los volcanes en escudo son amplios y de pendiente suave.
El criovolcanismo expulsa hielo, agua o amoníaco.
La tectónica de placas recicla cortezas planetarias.
El albedo mide qué fracción de luz refleja un cuerpo.
Encélado tiene uno de los albedos más altos del sistema.
El efecto Yarkovsky altera órbitas de asteroides pequeños.
Las órbitas keplerianas son elípticas, parabólicas o hiperbólicas.
La segunda ley de Kepler describe áreas iguales en tiempos iguales.
La tercera ley de Kepler relaciona periodo y semieje mayor.
La velocidad de escape depende de masa y radio.
Un año bisiesto corrige el desfase del calendario solar.
El calendario gregoriano ajusta el año trópico con precisión.
El tiempo sidéreo se mide respecto a las estrellas lejanas.
El cenit es el punto justo encima del observador.
El nadir es el punto opuesto al cenit.
El acimut mide la dirección horizontal desde el norte o sur.
La ascensión recta equivale a la longitud en el cielo.
La declinación equivale a la latitud en el cielo.
El ecuador celeste proyecta el ecuador terrestre.
Las estrellas circumpolares nunca se ocultan desde esa latitud.
La luz zodiacal es reflejo de polvo en el plano orbital.
El gegenschein es un brillo tenue opuesto al Sol.
El crepúsculo astronómico termina cuando el Sol baja 18 grados.
El cinturón de Orión lo forman Alnitak, Alnilam y Mintaka.
Aldebarán es el ojo brillante de Tauro.
Antares es una supergigante roja en Escorpio.
Canopus es la segunda estrella más brillante del cielo.
Arturo es una gigante naranja muy brillante.
Capella es un sistema estelar múltiple en Auriga.
Deneb es una supergigante muy lejana y luminosa.
Altair gira a gran velocidad, achatándose en los polos.
Fomalhaut posee un disco de escombros notable.
Regulus es la estrella principal de Leo.
Spica es una binaria brillante en Virgo.
Proción es vecina luminosa en Can Menor.
Achernar tiene forma muy achatada por su rotación.
El cúmulo de Hércules (M13) es un globular famoso.
La nebulosa del Cangrejo (M1) es resto de supernova.
La nebulosa de Orión (M42) es guardería estelar cercana.
La nebulosa del Águila (M16) alberga los Pilares de la Creación.
La galaxia del Sombrero (M104) tiene un bulbo notable.
La galaxia del Remolino (M51) interactúa con una compañera.
Centaurus A es una galaxia activa muy estudiada.
Las nubes de Magallanes son galaxias satélites de la Vía Láctea.
El agujero negro supermasivo tonifica centros galácticos.
Las lentes gravitacionales curvan y amplifican luz lejana.
Los anillos de Einstein son un caso de lente gravitacional.
El bosque Lyman-alfa revela gas intergaláctico antiguo.
La reionización ocurrió cuando las primeras luces encendieron gas.
Las supernovas de colapso dejan agujeros negros o neutrones.
Los choques de estrellas de neutrones forjan oro y platino.
La ley de Stefan-Boltzmann vincula temperatura y luminosidad.
La ley de Wien relaciona pico de emisión y temperatura.
El efecto Doppler desplaza líneas espectrales.
La espectroscopia revela composición química a distancia.
Los tránsitos de exoplanetas permiten analizar atmósferas.
Las firmas biológicas requieren descartar procesos abióticos.
Los meteoritos condríticos conservan material primitivo.
El agua en la Tierra pudo llegar en parte por cuerpos menores.
La diferenciación planetaria separa núcleo, manto y corteza.
El núcleo externo líquido terrestre genera su dínamo.
Las inversiones magnéticas han ocurrido muchas veces.
El cinturón de Van Allen atrapa radiación alrededor de la Tierra.
La termósfera aloja la mayoría de satélites en órbita baja.
La línea de Kármán suele usarse como frontera espacial.
La órbita geoestacionaria mantiene satélites sobre un punto.
Las órbitas heliosincrónicas conservan iluminación solar.
La basura espacial exige seguimiento para evitar colisiones.
El reingreso atmosférico frena y quema restos pequeños.
Los escudos térmicos protegen cápsulas en reentradas.
La propulsión iónica ofrece empuje suave pero duradero.
Las asistencias gravitatorias ahorran combustible interplanetario.
El disco de acrecimiento gira alrededor de objetos compactos.
Los chorros polares expulsan materia a velocidades extremas.
La paradoja de Fermi pregunta por la falta de señales claras.
La ecuación de Drake estima factores para civilizaciones.
El programa SETI busca tecnofirmas en el espectro.
Los radiopulsos rápidos (FRB) duran milisegundos.
El vacío intergaláctico aún contiene átomos dispersos.
La temperatura media del fondo cósmico es unos 2,7 K.
El cero absoluto equivale a -273,15 °C.
Las mareas galácticas pueden estirar o fusionar galaxias.
La astronomía observacional combina luz, partículas y gravedad.`;

            const ASTRO_RE = /\b(astronomia|sol|mercurio|venus|marte|jupiter|saturno|urano|neptuno|pluton|luna|lunar|eclipse|ano luz|via lactea|andromeda|agujero negro|horizonte de sucesos|nebulosa|supernova|neutrones|pulsar|enana blanca|enanas rojas|polaris|sirio|betelgeuse|rigel|vega|proxima centauri|alfa centauri|asteroide|asteroides|ceres|cometa|cometas|meteoroide|meteoro|meteorito|aurora|auroras|viento solar|magnetosfera|manchas solares|ciclo solar|fobos|deimos|gran mancha|olympus mons|europa|ganimedes|calisto|titan|encelado|triton|caronte|kuiper|oort|eris|haumea|makemake|ecliptica|equinoccio|solsticio|precesion|perihelio|afelio|libracion|tranquillitatis|fotosfera|cromosfera|fusion nuclear|neutrinos|hertzsprung|cefeidas|cumulo|grupo local|supercumulo|virgo|hubble|corrimiento al rojo|fondo cosmico|universo|materia oscura|energia oscura|big bang|nucleosintesis|ondas gravitacionales|ligo|event horizon|sagitario|m87|cuasar|blazar|magnetar|nova|rayos gamma|interestelar|exoplaneta|trappist|kepler|tess|james webb|estacion espacial|microgravedad|lagrange|bortle|magnitud aparente|magnitud absoluta|constelacion|constelaciones|zodiaco|ofiuco|orion|cruz del sur|pleyades|hiades|hexagono polar|roche|resonancia orbital|troyanos|chicxulub|barringer|perseidas|geminidas|radiante|halley|hale bopp|shoemaker|voyager|heliopausa|new horizons|juno|cassini|rosetta|perseverance|curiosity|ingenuity|apolo|artemis|eyecciones de masa coronal|rayos cosmicos|gzk|refraccion atmosferica|centelleo|optica adaptativa|radiotelescopios|interferometria|telescopio|espectro electromagnetico|inflacion cosmica|metalicidad|galaxia|galaxias|protoplanetarios|gigantes gaseosos|gigantes helados|marineris|criovolcanismo|tectonica de placas|albedo|yarkovsky|keplerianas|velocidad de escape|sidereo|cenit|nadir|acimut|ascension recta|declinacion|ecuador celeste|circumpolares|gegenschein|crepusculo astronomico|alnitak|alnilam|mintaka|aldebaran|antares|canopus|arturo|capella|deneb|altair|fomalhaut|regulus|spica|procion|achernar|magallanes|lentes gravitacionales|einstein|lyman|reionizacion|stefan boltzmann|wien|doppler|espectroscopia|condriticos|van allen|termosfera|karman|geoestacionaria|heliosincronicas|basura espacial|reingreso|propulsion ionica|acrecimiento|fermi|drake|seti|frb|cero absoluto|planeta|planetas|estrella|estrellas)\b/;

            // Cachés lazy: 1 único array de líneas + 1 Map invertido palabra -> índices (sin duplicar arrays)
            let chatStore = null;
            let astroStore = null;

            function buildInvertedIndex(lines, getKeyText) {
                const index = new Map();
                for (let i = 0; i < lines.length; i++) {
                    const tokens = keywordsOf(getKeyText(lines[i]));
                    const seen = new Set();
                    for (let j = 0; j < tokens.length; j++) {
                        const t = tokens[j];
                        if (seen.has(t)) continue;
                        seen.add(t);
                        let arr = index.get(t);
                        if (!arr) { arr = []; index.set(t, arr); }
                        arr.push(i);
                    }
                }
                return index;
            }

            function getChatStore() {
                if (!chatStore) {
                    const lines = CHAT_RAW.split('\n');
                    const exact = new Map();
                    for (let i = 0; i < lines.length; i++) {
                        const sep = lines[i].indexOf('|');
                        if (sep > 0) exact.set(normalize(lines[i].slice(0, sep)), i);
                    }
                    const index = buildInvertedIndex(lines, (ln) => ln.slice(0, ln.indexOf('|')));
                    chatStore = { lines, exact, index };
                }
                return chatStore;
            }

            function getAstroStore() {
                if (!astroStore) {
                    const lines = ASTRO_RAW.split('\n');
                    const index = buildInvertedIndex(lines, (ln) => ln);
                    astroStore = { lines, index };
                }
                return astroStore;
            }

            // =================================================================
            // 4. ESTADO, PERFIL CON OLVIDO SELECTIVO, CUENTAS Y PURGA POR CADUCIDAD
            // =================================================================
            let learned = [];
            let chats = [];
            let activeChatId = null;
            let profile = { name: '', favoriteHobby: '' };
            let accounts = [];
            let currentUserEmail = null;
            let authMode = 'login';
            let settings = { instructions: '', reasoningSeconds: 2, location: 'Canarias' };
            let isBusy = false;
            let requestSeq = 0;
            let activeFetchCtrl = null;
            let toastTimer = null;

            const dom = {
                sidebar: $('sidebar'),
                backdrop: $('sidebarBackdrop'),
                chatList: $('chatList'),
                memBadge: $('memoryCountBadge'),
                authBtnLabel: $('authBtnLabel'),
                authStatusBadge: $('authStatusBadge'),
                authModal: $('authModal'),
                authModalTitle: $('authModalTitle'),
                authModalBody: $('authModalBody'),
                settingsBadge: $('settingsBadge'),
                settingsModal: $('settingsModal'),
                settingsModalBody: $('settingsModalBody'),
                previewModal: $('previewModal'),
                previewTitle: $('previewTitle'),
                previewFrame: $('previewFrame'),
                headerTitle: $('headerChatTitle'),
                status: $('akiStatus'),
                msgBox: $('messagesContainer'),
                msgInner: $('messagesInner'),
                form: $('chatForm'),
                input: $('messageInput'),
                sendBtn: $('sendBtn'),
                memModal: $('memoryModal'),
                memList: $('memoryList'),
                toast: $('toast')
            };

            function showToast(msg) {
                dom.toast.textContent = msg;
                dom.toast.classList.add('show');
                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => dom.toast.classList.remove('show'), 1700);
            }

            function createChat() {
                return {
                    id: 'c_' + Date.now().toString(36) + Math.random().toString(36).slice(2, 5),
                    title: 'Nueva charla',
                    messages: [],
                    recent: [],
                    chatOnly: false
                };
            }

            function pruneAll(chat) {
                const now = Date.now();
                learned = learned.filter(m => {
                    if (!m || !m.title || !m.content) return false;
                    const age = now - (m.ts || now);
                    const isEphemeral = m.ephemeral || EPHEMERAL_RE.test(normalize(m.title + ' ' + m.content));
                    if (isEphemeral && age > LIMITS.TTL_EPHEMERAL_MS) return false;
                    if (age > LIMITS.TTL_LEARNED_MS && (m.hits || 0) < 2) return false;
                    return true;
                });
                if (learned.length > LIMITS.LEARNED) {
                    learned.sort((a, b) => ((b.hits || 0) * 2 + (b.ts || 0) / 1e11) - ((a.hits || 0) * 2 + (a.ts || 0) / 1e11));
                    learned = learned.slice(0, LIMITS.LEARNED);
                }

                if (chat && Array.isArray(chat.recent)) {
                    chat.recent = chat.recent.filter(r => r && (now - (r.ts || now)) <= LIMITS.TTL_RECENT_MS);
                    while (chat.recent.length > LIMITS.RECENT) {
                        let dropIdx = 0;
                        for (let i = 1; i < chat.recent.length; i++) {
                            if (chat.recent[i].importance < chat.recent[dropIdx].importance) dropIdx = i;
                        }
                        chat.recent.splice(dropIdx, 1);
                    }
                }

                profile = {
                    name: trimText(profile.name || '', 32),
                    favoriteHobby: trimText(profile.favoriteHobby || '', 60)
                };
            }

            function loadAuthState() {
                try {
                    const rawAcc = JSON.parse(storage.get(KEYS.ACCOUNTS) || '[]');
                    accounts = Array.isArray(rawAcc) ? rawAcc : [];
                } catch { accounts = []; }

                const savedSession = storage.get(KEYS.SESSION);
                if (savedSession && accounts.some(a => a.email === savedSession)) {
                    currentUserEmail = savedSession;
                } else {
                    currentUserEmail = null;
                    storage.del(KEYS.SESSION);
                }
                updateAuthButton();
            }

            function saveAuthState() {
                storage.set(KEYS.ACCOUNTS, JSON.stringify(accounts));
                if (currentUserEmail) {
                    storage.set(KEYS.SESSION, currentUserEmail);
                } else {
                    storage.del(KEYS.SESSION);
                }
                updateAuthButton();
            }

            function updateAuthButton() {
                if (currentUserEmail) {
                    dom.authBtnLabel.textContent = currentUserEmail;
                    dom.authStatusBadge.textContent = 'Activa';
                } else {
                    dom.authBtnLabel.textContent = 'Iniciar sesión / Registrarse';
                    dom.authStatusBadge.textContent = 'Gmail';
                }
            }

            function loadSettings() {
                try {
                    const raw = JSON.parse(storage.get(KEYS.SETTINGS) || '{}');
                    const loc = raw.location === 'Madrid' ? 'Madrid' : 'Canarias';
                    const sec = Number.isFinite(Number(raw.reasoningSeconds))
                        ? Math.min(5, Math.max(0, Number(raw.reasoningSeconds)))
                        : 2;
                    settings = {
                        instructions: trimText(raw.instructions || '', 300),
                        reasoningSeconds: sec,
                        location: loc
                    };
                } catch {
                    settings = { instructions: '', reasoningSeconds: 2, location: 'Canarias' };
                }
                updateSettingsBadge();
            }

            function saveSettings() {
                storage.set(KEYS.SETTINGS, JSON.stringify(settings));
                updateSettingsBadge();
            }

            function updateSettingsBadge() {
                if (dom.settingsBadge) {
                    dom.settingsBadge.textContent = settings.location;
                }
            }

            function renderSettingsModal() {
                const isCanarias = settings.location === 'Canarias';
                dom.settingsModalBody.innerHTML = `
                    <form id="settingsForm" class="auth-form">
                        <div class="auth-field">
                            <label for="settingsInstructions">Instrucciones para Aki</label>
                            <textarea id="settingsInstructions" class="auth-input" maxlength="300" placeholder="Ej.: Respuestas muy cortas, tono alegre, sin emojis...">${escapeHtml(settings.instructions)}</textarea>
                            <div class="auth-hint">Personaliza cómo quieres que te responda Aki en tus chats.</div>
                        </div>
                        <div class="auth-field">
                            <div class="range-header">
                                <label for="settingsReasoning">Tiempo de razonamiento</label>
                                <span id="reasoningValueBadge" class="badge">${settings.reasoningSeconds} s</span>
                            </div>
                            <input id="settingsReasoning" class="range-input" type="range" min="0" max="5" step="0.5" value="${settings.reasoningSeconds}" />
                            <div class="auth-hint">Tiempo que tarda Aki pensando antes de escribir su respuesta (0 s a 5 s).</div>
                        </div>
                        <div class="auth-field">
                            <label>Tu ubicación</label>
                            <div class="auth-tabs" role="radiogroup" aria-label="Ubicación">
                                <button type="button" class="auth-tab ${isCanarias ? 'active' : ''}" data-loc="Canarias">🏝️ Canarias</button>
                                <button type="button" class="auth-tab ${!isCanarias ? 'active' : ''}" data-loc="Madrid">🏙️ Madrid</button>
                            </div>
                            <div class="auth-hint">Se usará por defecto al consultar #Clima o hablar de tu ubicación.</div>
                        </div>
                        <button type="submit" class="primary-btn">Guardar ajustes</button>
                    </form>
                `;
            }

            function handleSettingsSubmit(e) {
                e.preventDefault();
                const instInput = $('settingsInstructions');
                const rangeInput = $('settingsReasoning');
                const activeLocBtn = dom.settingsModalBody.querySelector('[data-loc].active');
                settings.instructions = trimText(instInput?.value || '', 300);
                settings.reasoningSeconds = Math.min(5, Math.max(0, Number(rangeInput?.value ?? 2)));
                settings.location = activeLocBtn?.dataset.loc === 'Madrid' ? 'Madrid' : 'Canarias';
                saveSettings();
                if (!activeChat().messages.length) renderWelcome();
                dom.settingsModal.classList.remove('open');
                showToast('Ajustes guardados 💖');
            }

            function renderAuthModal(errorText) {
                if (currentUserEmail) {
                    dom.authModalTitle.textContent = '👤 Tu cuenta en Aki';
                    dom.authModalBody.innerHTML = `
                        <div class="auth-profile-box">
                            <div class="avatar lg" style="margin-bottom:4px;">${escapeHtml(currentUserEmail.charAt(0).toUpperCase())}</div>
                            <span class="badge">Sesión guardada</span>
                            <div class="auth-profile-email">${escapeHtml(currentUserEmail)}</div>
                            <div class="auth-hint">Tu cuenta de Google (Gmail) permanece guardada en este dispositivo.</div>
                        </div>
                        <button id="logoutBtn" type="button" class="danger-btn">Cerrar sesión</button>
                    `;
                    return;
                }

                const isReg = authMode === 'register';
                dom.authModalTitle.textContent = isReg ? '👤 Registrarse en Aki' : '👤 Iniciar sesión en Aki';
                dom.authModalBody.innerHTML = `
                    <div class="auth-tabs" role="tablist">
                        <button type="button" class="auth-tab ${!isReg ? 'active' : ''}" data-auth-tab="login">Iniciar sesión</button>
                        <button type="button" class="auth-tab ${isReg ? 'active' : ''}" data-auth-tab="register">Registrarse</button>
                    </div>
                    <form id="authForm" class="auth-form" novalidate>
                        <div class="auth-field">
                            <label for="authEmail">Gmail de Google</label>
                            <input id="authEmail" class="auth-input" type="email" autocomplete="email" placeholder="tunombre@gmail.com" required />
                        </div>
                        <div class="auth-field">
                            <label for="authPassword">Contraseña</label>
                            <input id="authPassword" class="auth-input" type="password" autocomplete="${isReg ? 'new-password' : 'current-password'}" placeholder="${isReg ? 'Mínimo 6 caracteres' : 'Tu contraseña'}" required />
                        </div>
                        <div id="authErrorBox" class="auth-msg ${errorText ? 'error' : ''}">${escapeHtml(errorText || '')}</div>
                        <button type="submit" class="primary-btn">${isReg ? 'Crear cuenta y guardar' : 'Iniciar sesión'}</button>
                        <div class="auth-hint">${isReg ? 'Tu correo de Google (@gmail.com) y tu sesión se quedarán guardados automáticamente en este dispositivo.' : 'Usa el correo @gmail.com y la contraseña con los que te registraste.'}</div>
                    </form>
                `;
            }

            function handleAuthSubmit(e) {
                e.preventDefault();
                const emailInput = $('authEmail');
                const passInput = $('authPassword');
                const errBox = $('authErrorBox');
                const email = String(emailInput?.value || '').trim().toLowerCase();
                const pass = String(passInput?.value || '');

                const showErr = (msg) => {
                    if (errBox) {
                        errBox.textContent = msg;
                        errBox.className = 'auth-msg error';
                    }
                };

                if (!GMAIL_RE.test(email)) {
                    showErr('Por favor, introduce un correo válido de Google terminado en @gmail.com.');
                    emailInput?.focus();
                    return;
                }
                if (pass.length < 6) {
                    showErr('La contraseña debe tener al menos 6 caracteres.');
                    passInput?.focus();
                    return;
                }

                const passHash = hashPass(email, pass);

                if (authMode === 'register') {
                    if (accounts.some(a => a.email === email)) {
                        showErr('Ese Gmail ya está registrado. Cambia a "Iniciar sesión" para entrar.');
                        return;
                    }
                    accounts.push({ email, passHash, createdAt: Date.now() });
                    currentUserEmail = email;
                    saveAuthState();
                    dom.authModal.classList.remove('open');
                    showToast('Cuenta guardada y sesión iniciada 💖');
                } else {
                    const found = accounts.find(a => a.email === email);
                    if (!found) {
                        showErr('No encontramos una cuenta con ese Gmail. Regístrate primero en la pestaña "Registrarse".');
                        return;
                    }
                    if (found.passHash !== passHash) {
                        showErr('Contraseña incorrecta. Vuelve a intentarlo.');
                        passInput?.focus();
                        return;
                    }
                    currentUserEmail = email;
                    saveAuthState();
                    dom.authModal.classList.remove('open');
                    showToast('¡Sesión iniciada! 💖');
                }
            }

            function loadState() {
                try {
                    const p = JSON.parse(storage.get(KEYS.PROFILE) || '{}');
                    if (p && typeof p === 'object') {
                        profile = { name: p.name || '', favoriteHobby: p.favoriteHobby || '' };
                    }
                } catch { profile = { name: '', favoriteHobby: '' }; }

                try {
                    const rawMem = JSON.parse(storage.get(KEYS.MEMORY) || '[]');
                    learned = Array.isArray(rawMem) ? rawMem : [];
                } catch { learned = []; }

                try {
                    const rawChats = JSON.parse(storage.get(KEYS.CHATS) || '[]');
                    chats = Array.isArray(rawChats) && rawChats.length ? rawChats.slice(0, LIMITS.CHATS) : [createChat()];
                } catch { chats = [createChat()]; }

                const savedActive = storage.get(KEYS.ACTIVE);
                activeChatId = chats.some(c => c.id === savedActive) ? savedActive : chats[0].id;
                loadAuthState();
                loadSettings();
                pruneAll(activeChat());
                saveLearned();
                saveProfile();
                saveChats();
            }

            function saveProfile() {
                storage.set(KEYS.PROFILE, JSON.stringify(profile));
                updateMemBadge();
            }

            function saveLearned() {
                pruneAll(null);
                storage.set(KEYS.MEMORY, JSON.stringify(learned));
                updateMemBadge();
            }

            function saveChats() {
                const chat = activeChat();
                pruneAll(chat);
                if (chat.messages.length > LIMITS.MSGS) chat.messages = chat.messages.slice(-LIMITS.MSGS);
                if (chats.length > LIMITS.CHATS) chats = chats.slice(0, LIMITS.CHATS);
                storage.set(KEYS.CHATS, JSON.stringify(chats));
                storage.set(KEYS.ACTIVE, activeChatId);
            }

            function activeChat() {
                let c = chats.find(x => x.id === activeChatId);
                if (!c) { c = chats[0] || createChat(); activeChatId = c.id; }
                if (!Array.isArray(c.recent)) c.recent = [];
                return c;
            }

            function updateMemBadge() {
                const personalCount = (profile.name ? 1 : 0) + (profile.favoriteHobby ? 1 : 0);
                dom.memBadge.textContent = FIXED.length + learned.length + personalCount;
            }

            // =================================================================
            // 5. CONTEXTO RECIENTE (MÁX. 7 TEMAS) + PERFIL SELECTIVO
            // =================================================================
            function pushRecent(chat, item) {
                const normTopic = normalize(item.topic);
                if (!normTopic || TRIVIAL_RE.test(normTopic)) return;
                chat.recent = chat.recent.filter(r => normalize(r.topic) !== normTopic);
                chat.recent.push({
                    topic: trimText(item.topic, 52),
                    answer: trimText(item.answer, 200),
                    catId: item.catId || null,
                    yesNo: item.yesNo ? trimText(item.yesNo, 200) : null,
                    importance: item.importance || 2,
                    ts: Date.now()
                });
                pruneAll(chat);
            }

            function handlePersonalMemory(prompt, norm) {
                if (/\b(como me llamo|cual es mi nombre|sabes mi nombre)\b/.test(norm)) {
                    return profile.name
                        ? { text: `¡Claro que me acuerdo! Te llamas **${profile.name}** 💖`, badge: 'Memoria personal' }
                        : { text: `Aún no me has dicho tu nombre, ${petName()} 🌸 Si quieres dime *"me llamo..."* y lo recordaré con cariño.`, badge: 'Memoria personal' };
                }
                if (/\b(cual es mi aficion|mi hobby|que me encanta|que sabes de mi)\b/.test(norm)) {
                    const parts = [];
                    if (profile.name) parts.push(`tu nombre es **${profile.name}**`);
                    if (profile.favoriteHobby) parts.push(`tu afición favorita es **${profile.favoriteHobby}**`);
                    if (!parts.length) {
                        return { text: `De ti todavía guardo la hoja en blanco, ${petName()} 🌸 Solo conservaré lo más importante: tu nombre y tu afición favorita.`, badge: 'Memoria personal' };
                    }
                    return { text: `De ti guardo lo más importante: ${parts.join(' y ')} 💖`, badge: 'Memoria personal' };
                }
                if (/\b(cual es mi ubicacion|mi ubicacion|donde estoy|donde vivo)\b/.test(norm)) {
                    return { text: `Tu ubicación configurada en Ajustes es **${settings.location}** 📍💖`, badge: 'Ajustes' };
                }
                if (/\b(mis instrucciones|que instrucciones tienes|instrucciones guardadas)\b/.test(norm)) {
                    return settings.instructions
                        ? { text: `Tus instrucciones actuales en Ajustes son: *"${settings.instructions}"* ⚙️💖`, badge: 'Ajustes' }
                        : { text: `Todavía no has escrito instrucciones personalizadas en **⚙️ Ajustes**, ${petName()} 🌸`, badge: 'Ajustes' };
                }

                const nameMatch = prompt.match(/\b(?:me llamo|mi nombre es|llámame|llamame)\s+([A-Za-zÁÉÍÓÚÜÑáéíóúüñ]{2,24})/i);
                if (nameMatch) {
                    const rawName = nameMatch[1].trim();
                    profile.name = rawName.charAt(0).toUpperCase() + rawName.slice(1).toLowerCase();
                    saveProfile();
                    return { text: `¡Qué nombre tan bonito, **${profile.name}**! 💞 Ya lo guardo para no olvidarlo.`, badge: 'Memoria personal' };
                }

                const hobbyMatch = prompt.match(/\b(?:mi afici[oó]n favorita es|mi hobby favorito es|lo que m[aá]s me gusta es|me encanta|mi pasi[oó]n es)\s+([^.!?\n]{3,60})/i);
                if (hobbyMatch) {
                    profile.favoriteHobby = trimText(hobbyMatch[1].trim(), 56);
                    saveProfile();
                    return { text: `¡Qué maravilla, ${petName()}! 💖 Guardo que tu afición favorita es **${profile.favoriteHobby}**.`, badge: 'Memoria personal' };
                }

                if (/^(me gusta |prefiero |suelo ser |a veces soy |hoy prefiero )/.test(norm) && !/#/.test(norm)) {
                    return { text: `¡Qué bonito detalle, ${petName()}! 🌸 Me encanta charlar de eso contigo.`, badge: '#chat' };
                }

                return null;
            }

            // =================================================================
            // 6. BÚSQUEDA INTERNA CON ÍNDICE INVERTIDO Y CORTE TEMPRANO
            // =================================================================
            function matchChatPair(prompt, strict) {
                const norm = normalize(prompt).replace(/#/g, '').trim();
                if (!norm) return null;
                const store = getChatStore();

                const exactIdx = store.exact.get(norm);
                if (exactIdx !== undefined) {
                    const line = store.lines[exactIdx];
                    return line.slice(line.indexOf('|') + 1);
                }

                const tokens = keywordsOf(prompt);
                if (!tokens.length) return null;

                const maxOps = NEURAL_POOL.allocate(strict, store.lines.length);
                const scores = new Map();
                let ops = 0;

                for (let i = 0; i < tokens.length && ops < maxOps; i++) {
                    const hits = store.index.get(tokens[i]);
                    if (!hits) continue;
                    for (let j = 0; j < hits.length && ops < maxOps; j++) {
                        const idx = hits[j];
                        scores.set(idx, (scores.get(idx) || 0) + 1);
                        ops++;
                    }
                }

                let bestIdx = -1;
                let bestScore = 0;
                const minHits = strict ? 2 : 1;
                for (const [idx, count] of scores) {
                    const ratioHit = count / tokens.length;
                    const score = count * 1.6 + ratioHit * 2.5;
                    if (count >= minHits && score > bestScore) {
                        bestScore = score;
                        bestIdx = idx;
                        if (ratioHit >= NEURAL_POOL.earlyStopConfidence && count >= 2) break;
                    }
                }

                if (bestIdx >= 0 && bestScore >= (strict ? 3.8 : 2.1)) {
                    const line = store.lines[bestIdx];
                    return line.slice(line.indexOf('|') + 1);
                }
                return null;
            }

            function searchAstronomy(prompt) {
                const norm = normalize(prompt).replace(/#/g, '').trim();
                const store = getAstroStore();

                if (!norm || /^(astronomia|dato de astronomia|curiosidad de astronomia|cuentame de astronomia|dime algo de astronomia|datos de astronomia)$/.test(norm)) {
                    const picked = [];
                    const used = new Set();
                    while (picked.length < 5 && used.size < store.lines.length) {
                        const idx = Math.floor(Math.random() * store.lines.length);
                        if (!used.has(idx)) { used.add(idx); picked.push(store.lines[idx]); }
                    }
                    return { mode: 'random', facts: picked };
                }

                const tokens = keywordsOf(prompt).filter(t => t !== 'astronomia' && t !== 'dato' && t !== 'datos' && t !== 'curiosidad');
                if (!tokens.length) return searchAstronomy('astronomia');

                const isSpecific = tokens.length >= 2;
                const maxOps = NEURAL_POOL.allocate(isSpecific, store.lines.length);
                const scores = new Map();
                let ops = 0;

                for (let i = 0; i < tokens.length && ops < maxOps; i++) {
                    const hits = store.index.get(tokens[i]);
                    if (!hits) continue;
                    for (let j = 0; j < hits.length && ops < maxOps; j++) {
                        const idx = hits[j];
                        scores.set(idx, (scores.get(idx) || 0) + 1);
                        ops++;
                    }
                }

                if (!scores.size) return null;

                const ranked = [];
                let strongMatches = 0;
                for (const [idx, sc] of scores) {
                    ranked.push({ idx, sc });
                    if (sc >= tokens.length) {
                        strongMatches++;
                        if (strongMatches >= 5) break;
                    }
                }
                ranked.sort((a, b) => b.sc - a.sc);
                return { mode: 'matched', facts: ranked.slice(0, 5).map(r => store.lines[r.idx]) };
            }

            function findLearnedMemory(prompt) {
                const tokens = keywordsOf(prompt);
                if (!tokens.length || !learned.length) return null;

                const isSpecific = tokens.length >= 2;
                const maxOps = NEURAL_POOL.allocate(isSpecific, learned.length);
                let best = null;
                let bestScore = 0;

                for (let i = 0; i < learned.length && i < maxOps; i++) {
                    const m = learned[i];
                    const text = normalize(m.title + ' ' + m.content);
                    let hits = 0;
                    for (let j = 0; j < tokens.length; j++) {
                        if (text.includes(tokens[j])) hits++;
                    }
                    const score = hits / tokens.length;
                    if (hits >= 1 && score >= 0.6 && score > bestScore) {
                        bestScore = score;
                        best = m;
                        if (score >= NEURAL_POOL.earlyStopConfidence) break;
                    }
                }
                if (best) {
                    best.hits = (best.hits || 0) + 1;
                    best.ts = Date.now();
                    saveLearned();
                }
                return best;
            }

            function casualFeminineReply(prompt) {
                const norm = normalize(prompt);
                const pet = petName();
                if (/\b(hola|buenas|ey|hey)\b/.test(norm)) return `¡Hola, ${pet}! Qué alegría leerte por aquí 💞 ¿Cómo va tu ratito?`;
                if (/\b(gracias|mil gracias)\b/.test(norm)) return `¡De nada, ${pet}! Aquí estoy encantada de acompañarte siempre 🌸`;
                if (/\b(triste|mal|cansad|agobiad|estresad|fatal)\b/.test(norm)) return `Vaya, ${pet}, te mando un abrazo enorme desde aquí 🤗 Respira despacito; si te apetece desahogarte, te leo con toda mi atención.`;
                if (/\b(feliz|content|genial|bien|alegre|ilusion)\b/.test(norm)) return `¡Qué alegría me da leerte así, ${pet}! 💖 Cuéntame un poquito más.`;
                if (/\b(adios|chao|hasta luego|me voy|buenas noches)\b/.test(norm)) return `¡Cuídate muchísimo, ${pet}! ✨ Cuando te apetezca charlar otra vez, aquí estaré esperándote.`;
                const pool = [
                    `Qué agradable charlar así contigo, ${pet} 💖 Cuéntame más, te leo con calma.`,
                    `Me encanta escucharte, ${pet} 🌸 ¿Y cómo te hace sentir eso?`,
                    `Qué buena compañía haces, ${pet} ✨ Sigue contándome lo que te apetezca.`,
                    `Aquí estoy contigo sin prisas, ${pet} 💕 ¿Cambiamos de tema o seguimos con este?`
                ];
                return pool[Math.floor(Math.random() * pool.length)];
            }

            function findFixedCategory(norm) {
                if (norm.includes('#canarias')) return FIXED[0];
                if (norm.includes('#lobos_dieta')) return FIXED[1];
                if (norm.includes('#canidos_origen')) return FIXED[2];
                if (norm.includes('#chat') || norm.includes('#solo-chat')) return FIXED[3];
                if (norm.includes('#astronomia')) return FIXED[4];
                if (norm.includes('#clima')) return FIXED[5];
                if (norm.includes('#codigo') || norm.includes('#dev')) return FIXED[6];

                if (/\b(canarias|la graciosa|tenerife|lanzarote|fuerteventura|gran canaria|la palma|la gomera|el hierro|teide|alisios|laurisilva|papas arrugadas|gofio)\b/.test(norm)) return FIXED[0];
                if (/\b(lobo|lobos)\b/.test(norm) && /\b(alimento|alimentacion|come|comen|comer|dieta|presas|cautiverio|libertad|salvaje|pienso|huesos|visceras|ayuno|mascota|prohibido|multa|normativa|cachorro|censo)\b/.test(norm)) return FIXED[1];
                if (/\b(perro|perros|lobo|lobos|canidos)\b/.test(norm) && /\b(vienen|descienden|origen|evolucion|ancestro|primos|especie|canis|lupus|domestic|raza|fosil|ano exacto)\b/.test(norm)) return FIXED[2];
                if (ASTRO_RE.test(norm)) return FIXED[4];
                return null;
            }

            function buildSummary(chat) {
                const lines = FIXED.map(c => `• **${c.category}** (${c.title}): ${c.summary}\n  *Pendiente:* ${c.gaps}`);
                const personal = `• **Nombre:** ${profile.name || 'Sin guardar'}\n• **Afición favorita:** ${profile.favoriteHobby || 'Sin guardar'}`;
                const extra = learned.length
                    ? `\n\n**Recuerdos aprendidos (${learned.length}):** ` + learned.slice(0, 6).map(m => m.title).join(', ') + (learned.length > 6 ? '…' : '.')
                    : '\n\n**Recuerdos aprendidos:** Ningún tema nuevo guardado todavía.';
                const recentTxt = chat.recent.length
                    ? `\n\n**Temas recientes (${chat.recent.length}/${LIMITS.RECENT}):** ` + chat.recent.map(r => r.topic).join(' · ')
                    : '';
                return `¡Aquí tienes el resumen de mi memoria, ${petName()}! 🧠💖\n\n**Categorías fijas:**\n${lines.join('\n\n')}\n\n**Sobre ti:**\n${personal}${extra}${recentTxt}`;
            }

            async function searchInternet(query) {
                const topic = cleanTopic(query);
                if (activeFetchCtrl) { try { activeFetchCtrl.abort(); } catch {} }
                const ctrl = new AbortController();
                activeFetchCtrl = ctrl;
                const timer = setTimeout(() => ctrl.abort(), 6500);
                try {
                    const searchUrl = `https://es.wikipedia.org/w/api.php?action=opensearch&search=${encodeURIComponent(topic)}&limit=2&namespace=0&format=json&origin=*`;
                    const sRes = await fetch(searchUrl, { signal: ctrl.signal });
                    if (sRes.ok) {
                        const sData = await sRes.json();
                        const title = sData?.[1]?.[0];
                        if (title) {
                            const sumUrl = `https://es.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(title)}`;
                            const pRes = await fetch(sumUrl, { signal: ctrl.signal });
                            if (pRes.ok) {
                                const pData = await pRes.json();
                                if (pData.extract) {
                                    const short = trimText(pData.extract.split(/(?<=[.!?])\s+/).slice(0, 2).join(' '), LIMITS.EXTRACT_CHARS);
                                    return { title: trimText(pData.title || title, 60), text: short };
                                }
                            }
                        }
                    }
                    const ddgUrl = `https://api.duckduckgo.com/?q=${encodeURIComponent(topic)}&format=json&no_html=1&skip_disambig=1`;
                    const dRes = await fetch(ddgUrl, { signal: ctrl.signal });
                    if (dRes.ok) {
                        const dData = await dRes.json();
                        const txt = dData.AbstractText || dData.RelatedTopics?.[0]?.Text;
                        if (txt) return { title: trimText(dData.Heading || topic, 60), text: trimText(txt, LIMITS.EXTRACT_CHARS) };
                    }
                } catch {} finally {
                    clearTimeout(timer);
                    if (activeFetchCtrl === ctrl) activeFetchCtrl = null;
                }
                return null;
            }

            // =================================================================
            // CONSULTA DE CLIMA SOLO EN TEXTO (SIN ENLACES) · AEMET / OPEN-METEO
            // =================================================================
            const WEATHER_RE = /\b(clima|tiempo|temperatura|lluvia|llover|llueve|sol|viento|pronostico|meteorologia|aemet|calor|frio|grados|nublado|tormenta)\b/;

            const WMO_TEXT = {
                0: 'Despejado',
                1: 'Mayormente despejado',
                2: 'Parcialmente nublado',
                3: 'Nublado',
                45: 'Niebla',
                48: 'Niebla con cencellada',
                51: 'Llovizna ligera',
                53: 'Llovizna moderada',
                55: 'Llovizna densa',
                61: 'Lluvia débil',
                63: 'Lluvia moderada',
                65: 'Lluvia fuerte',
                71: 'Nieve débil',
                73: 'Nieve moderada',
                75: 'Nieve fuerte',
                80: 'Chubascos débiles',
                81: 'Chubascos moderados',
                82: 'Chubascos fuertes',
                95: 'Tormenta',
                96: 'Tormenta con granizo débil',
                99: 'Tormenta con granizo fuerte'
            };

            function extractWeatherPlace(prompt) {
                const match = prompt.match(/\b(?:en|de|para)\s+([A-Za-zÁÉÍÓÚÜÑáéíóúüñ\s,-]{2,36})/i);
                if (match) {
                    const cleaned = match[1]
                        .replace(/\b(hoy|manana|mañana|ahora|esta tarde|esta noche|por favor|aemet)\b/gi, '')
                        .replace(/[?!.,]+$/g, '')
                        .trim();
                    if (cleaned.length >= 2) return cleaned;
                }
                return settings.location || 'Canarias';
            }

            async function fetchWeatherText(place) {
                if (activeFetchCtrl) { try { activeFetchCtrl.abort(); } catch {} }
                const ctrl = new AbortController();
                activeFetchCtrl = ctrl;
                const timer = setTimeout(() => ctrl.abort(), 7000);
                try {
                    const queryPlace = /^canarias$/i.test(place.trim()) ? 'Santa Cruz de Tenerife' : place;
                    const geoUrl = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(queryPlace)}&count=1&language=es&format=json`;
                    const gRes = await fetch(geoUrl, { signal: ctrl.signal });
                    if (!gRes.ok) return null;
                    const gData = await gRes.json();
                    const loc = gData?.results?.[0];
                    if (!loc) return null;

                    const wUrl = `https://api.open-meteo.com/v1/forecast?latitude=${loc.latitude}&longitude=${loc.longitude}&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto&forecast_days=1`;
                    const wRes = await fetch(wUrl, { signal: ctrl.signal });
                    if (!wRes.ok) return null;
                    const wData = await wRes.json();
                    const cur = wData?.current;
                    const daily = wData?.daily;
                    if (!cur) return null;

                    const desc = WMO_TEXT[cur.weather_code] || 'Condiciones variables';
                    const temp = Math.round(cur.temperature_2m);
                    const hum = Math.round(cur.relative_humidity_2m);
                    const wind = Math.round(cur.wind_speed_10m);
                    const tMax = daily?.temperature_2m_max?.[0] !== undefined ? Math.round(daily.temperature_2m_max[0]) : null;
                    const tMin = daily?.temperature_2m_min?.[0] !== undefined ? Math.round(daily.temperature_2m_min[0]) : null;
                    const rainProb = daily?.precipitation_probability_max?.[0] !== undefined ? Math.round(daily.precipitation_probability_max[0]) : null;
                    const region = loc.admin1 && loc.admin1 !== loc.name ? `, ${loc.admin1}` : '';
                    const locationLabel = /^canarias$/i.test(place.trim()) ? `Canarias (${loc.name})` : `${loc.name}${region}`;

                    const lines = [
                        `**Estado actual:** ${desc}`,
                        `**Temperatura:** ${temp} °C` + (tMin !== null && tMax !== null ? ` (mín. ${tMin} °C / máx. ${tMax} °C)` : ''),
                        `**Humedad:** ${hum} %`,
                        `**Viento:** ${wind} km/h`
                    ];
                    if (rainProb !== null) lines.push(`**Probabilidad de lluvia:** ${rainProb} %`);

                    return { locationLabel, body: lines.join('\n• ') };
                } catch {} finally {
                    clearTimeout(timer);
                    if (activeFetchCtrl === ctrl) activeFetchCtrl = null;
                }
                return null;
            }

            async function generateResponse(prompt, chat) {
                const norm = normalize(prompt);
                const pet = petName();
                const last = chat.recent[chat.recent.length - 1] || null;

                // 0. Identidad de Aki, Yeikon (creador) y modelo Aki Astrea
                if (/\b(quien te creo|quien es tu creador|quien es yeikon|soy yeikon|tu creador)\b/.test(norm)) {
                    return {
                        text: 'Soy **Aki** (modelo **Aki Astrea**), la inteligencia artificial personal de **Yeikon** 💞 Él es mi creador y usuario, y estoy lista para charlar o crear apps, webs y juegos HTML5 completos siempre que me lo pidas ✨',
                        badge: 'Aki · Yeikon'
                    };
                }
                const asksIdentity = /\b(como te llamas|como se llamaba|como se llama|cual es tu nombre|quien eres|quien es aki|presentate|que modelo eres|como se llama el modelo|nombre del modelo|que ia eres)\b/.test(norm);
                if (asksIdentity) {
                    const asksModel = /\b(modelo|version|ia eres)\b/.test(norm);
                    const idText = asksModel
                        ? 'Mi nombre es Aki, estoy aquí para hablar contigo 💞\n\nSoy el modelo Aki Astrea ✨'
                        : 'Mi nombre es Aki, estoy aquí para hablar contigo 💞';
                    return { text: idText, badge: 'Aki Astrea' };
                }

                // 0.5. Creación de código, aplicaciones y juegos HTML5 completos
                const codeReply = handleCodeRequest(prompt, norm);
                if (codeReply) {
                    chat.chatOnly = false;
                    pushRecent(chat, { topic: `#codigo · ${trimText(cleanTopic(prompt), 36)}`, answer: 'Archivo index.html generado y listo para probar.', catId: 'cat_codigo', importance: 4 });
                    return codeReply;
                }

                // 1. Salir de #chat
                if (/\b(salir de chat|salir del chat|modo normal|desactivar chat)\b/.test(norm.replace(/#/g, ''))) {
                    chat.chatOnly = false;
                    return { text: `¡Listo, ${pet}! Volvemos al modo normal ✨ Ya puedes preguntarme por cualquier categoría o tema nuevo.`, badge: 'Modo normal' };
                }

                // 2. Resumen de memoria
                if (/\b(resumen de memoria|resumen memoria|que sabes|que tienes guardado|mostrar memoria)\b/.test(norm)) {
                    chat.chatOnly = false;
                    return { text: buildSummary(chat), badge: 'Resumen de memoria' };
                }

                // 3. Memoria personal selectiva (solo nombre y afición favorita)
                const personalReply = handlePersonalMemory(prompt, norm);
                if (personalReply) return personalReply;

                // 3.5. Consulta de #Clima solo en texto (sin enlaces · referencia AEMET)
                const asksWeather = (norm.includes('#clima') || WEATHER_RE.test(norm)) && !norm.includes('#chat') && !norm.includes('#solo-chat');
                if (asksWeather) {
                    const place = extractWeatherPlace(prompt);
                    dom.status.textContent = 'Consultando #Clima (AEMET)… ✨';
                    const weather = await fetchWeatherText(place);
                    if (weather) {
                        const text = `Aquí tienes el parte de **#Clima** para **${weather.locationLabel}**, ${pet} (referencia: Agencia Estatal de Meteorología - AEMET, Gobierno de España · solo texto, sin enlaces) 🌤️:\n• ${weather.body}`;
                        pushRecent(chat, { topic: `#Clima · ${weather.locationLabel}`, answer: text.replace(/\*\*/g, ''), catId: 'cat_clima', importance: 3 });
                        return { text, badge: '#Clima · AEMET' };
                    }
                    return {
                        text: `Ahora mismo no he podido obtener el parte de **#Clima** para **${place}**, ${pet}. Prueba indicándome la ciudad o isla (por ejemplo: *"#Clima en Tenerife"*) y te lo escribo solo en texto, sin enlaces.`,
                        badge: '#Clima · AEMET'
                    };
                }

                // 4. Modo #chat activo (solo charla, sin búsquedas)
                const asksOtherCat = /#(canarias|lobos_dieta|canidos_origen|astronomia|clima|codigo)/.test(norm);
                if (chat.chatOnly && !asksOtherCat) {
                    const matched = matchChatPair(prompt, false);
                    return { text: matched || casualFeminineReply(prompt), badge: '#chat' };
                }

                // 5. Seguimiento sobre los últimos 7 temas importantes
                if (last) {
                    if (/^(si o no|es verdad|en serio|seguro|segura|de verdad)$/.test(norm)) {
                        const ans = last.yesNo || `Sobre **${last.topic}**, tengo confirmado: ${last.answer}`;
                        return { text: `${ans} 💖`, badge: `Contexto · ${last.topic}` };
                    }
                    if (/\b(que te pregunte|de que hablabamos|que recuerdas|temas recientes)\b/.test(norm)) {
                        const list = chat.recent.map((r, i) => `${i + 1}. **${r.topic}**`).join('\n');
                        return { text: `Recuerdo estos **${chat.recent.length} temas importantes**, ${pet} 🧠💖:\n\n${list}`, badge: 'Contexto' };
                    }
                    if (/^(resumelo|resumen|mas corto|en resumen)$/.test(norm)) {
                        return { text: `En cortito sobre **${last.topic}**, ${pet}: ${last.answer} 🌸`, badge: `Contexto · ${last.topic}` };
                    }
                    if (last.catId === 'cat_lobos_dieta' && /\b(cautiverio|libertad|salvaje|no deben|prohibido|toxico|legal|mascota)\b/.test(norm)) {
                        return { text: `Siguiendo con **#lobos_dieta**, ${pet} 🐺💖:\n\n${FIXED[1].content}`, badge: '#lobos_dieta' };
                    }
                    if (last.catId === 'cat_canarias' && /\b(teide|clima|comida|gastronomia|paisaje|islas|graciosa)\b/.test(norm)) {
                        return { text: `Sobre **#canarias**, ${pet} 🏝️💖:\n\n${FIXED[0].content}`, badge: '#canarias' };
                    }
                }

                // 6. Categorías fijas
                const fixedCat = findFixedCategory(norm);
                if (fixedCat) {
                    if (fixedCat.id === 'cat_chat') {
                        chat.chatOnly = true;
                        pushRecent(chat, { topic: '#chat · Charla', answer: fixedCat.summary, catId: fixedCat.id, yesNo: fixedCat.yesNo, importance: 2 });
                        return { text: fixedCat.content, badge: '#chat' };
                    }
                    chat.chatOnly = false;

                    // Si falta un dato en categoría fija: solo dilo sin inventar (sin ofrecer buscar en internet)
                    if (fixedCat.gapRe && fixedCat.gapRe.test(norm)) {
                        pushRecent(chat, {
                            topic: `${fixedCat.category} · ${fixedCat.title}`,
                            answer: fixedCat.summary,
                            catId: fixedCat.id,
                            yesNo: fixedCat.yesNo,
                            importance: 4
                        });
                        return {
                            text: `En mi categoría **${fixedCat.category}** no tengo confirmado ese dato concreto, y prefiero decírtelo claro sin inventar, ${pet} 🌸\n\nLo que sí guardo es: ${fixedCat.summary}`,
                            badge: `${fixedCat.category} · Sin confirmar`
                        };
                    }

                    if (fixedCat.id === 'cat_astronomia') {
                        const astro = searchAstronomy(prompt);
                        if (astro && astro.facts.length) {
                            const bullets = astro.facts.map(f => `• ${f}`).join('\n');
                            const intro = astro.mode === 'random'
                                ? `¡Me encanta mirar al cielo contigo, ${pet}! 🔭✨ Aquí tienes 5 de mis **300 datos de #astronomia**:`
                                : `¡Aquí tienes lo que guardo en **#astronomia**, ${pet}! 🔭✨`;
                            pushRecent(chat, {
                                topic: `#astronomia · ${astro.mode === 'random' ? 'Curiosidades' : cleanTopic(prompt)}`,
                                answer: astro.facts.join(' '),
                                catId: fixedCat.id,
                                yesNo: `Sí, en #astronomia tengo confirmado que: ${astro.facts[0]}`,
                                importance: 4
                            });
                            return { text: `${intro}\n\n${bullets}`, badge: '#astronomia' };
                        }
                    }

                    pushRecent(chat, {
                        topic: `${fixedCat.category} · ${fixedCat.title}`,
                        answer: fixedCat.summary,
                        catId: fixedCat.id,
                        yesNo: fixedCat.yesNo,
                        importance: 4
                    });
                    return { text: `¡Claro que sí, ${pet}! 💖\n\n${fixedCat.content}`, badge: fixedCat.category };
                }

                // 7. Frase directa de #chat o saludo corto
                const directChat = matchChatPair(prompt, true);
                if (directChat) return { text: directChat, badge: '#chat' };
                if (TRIVIAL_RE.test(norm) || /^(buenos dias|buenas tardes|buenas noches|que tal|como estas|hasta luego)$/.test(norm)) {
                    return { text: casualFeminineReply(prompt), badge: '#chat' };
                }

                // 8. Recuerdos aprendidos vigentes
                const mem = findLearnedMemory(prompt);
                if (mem) {
                    pushRecent(chat, { topic: mem.title, answer: mem.content, importance: 3 });
                    return { text: `¡Me acuerdo perfectamente, ${pet}! 💖\n\n**${mem.title}:** ${mem.content}`, badge: 'Memoria guardada' };
                }

                // 9. Consulta automática para temas generales nuevos
                dom.status.textContent = 'Pensando para ti… ✨';
                const web = await searchInternet(prompt);
                if (web) {
                    const isEphemeral = EPHEMERAL_RE.test(norm);
                    learned.unshift({
                        id: 'm_' + Date.now().toString(36),
                        title: web.title,
                        content: web.text,
                        ts: Date.now(),
                        hits: 1,
                        ephemeral: isEphemeral
                    });
                    saveLearned();
                    pushRecent(chat, { topic: web.title, answer: web.text, importance: isEphemeral ? 2 : 3 });
                    return { text: `Lo consulté rapidito y lo guardé en mi memoria, ${pet} 💖\n\n**${web.title}:** ${web.text}`, badge: 'Aprendido' };
                }

                // Respaldo cariñoso (nunca dice "no sé")
                return {
                    text: `¡Qué tema tan curioso, ${pet}! 🌸 Ahora mismo no me ha llegado información sobre "${cleanTopic(prompt)}", pero si me cuentas un poquito o lo probamos con otra palabra, lo vemos juntas con todo cariño 💖`,
                    badge: 'Aki Astrea'
                };
            }

            // =================================================================
            // 7. RENDERIZADO LIGERO (MÁX. 35 MENSAJES EN DOM)
            // =================================================================
            function makeMsgId() {
                return 'm_' + Date.now().toString(36) + Math.random().toString(36).slice(2, 5);
            }

            function createMessageNode(msg) {
                if (!msg.id) msg.id = makeMsgId();
                const wrap = document.createElement('div');
                if (msg.role === 'user') {
                    wrap.className = 'row-user';
                    wrap.innerHTML = `<div class="bubble-user">${escapeHtml(msg.text)}</div>`;
                } else {
                    wrap.className = 'row-aki';
                    const badgeHtml = msg.badge ? `<span class="badge">${escapeHtml(msg.badge)}</span>` : '';
                    wrap.innerHTML = `
                        <div class="avatar sm">A</div>
                        <div class="aki-col">
                            <div class="aki-meta"><span>Aki</span>${badgeHtml}</div>
                            <div class="bubble-aki">${formatMd(msg.text, msg.id)}</div>
                            <button type="button" class="copy-btn" data-copy-id="${escapeHtml(msg.id)}">Copiar</button>
                        </div>
                    `;
                }
                return wrap;
            }

            function trimDomMessages() {
                while (dom.msgInner.children.length > LIMITS.MSGS) {
                    dom.msgInner.removeChild(dom.msgInner.firstElementChild);
                }
            }

            function renderWelcome() {
                dom.msgInner.innerHTML = `
                    <div class="welcome">
                        <div class="avatar lg">A</div>
                        <span class="badge" style="display:inline-block;margin-bottom:10px;">Aki Astrea ✨</span>
                        <h2>Mi nombre es Aki, estoy aquí para hablar contigo 💞</h2>
                        <p>Explora cualquiera de mis 7 categorías (<strong>#codigo</strong>, <strong>#chat</strong>, <strong>#Clima</strong>, <strong>#astronomia</strong>, <strong>#canarias</strong>, <strong>#lobos_dieta</strong> y <strong>#canidos_origen</strong>) o pídeme <em>"crear aplicación"</em> o <em>"crear juego"</em>.</p>
                        <div class="chips">
                            <button type="button" data-q="#codigo" class="chip">💻 #codigo</button>
                            <button type="button" data-q="crear juego" class="chip">🎮 Crear juego</button>
                            <button type="button" data-q="crear aplicación" class="chip">📱 Crear app</button>
                            <button type="button" data-q="#chat" class="chip">💬 #chat</button>
                            <button type="button" data-q="#Clima en ${escapeHtml(settings.location)}" class="chip">🌤️ #Clima</button>
                            <button type="button" data-q="#astronomia" class="chip">🔭 #astronomia</button>
                            <button type="button" data-q="¿Qué sabes?" class="chip">🧠 Resumen de memoria</button>
                            <button type="button" data-q="#canarias" class="chip">🏝️ #canarias</button>
                            <button type="button" data-q="#lobos_dieta" class="chip">🐺 #lobos_dieta</button>
                            <button type="button" data-q="#canidos_origen" class="chip">🐶 #canidos_origen</button>
                        </div>
                    </div>
                `;
            }

            function renderMessages() {
                const chat = activeChat();
                dom.headerTitle.textContent = chat.title === 'Nueva charla' ? 'Aki' : chat.title;
                dom.status.textContent = chat.chatOnly ? 'Aki Astrea · Modo #chat 💞' : 'Aki Astrea · Siempre atenta para ti ✨';
                dom.msgInner.textContent = '';
                if (!chat.messages.length) {
                    renderWelcome();
                    return;
                }
                const visible = chat.messages.slice(-LIMITS.MSGS);
                const frag = document.createDocumentFragment();
                visible.forEach(m => frag.appendChild(createMessageNode(m)));
                dom.msgInner.appendChild(frag);
                dom.msgBox.scrollTop = dom.msgBox.scrollHeight;
            }

            function renderChatList() {
                dom.chatList.textContent = '';
                const frag = document.createDocumentFragment();
                chats.forEach(c => {
                    const item = document.createElement('div');
                    item.className = 'chat-item' + (c.id === activeChatId ? ' active' : '');
                    item.dataset.chatId = c.id;
                    item.innerHTML = `
                        <span class="chat-title">${escapeHtml(c.title)}</span>
                        <button type="button" class="del-btn" data-del-chat="${escapeHtml(c.id)}" title="Eliminar chat" aria-label="Eliminar chat">
                            <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                        </button>
                    `;
                    frag.appendChild(item);
                });
                dom.chatList.appendChild(frag);
            }

            function renderMemoryModal() {
                const chat = activeChat();
                pruneAll(chat);
                const parts = [];

                parts.push(`<div class="mem-section">Sobre ti</div>`);
                parts.push(`
                    <div class="mem-card">
                        <div class="mem-top">
                            <span class="mem-title">Recuerdos esenciales</span>
                            <span class="badge">Personal</span>
                        </div>
                        <div><strong>Nombre:</strong> ${escapeHtml(profile.name || 'Sin guardar')}</div>
                        <div><strong>Afición favorita:</strong> ${escapeHtml(profile.favoriteHobby || 'Sin guardar')}</div>
                        <div class="mem-sub" style="margin-top:4px;">Solo conservo lo más importante de ti y dejo ir los detalles pasajeros.</div>
                    </div>
                `);

                parts.push(`<div class="mem-section">Categorías fijas (${FIXED.length})</div>`);
                FIXED.forEach(c => {
                    parts.push(`
                        <div class="mem-card">
                            <div class="mem-top">
                                <span class="mem-title">${escapeHtml(c.title)}</span>
                                <span class="badge">${escapeHtml(c.category)}</span>
                            </div>
                            <div>${escapeHtml(c.summary)}</div>
                            <div class="mem-sub" style="margin-top:4px;"><strong>Pendiente:</strong> ${escapeHtml(c.gaps)}</div>
                        </div>
                    `);
                });

                parts.push(`<div class="mem-section">Temas recientes (${chat.recent.length}/${LIMITS.RECENT})</div>`);
                if (chat.recent.length) {
                    chat.recent.forEach((r, idx) => {
                        parts.push(`
                            <div class="mem-card">
                                <div class="mem-top">
                                    <span class="mem-title">${idx + 1}. ${escapeHtml(r.topic)}</span>
                                </div>
                                <div class="mem-sub">${escapeHtml(trimText(r.answer, 140))}</div>
                            </div>
                        `);
                    });
                } else {
                    parts.push(`<div class="mem-card mem-sub">Sin temas recientes en esta charla.</div>`);
                }

                parts.push(`<div class="mem-section">Recuerdos aprendidos (${learned.length}/${LIMITS.LEARNED})</div>`);
                if (learned.length) {
                    learned.forEach(m => {
                        parts.push(`
                            <div class="mem-card">
                                <div class="mem-top">
                                    <span class="mem-title">${escapeHtml(m.title)}</span>
                                    <button type="button" class="del-btn" data-del-mem="${escapeHtml(m.id)}" title="Olvidar recuerdo" aria-label="Olvidar recuerdo">
                                        <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                                    </button>
                                </div>
                                <div class="mem-sub">${escapeHtml(m.content)}</div>
                            </div>
                        `);
                    });
                } else {
                    parts.push(`<div class="mem-card mem-sub">Todavía no hay recuerdos adicionales.</div>`);
                }

                dom.memList.innerHTML = parts.join('');
            }

            function copyText(text, btn) {
                const onCopied = () => {
                    showToast('Copiado 💖');
                    if (btn) {
                        btn.textContent = '✓ Copiado';
                        setTimeout(() => { if (btn.isConnected) btn.textContent = 'Copiar'; }, 1400);
                    }
                };
                if (navigator.clipboard && window.isSecureContext) {
                    navigator.clipboard.writeText(text).then(onCopied).catch(() => fallbackCopy(text, onCopied));
                } else {
                    fallbackCopy(text, onCopied);
                }
            }

            function fallbackCopy(text, onCopied) {
                const ta = document.createElement('textarea');
                ta.value = text;
                ta.setAttribute('readonly', '');
                ta.style.position = 'fixed';
                ta.style.opacity = '0';
                document.body.appendChild(ta);
                ta.select();
                ta.setSelectionRange(0, text.length);
                try {
                    if (document.execCommand('copy') && onCopied) onCopied();
                } catch {}
                document.body.removeChild(ta);
            }

            function cancelPendingRequest() {
                requestSeq++;
                if (activeFetchCtrl) { try { activeFetchCtrl.abort(); } catch {} activeFetchCtrl = null; }
                isBusy = false;
                dom.sendBtn.disabled = false;
            }

            // =================================================================
            // 8. ENVÍO INCREMENTAL Y DELEGACIÓN ÚNICA DE EVENTOS
            // =================================================================
            async function sendMessage(forced) {
                if (isBusy) return;
                const text = String(forced !== undefined ? forced : dom.input.value).trim();
                if (!text) return;

                isBusy = true;
                dom.sendBtn.disabled = true;
                const reqId = ++requestSeq;

                const chat = activeChat();
                const targetChatId = chat.id;
                if (chat.messages.length === 0) {
                    chat.title = trimText(text, 30);
                    dom.headerTitle.textContent = chat.title;
                    dom.msgInner.textContent = '';
                    renderChatList();
                }

                const userMsg = { id: makeMsgId(), role: 'user', text };
                chat.messages.push(userMsg);
                dom.msgInner.appendChild(createMessageNode(userMsg));
                trimDomMessages();
                saveChats();

                if (forced === undefined) {
                    dom.input.value = '';
                    dom.input.style.height = 'auto';
                }

                const typingEl = document.createElement('div');
                typingEl.className = 'row-aki';
                typingEl.innerHTML = '<div class="avatar sm">A</div><div class="typing"><span class="dot"></span><span class="dot"></span><span class="dot"></span></div>';
                dom.msgInner.appendChild(typingEl);
                dom.msgBox.scrollTop = dom.msgBox.scrollHeight;
                dom.status.textContent = settings.reasoningSeconds > 0 ? 'Razonando… ✨' : 'Escribiendo… ✨';

                try {
                    const waitMs = Math.max(0, Number(settings.reasoningSeconds) || 0) * 1000;
                    const [reply] = await Promise.all([
                        generateResponse(text, chat),
                        waitMs > 0 ? new Promise((resolve) => setTimeout(resolve, waitMs)) : Promise.resolve()
                    ]);
                    if (reqId !== requestSeq) return;
                    let finalText = reply.text;
                    if (settings.instructions && /\bsin emojis?\b/i.test(normalize(settings.instructions))) {
                        finalText = finalText.replace(/[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}]/gu, '').replace(/\s{2,}/g, ' ').trim();
                    }
                    const akiMsg = { id: makeMsgId(), role: 'aki', text: finalText, badge: reply.badge || '' };
                    chat.messages.push(akiMsg);
                    if (activeChatId === targetChatId && typingEl.isConnected) {
                        typingEl.replaceWith(createMessageNode(akiMsg));
                        trimDomMessages();
                    }
                } catch {
                    if (reqId !== requestSeq) return;
                    const errMsg = { id: makeMsgId(), role: 'aki', text: `Aquí sigo contigo, ${petName()} 💞 Cuéntame un poquito más y lo vemos juntas.` };
                    chat.messages.push(errMsg);
                    if (activeChatId === targetChatId && typingEl.isConnected) {
                        typingEl.replaceWith(createMessageNode(errMsg));
                    }
                } finally {
                    if (reqId === requestSeq) {
                        saveChats();
                        dom.status.textContent = chat.chatOnly ? 'Aki Astrea · Modo #chat 💞' : 'Aki Astrea · Siempre atenta para ti ✨';
                        isBusy = false;
                        dom.sendBtn.disabled = false;
                        dom.msgBox.scrollTop = dom.msgBox.scrollHeight;
                    }
                }
            }

            const openSidebar = () => { dom.sidebar.classList.add('open'); dom.backdrop.classList.add('open'); };
            const closeSidebar = () => { dom.sidebar.classList.remove('open'); dom.backdrop.classList.remove('open'); };

            $('openSidebarBtn').addEventListener('click', openSidebar);
            $('closeSidebarBtn').addEventListener('click', closeSidebar);
            dom.backdrop.addEventListener('click', closeSidebar);

            $('themeToggleBtn').addEventListener('click', () => {
                const dark = document.documentElement.classList.toggle('dark');
                storage.set(KEYS.THEME, dark ? 'dark' : 'light');
            });

            $('newChatBtn').addEventListener('click', () => {
                cancelPendingRequest();
                const c = createChat();
                chats.unshift(c);
                activeChatId = c.id;
                saveChats();
                renderChatList();
                renderMessages();
                closeSidebar();
            });

            // Eventos de cuenta (Iniciar sesión / Registrarse)
            $('openAuthBtn').addEventListener('click', () => {
                if (!currentUserEmail) authMode = accounts.length ? 'login' : 'register';
                renderAuthModal();
                dom.authModal.classList.add('open');
                closeSidebar();
            });
            $('closeAuthBtn').addEventListener('click', () => dom.authModal.classList.remove('open'));
            dom.authModal.addEventListener('click', (e) => {
                if (e.target === dom.authModal) dom.authModal.classList.remove('open');
            });
            dom.authModalBody.addEventListener('click', (e) => {
                const tab = e.target.closest('[data-auth-tab]');
                if (tab) {
                    authMode = tab.dataset.authTab;
                    renderAuthModal();
                    return;
                }
                if (e.target.closest('#logoutBtn')) {
                    currentUserEmail = null;
                    saveAuthState();
                    authMode = 'login';
                    renderAuthModal();
                    showToast('Sesión cerrada');
                }
            });
            dom.authModalBody.addEventListener('submit', (e) => {
                if (e.target && e.target.id === 'authForm') {
                    handleAuthSubmit(e);
                }
            });

            // Eventos de Ajustes (instrucciones, tiempo de razonamiento y ubicación)
            $('openSettingsBtn').addEventListener('click', () => {
                renderSettingsModal();
                dom.settingsModal.classList.add('open');
                closeSidebar();
            });
            $('closeSettingsBtn').addEventListener('click', () => dom.settingsModal.classList.remove('open'));
            dom.settingsModal.addEventListener('click', (e) => {
                if (e.target === dom.settingsModal) dom.settingsModal.classList.remove('open');
            });
            dom.settingsModalBody.addEventListener('click', (e) => {
                const locBtn = e.target.closest('[data-loc]');
                if (locBtn) {
                    dom.settingsModalBody.querySelectorAll('[data-loc]').forEach(b => b.classList.remove('active'));
                    locBtn.classList.add('active');
                }
            });
            dom.settingsModalBody.addEventListener('input', (e) => {
                if (e.target && e.target.id === 'settingsReasoning') {
                    const badge = $('reasoningValueBadge');
                    if (badge) badge.textContent = `${e.target.value} s`;
                }
            });
            dom.settingsModalBody.addEventListener('submit', (e) => {
                if (e.target && e.target.id === 'settingsForm') {
                    handleSettingsSubmit(e);
                }
            });

            $('openMemoryBtn').addEventListener('click', () => {
                renderMemoryModal();
                dom.memModal.classList.add('open');
                closeSidebar();
            });
            $('closeMemoryBtn').addEventListener('click', () => dom.memModal.classList.remove('open'));
            dom.memModal.addEventListener('click', (e) => {
                if (e.target === dom.memModal) dom.memModal.classList.remove('open');
            });

            function closePreviewModal() {
                dom.previewModal.classList.remove('open');
                dom.previewFrame.srcdoc = '';
            }
            $('closePreviewBtn').addEventListener('click', closePreviewModal);
            dom.previewModal.addEventListener('click', (e) => {
                if (e.target === dom.previewModal) closePreviewModal();
            });

            dom.chatList.addEventListener('click', (e) => {
                const delBtn = e.target.closest('[data-del-chat]');
                if (delBtn) {
                    e.stopPropagation();
                    const id = delBtn.dataset.delChat;
                    if (activeChatId === id) cancelPendingRequest();
                    chats = chats.filter(c => c.id !== id);
                    if (!chats.length) chats.push(createChat());
                    if (activeChatId === id) activeChatId = chats[0].id;
                    saveChats();
                    renderChatList();
                    renderMessages();
                    showToast('Chat eliminado');
                    return;
                }
                const item = e.target.closest('[data-chat-id]');
                if (item) {
                    cancelPendingRequest();
                    activeChatId = item.dataset.chatId;
                    saveChats();
                    renderChatList();
                    renderMessages();
                    closeSidebar();
                }
            });

            dom.msgInner.addEventListener('click', (e) => {
                const chip = e.target.closest('.chip');
                if (chip) { sendMessage(chip.dataset.q); return; }

                const codeCopy = e.target.closest('[data-code-copy]');
                if (codeCopy) {
                    const msg = activeChat().messages.find(m => m.id === codeCopy.dataset.codeCopy);
                    const block = msg && extractCodeBlocks(msg.text)[Number(codeCopy.dataset.codeIdx)];
                    if (block) copyText(block.code, codeCopy);
                    return;
                }

                const codeDl = e.target.closest('[data-code-download]');
                if (codeDl) {
                    const msg = activeChat().messages.find(m => m.id === codeDl.dataset.codeDownload);
                    const block = msg && extractCodeBlocks(msg.text)[Number(codeDl.dataset.codeIdx)];
                    if (block) {
                        const isRestrictedView = /usercontent\.goog|wv\)/i.test(location.hostname + ' ' + navigator.userAgent);
                        if (isRestrictedView) {
                            copyText(block.code, codeDl);
                            showToast('Código index.html copiado (guárdalo como .html) 📋');
                        } else {
                            try {
                                const blob = new Blob([block.code], { type: 'text/html;charset=utf-8' });
                                const url = URL.createObjectURL(blob);
                                const a = document.createElement('a');
                                a.href = url;
                                a.download = 'index.html';
                                a.rel = 'noopener';
                                document.body.appendChild(a);
                                a.click();
                                document.body.removeChild(a);
                                setTimeout(() => URL.revokeObjectURL(url), 5000);
                                showToast('Descargado como index.html ⬇️');
                            } catch {
                                copyText(block.code, codeDl);
                                showToast('Código index.html copiado 📋');
                            }
                        }
                    }
                    return;
                }

                const codePrev = e.target.closest('[data-code-preview]');
                if (codePrev) {
                    const msg = activeChat().messages.find(m => m.id === codePrev.dataset.codePreview);
                    const block = msg && extractCodeBlocks(msg.text)[Number(codePrev.dataset.codeIdx)];
                    if (block) {
                        dom.previewTitle.textContent = '▶️ Vista previa · index.html';
                        dom.previewFrame.srcdoc = block.code;
                        dom.previewModal.classList.add('open');
                    }
                    return;
                }

                const copyBtn = e.target.closest('[data-copy-id]');
                if (copyBtn) {
                    const id = copyBtn.dataset.copyId;
                    const msg = activeChat().messages.find(m => m.id === id);
                    if (msg) copyText(msg.text, copyBtn);
                }
            });

            dom.memList.addEventListener('click', (e) => {
                const del = e.target.closest('[data-del-mem]');
                if (!del) return;
                learned = learned.filter(m => m.id !== del.dataset.delMem);
                saveLearned();
                renderMemoryModal();
                showToast('Recuerdo olvidado');
            });

            dom.form.addEventListener('submit', (e) => { e.preventDefault(); sendMessage(); });
            dom.input.addEventListener('input', () => {
                dom.input.style.height = 'auto';
                dom.input.style.height = Math.min(dom.input.scrollHeight, 120) + 'px';
            });
            dom.input.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' && !e.shiftKey) {
                    e.preventDefault();
                    sendMessage();
                }
            });

            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    dom.memModal.classList.remove('open');
                    dom.authModal.classList.remove('open');
                    dom.settingsModal.classList.remove('open');
                    closePreviewModal();
                    closeSidebar();
                }
            });

            // Arranque limpio
            cleanLegacyStorage();
            const savedTheme = storage.get(KEYS.THEME);
            const useDark = savedTheme ? savedTheme === 'dark' : window.matchMedia?.('(prefers-color-scheme: dark)').matches;
            document.documentElement.classList.toggle('dark', !!useDark);
            loadState();
            renderChatList();
            renderMessages();
        })();
    </script>
</body>
</html>
```
