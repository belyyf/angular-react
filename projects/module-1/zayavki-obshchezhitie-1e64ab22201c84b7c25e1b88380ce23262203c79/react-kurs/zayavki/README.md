# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.


# Доска заявок «Общежитие» — Модуль 1 (React)

Это мой итоговый проект по первому модулю. Я прошел главы 1.1–1.7, собрал базовую доску заявок на Vite + React + TypeScript, а затем переделал её под вариант «Общежитие» (заявки жильцов коменданту).

Проект полностью готов к защите: все механизмы работают, данные сохраняются, код проходит сборку и линтер.

## Что переделано под вариант «Общежитие»
Согласно заданию, механизмы доски (состояние, `map`, обработчики, сохранение, отправка) остались без изменений — я менял только данные и тексты.
- **Шапка:** Заголовок «Заявки в общежитие», подпись «заявки жильцов коменданту».
- **Поле места:** Переименовано в «Комната», в карточках сокращение «комн.».
- **Категории:** Сантехника, Электрика, Мебель, Интернет.
- **Начальные данные:** 5 заявок (протекает кран, не работает розетка, сломалась дверца шкафа и т.д.).
- **Хранилище:** Ключ в `localStorage` изменен на `'zayavki-obshchezhitie'`, чтобы доска не подхватила старые заявки ИТ-отдела.

## Инструкция по запуску
1. Перейдите в папку с проектом:
   ```bash
   cd zayavki
2. Установите зависимости (если папки node_modules нет):
   ```bash
   npm install
3. Запустите сервер разработки:
    ```bash
   npm run dev

### Доступные команды

| Команда | Что делает |
| :--- | :--- |
| `npm run dev` | Запуск сервера для разработки (с HMR) |
| `npm run build` | Проверка типов (`tsc`) и сборка проекта в папку `dist` |
| `npm run lint` | Проверка кода линтером Oxlint |
| `npm run preview` | Локальный просмотр уже собранной версии |

## Структура проекта

```text
zayavki/
├── index.html                  Точка входа (HTML-каркас)
├── package.json                Зависимости и скрипты
├── src/
│   ├── main.tsx                Рендер React-приложения в DOM
│   ├── App.tsx                 Главный компонент: состояние, фильтр, localStorage, отправка
│   ├── requests.ts             Типы (Status, Category), массив начальных заявок, nextStatus
│   ├── storage.ts              Функции сохранения и загрузки из localStorage
│   ├── notify.ts               Отправка POST-запроса на вебхук n8n
│   ├── index.css               Все стили доски
│   └── components/
│       ├── Header.tsx          Шапка с названием и счетчиком новых заявок
│       ├── RequestForm.tsx     Управляемая форма с валидацией
│       └── RequestCard.tsx     Карточка заявки (статусы, подробности, удаление)
├── ai-log.md                   Журнал работы с ИИ (режим Р1)
└── README.md                   Этот файл

Чек-лист выполненных требований
☑ Шапка с названием службы («Заявки в общежитие») и числом новых заявок.
☑ Форма: название, комната, категория (из 4-х), подробности.
☑ 5 начальных заявок разных статусов, у каждой уникальный id.
☑ Вывод карточек через map с ключом key={r.id}.
☑ Смена статуса кнопкой (Новая -> В работе -> Готово), удаление готовых.
☑ Раскрытие подробностей по кнопке.
☑ Фильтр по статусам и сообщение при пустом списке.
☑ Новая заявка появляется первой, форма очищается.
☑ Валидация: пустые поля не пропускаются, выводится ошибка.
☑ Сохранение заявок и статусов в localStorage.
☑ npm run build и npm run lint проходят без ошибок.

Как сбросить данные
Если нужно вернуть доску к исходным 5 заявкам (например, перед показом преподавателю):

Откройте DevTools в браузере (F12) → вкладка Application.

Слева выберите Local Storage → http://localhost:5173.

Удалите ключ zayavki-obshchezhitie.

Обновите страницу (F5).

