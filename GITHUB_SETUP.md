# 🚀 GitHub Setup & Deploy Guide

Полная инструкция по подготовке репозитория и автоматическому деплою на GitHub Pages.

---

## 1️⃣ Создание репозитория на GitHub

### Вариант A: Новый репозиторий
1. Перейдите на [GitHub](https://github.com/new)
2. Введите имя: `grimoire-mariya`
3. Добавьте описание: "Financial tracking app with Harry Potter aesthetics"
4. Выберите **Public** (для Pages)
5. ✅ Создайте репозиторий

### Вариант B: Существующий репозиторий
Пропустите — работаем с существующим.

---

## 2️⃣ Первоначальная загрузка

```bash
cd /home/claude/repo

# Инициализируем Git (если ещё нет)
git init
git config user.name "Your Name"
git config user.email "your@email.com"

# Добавляем все файлы
git add .

# Создаём первый коммит
git commit -m "Initial commit: Grimoire Mariya financial tracking app"

# Добавляем удалённый репозиторий
git remote add origin https://github.com/YOUR_USERNAME/grimoire-mariya.git

# Загружаем на GitHub
git branch -M main
git push -u origin main
```

**Замените `YOUR_USERNAME` на ваше имя пользователя GitHub.**

---

## 3️⃣ Включение GitHub Pages

1. Откройте репозиторий на GitHub
2. Перейдите в **Settings > Pages**
3. Выберите:
   - **Source**: Deploy from a branch
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. ✅ Нажмите **Save**

Сайт будет доступен по адресу:
```
https://YOUR_USERNAME.github.io/grimoire-mariya/
```

---

## 4️⃣ Автоматический деплой (GitHub Actions)

### Создание workflow файла

1. Создайте директорию:
```bash
mkdir -p .github/workflows
```

2. Создайте файл `.github/workflows/deploy.yml`:
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies (if needed)
      run: npm ci --if-present
    
    - name: Build project (if build script exists)
      run: npm run build --if-present
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./project
        cname: grimoire-mariya.com  # Если у вас свой домен
```

3. Загрузите на GitHub:
```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions workflow for deployment"
git push
```

### Что делает workflow?
- ✅ Запускается при push в `main`
- ✅ Проверяет код
- ✅ Собирает проект (если есть скрипт)
- ✅ Загружает в GitHub Pages
- ✅ Сайт обновляется автоматически

---

## 5️⃣ Настройка пользовательского домена (опционально)

Если у вас есть свой домен (например, `grimoire-mariya.com`):

### На GitHub
1. **Settings > Pages > Custom domain**
2. Введите домен: `grimoire-mariya.com`
3. ✅ Сохраните

### На вашем хостинге домена
Добавьте DNS запись:
```
CNAME  www  -> YOUR_USERNAME.github.io
или
A      @    -> IP GitHub Pages (см. документацию GitHub)
```

---

## 6️⃣ Структура репозитория

Финальная структура должна быть:

```
grimoire-mariya/
├── .github/
│   └── workflows/
│       └── deploy.yml          # Автоматический деплой
├── .gitignore                  # Игнорируемые файлы
├── LICENSE                     # MIT License
├── README.md                   # Основная документация
├── GITHUB_SETUP.md             # Эта инструкция
├── CONTRIBUTING.md             # Гайд для контрибьюторов
├── ИСПОЛЬЗОВАНИЕ.md            # Документация для пользователей
├── index.html                  # Главная страница (редирект)
└── project/
    ├── Гримуар Марии.html      # Основное приложение ✨
    ├── Гримуар Марии - улучшенная.html
    └── uploads/
        └── ... (медиафайлы)
```

---

## 7️⃣ Ежедневный workflow

### Когда вы изменяли что-то локально:

```bash
# Проверить изменения
git status

# Добавить все файлы
git add .

# Создать коммит с описанием
git commit -m "Update: добавлены новые проекты в гримуар"

# Отправить на GitHub (автоматически запустится деплой)
git push
```

### GitHub Actions
- Каждый push → автоматический деплой
- Проверка статуса: **Actions** вкладка в репозитории
- Сайт обновляется за 1-2 минуты

---

## 8️⃣ Проверка статуса деплоя

### На GitHub
1. Откройте репозиторий
2. Нажмите на **Actions** вкладку
3. Увидите историю деплоев
4. Зелёный ✅ = успешно, красный ❌ = ошибка

### Если деплой сломался
Нажмите на workflow → посмотрите логи → исправьте ошибку.

---

## 9️⃣ Дополнительные настройки

### Защита main ветки
1. **Settings > Branches**
2. Добавьте правило для `main`:
   - ✅ Require pull request reviews
   - ✅ Require status checks to pass
3. Это предотвратит случайные сломанные деплои

### Автоматическая проверка кода
1. Добавьте в workflow HTML linter:
```yaml
- name: Validate HTML
  run: npm install -g html-validate && html-validate project/*.html
```

### Уведомления
- GitHub отправляет уведомления о статусе деплоя
- Включите их в **Settings > Notifications**

---

## 🔟 Готово! ✨

Ваш сайт:
- ✅ На GitHub Pages
- ✅ С автоматическим деплоем
- ✅ С версионированием
- ✅ Всегда актуальный

### Команды для памяти:
```bash
git add .                    # Добавить все изменения
git commit -m "Message"      # Создать коммит
git push                     # Отправить на GitHub (запустит деплой)
git pull                     # Скачать изменения с GitHub
git log --oneline            # История коммитов
git status                   # Статус репозитория
```

---

## 📚 Полезные ссылки

- [GitHub Pages Documentation](https://pages.github.com/)
- [GitHub Actions Documentation](https://docs.github.com/actions)
- [Configuring DNS for GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)

---

**Всё готово для деплоя! 🚀**
