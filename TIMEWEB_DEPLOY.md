# 🚀 Деплой на TimeWeb - Пошаговая инструкция

## 📋 Подготовка к деплою

### 1. Создание архива проекта
```bash
# Создайте архив со всеми файлами проекта
# Исключите node_modules и .next
```

### 2. Файлы для загрузки на TimeWeb:
```
test-certificate-system/
├── .next/                    # Собранный проект
├── app/                      # Исходный код
├── prisma/                   # Схема базы данных
├── types/                    # TypeScript типы
├── package.json              # Зависимости
├── next.config.js           # Конфигурация Next.js
├── tailwind.config.js       # Конфигурация Tailwind
├── tsconfig.json            # Конфигурация TypeScript
├── postcss.config.js        # Конфигурация PostCSS
├── ecosystem.config.js       # Конфигурация PM2
├── .gitignore               # Исключения Git
├── README.md                # Документация
└── logs/                    # Папка для логов
```

## 🌐 Настройка на TimeWeb

### 1. Создание сайта
1. Войдите в панель управления TimeWeb
2. Перейдите в раздел "Сайты"
3. Нажмите "Создать сайт"
4. Выберите тип "Node.js"
5. Укажите ваш домен (например: testcert.kz)

### 2. Настройка домена
- Укажите ваш домен
- Настройте SSL сертификат
- Настройте редирект с www на основную версию

### 3. Загрузка файлов
1. Подключитесь к серверу через FTP/SFTP
2. Загрузите все файлы проекта в корневую папку сайта
3. Убедитесь, что структура папок сохранена

### 4. Настройка переменных окружения
Создайте файл `.env.local` на сервере:
```env
# База данных (получите данные в панели TimeWeb)
DATABASE_URL="mysql://username:password@host:port/database"

# NextAuth
NEXTAUTH_SECRET="your-super-secret-key-here"
NEXTAUTH_URL="https://your-domain.com"

# Другие настройки
NODE_ENV="production"
```

### 5. Настройка базы данных
1. Создайте MySQL базу данных в панели TimeWeb
2. Запишите данные для подключения
3. Обновите DATABASE_URL в .env.local

## 🔧 Установка на сервере

### 1. Подключение к серверу
```bash
# Подключение через SSH
ssh username@your-server.com

# Переход в папку проекта
cd /path/to/your/project
```

### 2. Установка зависимостей
```bash
# Установка зависимостей
npm install --production

# Генерация Prisma клиента
npx prisma generate

# Применение миграций базы данных
npx prisma migrate deploy
```

### 3. Настройка PM2
```bash
# Установка PM2 глобально
npm install -g pm2

# Запуск приложения через PM2
pm2 start ecosystem.config.js

# Сохранение конфигурации
pm2 save

# Настройка автозапуска
pm2 startup
```

### 4. Настройка Nginx (если требуется)
Создайте файл `/etc/nginx/sites-available/testcert`:
```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Активируйте конфигурацию:
```bash
ln -s /etc/nginx/sites-available/testcert /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

## ✅ Проверка работоспособности

### 1. Проверка сайта
- Откройте ваш домен в браузере
- Проверьте все основные страницы
- Убедитесь, что стили загружаются корректно

### 2. Проверка функциональности
- Тест регистрации и входа
- Тест создания и прохождения тестов
- Проверка генерации сертификатов

### 3. Проверка производительности
```bash
# Мониторинг процессов
pm2 monit

# Просмотр логов
pm2 logs testcert

# Статистика использования ресурсов
pm2 show testcert
```

## 🔄 Обновление сайта

### 1. Загрузка обновлений
```bash
# Остановка приложения
pm2 stop testcert

# Загрузка новых файлов через FTP/SFTP

# Установка новых зависимостей
npm install

# Сборка проекта
npm run build

# Запуск приложения
pm2 start testcert
```

### 2. Откат изменений
```bash
# Остановка приложения
pm2 stop testcert

# Восстановление предыдущей версии
# (загрузите предыдущие файлы)

# Перезапуск
pm2 start testcert
```

## 📊 Мониторинг и поддержка

### 1. Логи
```bash
# Просмотр логов приложения
pm2 logs testcert

# Просмотр логов Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

### 2. Мониторинг ресурсов
```bash
# Использование CPU и памяти
htop

# Использование диска
df -h

# Сетевые соединения
netstat -tulpn
```

### 3. Резервное копирование
```bash
# Создание бэкапа базы данных
mysqldump -u username -p database_name > backup.sql

# Создание бэкапа файлов
tar -czf backup.tar.gz /path/to/your/project
```

## 🔐 Безопасность

### 1. Настройка файрвола
```bash
# Открытие только необходимых портов
ufw allow 22    # SSH
ufw allow 80    # HTTP
ufw allow 443   # HTTPS
ufw enable
```

### 2. Обновление системы
```bash
# Обновление пакетов
apt update && apt upgrade

# Обновление Node.js
nvm install node
nvm use node
```

### 3. SSL сертификат
```bash
# Установка Certbot
apt install certbot python3-certbot-nginx

# Получение SSL сертификата
certbot --nginx -d your-domain.com -d www.your-domain.com
```

## 🆘 Полезные команды

```bash
# Перезапуск приложения
pm2 restart testcert

# Перезагрузка Nginx
systemctl reload nginx

# Проверка статуса сервисов
systemctl status nginx
pm2 status

# Очистка кэша
npm run build
pm2 restart testcert
```

## 📞 Контакты поддержки

При возникновении проблем:
- **TimeWeb поддержка**: support@timeweb.ru
- **Техническая поддержка проекта**: support@testcert.kz
- **Telegram**: @testcert_support

## 🎯 Чек-лист деплоя

- [ ] Создан сайт в панели TimeWeb
- [ ] Настроен домен и SSL
- [ ] Загружены все файлы проекта
- [ ] Создан файл .env.local с правильными данными
- [ ] Создана база данных MySQL
- [ ] Установлены зависимости (npm install)
- [ ] Сгенерирован Prisma клиент (npx prisma generate)
- [ ] Применены миграции (npx prisma migrate deploy)
- [ ] Установлен и настроен PM2
- [ ] Настроен Nginx (если требуется)
- [ ] Протестированы все функции сайта
- [ ] Настроено резервное копирование
- [ ] Настроена безопасность

После выполнения всех пунктов ваш сайт будет полностью готов к работе! 🚀 