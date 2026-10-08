# CPPK WebApp — Интерфейс оформления обращений

Фронтенд-модуль для Telegram-бота техподдержки, реализованный на базе Telegram WebApp API.

## Функционал
* Адаптивная форма создания заявки под мобильные и десктопные клиенты Telegram.
* Валидация введённых данных перед отправкой.
* Передача сформированного объекта обращения обратно в чат-бот через Telegram WebApp SDK (`Telegram.WebApp.sendData`).

## Стек технологий
* HTML5, CSS3
* Vanilla JavaScript
* Telegram WebApp API
* Векторная графика (SVG)

## Использование
Размещается на статическом хостинге (например, GitHub Pages) и подключается в основном боте через `InlineKeyboardButton(web_app=WebAppInfo(url=...))` или `MenuButtonWebApp`.

