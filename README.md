# RAY — Interior Design Studio

Многостраничный сайт-портфолио студии дизайна интерьера. Тёмная luxury-тема, золотой акцент, язык интерфейса — русский.

Один файл `index.html`, чистый HTML/CSS/JS, без сборки и зависимостей (кроме Google Fonts).

## Страницы

- `#/` — Главная
- `#/about` — О студии
- `#/portfolio` — Портфолио, `#/portfolio/<slug>` — страница проекта
- `#/contacts` — Контакты

## Запуск

Откройте `index.html` в браузере или поднимите локальный сервер:

```bash
python3 -m http.server 8000
```

## Публикация на GitHub Pages

Settings → Pages → Source: «Deploy from a branch» → Branch: `main`, папка `/ (root)`.

## Настройка

- Данные проектов, команды и этапов — в начале `<script>` (`PROJECTS`, `TEAM`, `STEPS`).
- Фото проекта: путь в поле `img` (например, `img/project-1.jpg`).
- Отправка формы: блок `TODO` в обработчике формы контактов.
