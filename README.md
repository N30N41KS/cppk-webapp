# CPPK WebApp

Фронтенд-форма для Telegram-бота [CPPK-BOT](https://github.com/N30N41KS/CPPK-BOT) на базе Telegram WebApp API.

Размещается на GitHub Pages: `https://n30n41ks.github.io/cppk-webapp/index.html?v=4`.

## Возможности
- Фирменное оформление под каждую ветку (цвет, контрастный текст, иконка линии, шапка, фокус полей и полоса на поезде) плюс лента быстрого фильтра по линиям.
- Переключение между категориями МЦД (ЦППК) и Метро/МЦК (Дептранс).
- Актуальный список из 447 станций (включая линии 16 Троицкую и 17 Рублёво-Архангельскую, без закрытого монорельса 13).
- Поиск станции с автодополнением и иконками линий.
- Сброс выбранной станции при ручном редактировании поля, чтобы не ушла старая станция.
- Блокировка вкладок и полей на время анимации отправки, снимок payload перед запуском таймера.
- Проверка лимита `Telegram.WebApp.sendData()` (4096 байт), счётчик символов и `maxlength`.
- Безопасный fallback для `Telegram.WebApp` / `HapticFeedback` (страница не падает вне Telegram) и для отсутствующих иконок линий.

## Стек
- HTML5, CSS3, Vanilla JS
- Telegram WebApp API
- SVG

## Подключение к боту
`Telegram.WebApp.sendData()` работает **только** при открытии WebApp через `ReplyKeyboardMarkup` (`KeyboardButton(text="...", web_app=WebAppInfo(url=...))`).

При открытии через `InlineKeyboardButton` или `MenuButtonWebApp` Telegram не отправляет данные в `web_app_data`.
