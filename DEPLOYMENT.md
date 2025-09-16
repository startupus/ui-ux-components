# Инструкции по развертыванию UI Template

## Создание GitHub репозитория

### Вариант 1: Через GitHub CLI (рекомендуется)

```bash
# Установите GitHub CLI если не установлен
# https://cli.github.com/

# Аутентификация
gh auth login

# Создание репозитория
gh repo create ui-template --public --description "UI/UX Component Library for Startupus company projects - Collection of HTML and React components based on TailGrids"

# Инициализация git в локальной папке
cd "/Users/dmitriy/Google Диск/Проекты курсор/Situs/UI:UX Component"
git init
git add .
git commit -m "Initial commit: UI/UX Component Library"

# Добавление удаленного репозитория
git remote add origin https://github.com/[YOUR_USERNAME]/ui-template.git
git branch -M main
git push -u origin main
```

### Вариант 2: Через веб-интерфейс GitHub

1. Перейдите на [GitHub.com](https://github.com)
2. Нажмите "New repository"
3. Название: `ui-template`
4. Описание: `UI/UX Component Library for Startupus company projects - Collection of HTML and React components based on TailGrids`
5. Выберите "Public"
6. НЕ инициализируйте с README, .gitignore или лицензией (они уже есть)
7. Нажмите "Create repository"

### Загрузка файлов в репозиторий

После создания репозитория выполните:

```bash
cd "/Users/dmitriy/Google Диск/Проекты курсор/Situs/UI:UX Component"
git init
git add .
git commit -m "Initial commit: UI/UX Component Library

- Added HTML Pro Components (TailGrids v2.3.0)
- Added React Pro Components (React 19 + Vite)
- Added 16 HTML templates for various site types
- Added 15 React templates with modern architecture
- Added comprehensive documentation
- Added deployment instructions"

git remote add origin https://github.com/[YOUR_USERNAME]/ui-template.git
git branch -M main
git push -u origin main
```

## Структура репозитория

После загрузки репозиторий будет содержать:

```
ui-template/
├── README.md                 # Основная документация
├── .gitignore               # Git ignore файл
├── DEPLOYMENT.md            # Инструкции по развертыванию
├── html-pro-components-main/ # HTML компоненты
├── react-pro-components-main/ # React компоненты
├── html-templates/          # HTML шаблоны
└── react-templates-main/    # React шаблоны
```

## Настройка GitHub Pages (опционально)

Для демонстрации компонентов можно настроить GitHub Pages:

1. Перейдите в Settings репозитория
2. Найдите раздел "Pages"
3. Source: "Deploy from a branch"
4. Branch: "main" / "/ (root)"
5. Сохраните настройки

## Дополнительные настройки

### Topics (теги)
Добавьте следующие topics в настройках репозитория:
- `ui-components`
- `react`
- `html`
- `tailwindcss`
- `tailgrids`
- `frontend`
- `design-system`
- `templates`

### Описание
```
🎨 Comprehensive UI/UX Component Library for modern web development

Features:
✅ 600+ HTML & React components
✅ 16 ready-to-use templates
✅ Tailwind CSS 4.x + React 19
✅ Modern build tools (Vite)
✅ TypeScript ready
✅ Responsive design
✅ Dark/Light themes

Perfect for:
- Rapid prototyping
- Landing pages
- Admin dashboards
- E-commerce sites
- SaaS applications
```

## Полезные ссылки

- [GitHub CLI Documentation](https://cli.github.com/manual/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [TailGrids Official Site](https://tailgrids.com)
