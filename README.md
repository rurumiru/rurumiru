![rurumiru · Reading and publishing platforms](./assets/night.svg)

<div align="center">

**[Русский](./README_RU.md)** &nbsp; · &nbsp; **[Rurumi](https://rurumi.ru/)** &nbsp; · &nbsp; **[XI Novels](https://wp.xi.community/)** &nbsp; · &nbsp; **[Telegram](https://t.me/licht_re)**

</div>

I build tools for the people on both sides of a chapter. Readers can find a series and pick up where they left off. Authors and translation teams can edit drafts, schedule chapters and run their own libraries.

## `01`  [Rurumi ↗](https://rurumi.ru/)

**Laravel · Livewire** &nbsp; · &nbsp; Start with a genre, check the rankings or open a chapter straight from the updates feed.

[![Rurumi homepage on desktop and mobile](./assets/rurumi-live.jpg)](https://rurumi.ru/)

<div align="center">

**[rurumi.ru ↗](https://rurumi.ru/)** &nbsp; · &nbsp; **[Source](https://github.com/rurumiru/novel-site-platform)** &nbsp; · &nbsp; **[Catalog](https://rurumi.ru/novels)** &nbsp; · &nbsp; **[Rankings](https://rurumi.ru/rankings)**

</div>

## `02`  [XI Novels ↗](https://wp.xi.community/)

**WordPress · PHP** &nbsp; · &nbsp; A WordPress theme for serial fiction. Try the chapter reader with its built-in glossary, text-to-speech and EPUB export.

[![XI Novels homepage on desktop and mobile](./assets/xi.jpg)](https://wp.xi.community/)

<div align="center">

**[wp.xi.community ↗](https://wp.xi.community/)** &nbsp; · &nbsp; **[Source](https://github.com/rurumiru/wordpress-novel-themes)** &nbsp; · &nbsp; **[Releases](https://github.com/rurumiru/wordpress-novel-themes/releases)**

</div>

## `03`  More projects

| Project | What you can do with it |
|:--|:--|
| **[Chapter Cannon](https://github.com/rurumiru/ChapterCannon)** | Publish chapters in batches on tl.rulate.ru and calculate prices by text length. |
| **[Novel Reader UI](https://github.com/rurumiru/novel-reader-ui)** | Try three reading themes and keep typography settings between visits. |
| **[Joomla Novels](https://github.com/rurumiru/Joomla-Novel-Themes-Plugins)** | Set up a fiction library with Joomla themes and plugins. |
| **[Longhand](https://github.com/rurumiru/longhand-blog)** | Turn Markdown posts into a static blog with GitHub Actions. |
| **[Craftlane](https://github.com/rurumiru/Craftlane)** | Organize freelance work around contracts, milestones and payments. |
| **[Wrenhouse Coffee](https://github.com/rurumiru/wrenhouse-coffee)** | Explore a café website built with plain HTML, CSS and JavaScript. |

[All repositories →](https://github.com/rurumiru?tab=repositories)

## `04`  Tools & implementation

![PHP](https://img.shields.io/badge/PHP-57418B?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-57418B?style=flat-square&logo=laravel&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-57418B?style=flat-square&logo=wordpress&logoColor=white) ![Filament](https://img.shields.io/badge/Filament-57418B?style=flat-square&logo=filament&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-863F69?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-863F69?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-863F69?style=flat-square&logo=next.js&logoColor=white) ![Livewire](https://img.shields.io/badge/Livewire-863F69?style=flat-square&logo=livewire&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-245469?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-245469?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-245469?style=flat-square&logo=redis&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-245469?style=flat-square&logo=sqlite&logoColor=white)

<details>
<summary><b>&nbsp;Laravel &amp; WordPress</b></summary>

<br>

- Laravel 12 on PHP 8.2+: Eloquent, policies, queues, form requests, a real service layer, Blade + Livewire.
- **Filament 3** admin panels; `spatie/laravel-permission` for roles, permissions and staff scopes.
- Money paths done carefully: purchases, subscriptions, donations, payouts and withdrawals on a
  ledger, not on a balance column.
- Media and formats: Intervention Image, Flysystem to S3, DOCX/EPUB/FB2 import and export.
- WordPress as a platform, not a blog: custom post types, taxonomies, `WP_Query` tuning, roles and
  capabilities, REST endpoints, i18n — and themes that install by upload, with **zero npm and no build step**.

</details>

<details>
<summary><b>&nbsp;Next.js &amp; the front end</b></summary>

<br>

- Next.js 16 / React 19: App Router, server components, route handlers, streaming, middleware.
- Auth without a vendor: `argon2` + `iron-session`, device/session tracking, e-mail confirmation flows.
- Prisma over PostgreSQL, `zod` at every boundary, S3 presigned uploads, MaxMind GeoIP for
  territory rules, TipTap editors, Radix UI + Tailwind design systems.
- Readers built for people who read for hours: multiple themes, persisted typography,
  text-to-speech, glossary popovers, keyboard navigation and no layout shift.

</details>

<details>
<summary><b>&nbsp;Databases</b></summary>

<br>

- **PostgreSQL** by default: schema design, migrations, composite and partial indexes, full-text
  search, JSONB where it earns its place, and job queues that live in the database.
- **MySQL / MariaDB** wherever WordPress lives — including the query plans behind large catalogues.
- **SQLite** for single-node and demo installs; **Redis** for cache and sessions when it pays for itself.
- Schemas at real scale: 118 Prisma models on one platform, 89 migrations and 52 Eloquent models on another.
- I review the SQL generated by Eloquent and Prisma.

</details>

## `05`  GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake.svg">
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/rurumiru/rurumiru/output/snake.svg" width="100%">
</picture>

---

<div align="center">

**Working on a reading platform?**

**[Telegram · @licht_re](https://t.me/licht_re)** &nbsp; · &nbsp; **[xi.community](https://xi.community/)**

</div>
