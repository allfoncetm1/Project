# 🚀 Инструкции по деплою на TimeWeb

## Подготовка проекта

### 1. Сборка проекта
```bash
# Установка зависимостей
npm install

# Сборка проекта
npm run build

# Проверка сборки
npm start
```

### 2. Подготовка файлов для загрузки
Создайте архив со следующими файлами и папками:
```
test-certificate-system/
├── .next/                    # Папка со сборкой
├── app/                      # Исходный код
├── components/               # Компоненты
├── lib/                      # Утилиты
├── public/                   # Статические файлы
├── package.json              # Зависимости
├── next.config.js           # Конфигурация Next.js
├── tailwind.config.js       # Конфигурация Tailwind
├── tsconfig.json            # Конфигурация TypeScript
└── README.md                # Документация
```

## Настройка на TimeWeb

### 1. Создание сайта
1. Войдите в панель управления TimeWeb
2. Перейдите в раздел "Сайты"
3. Нажмите "Создать сайт"
4. Выберите тип "Node.js"

### 2. Настройка домена
- Укажите ваш домен (например: testcert.kz)
- Настройте SSL сертификат
- Настройте редирект с www на основную версию

### 3. Загрузка файлов
1. Подключитесь к серверу через FTP/SFTP
2. Загрузите все файлы проекта в корневую папку сайта
3. Убедитесь, что структура папок сохранена

### 4. Настройка переменных окружения
Создайте файл `.env.local` на сервере:
```env
# База данных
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

### 6. Установка зависимостей на сервере
```bash
# Подключение к серверу через SSH
ssh username@your-server.com

# Переход в папку проекта
cd /path/to/your/project

# Установка зависимостей
npm install --production

# Генерация схемы базы данных
npx prisma generate

# Применение миграций
npx prisma migrate deploy
```

### 7. Настройка PM2 (Process Manager)
```bash
# Установка PM2
npm install -g pm2

# Создание конфигурации PM2
pm2 init

# Настройка ecosystem.config.js
module.exports = {
  apps: [{
    name: 'testcert',
    script: 'npm',
    args: 'start',
    cwd: '/path/to/your/project',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
}

# Запуск приложения
pm2 start ecosystem.config.js

# Сохранение конфигурации
pm2 save

# Настройка автозапуска
pm2 startup
```

### 8. Настройка Nginx (если требуется)
Создайте файл конфигурации `/etc/nginx/sites-available/testcert`:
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

## Проверка работоспособности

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

## Обновление сайта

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

## Мониторинг и поддержка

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

## Безопасность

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

## Контакты поддержки

При возникновении проблем:
- **TimeWeb поддержка**: support@timeweb.ru
- **Техническая поддержка проекта**: support@testcert.kz
- **Telegram**: @testcert_support

## Полезные команды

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