# MEGALODON

Многостраничный сайт курса: главная, программа и форматы обучения.

## Запуск

Требуется Python 3. Из корня проекта:

```powershell
python -m http.server 4173 --directory dist
```

Откройте http://localhost:4173 . Сборка и npm-зависимости не требуются.

## Состав

- dist/index.html — главная
- dist/program.html — программа
- dist/formats.html — форматы
- dist/app.js — контент и взаимодействия
- dist/style.css — адаптивное оформление
- dist/assets/mentor.png — сгенерированный персонаж
- DESIGN.md — дизайн и ограничения контента

Шрифт Onest загружается из Google Fonts; предусмотрен системный fallback.
Оплата, приём заявок и аудио не подключены. Выбор формата сохраняется локально в браузере.
