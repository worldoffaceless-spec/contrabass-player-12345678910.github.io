<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Контрабас Плэер 12345678910</title>
    <style>
        :root {
            --primary-color: #2c1e1e; /* Цвет темного дерева */
            --accent-color: #d4af37; /* Золотой */
            --text-color: #f4f4f4;
            --bg-color: #1a1a1a;
        }

        body {
            font-family: 'Georgia', serif;
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        header {
            background-color: var(--primary-color);
            padding: 2rem;
            text-align: center;
            border-bottom: 3px solid var(--accent-color);
        }

        h1 {
            margin: 0;
            font-size: 2.5rem;
            letter-spacing: 2px;
            color: var(--accent-color);
        }

        .subtitle {
            font-style: italic;
            opacity: 0.8;
            margin-top: 10px;
        }

        nav {
            display: flex;
            justify-content: center;
            background: #111;
            padding: 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-color);
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
        }

        .hero {
            text-align: center;
            padding: 50px 20px;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1518609878373-06d740f60d8b?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            border-radius: 8px;
            margin-bottom: 30px;
        }

        .section {
            margin-bottom: 40px;
            background: #252525;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        h2 {
            color: var(--accent-color);
            border-left: 4px solid var(--accent-color);
            padding-left: 10px;
        }

        .tips-list li {
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            background-color: var(--primary-color);
            margin-top: 40px;
            font-size: 0.9rem;
        }

        /* Адаптивность для мобильных */
        @media (max-width: 600px) {
            h1 { font-size: 1.8rem; }
            nav { flex-direction: column; text-align: center; }
            nav a { margin: 5px 0; }
        }
    </style>
</head>
<body>

<header>
    <h1>Контрабас Плэер 12345678910</h1>
    <div class="subtitle">Искусство низких частот</div>
</header>

<nav>
    <a href="#about">Об инструменте</a>
    <a href="#technique">Техника игры</a>
    <a href="#repertoire">Репертуар</a>
    <a href="#contact">Контакты</a>
</nav>

<div class="container">
    <div class="hero">
        <h2>Добро пожаловать в мир контрабаса</h2>
        <p>От джазовых импровизаций до симфонических глубин.</p>
    </div>

    <section id="about" class="section">
        <h2>Почему контрабас?</h2>
        <p>Контрабас — это фундамент любого оркестра. Будучи музыкантом, понимающим гармонию (как пианист) и дыхание фразы (как вокалист), вы оцените уникальную роль этого инструмента. Он соединяет ритмическую пульсацию с мелодической выразительностью.</p>
    </section>

    <section id="technique" class="section">
        <h2>Основы техники</h2>
        <ul class="tips-list">
            <li><strong>Постановка рук:</strong> Расслабленное плечо и уверенный хват грифа.</li>
            <li><strong>Pizzicato (Пиццикато):</strong> Щипок должен быть глубоким, используйте подушечку пальца, а не ноготь.</li>
            <li><strong>Arco (Смычок):</strong> Контроль веса смычка и скорости ведения для создания ровного тона.</li>
            <li><strong>Интонация:</strong> На безладовом инструменте слух — ваш главный ориентир.</li>
        </ul>
    </section>

    <section id="repertoire" class="section">
        <h2>Что играть?</h2>
        <p>Для начала рекомендуем обратить внимание на сюиты Баха (транскрипции), этноды Купера и стандарты джазовой классики.</p>
    </section>

    <section id="contact" class="section">
        <h2>Связь с нами</h2>
        <p>Есть вопросы по аппликатуре или выбору струн? Пишите нам!</p>
        <p>Email: player@contrabass12345678910.com</p>
    </section>
</div>

<footer>
    &copy; 2026 Контрабас Плэер 12345678910. Все права защищены.
</footer>

</body>
</html># contrabass-player-12345678910.github.io