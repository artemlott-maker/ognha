# Task task_mr35tmbh_7mz0o2

**Project:** ognha-demo (cmr35t56v0000grqa56rssw27)
**Risk:** medium
**Safety mode:** normal
**Recommended model:** glm-4.6 (zai)
**Generated:** 2026-07-02T07:05:11.742Z

## Goal
Создать в корне репозитория файл hello-cockpit.md с одной строкой текста: «Привет от Cockpit — реальный PR.»

## Original idea
Создай файл hello-cockpit.md с одной строкой текста: Привет от Cockpit — реальный PR.

## Acceptance criteria
- [ ] В корне проекта существует файл hello-cockpit.md.
- [ ] Файл hello-cockpit.md содержит ровно одну строку: «Привет от Cockpit — реальный PR.»
- [ ] В файле нет дополнительных строк, заголовков или иного текста.
- [ ] Существующие файлы functions/[[path]].ts и public/index.html не изменены.

## Required context

## Context-pack
- Files: 2
- Key files: —
- Relevant files: —
- Branch: unknown@—

## Skills (по уровням: platform > app > org > personal)
- **[platform]** Frontend Design: Frontend design best practices, design systems, accessible UI — Reference for design system rules
- **[platform]** impeccable: CI gate for design quality — npx impeccable detect — Use as CI gate per Part 15
- **[platform]** Playwright MCP: Browser automation MCP — screenshots, E2E tests — Required for vision-in-loop (Part 15)

> platform-скиллы — правила платформы/безопасности, не переопределять. При конфликте выигрывает более высокий уровень.

## Forbidden
- не изменять functions/[[path]].ts
- не изменять public/index.html
- не вносить изменения в auth/payments логику
- не выполнять изменения схемы данных и миграций
- не менять production/env конфигурации

## Verification
- No verification commands available (no package.json or commands not in allowlist)

## Allowed files (scope)
- hello-cockpit.md

## Final report (required format)
Agent MUST include at end of run:
- **Changed files:** list of files modified
- **Why:** rationale for each significant change
- **Decisions:** non-obvious decisions made
- **To verify:** manual steps user should check
- **Limitations:** known caveats / TODOs

## CURRENT RUN MODE

BUILD — ЗАПРЕЩЕНО выходить за scope/трогать чужие файлы
