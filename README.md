# Мои работы по дисциплине «Angular и React»

Репозиторий с проектами по курсу «Angular и React». Здесь собраны доска заявок для общежития, автоматизация в n8n и проекты всех четырёх модулей.

**Автор:** belyyf
**Курс:** 2026/2027
**Стек:** React 19, TypeScript, Vite, PocketBase, n8n, GitHub Actions

## Лучшие работы

| Работа | Что умеет |
| :--- | :--- |
| **Модуль 1. Доска заявок в общежитие** | Форма, статусы, сохранение в браузере (`localStorage`) и уведомления в Telegram. |
| **Модуль 2. Доска заявок с базой** | PocketBase, обновления в реальном времени (Realtime), хук `useRequests`. |
| **Модуль 3. Мониторинг сайтов группы** | Сводка, история проверок, GitHub Actions и оповещения в Telegram. |
| **Модуль 4. Дайджест новостей** | Лента с поиском, фильтром по тегам и отметкой «Прочитано». |

## Ссылки на проекты
Модуль 3 (Мониторинг): [Репозиторий](https://github.com/belyyf/monitoring)

Модуль 4 (Дайджест): [Репозиторий](https://github.com/belyyf/digest) | [Сайт](https://belyyf.github.io/digest/)

## Структура

```text
react-kurs/
├── zayavki/           доска заявок по главам справочника
├── avtomatizaciya/    Docker: n8n, PocketBase (создаётся на странице «Автоматизация»)
├── projects/          проекты модулей: папка pN-<вариант> на проект
├── monitoring/        мониторинг сайтов (Модуль 3)
├── digest/            дайджест новостей (Модуль 4)
└── README.md          этот файл
```
## Как запустить

Каждый проект запускается из своей папки командами `npm install` и `npm run dev`.

### Модуль 1 (доска заявок на localStorage)
```bash
cd projects/module-1
npm install
npm run dev
```

## Модуль 2 (доска заявок на PocketBase)
```bash
cd projects/module-2
npm install
npm run dev
```
## Модуль 3 (мониторинг сайтов)
```bash
cd monitoring
npm install
npm run dev
```
Сайт откроется по адресу http://localhost:5173/monitoring/.

## Модуль 4 (дайджест новостей)
Модуль 4 тоже в отдельном репозитории. Локальный запуск:
```bash
cd digest
npm install
npm run dev
```
Сайт откроется по адресу http://localhost:5173/digest/.

## Материалы курса
- [Справочник по Angular и React](https://maximbytecamp.github.io/angular_react_makarov/index.html)
- [Конспекты пройденных глав](https://github.com/Aizenrix/angular/blob/main/lectures/README.md)
- [Как сдавать работы](https://github.com/Aizenrix/angular/blob/main/docs/SUBMIT.md) и [как приходят новые материалы](https://github.com/Aizenrix/angular/blob/main/docs/UPDATES.md)
- [Пошаговая инструкция по работе с репозиторием](https://algorthimization-course-vvodnoe.vercel.app/angular-react/repozitoriy/index.html)
- [Страница дисциплины](https://algorthimization-course-vvodnoe.vercel.app/angular-react/index.html) и [стандарт репозитория студента](https://algorthimization-course-vvodnoe.vercel.app/shared/standart-repozitoriya/index.html)
