# Contributing to Voyager

Спасибо, что зашёл! Voyager — открытый проект, и любая помощь ценна: код, идеи, баг-репорты, документация, видео, тесты на разных серверах.

---

## Кодекс

Будь нормальным человеком. Без токсика, без харасмента, без спама. Любой неконструктив = бан.

---

## С чего начать

1. Посмотри [Issues](../../issues), особенно те, что помечены `good first issue` и `help wanted`.
2. Если идея своя — открой Issue **до** написания кода, обсудим.
3. Форкни репу, сделай ветку от `main`:
   ```bash
   git checkout -b feature/<short-description>
   # или
   git checkout -b fix/<short-description>
   ```

---

## Структура репозитория

```
voyager/
├── bridge/          # Node.js бот-бридж (Mineflayer)
├── agent/           # Python ИИ-агент
├── configs/         # YAML конфиги режимов
├── docs/            # Расширенная документация
├── server/          # Скрипты для поднятия сервера Minecraft
└── tests/           # Интеграционные тесты
```

---

## Стандарты кода

### Python (`agent/`)
- Python **3.11+**
- Форматтер: `ruff format`
- Линтер: `ruff check`
- Типы: `mypy --strict`
- Тесты: `pytest`

```bash
cd agent
pip install -e ".[dev]"
ruff check . && ruff format --check . && mypy . && pytest
```

### Node.js (`bridge/`)
- Node **20+**
- TypeScript strict mode
- Форматтер: `prettier`
- Линтер: `eslint`

```bash
cd bridge
npm install
npm run lint && npm run typecheck && npm test
```

---

## Коммиты

Используем [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(agent): add diamond-tier crafting goal
fix(bridge): correct entity tracking on chunk reload
docs(readme): update install steps for Paper 1.21
refactor(agent): split planner from executor
test(bridge): add reconnection scenario
chore(deps): bump mineflayer to 4.20.0
```

Префиксы: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`.

---

## Pull Requests

- Один PR = одна логически законченная штука.
- Описание PR должно отвечать на: **что**, **зачем**, **как тестировал**.
- Все CI-проверки должны быть зелёными.
- Если меняешь поведение бота — приложи короткое видео/гифку матча.
- PR-ы в `main` идут через review минимум одного мейнтейнера.

Шаблон описания:

```markdown
## What
Короткое описание изменений.

## Why
Зачем это нужно. Линк на Issue если есть.

## How tested
- [ ] Юнит-тесты
- [ ] Интеграционный матч на локальном сервере
- [ ] Что-то ещё

## Screenshots / Replay
(опционально)
```

---

## Баг-репорты

Открывай Issue с:
- Версией Minecraft и сервера
- Версией Python / Node
- Конфигом, на котором словил баг
- Логами (`agent/logs/`, `bridge/logs/`)
- Шагами воспроизведения
- Что ожидал vs что получил

---

## Идеи и обсуждения

Большие фичи — через [Discussions](../../discussions). Маленькие — через Issue.

---

## Лицензия

Контрибьютя, ты соглашаешься, что твой код будет под [MIT](./LICENSE).
