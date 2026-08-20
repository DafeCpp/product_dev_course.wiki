# LOS-151 — auth: SMTP integration for password reset

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-151/auth-smtp-integration-for-password-reset).

## Сведения

- Статус: отменена
- Отменена: 2026-08-16

## Описание

Email sent on POST /auth/forgot-password, SMTP config (SMTP_HOST, PORT, USER, PASSWORD, FROM). Frontend: /reset-password page with token validation. Rate limit: 3 reqs/hour per email.

See: docs/experiment-tracking-status-and-roadmap.md line 258

## Связанные задачи

- Связана: LOS-161
