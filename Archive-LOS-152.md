# LOS-152 — backend(experiment-service): auto-complete timeout for runs

Источник: [Linear](https://linear.app/lostpointer/issue/LOS-152/backendexperiment-service-auto-complete-timeout-for-runs).

## Сведения

- Статус: отменена
- Отменена: 2026-08-14

## Описание

Add auto_complete_after_minutes field to Run. Background worker auto-completes runs when timeout expires. Audit event: run.auto_completed.

See: docs/experiment-tracking-status-and-roadmap.md line 152
