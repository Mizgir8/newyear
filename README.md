<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>Новогодний пожелатор</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Segoe UI', 'Arial', system-ui, -apple-system, sans-serif;
            background: linear-gradient(145deg, #0b2b4f 0%, #1b4f7a 40%, #5b9bc0 80%, #c6e9ff 100%);
            position: relative;
            overflow-x: hidden;
            padding: 16px;
        }

        /* Падающий снег */
        #snow-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .snowflake {
            position: absolute;
            top: -10px;
            background: white;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255, 255, 255, 0.8);
            animation: fall linear infinite;
            will-change: transform;
        }

        @keyframes fall {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 0.9;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0.2;
            }
        }

        /* Конфетти-слой */
        #confetti-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
            overflow: hidden;
        }

        .confetti-piece {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #f7d44a;
            opacity: 0;
            border-radius: 2px;
            animation: confettiFly 1.8s ease-out forwards;
            transform-origin: center;
        }

        @keyframes confettiFly {
            0% {
                opacity: 1;
                transform: translate(0, 0) rotate(0deg) scale(1);
            }
            100% {
                opacity: 0;
                transform: translate(var(--tx), var(--ty)) rotate(720deg) scale(0.6);
            }
        }

        /* Основная карточка */
        .wisher {
            position: relative;
            z-index: 10;
            width: 100%;
            max-width: 640px;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border-radius: 48px;
            padding: 32px 24px 28px;
            box-shadow: 
                0 30px 50px rgba(0, 20, 40, 0.5),
                0 0 0 1px rgba(255, 255, 255, 0.7) inset,
                0 0 30px rgba(200, 230, 255, 0.8);
            border: 1px solid rgba(255, 255, 255, 0.9);
            transition: box-shadow 0.3s ease, transform 0.3s ease;
            animation: floatIn 0.9s cubic-bezier(0.16, 1, 0.3, 1);
        }

        @keyframes floatIn {
            0% {
                opacity: 0;
                transform: translateY(30px) scale(0.96);
            }
            100% {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .wisher:hover {
            box-shadow: 
                0 35px 60px rgba(0, 20, 40, 0.6),
                0 0 0 1px rgba(255, 255, 255, 0.9) inset,
                0 0 40px rgba(180, 220, 255, 1);
        }

        h1 {
            text-align: center;
font-size: clamp(1.8rem, 7vw, 2.8rem);
            font-weight: 800;
            letter-spacing: 0.5px;
            color: #0a2a44;
            text-shadow: 0 3px 10px rgba(255, 255, 255, 0.9), 0 0 20px rgba(255, 240, 150, 0.7);
            margin-bottom: 28px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        h1 span {
            font-size: 2.2rem;
            filter: drop-shadow(0 0 6px #ffd966);
        }

        /* Карточка пожелания */
        .wish-card {
            background: linear-gradient(135deg, #ffffff 0%, #e6f2ff 100%);
            border-radius: 36px;
            padding: 32px 20px;
            margin-bottom: 28px;
            box-shadow: 
                0 12px 25px rgba(0, 30, 60, 0.2),
                0 0 0 2px rgba(255, 255, 255, 0.8) inset,
                0 0 30px rgba(190, 225, 255, 0.9);
            border: 1px solid rgba(255, 255, 255, 0.9);
            transition: all 0.2s ease;
            min-height: 200px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .wish-card::before {
            content: "❄️";
            position: absolute;
            top: -10px;
            left: 10px;
            font-size: 3rem;
            opacity: 0.15;
            transform: rotate(-15deg);
            pointer-events: none;
        }

        .wish-card::after {
            content: "🎄";
            position: absolute;
            bottom: -15px;
            right: 5px;
            font-size: 4rem;
            opacity: 0.12;
            transform: rotate(10deg);
            pointer-events: none;
        }

        #wishText {
            font-size: clamp(1.3rem, 5vw, 1.8rem);
            font-weight: 600;
            line-height: 1.5;
            color: #103a5e;
            text-shadow: 0 1px 2px white;
            transition: opacity 0.25s ease, transform 0.25s ease;
            padding: 8px 10px;
            word-break: break-word;
            position: relative;
            z-index: 2;
            max-width: 100%;
        }

        .fade-out {
            opacity: 0;
            transform: scale(0.96);
        }

        .fade-in {
            animation: wishAppear 0.4s cubic-bezier(0.2, 0.9, 0.3, 1.2) forwards;
        }

        @keyframes wishAppear {
            0% {
                opacity: 0;
                transform: scale(0.92) translateY(8px);
            }
            100% {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        /* Кнопки */
        .buttons {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 16px;
        }

        .btn {
            border: none;
            background: linear-gradient(145deg, #f5fbff, #d4eaff);
            color: #0c3b60;
            font-weight: 700;
            font-size: clamp(1rem, 4vw, 1.2rem);
            padding: 16px 30px;
            border-radius: 50px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 
                0 10px 20px rgba(0, 30, 60, 0.3),
                0 0 0 2px rgba(255, 255, 255, 0.8) inset,
                0 0 15px rgba(180, 220, 255, 0.8);
            transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.3s ease;
            letter-spacing: 0.3px;
            flex: 1 1 auto;
            min-width: 180px;
            border: 1px solid rgba(255, 255, 255, 0.9);
            -webkit-tap-highlight-color: transparent;
        }

        .btn:hover {
            background: linear-gradient(145deg, #ffffff, #c6e2ff);
            box-shadow: 
                0 14px 25px rgba(0, 40, 80, 0.4), 0 0 0 2px rgba(255, 255, 255, 0.9) inset,
                0 0 25px #b8dfff;
            transform: translateY(-2px);
        }

        .btn:active {
            transform: translateY(2px) scale(0.98);
            box-shadow: 
                0 5px 12px rgba(0, 30, 60, 0.4),
                0 0 0 2px rgba(255, 255, 255, 0.8) inset,
                0 0 15px #aad0ff;
        }

        .btn-copy {
            background: linear-gradient(145deg, #fff6e0, #ffe8b5);
            color: #5e3f0c;
            box-shadow: 
                0 10px 20px rgba(180, 120, 0, 0.25),
                0 0 0 2px rgba(255, 255, 240, 0.9) inset,
                0 0 15px #ffe28a;
        }

        .btn-copy:hover {
            background: linear-gradient(145deg, #fff9ed, #ffd966);
            box-shadow: 
                0 14px 25px rgba(180, 120, 0, 0.35),
                0 0 0 2px rgba(255, 255, 240, 0.9) inset,
                0 0 30px #ffdb7c;
        }

        .btn-icon {
            font-size: 1.4rem;
            line-height: 1;
        }

        /* Уведомление о копировании */
        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(10, 40, 65, 0.9);
            backdrop-filter: blur(8px);
            color: #f0f9ff;
            padding: 12px 26px;
            border-radius: 40px;
            font-weight: 500;
            font-size: 1rem;
            box-shadow: 0 15px 25px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(255, 255, 255, 0.2) inset;
            border: 1px solid rgba(255, 255, 255, 0.3);
            z-index: 1000;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.3s ease, visibility 0.3s ease, transform 0.2s ease;
            white-space: nowrap;
            pointer-events: none;
            letter-spacing: 0.3px;
        }

        .toast.show {
            opacity: 1;
            visibility: visible;
            transform: translateX(-50%) translateY(0);
        }

        /* Адаптив для маленьких экранов */
        @media (max-width: 500px) {
            .wisher {
                padding: 24px 16px 22px;
                border-radius: 36px;
            }

            .wish-card {
                padding: 26px 14px;
                min-height: 180px;
                border-radius: 28px;
            }

            .btn {
                padding: 14px 18px;
                min-width: 140px;
                font-size: 1rem;
                gap: 8px;
            }

            .btn-icon {
                font-size: 1.2rem;
            }

            .toast {
                padding: 10px 18px;
                font-size: 0.9rem;
                bottom: 20px;
            }
        }

        /* Уважаем настройки пользователя */
        @media (prefers-reduced-motion: reduce) {
            .snowflake,
            .confetti-piece,
            .btn,
            .wisher {
                animation-duration: 0.01ms !important;
                transition-duration: 0.01ms !important;
            }
        }
    </style>
</head>
<body>

    <!-- Падающий снег -->
    <div id="snow-container"></div>
    <!-- Слой для конфетти -->
    <div id="confetti-container"></div>

    <!-- Основной блок -->
    <main class="wisher">
        <h1>
            <span>🎄</span> Новогодний пожелатор <span>❄️</span>
        </h1>

        <div class="wish-card">
            <div id="wishText">Нажми на кнопку — получи праздничное пожелание!</div>
        </div>

        <div class="buttons">
            <button class="btn" id="generateBtn">
                <span class="btn-icon">🎲</span> Случайное пожелание
            </button>
            <button class="btn btn-copy" id="copyBtn">
                <span class="btn-icon">📋</span> Скопировать
            </button>
        </div>
    </main>

    <!-- Всплывающее уведомление -->
    <div id="toast" class="toast">✨ Пожелание скопировано!</div>

    <script>
	(function() {
            // Расширенный список пожеланий (23 фразы)
            const WISHES = [
                "Да чтоб ты счастлив был!",
                "Пусть сияют глаза и пылает сердце!",
                "Не налегай на оливье - влезешь в новое платьЕ!",
                "Держитесь люди, скоро лето!",
                "Интересных событий и увлекательного чтения!",
                "Подружись с соседями, тебе ещё с ними жить!",
                "Острого зрения, тонкого юмора и крепкого здоровья!",
                "Пусть сбудется то, что ты загадаешь под бой курантов.",
                "Здоровья — крепкого, как январский мороз.",
                "Тепла в доме и уюта в сердце.",
                "Новых дорог, которые ведут к хорошему.",
                "Денег — в достатке, забот — в меру.",
                "Любви — взаимной и без условий.",
                "Друзей рядом, когда трудно и когда весело.",
                "Сил на всё, что ты задумал.",
                "Мира — в семье, в стране, в душе.",
                "Радости от простых вещей: снега, чая, смеха.",
                "Удачи в мелочах — из них складывается год.",
                "Чтобы работа приносила гордость, а не усталость.",
                "Путешествий — хотя бы одно, но запоминающееся.",
                "Хороших новостей больше, чем плохих.",
                "Времени на себя — без чувства вины.",
                "Чтобы близкие были здоровы и рядом.",
                "Смелости начать то, что давно откладывал.",
                "Терпения там, где его не хватает.",
                "Сюрпризов — приятных и вовремя."
            ];

            // DOM-элементы
            const wishTextEl = document.getElementById('wishText');
            const generateBtn = document.getElementById('generateBtn');
            const copyBtn = document.getElementById('copyBtn');
            const toastEl = document.getElementById('toast');
            const snowContainer = document.getElementById('snow-container');
            const confettiContainer = document.getElementById('confetti-container');

            // Переменные состояния
            let currentWish = null;
            let lastWishIndex = -1;
            let toastTimeout = null;
            let isAnimating = false;

            // ========== 1. ГЕНЕРАЦИЯ СНЕГА ==========
            function createSnow() {
                const snowflakeCount = window.innerWidth < 600 ? 60 : 120;
                for (let i = 0; i < snowflakeCount; i++) {
                    const snowflake = document.createElement('div');
                    snowflake.classList.add('snowflake');

                    const size = Math.random() * 8 + 2;
                    const left = Math.random() * 100;
                    const animationDuration = Math.random() * 8 + 6;
                    const animationDelay = Math.random() * 5;
                    const opacity = Math.random() * 0.5 + 0.3;

                    snowflake.style.width = size + 'px';
                    snowflake.style.height = size + 'px';
                    snowflake.style.left = left + '%';
                    snowflake.style.opacity = opacity;
                    snowflake.style.animationDuration = animationDuration + 's';
                    snowflake.style.animationDelay = animationDelay + 's';
                    snowflake.style.background = `radial-gradient(circle, #fff, #e0f0ff)`;

                    snowContainer.appendChild(snowflake);
                }
            }

            // ========== 2. КОНФЕТТИ ==========
            function launchConfetti(count = 45) {
                const colors = ['#f7d44a', '#ff6b6b', '#4ecdc4', '#ffe66d', '#a8e6cf', '#ff9f1c', '#b5e2ff', '#ffffff'];
                const container = confettiContainer;

                for (let i = 0; i < count; i++) {
                    const piece = document.createElement('div');
                    piece.classList.add('confetti-piece');

                    const size = Math.random() * 10 + 6;
					const left = Math.random() * 100;
                    const top = Math.random() * 20 + 5;

                    const angle = Math.random() * Math.PI * 2;
                    const distance = Math.random() * 200 + 80;
                    const tx = Math.cos(angle) * distance;
                    const ty = Math.sin(angle) * distance;

                    piece.style.left = left + '%';
                    piece.style.top = top + '%';
                    piece.style.width = size + 'px';
                    piece.style.height = size + 'px';
                    piece.style.background = colors[Math.floor(Math.random() * colors.length)];
                    piece.style.setProperty('--tx', tx + 'px');
                    piece.style.setProperty('--ty', ty + 'px');
                    piece.style.animationDuration = (Math.random() * 0.8 + 1.2) + 's';
                    piece.style.animationDelay = (Math.random() * 0.3) + 's';
                    piece.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';

                    container.appendChild(piece);

                    piece.addEventListener('animationend', () => {
                        if (piece.parentNode) piece.remove();
                    });
                }
            }

            // ========== 3. ВЫБОР СЛУЧАЙНОГО ПОЖЕЛАНИЯ (без повторов подряд) ==========
            function getRandomWishIndex() {
                const total = WISHES.length;
                if (total === 1) return 0;

                let newIndex;
                do {
                    newIndex = Math.floor(Math.random() * total);
                } while (newIndex === lastWishIndex);

                return newIndex;
            }

            // ========== 4. ОБНОВЛЕНИЕ ПОЖЕЛАНИЯ С АНИМАЦИЕЙ ==========
            function updateWish() {
                if (isAnimating) return;
                isAnimating = true;

                const newIndex = getRandomWishIndex();
                const newWish = WISHES[newIndex];

                wishTextEl.classList.add('fade-out');

                setTimeout(() => {
                    wishTextEl.textContent = newWish;
                    currentWish = newWish;
                    lastWishIndex = newIndex;

                    wishTextEl.classList.remove('fade-out');
                    wishTextEl.classList.add('fade-in');

                    launchConfetti(45);

                    setTimeout(() => {
                        wishTextEl.classList.remove('fade-in');
                        isAnimating = false;
                    }, 400);
                }, 200);
            }

            // ========== 5. КОПИРОВАНИЕ ПОЖЕЛАНИЯ ==========
            function copyWish() {
                if (!currentWish) {
                    showToast('👆 Сначала выбери пожелание!');
                    return;
                }

                if (navigator.clipboard && window.isSecureContext) {
                    navigator.clipboard.writeText(currentWish)
                        .then(() => showToast('✨ Пожелание скопировано!'))
                        .catch(() => fallbackCopy(currentWish));
                } else {
                    fallbackCopy(currentWish);
                }
            }

            function fallbackCopy(text) {
                try {
                    const textArea = document.createElement('textarea');
                    textArea.value = text;
                    textArea.style.position = 'fixed';
                    textArea.style.left = '-9999px';
                    textArea.style.top = '0';
                    document.body.appendChild(textArea);
                    textArea.focus();
                    textArea.select();
                    const success = document.execCommand('copy');
                    document.body.removeChild(textArea);

                    if (success) {
                        showToast('✨ Пожелание скопировано!');
                    } else {
					showToast('❌ Не удалось скопировать');
                    }
                } catch (err) {
                    showToast('❌ Ошибка копирования');
                }
            }

            // ========== 6. ПОКАЗ УВЕДОМЛЕНИЯ ==========
            function showToast(message) {
                toastEl.textContent = message;
                toastEl.classList.add('show');

                if (toastTimeout) {
                    clearTimeout(toastTimeout);
                }
                toastTimeout = setTimeout(() => {
                    toastEl.classList.remove('show');
                    toastTimeout = null;
                }, 2000);
            }

            // ========== 7. ИНИЦИАЛИЗАЦИЯ ==========
            function init() {
                createSnow();

                const initialIndex = Math.floor(Math.random() * WISHES.length);
                wishTextEl.textContent = WISHES[initialIndex];
                currentWish = WISHES[initialIndex];
                lastWishIndex = initialIndex;

                generateBtn.addEventListener('click', () => {
                    updateWish();
                });

                copyBtn.addEventListener('click', () => {
                    copyWish();
                });

                setTimeout(() => {
                    launchConfetti(25);
                }, 400);
            }

            if (document.readyState === 'loading') {
                document.addEventListener('DOMContentLoaded', init);
            } else {
                init();
            }
        })();
    </script>
</body>
</html>
