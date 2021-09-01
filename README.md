# QurreHub-Dashboard

> Продвинутый Discord бот для Qurre сообщества с веб-дашбордом

[![Discord.js](https://img.shields.io/badge/discord.js-v13.x-blue.svg)](https://discord.js.org)
[![Node.js](https://img.shields.io/badge/node.js-16.x-green.svg)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 О проекте

Продвинутый Discord бот для Qurre сообщества с веб-дашбордом

Разработан в **2021 году** с использованием современных технологий Discord.js. Этот бот был создан для решения конкретных задач и прошел проверку временем на реальных серверах.

## ✨ Основные возможности

📊 Веб-дашборд для управления сервером
👥 Система уровней и опыта
🎫 Модуль тикет-системы
📝 Расширенное логирование действий
⚙️ Гибкая система настроек через веб-панель
🔐 OAuth авторизация через Discord

## 🛠 Технологии

- **Discord.js 13, Express, MongoDB, Passport**
- **База данных:** MongoDB (Mongoose)
- **Архитектура:** Модульная с веб-дашбордом

## 📦 Установка

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/uwu-loli/qurrehub-dashboard.git
cd qurrehub-dashboard

# 2. Установите зависимости
npm install

# 3. Создайте .env файл (см. .env.example)
cp .env.example .env
nano .env

# 4. Запустите бота
npm start
```

## ⚙️ Настройка

1. Настройте MongoDB:
   ```env
   MONGODB_URI=mongodb://localhost:27017/qurrebot
   ```

2. Настройте Discord OAuth приложение:
   - Перейдите в https://discord.com/developers/applications
   - Добавьте redirect URI: `http://localhost:3000/callback`

3. Конфигурация бота:
   ```env
   DISCORD_TOKEN=ваш_токен_бота
   CLIENT_ID=id_приложения
   CLIENT_SECRET=секрет_приложения
   SESSION_SECRET=случайная_строка
   ```

4. Запустите веб-дашборд:
   ```bash
   npm run dashboard
   ```

## 🚀 Запуск

### Режим разработки
```bash
npm run dev
```

### Production режим
```bash
npm start
```

### С PM2 (рекомендуется для продакшена)
```bash
pm2 start ecosystem.config.js
pm2 save
```

## 📝 Команды

См. полный список команд в файле `COMMANDS.md` или используйте команду `!help` в Discord.

## 🔧 Конфигурация

Основные настройки находятся в:
- `.env` - токены и ключи API
- `config.json` - параметры бота
- `config/` - дополнительные конфигурации модулей

## 🐛 Известные проблемы

- Бот разработан для Discord.js 13.x, может требовать обновления для новых версий
- Некоторые зависимости могут быть устаревшими - обновите их осторожно

## 📚 Полезные ссылки

- [Discord.js Documentation](https://discord.js.org)
- [Discord Developer Portal](https://discord.com/developers)
- [MongoDB Documentation](https://docs.mongodb.com) (если используется)

## 🤝 Автор

**uwu-loli**
- GitHub: [@uwu-loli](https://github.com/uwu-loli)
- Discord: uwu-loli

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл [LICENSE](LICENSE) для деталей.

## ⚠️ Disclaimer

Это архивный проект 2021 года, предоставляется "как есть" без гарантий. Используйте на свой риск.

---

**Сделано с ❤️ для Discord сообщества**

*Если проект был полезен - поставьте ⭐ на GitHub!*
