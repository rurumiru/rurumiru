![rurumiru · Платформы для чтения и публикации](./assets/night-ru.svg)

<div align="center">

**[English](./README.md)** &nbsp; · &nbsp; **[Rurumi](https://rurumi.ru/)** &nbsp; · &nbsp; **[XI Novels](https://wp.xi.community/)** &nbsp; · &nbsp; **[Telegram](https://t.me/licht_re)**

</div>

Делаю сайты для тех, кто читает, пишет и переводит новеллы. Читателям помогаю найти новую историю и вернуться к последней главе. Авторам и переводчикам даю инструменты для работы с черновиками, расписанием и собственной библиотекой.

## `01`  [Rurumi ↗](https://rurumi.ru/)

**Laravel · Livewire** &nbsp; · &nbsp; Выберите жанр, загляните в рейтинг или откройте главу прямо из ленты обновлений.

[![Rurumi на компьютере и телефоне](./assets/rurumi-live.jpg)](https://rurumi.ru/)

<div align="center">

**[rurumi.ru ↗](https://rurumi.ru/)** &nbsp; · &nbsp; **[Код](https://github.com/rurumiru/novel-site-platform)** &nbsp; · &nbsp; **[Каталог](https://rurumi.ru/novels)** &nbsp; · &nbsp; **[Рейтинги](https://rurumi.ru/rankings)**

</div>

## `02`  [XI Novels ↗](https://wp.xi.community/)

**WordPress · PHP** &nbsp; · &nbsp; Тема WordPress для публикации новелл по главам. В читалке есть глоссарий, озвучка и экспорт в EPUB.

[![XI Novels на компьютере и телефоне](./assets/xi.jpg)](https://wp.xi.community/)

<div align="center">

**[wp.xi.community ↗](https://wp.xi.community/)** &nbsp; · &nbsp; **[Код](https://github.com/rurumiru/wordpress-novel-themes)** &nbsp; · &nbsp; **[Релизы](https://github.com/rurumiru/wordpress-novel-themes/releases)**

</div>

## `03`  Другие проекты

| Проект | Что можно сделать |
|:--|:--|
| **[Chapter Cannon](https://github.com/rurumiru/ChapterCannon)** | Загружать главы на tl.rulate.ru пачками и рассчитывать цену по объёму текста. |
| **[Novel Reader UI](https://github.com/rurumiru/novel-reader-ui)** | Примерить три темы читалки и сохранять настройки шрифта между визитами. |
| **[Joomla Novels](https://github.com/rurumiru/Joomla-Novel-Themes-Plugins)** | Собрать библиотеку новелл из тем и плагинов для Joomla. |
| **[Longhand](https://github.com/rurumiru/longhand-blog)** | Собирать статический блог из Markdown через GitHub Actions. |
| **[Craftlane](https://github.com/rurumiru/Craftlane)** | Вести фриланс-проекты от договора до оплаты этапов. |
| **[Wrenhouse Coffee](https://github.com/rurumiru/wrenhouse-coffee)** | Посмотреть сайт кофейни на чистых HTML, CSS и JavaScript. |

[Все репозитории →](https://github.com/rurumiru?tab=repositories)

## `04`  Технологии и реализация

![PHP](https://img.shields.io/badge/PHP-57418B?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-57418B?style=flat-square&logo=laravel&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-57418B?style=flat-square&logo=wordpress&logoColor=white) ![Filament](https://img.shields.io/badge/Filament-57418B?style=flat-square&logo=filament&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-863F69?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-863F69?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-863F69?style=flat-square&logo=next.js&logoColor=white) ![Livewire](https://img.shields.io/badge/Livewire-863F69?style=flat-square&logo=livewire&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-245469?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-245469?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-245469?style=flat-square&logo=redis&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-245469?style=flat-square&logo=sqlite&logoColor=white)

<details>
<summary><b>&nbsp;Laravel и WordPress</b></summary>

<br>

- Laravel 12 на PHP 8.2+: Eloquent, политики, очереди, form requests, честный сервисный слой, Blade + Livewire.
- Админки на **Filament 3**; роли, права и области доступа персонала через `spatie/laravel-permission`.
- Денежные сценарии аккуратно: покупки, подписки, донаты, выплаты и вывод средств — на реестре
  операций, а не на колонке «баланс».
- Медиа и форматы: Intervention Image, Flysystem в S3, импорт и экспорт DOCX/EPUB/FB2.
- WordPress как платформа, а не блог: свои типы записей, таксономии, тюнинг `WP_Query`, роли и
  capabilities, REST-эндпоинты, i18n — и темы, которые ставятся загрузкой архива, **без npm и сборки**.

</details>

<details>
<summary><b>&nbsp;Next.js и фронтенд</b></summary>

<br>

- Next.js 16 / React 19: App Router, серверные компоненты, route handlers, стриминг, middleware.
- Авторизация без вендора: `argon2` + `iron-session`, учёт устройств и сессий, подтверждение почты.
- Prisma поверх PostgreSQL, `zod` на каждой границе, presigned-загрузки в S3, MaxMind GeoIP для
  территориальных правил, редакторы на TipTap, дизайн-система на Radix UI + Tailwind.
- Читалка для тех, кто читает часами: несколько тем, запоминание типографики, синтез речи,
  всплывающий глоссарий, навигация с клавиатуры и никаких скачков вёрстки.

</details>

<details>
<summary><b>&nbsp;Базы данных</b></summary>

<br>

- **PostgreSQL** по умолчанию: проектирование схемы, миграции, составные и частичные индексы,
  полнотекстовый поиск, JSONB там, где он оправдан, и очереди задач внутри самой базы.
- **MySQL / MariaDB** везде, где живёт WordPress — включая планы запросов на больших каталогах.
- **SQLite** для одиночных и демо-установок; **Redis** под кеш и сессии, когда он себя окупает.
- Схемы реального размера: 118 моделей Prisma на одной платформе, 89 миграций и 52 модели Eloquent на другой.
- Проверяю SQL, который генерируют Eloquent и Prisma.

</details>

## `05`  Активность на GitHub

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake.svg">
  <img alt="График активности" src="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake.svg" width="100%">
</picture>

---

<div align="center">

**Делаете платформу для чтения?**

**[Telegram · @licht_re](https://t.me/licht_re)** &nbsp; · &nbsp; **[xi.community](https://xi.community/)**

</div>
