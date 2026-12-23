# Портфолио Ералы Ерланулы

Личный сайт-портфолио студента группы ТИБ-24Р: обо мне, навыки, учебные проекты и контакты.
Сайт опубликован на GitHub Pages: **https://erlanulyerali08-wq.github.io/portfolio/**

## Что внутри

- `index.html` — главная страница портфолио (шапка, «Обо мне», навыки, проекты, контакты);
- `css/style.css` — стили: тёмная шапка, адаптивная сетка, мобильное меню;
- `js/main.js` — кнопка-бургер для меню на телефоне;
- `images/` — собственные SVG-иллюстрации и обложки проектов;
- `projects/coffee/` — лендинг кофейни «Дем»;
- `projects/calculator/` — калькулятор на JavaScript;
- `projects/todo/` — список дел с сохранением в `localStorage`.

## Технологии

- HTML5, CSS3 (Flexbox, Grid, адаптивность);
- JavaScript (DOM, события, `localStorage`, IntersectionObserver);
- Git, GitHub, GitHub Pages;
- VS Code, DevTools, W3C-валидаторы.

## Как открыть локально

Скачать репозиторий и открыть `index.html` в браузере или запустить расширение Live Server в VS Code:

```bash
git clone https://github.com/erlanulyerali08-wq/portfolio.git
```

## Как устроена работа с Git

- Ветка `main` — основная линия разработки.
- Ветка `dark-footer` — тёмный подвал; влита в `main` через `git merge`.
- Ветка `title-a` — альтернативный заголовок; при слиянии в `main` возник конфликт, разрешён вручную в VS Code.
- `.gitignore` исключает `.vscode/`, `.DS_Store`, `node_modules/`, `*.log`.

Учебный проект. Автор: Ералы Ерланулы, Алматинский инновационный технический колледж.
