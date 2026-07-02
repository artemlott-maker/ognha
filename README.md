# ognha-demo

Демо-проект с минимальной структурой: статический фронт в `public/` и серверная функция-роутер в `functions/[[path]].ts` (catch-all маршрут).

## Что внутри

- **Статика**: `public/index.html`
- **Серверная логика**: `functions/[[path]].ts`
- **Служебные заметки**: `TASKS.md`, `hello-cockpit.md`

---

## Стек

- **TypeScript** (для функции)
- **HTML** (статическая страница)
- **Custom runtime** (деплой не настроен)

> По структуре проект совместим с подходом “static + functions” (например, Pages Functions-подобный запуск локально).

---

## Требования

- Node.js **18+**
- npm **9+**
- npx (входит в npm)

Проверка версий:

```bash
node -v
npm -v
```

---

## Установка

1. Клонировать репозиторий:
```bash
git clone https://github.com/artemlott-maker/ognha.git
cd ognha
```

2. Установить зависимости (если есть `package.json`):
```bash
npm install
```

3. (Опционально) создать `.env` для локальных переменных:
```env
API_KEY=your-api-key-here
API_URL=https://api.example.com
```

---

## Запуск

### Dev (локально)

Если используете runtime с поддержкой `functions/` + `public/`:

```bash
npx wrangler pages dev public --functions ./functions --port 8788
```

После старта откройте:
- `http://localhost:8788`

### Prod

В репозитории **нет настроенного деплоя** (`deploy: none`), поэтому production-пайплайн нужно добавить отдельно.

Для локальной проверки “как в проде” можно запустить с `NODE_ENV=production`:

```bash
NODE_ENV=production npx wrangler pages dev public --functions ./functions --port 8788
```

---

## Основные команды

```bash
# Установка зависимостей
npm install

# Локальный запуск (статика + functions)
npx wrangler pages dev public --functions ./functions --port 8788

# Проверка форматирования/типов (если скрипты добавлены в package.json)
npm run lint
npm run typecheck
```

> Если `npm run lint` / `npm run typecheck` не определены — добавьте их в `package.json`.

---

## Структура проекта

```text
ognha-demo/
├─ TASKS.md
├─ hello-cockpit.md
├─ functions/
│  └─ [[path]].ts
└─ public/
   └─ index.html
```

---

## Примечания

- Не храните реальные секреты в репозитории.
- Используйте только переменные окружения и плейсхолдеры вроде `your-api-key-here`.