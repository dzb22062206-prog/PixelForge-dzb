<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PixelForge dzb — создание игр на Godot под ключ | GDScript разработка</title>
    <meta name="description" content="PixelForge dzb — разработка любой игры на движке Godot с помощью ИИ. Быстро, качественно, по цене ниже студийной. Первая консультация бесплатно.">
    <meta name="keywords" content="dzb, godot, gdscript, создание игр, разработка игр под ключ, инди игры, заказ игры">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🎮</text></svg>">
    <style>
        :root {
            --bg: #0b0b1e;
            --bg2: #0f0c29;
            --card: rgba(255,255,255,0.05);
            --border: rgba(255,255,255,0.1);
            --accent: #8338ec;
            --accent2: #06d6a0;
            --text: #e2e8f0;
            --muted: #94a3b8;
        }
        body.inferno {
            --bg: #1a0a00;
            --bg2: #2b0f00;
            --accent: #ff6b00;
            --accent2: #ffc300;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body {
            background: linear-gradient(135deg, var(--bg), var(--bg2));
            color: var(--text);
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.7;
            overflow-x: hidden;
            transition: background .8s ease;
        }
        #stars { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
        header, section, footer { position: relative; z-index: 1; }
        section { scroll-margin-top: 90px; }

        /* ---------- header ---------- */
        header {
            position: fixed; top: 0; left: 0; right: 0; z-index: 100;
            background: rgba(11,11,30,0.75);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border);
        }
        body.inferno header { background: rgba(26,10,0,0.75); }
        .nav {
            max-width: 1100px; margin: 0 auto; padding: 14px 20px;
            display: flex; align-items: center; justify-content: space-between;
        }
        .logo { display: flex; align-items: center; gap: 10px; cursor: pointer; user-select: none; }
        .logo .mark { font-size: 1.6rem; }
        .logo .name { font-weight: 800; font-size: 1.25rem; letter-spacing: 1px; }
        .logo .badge {
            font-size: .7rem; font-weight: 700; letter-spacing: 2px;
            padding: 3px 8px; border-radius: 999px;
            color: var(--accent2); border: 1px solid var(--accent2);
        }
        nav.links { display: flex; gap: 28px; }
        nav.links a {
            color: var(--muted); text-decoration: none; font-size: .95rem;
            transition: color .2s;
        }
        nav.links a:hover { color: var(--accent2); }
        .nav-cta {
            padding: 9px 22px; border-radius: 999px; text-decoration: none;
            background: var(--accent); color: #fff; font-weight: 600; font-size: .9rem;
            transition: transform .2s, box-shadow .2s;
        }
        .nav-cta:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(131,56,236,.45); }
        body.inferno .nav-cta:hover { box-shadow: 0 8px 20px rgba(255,107,0,.45); }
        .burger {
            display: none; flex-direction: column; gap: 5px;
            background: none; border: none; cursor: pointer; padding: 6px;
        }
        .burger span { width: 24px; height: 2px; background: var(--text); border-radius: 2px; transition: .3s; }
        .burger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
        .burger.open span:nth-child(2) { opacity: 0; }
        .burger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
        .mobile-menu {
            display: none; flex-direction: column; gap: 4px;
            padding: 10px 20px 20px; border-top: 1px solid var(--border);
        }
        .mobile-menu a { color: var(--text); text-decoration: none; padding: 10px 4px; border-bottom: 1px solid rgba(255,255,255,.05); }
        .mobile-menu.show { display: flex; }

        /* ---------- hero ---------- */
        .hero {
            min-height: 100vh; display: flex; flex-direction: column;
            justify-content: center; align-items: center; text-align: center;
            padding: 120px 20px 60px;
        }
        .hero .tag {
            display: inline-block; padding: 6px 16px; border-radius: 999px;
            border: 1px solid var(--accent2); color: var(--accent2);
            font-size: .85rem; letter-spacing: 1px; margin-bottom: 24px;
        }
        h1 {
            font-size: clamp(2.2rem, 6vw, 4rem); line-height: 1.15;
            letter-spacing: 1px; margin-bottom: 20px;
            background: linear-gradient(90deg, var(--accent), var(--accent2));
            -webkit-background-clip: text; background-clip: text;
            -webkit-text-fill-color: transparent; color: transparent;
        }
        .typing { color: var(--muted); font-size: clamp(1rem, 2.4vw, 1.3rem); min-height: 2em; margin-bottom: 36px; }
        .typing .cursor { display: inline-block; width: 2px; height: 1em; background: var(--accent2); vertical-align: -2px; animation: blink 1s step-end infinite; margin-left: 2px; }
        @keyframes blink { 50% { opacity: 0; } }
        .hero-btns { display: flex; gap: 16px; flex-wrap: wrap; justify-content: center; }
        .btn {
            display: inline-block; padding: 14px 34px; border-radius: 999px;
            background: var(--accent); color: #fff; text-decoration: none;
            font-weight: 700; border: none; cursor: pointer; font-size: 1rem;
            transition: transform .2s, box-shadow .2s;
        }
        .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 25px rgba(131,56,236,.5); }
        body.inferno .btn:hover { box-shadow: 0 10px 25px rgba(255,107,0,.5); }
        .btn.ghost { background: transparent; border: 1px solid var(--border); color: var(--text); }
        .btn.ghost:hover { border-color: var(--accent2); color: var(--accent2); box-shadow: none; }

        /* ---------- sections ---------- */
        .section { padding: 90px 20px; max-width: 1100px; margin: 0 auto; }
        .section-title { text-align: center; font-size: clamp(1.6rem, 4vw, 2.4rem); margin-bottom: 14px; }
        .section-sub { text-align: center; color: var(--muted); max-width: 620px; margin: 0 auto 50px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 24px; }
        .card {
            background: var(--card); border: 1px solid var(--border);
            border-radius: 16px; padding: 28px;
            backdrop-filter: blur(8px);
            transition: transform .25s, border-color .25s;
        }
        .card:hover { transform: translateY(-6px); border-color: var(--accent); }
        .card .ico { font-size: 2rem; margin-bottom: 14px; }
        .card h3 { font-size: 1.15rem; margin-bottom: 10px; }
        .card p { color: var(--muted); font-size: .95rem; }

        /* ---------- AI section ---------- */
        .ai-wrap { display: grid; grid-template-columns: 1.1fr .9fr; gap: 40px; align-items: center; }
        .ai-text p { color: var(--muted); margin-bottom: 16px; }
        .ai-text ul { list-style: none; margin-top: 8px; }
        .ai-text li { padding-left: 26px; position: relative; margin-bottom: 10px; color: var(--text); }
        .ai-text li::before { content: '⚡'; position: absolute; left: 0; }
        .terminal {
            background: #0a0a14; border: 1px solid var(--border); border-radius: 14px;
            overflow: hidden; font-family: 'Courier New', monospace; font-size: .85rem;
            box-shadow: 0 20px 60px rgba(131,56,236,.15);
        }
        body.inferno .terminal { box-shadow: 0 20px 60px rgba(255,107,0,.15); }
        .term-bar { display: flex; gap: 7px; padding: 12px 16px; background: rgba(255,255,255,.04); }
        .term-bar i { width: 11px; height: 11px; border-radius: 50%; display: block; }
        .term-bar i:nth-child(1) { background: #ff5f57; }
        .term-bar i:nth-child(2) { background: #febc2e; }
        .term-bar i:nth-child(3) { background: #28c840; }
        .term-body { padding: 18px; min-height: 210px; white-space: pre-wrap; line-height: 1.8; }
        .term-body .cmd { color: var(--accent2); }
        .term-body .ok { color: #28c840; }

        /* ---------- process ---------- */
        .steps { counter-reset: step; }
        .step { display: flex; gap: 20px; align-items: flex-start; padding: 22px 0; border-bottom: 1px solid rgba(255,255,255,.06); }
        .step:last-child { border-bottom: none; }
        .step .num {
            counter-increment: step; flex: none;
            width: 46px; height: 46px; border-radius: 12px;
            display: flex; align-items: center; justify-content: center;
            font-weight: 800; font-size: 1.1rem;
            background: linear-gradient(135deg, var(--accent), var(--accent2)); color: #fff;
        }
        .step .num::before { content: counter(step); }
        .step h3 { margin-bottom: 6px; font-size: 1.05rem; }
        .step p { color: var(--muted); font-size: .95rem; }

        /* ---------- price (hidden) ---------- */
        .price-card { text-align: center; max-width: 640px; margin: 0 auto; padding: 44px 32px; }
        .price-card .ico { font-size: 2.4rem; }
        .price-card h3 { font-size: 1.4rem; margin: 14px 0 10px; }
        .price-card p { color: var(--muted); margin-bottom: 26px; }

        /* ---------- contact ---------- */
        .contact-box { text-align: center; max-width: 640px; margin: 0 auto; padding: 44px 32px; }
        #contact-reveal { display: none; margin-top: 28px; animation: fadeUp .5s ease; }
        #contact-reveal.show { display: block; }
        @keyframes fadeUp { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }
        .phone-big { font-size: clamp(1.4rem, 4vw, 2rem); font-weight: 800; letter-spacing: 1px; margin-bottom: 22px; }
        .phone-big a { color: var(--accent2); text-decoration: none; }
        .contact-btns { display: flex; gap: 14px; flex-wrap: wrap; justify-content: center; }
        .cbtn {
            display: inline-flex; align-items: center; gap: 8px;
            padding: 12px 26px; border-radius: 999px; text-decoration: none;
            font-weight: 600; font-size: .95rem; transition: transform .2s;
        }
        .cbtn:hover { transform: translateY(-2px); }
        .cbtn.wa { background: #25d366; color: #fff; }
        .cbtn.tg { background: #2aabee; color: #fff; }
        .cbtn.call { background: transparent; border: 1px solid var(--border); color: var(--text); }

        footer { border-top: 1px solid var(--border); padding: 34px 20px; text-align: center; color: var(--muted); font-size: .9rem; }

        /* ---------- reveal ---------- */
        .reveal { opacity: 0; transform: translateY(26px); transition: opacity .6s ease, transform .6s ease; }
        .reveal.on { opacity: 1; transform: none; }

        /* ---------- toast ---------- */
        #toast {
            position: fixed; bottom: 26px; left: 50%; transform: translateX(-50%) translateY(80px);
            background: var(--accent); color: #fff; padding: 12px 26px; border-radius: 999px;
            font-weight: 600; opacity: 0; transition: .4s; z-index: 200; pointer-events: none;
        }
        #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

        @media (max-width: 860px) {
            nav.links, .nav-cta { display: none; }
            .burger { display: flex; }
            .ai-wrap { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <canvas id="stars"></canvas>

    <header>
        <div class="nav">
            <div class="logo" id="logo" title="кликни 5 раз 😉">
                <span class="mark">⚡</span>
                <span class="name">PixelForge</span>
                <span class="badge">dzb</span>
            </div>
            <nav class="links">
                <a href="#services">Услуги</a>
                <a href="#ai">Как работает ИИ</a>
                <a href="#process">Процесс</a>
                <a href="#price">Условия</a>
                <a href="#contact">Контакты</a>
            </nav>
            <a class="nav-cta" href="#contact">Обсудить проект</a>
            <button class="burger" id="burger" aria-label="Меню">
                <span></span><span></span><span></span>
            </button>
        </div>
        <div class="mobile-menu" id="mmenu">
            <a href="#services">Услуги</a>
            <a href="#ai">Как работает ИИ</a>
            <a href="#process">Процесс</a>
            <a href="#price">Условия</a>
            <a href="#contact">Контакты</a>
        </div>
    </header>

    <section class="hero">
        <span class="tag">GODOT • GDSCRIPT • ИИ-РАЗРАБОТКА</span>
        <h1>PixelForge dzb</h1>
        <div class="typing"><span id="type-target"></span><span class="cursor"></span></div>
        <div class="hero-btns">
            <a class="btn" href="#contact">Заказать игру</a>
            <a class="btn ghost" href="#ai">Как я работаю</a>
        </div>
    </section>

    <section class="section reveal" id="services">
        <h2 class="section-title">Что я делаю</h2>
        <p class="section-sub">Любая игра на Godot — от идеи до готовой сборки. Вот что чаще всего заказывают:</p>
        <div class="grid">
            <div class="card"><div class="ico">🎮</div><h3>Игра под ключ</h3><p>Готовая игра с нуля: механики, уровни, интерфейс, звуки. Забираете проект и сборку для публикации.</p></div>
            <div class="card"><div class="ico">🚀</div><h3>Прототип за дни</h3><p>Быстрый играбельный прототип, чтобы проверить идею и показать инвесторам или комьюнити.</p></div>
            <div class="card"><div class="ico">🔧</div><h3>Доработка проекта</h3><p>Ваш существующий Godot-проект: новые фичи, оптимизация, багфиксы, портирование.</p></div>
            <div class="card"><div class="ico">📱</div><h3>Игры для бизнеса</h3><p>Мобильные мини-игры, промо-проекты и геймификация — для маркетинга и вовлечения клиентов.</p></div>
        </div>
    </section>

    <section class="section reveal" id="ai">
        <h2 class="section-title">Секрет скорости — ИИ</h2>
        <p class="section-sub">Игры создаются в связке с нейросетями, и это меняет всё.</p>
        <div class="ai-wrap">
            <div class="ai-text">
                <p>Я использую ИИ как полноценную часть процесса: генерация кода, баланса, диалогов и идей — под моим контролем, но в разы быстрее классической разработки.</p>
                <ul>
                    <li><strong>Скорость в 3–5 раз выше</strong> — прототип вместо месяцев получает дни, а не месяцы.</li>
                    <li><strong>Цена ниже студийной</strong> — меньше часов на рутину, платите за результат.</li>
                    <li><strong>Качество под контролем</strong> — каждую строку кода проверяю и отлаживаю вручную.</li>
                </ul>
            </div>
            <div class="terminal">
                <div class="term-bar"><i></i><i></i><i></i></div>
                <div class="term-body" id="term"></div>
            </div>
        </div>
    </section>

    <section class="section reveal" id="process">
        <h2 class="section-title">Как проходит работа</h2>
        <p class="section-sub">Понятный процесс без «чёрных ящиков»: вы всегда знаете, что происходит.</p>
        <div class="steps">
            <div class="step"><div class="num"></div><div><h3>Обсуждаем идею</h3><p>Вы рассказываете задумку в WhatsApp или Telegram. Формируем жанр, механики и референсы.</p></div></div>
            <div class="step"><div class="num"></div><div><h3>Прототип</h3><p>Делаем играбельное ядро игры. Вы играете и говорите, что нравится, а что переделать.</p></div></div>
            <div class="step"><div class="num"></div><div><h3>Полировка и контент</h3><p>Уровни, графика, интерфейс, звуки. Показываю прогресс по этапам — без сюрпризов в конце.</p></div></div>
            <div class="step"><div class="num"></div><div><h3>Сдача проекта</h3><p>Передаю исходники Godot и готовые сборки. Помогу с публикацией, если нужно.</p></div></div>
        </div>
    </section>

    <section class="section reveal" id="price">
        <div class="card price-card">
            <div class="ico">💰</div>
            <h3>Условия обсуждаются лично</h3>
            <p>Цена зависит от жанра, объёма контента и платформ — поэтому фиксированного прайса нет. Опишите проект, и я назову конкретную сумму и сроки уже в переписке. <strong>Консультация и оценка — бесплатно.</strong></p>
            <a class="btn" href="#contact">Узнать стоимость</a>
        </div>
    </section>

    <section class="section reveal" id="contact">
        <div class="card contact-box">
            <h2 class="section-title">Давайте создадим игру</h2>
            <p style="color: var(--muted); margin-bottom: 10px;">Есть идея? Напишите — обсудим за пару сообщений.</p>
            <button class="btn" id="reveal-btn">Показать контакт</button>
            <div id="contact-reveal">
                <div class="phone-big"><a href="tel:+79288708687">+7 (928) 870-86-87</a></div>
                <div class="contact-btns">
                    <a class="cbtn wa" href="https://wa.me/79288708687" target="_blank" rel="noopener">💬 WhatsApp</a>
                    <a class="cbtn tg" href="https://t.me/+79288708687" target="_blank" rel="noopener">✈️ Telegram</a>
                    <a class="cbtn call" href="tel:+79288708687">📞 Позвонить</a>
                </div>
            </div>
        </div>
    </section>

    <footer>
        PixelForge dzb — разработка игр на Godot • Godot Engine • GDScript<br>
        © 2026. Сделано с душой и нейросетями.
    </footer>

    <div id="toast"></div>

    <script>
        /* ---- звёздное небо ---- */
        const cv = document.getElementById('stars'), ctx = cv.getContext('2d');
        let stars = [];
        function resize() {
            cv.width = innerWidth; cv.height = innerHeight;
            stars = Array.from({length: Math.floor(innerWidth * innerHeight / 9000)}, () => ({
                x: Math.random() * cv.width, y: Math.random() * cv.height,
                r: Math.random() * 1.4 + .3, p: Math.random() * Math.PI * 2, s: .5 + Math.random() * 1.5
            }));
        }
        resize(); addEventListener('resize', resize);
        (function tick(t) {
            ctx.clearRect(0, 0, cv.width, cv.height);
            for (const st of stars) {
                const a = .35 + .65 * Math.abs(Math.sin(t / 1400 + st.p));
                ctx.globalAlpha = a;
                ctx.fillStyle = getComputedStyle(document.body).getPropertyValue('--accent2').trim() || '#06d6a0';
                ctx.beginPath(); ctx.arc(st.x, st.y, st.r, 0, 7); ctx.fill();
                st.y += st.s * .15; if (st.y > cv.height) st.y = 0;
            }
            ctx.globalAlpha = 1;
            requestAnimationFrame(tick);
        })(0);

        /* ---- печатающийся текст ---- */
        const phrases = [
            'Создаю любые игры на Godot.',
            'Прототипы, под ключ, доработка.',
            'Разработка с помощью ИИ — быстро и качественно.',
            'От идеи до готовой сборки.'
        ];
        const tEl = document.getElementById('type-target');
        let pi = 0, ci = 0, del = false;
        (function typeLoop() {
            const phrase = phrases[pi];
            ci += del ? -1 : 1;
            tEl.textContent = phrase.slice(0, ci);
            let pause = del ? 35 : 75;
            if (!del && ci === phrase.length) { del = true; pause = 1800; }
            else if (del && ci === 0) { del = false; pi = (pi + 1) % phrases.length; pause = 400; }
            setTimeout(typeLoop, pause);
        })();

        /* ---- терминал ---- */
        const term = document.getElementById('term');
        const lines = [
            '$ forge --new "Крутая игра"',
            'ИИ генерирует архитектуру проекта...',
            '✔ GDScript: 140 модулей написано',
            '✔ Балансировка уровней завершена',
            '✔ Тесты пройдены: 128/128',
            'Игра готова 🚀'
        ];
        let li = 0, done = false;
        const io = new IntersectionObserver(e => {
            if (e[0].isIntersecting && !done) { done = true; playTerm(); }
        }, { threshold: .4 });
        io.observe(term);
        function playTerm() {
            if (li >= lines.length) return;
            const d = document.createElement('div');
            d.className = li === 0 ? 'cmd' : (li === lines.length - 1 ? 'ok' : '');
            d.textContent = lines[li];
            term.appendChild(d);
            li++;
            setTimeout(playTerm, li === 1 ? 900 : 750);
        }

        /* ---- появление при скролле ---- */
        const ro = new IntersectionObserver(es => es.forEach(e => {
            if (e.isIntersecting) { e.target.classList.add('on'); ro.unobserve(e.target); }
        }), { threshold: .12 });
        document.querySelectorAll('.reveal').forEach(el => ro.observe(el));

        /* ---- мобильное меню ---- */
        const burger = document.getElementById('burger'), mmenu = document.getElementById('mmenu');
        burger.addEventListener('click', () => {
            burger.classList.toggle('open');
            mmenu.classList.toggle('show');
        });
        mmenu.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
            burger.classList.remove('open'); mmenu.classList.remove('show');
        }));

        /* ---- показать контакт ---- */
        const rb = document.getElementById('reveal-btn'), cr = document.getElementById('contact-reveal');
        rb.addEventListener('click', () => {
            rb.style.display = 'none';
            cr.classList.add('show');
        });

        /* ---- Inferno Mode: 5 кликов по логотипу ---- */
        const logo = document.getElementById('logo');
        let clicks = 0, timer = null;
        const toast = document.getElementById('toast');
        function showToast(msg) {
            toast.textContent = msg;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2200);
        }
        logo.addEventListener('click', () => {
            clicks++;
            clearTimeout(timer);
            timer = setTimeout(() => clicks = 0, 2500);
            if (clicks >= 5) {
                clicks = 0;
                document.body.classList.toggle('inferno');
                showToast(document.body.classList.contains('inferno')
                    ? '🔥 Inferno Mode активирован!' : '❄️ Обычный режим возвращён');
            }
        });
    </script>
</body>
</html>
