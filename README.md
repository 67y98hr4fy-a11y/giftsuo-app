# giftsuo-app
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GiftsUo App</title>
    <!-- Подключаем официальный скрипт Telegram Web App -->
    <script src="https://telegram.org"></script>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1c1c1e;
            color: #ffffff;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 90vh;
        }
        .container {
            text-align: center;
            background: #2c2c2e;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.3);
            width: 90%;
            max-width: 400px;
        }
        h1 { color: #3498db; margin-bottom: 5px; }
        .user-name { font-weight: bold; color: #f1c40f; }
        .gift-box {
            font-size: 80px;
            margin: 30px 0;
            cursor: pointer;
            transition: transform 0.3s;
        }
        .gift-box:hover { transform: scale(1.1); }
        .btn {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 10px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
        }
        .btn:disabled { background-color: #7f8c8d; }
        #result { margin-top: 20px; font-size: 18px; color: #2ecc71; font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <h1>GiftsUo 🎁</h1>
    <p>Игрок: <span id="username" class="user-name">Загрузка...</span></p>
    
    <div id="gift" class="gift-box">🎁</div>
    
    <button id="action-btn" class="btn" onclick="openGift()">Испытать удачу</button>
    <div id="result"></div>
</div>

<script>
    // Инициализация Telegram WebApp
    const tg = window.Telegram.WebApp;
    tg.expand(); // Расширяем окно на весь экран смартфона

    // Получаем данные пользователя из Telegram
    const user = tg.initDataUnsafe?.user;
    if (user) {
        document.getElementById('username').innerText = user.first_name + (user.last_name ? ' ' + user.last_name : '');
    } else {
        document.getElementById('username').innerText = "Гость";
    }

    // Логика «Битвы/Открытия подарка»
    function openGift() {
        const giftElement = document.getElementById('gift');
        const resultElement = document.getElementById('result');
        const btn = document.getElementById('action-btn');

        // Список возможных призов
        const prizes = [
            "🏆 +100 Очков рейтинга!",
            "🎫 Билет на супер-турнир!",
            "🪙 500 монет GiftsUo",
            "💥 Модификатор урона х2",
            "😢 Повезет в следующий раз!"
        ];

        // Анимация вращения коробки
        giftElement.style.transform = "rotate(15deg)";
        btn.disabled = true;

        setTimeout(() => {
            giftElement.style.transform = "rotate(-15deg)";
        }, 150);

        setTimeout(() => {
            giftElement.style.transform = "scale(1.2)";
            giftElement.innerText = "📦";
            
            // Выбираем случайный приз
            const randomPrize = prizes[Math.floor(Math.random() * prizes.length)];
            resultElement.innerText = randomPrize;
            
            // Кнопка закрытия приложения внутри интерфейса Telegram
            tg.MainButton.setText("Закрыть игру").show().onClick(() => {
                tg.close();
            });
        }, 400);
    }
</script>
</body>
</html>
