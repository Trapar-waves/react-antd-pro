<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-antd-pro

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-antd-pro)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-antd-pro)
![License](https://img.shields.io/github/license/Trapar-waves/react-antd-pro)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-antd-pro)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-antd-pro/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Корпоративный шаблон админки на React с Ant Design Pro, TanStack Query и Rsbuild.

![React Ant Design Pro](../assets/readme/hero.svg)

![React Ant Design Pro превью](../assets/readme/preview.jpeg)

## 🚀 Демо

[trapar-waves.github.io/react-antd-pro](https://trapar-waves.github.io/react-antd-pro/)

![Features](../assets/readme/headers/features.svg)

- **Современный фреймворк:** Строится на React 19, поддерживая компонентно-ориентированную разработку и паттерн хуков.
- **Корпоративный UI:** Интегрирует базовые компоненты Ant Design 5 + бизнес-компоненты Ant Design Pro (включая ProTable/ProForm и т.д.).
- **Безопасность типов:** Полная разработка на TypeScript с полной системой типов, охватывающей определения типов API и проверку типов состояния.
- **Быстрая сборка:** Использует Rsbuild вместо традиционного webpack, обеспечивая холодный старт сервера разработки за 2 секунды.
- **Интеллектуальный роутинг:** Файловый роутинг с TanStack Router, автоматическая генерация конфигураций роутов (поддерживает вложенные роуты).
- **Управление состоянием:** Легковесный Zustand вместо сложного Redux, предоставляющий составные атомарные решения для состояния.
- **Получение данных:** Обёрнутый экземпляр Axios + TanStack Query (v5) для автоматического кеширования/повтора/пагинации запросов.
- **Решение для стилизации:** Интегрированный Tailwind CSS v4 + CSS Modules, поддерживающий конфигурацию темы и адаптивный дизайн.
- **Инструменты отладки:** Встроенные TanStack DevTools (Query/Router) и панель анализа сборки Rsbuild.
- **Улучшение анимации:** Реализует переходные анимации (например, переключение роутов, отображение/скрытие компонентов) через библиотеку Motion.

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **Базовый фреймворк:** `React` — Ядро для компонентно-ориентированной разработки.
- **Библиотека UI-компонентов:** `Ant Design` & `Ant Design Pro` — Корпоративная библиотека базовых компонентов и бизнес-компонентов (ProTable/ProForm).
- **Управление состоянием:** `Zustand` — Легковесное решение для управления состоянием.
- **Роутинг:** `TanStack Router` — Файловый роутинг + безопасная по типам конфигурация.
- **Получение данных:** `Axios` & `TanStack Query` — Обёртка HTTP-клиента и управление серверным состоянием (авто-кеширование/повтор).
- **Инструмент сборки:** `Rsbuild` — Современный инструмент сборки на основе webpack.
- **Решение для стилизации:** `Tailwind CSS` & `CSS Modules` — Атомарный CSS-фреймворк и локальные стили компонентов.
- **Система типов:** `TypeScript` — Статическая проверка типов.
- **Инструменты отладки:** `TanStack DevTools` — Панель отладки Query/Router.
- **Анимация:** `Motion` — Декларативная библиотека анимаций (переходы роутов/компонентов).

Полный список зависимостей смотрите в [package.json](../package.json).

![Getting Started](../assets/readme/headers/getting-started.svg)

### Предварительные требования

- Node.js >= 24
- pnpm, npm или bun

### Установка

```bash
pnpm create trapar-waves
```

Другие пакетные менеджеры:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Затем выберите шаблон `react-antd-pro`, установите зависимости командой `pnpm install` и запустите `pnpm dev`.

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # Статические ресурсы
├── mock/               # Мок-данные для разработки
├── src/                # Исходный код
│   ├── api/            # API слой (экземпляр Axios, определения типов)
│   ├── hooks/          # Пользовательские React hooks
│   ├── layout/         # Компоненты макета приложения
│   ├── pages/          # Компоненты страниц
│   ├── routes/         # Файловые роуты TanStack Router
│   ├── store/          # Управление состоянием Zustand
│   ├── themes/         # Конфигурация темы
│   ├── global.css      # Глобальные стили и импорты Tailwind
│   ├── index.tsx       # Точка входа
│   └── router.ts       # Конфигурация роутера
├── rsbuild.config.ts   # Конфигурация Rsbuild
├── tsconfig.json       # Конфигурация TypeScript
├── eslint.config.js    # Конфигурация ESLint
└── package.json        # Зависимости и скрипты проекта
```

## 🧹 Чек-лист

- [ ] Измените `name` и `description` в `package.json`
- [ ] Замените заголовок страницы и favicon
- [ ] Укажите своего правообладателя в `LICENSE`
- [ ] Удалите `release.yml` (он публикует пакет в npm) и ненужный `pages.yml`
- [ ] Задайте `BASE_PATH`, если сайт разворачивается по подпути
- [ ] Удалите демонстрационные данные

## 🧭 Какой шаблон выбрать

| Шаблон | Когда выбирать |
|---|---|
| React Tailwind | нужен минимальный каркас React + Tailwind |
| React Mantine Tailwind | нужны готовые компоненты Mantine вместе с утилитами Tailwind |
| React TanStack | нужны типобезопасный роутинг и кэш серверного состояния |
| React Ant Design Pro | нужен корпоративный каркас админки или дашборда |
| React Three MapLibre | нужны 3D-карты на MapLibre |
| React VisGL MapLibre | нужна масштабная геовизуализация на Deck.gl |
| Vue Tailwind | нужен минимальный каркас Vue 3 |
| CLI Template | нужен CLI на Node с бандлингом и цветными логами |
| LLM Template | нужно типизированное AI-приложение с тестами |

![Contributing](../assets/readme/headers/contributing.svg)

Участие приветствуется и высоко ценится! Пожалуйста, следуйте этим шагам для вклада:

1. Fork репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add some amazing feature'`)
4. Отправьте изменения в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Автор

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **Профиль GitHub:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/react-antd-pro
- **Issues:** https://github.com/Trapar-waves/react-antd-pro/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.
