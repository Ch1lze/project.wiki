<!-- lab5-estimation -->
# Оценка задач и расписание проекта

План составлен 11.11.2026 по десяти Issues из [WBS](https://github.com/Ch1lze/project/wiki/WBS). Базовая задача — [#7](https://github.com/Ch1lze/project/issues/7) (таблица, 4 чел.-ч). Индивидуальная оценка сравнивает объём реализации и проверки каждой задачи с базой. Для первого этапа итоговый Estimate равен E по PERT. Для остальных использованы относительные оценки.

## PERT первого этапа

E = (O + 4M + P) / 6, σ = (P − O) / 6. Значения приведены в человеко-часах с округлением до сотых. O — оптимистичная, M — наиболее вероятная, P — пессимистичная оценка.

| Issue | O | M | P | E | σ |
|---|---:|---:|---:|---:|---:|
| [#3](https://github.com/Ch1lze/project/issues/3) | 2 | 3 | 4 | 3 | 0,33 |
| [#5](https://github.com/Ch1lze/project/issues/5) | 3 | 5 | 9 | 5,33 | 1 |
| [#19](https://github.com/Ch1lze/project/issues/19) | 3 | 5 | 10 | 5,5 | 1,17 |
| [#14](https://github.com/Ch1lze/project/issues/14) | 6 | 8 | 14 | 8,67 | 1,33 |
| [#7](https://github.com/Ch1lze/project/issues/7) | 2 | 4 | 8 | 4,33 | 1 |

Сумма Estimate — **68,83 чел.-ч**. Резерв трудозатрат — **11 чел.-ч** (15% с округлением вверх), всего **79,83 чел.-ч**. Резерв покрывает неопределённость в структуре датасета, чтении CSV и Excel и исправления по итогам проверки.

## Критический путь и календарь

Длительность задачи = ⌈Estimate / (исполнители × 6 ч/день)⌉. Принят один исполнитель на задачу, рабочие дни — понедельник–пятница. Один разработчик ведёт задачи последовательно. Эксперты проверяют результаты.

**Критический путь:** [#3](https://github.com/Ch1lze/project/issues/3) → [#5](https://github.com/Ch1lze/project/issues/5) → [#14](https://github.com/Ch1lze/project/issues/14) → [#7](https://github.com/Ch1lze/project/issues/7) → [#8](https://github.com/Ch1lze/project/issues/8) → [#10](https://github.com/Ch1lze/project/issues/10) → [#11](https://github.com/Ch1lze/project/issues/11) → [#17](https://github.com/Ch1lze/project/issues/17) — **12 рабочих дней** по технологическим зависимостям. Резервы рассчитаны относительно этого срока: TF = LS − ES, FF = min(ES преемников) − EF. Для финальной задачи FF = срок сети − EF. ES/EF и LS/LF — ранние и поздние границы в рабочих днях от старта.

| Issue | Дни | Предшественники | ES–EF | LS–LF | TF | FF |
|---|---:|---|---:|---:|---:|---:|
| [#3](https://github.com/Ch1lze/project/issues/3) | 1 | — | 0–1 | 0–1 | 0 | 0 |
| [#5](https://github.com/Ch1lze/project/issues/5) | 1 | [#3](https://github.com/Ch1lze/project/issues/3) | 1–2 | 1–2 | 0 | 0 |
| [#19](https://github.com/Ch1lze/project/issues/19) | 1 | [#3](https://github.com/Ch1lze/project/issues/3) | 1–2 | 3–4 | 2 | 2 |
| [#14](https://github.com/Ch1lze/project/issues/14) | 2 | [#5](https://github.com/Ch1lze/project/issues/5) | 2–4 | 2–4 | 0 | 0 |
| [#7](https://github.com/Ch1lze/project/issues/7) | 1 | [#14](https://github.com/Ch1lze/project/issues/14), [#19](https://github.com/Ch1lze/project/issues/19) | 4–5 | 4–5 | 0 | 0 |
| [#8](https://github.com/Ch1lze/project/issues/8) | 2 | [#7](https://github.com/Ch1lze/project/issues/7) | 5–7 | 5–7 | 0 | 0 |
| [#9](https://github.com/Ch1lze/project/issues/9) | 1 | [#8](https://github.com/Ch1lze/project/issues/8) | 7–8 | 8–9 | 1 | 1 |
| [#10](https://github.com/Ch1lze/project/issues/10) | 2 | [#8](https://github.com/Ch1lze/project/issues/8) | 7–9 | 7–9 | 0 | 0 |
| [#11](https://github.com/Ch1lze/project/issues/11) | 2 | [#9](https://github.com/Ch1lze/project/issues/9), [#10](https://github.com/Ch1lze/project/issues/10) | 9–11 | 9–11 | 0 | 0 |
| [#17](https://github.com/Ch1lze/project/issues/17) | 1 | [#11](https://github.com/Ch1lze/project/issues/11) | 11–12 | 11–12 | 0 | 0 |

Сеть допускает параллельное выполнение #5 и #19, а после #8 — #9 и #10. В календаре эти работы разнесены по дням из-за одного разработчика. #3 закрыт 15.10.2026 и учтён в общей оценке. С 12.11.2026 остаётся 13 рабочих дней, до 30.11.2026 включительно. **Буфер расписания — 2 рабочих дня, 01–02.12.2026** на повторную интеграционную проверку и замечания ревью.

При отставании crashing возможен за счёт привлечения второго исполнителя к независимым проверкам #11. При fast tracking черновик инструкции #17 можно начать по готовому интерфейсу во время #11, а окончательную версию обновить по итогам тестирования.

Сроки этапов — **20.11**, **27.11** и **02.12.2026**. Спринт 1 — 09–22.11, спринт 2 — 23.11–06.12. Майлстоун задаёт срок готовности этапа. Спринт задаёт ритм работы на две недели. Road Map показывает даты отдельных задач.

## Ссылки

- [GitHub Project](https://github.com/users/Ch1lze/projects/1)
- [Road Map](https://github.com/users/Ch1lze/projects/1/views/4)
- [Blocked Tasks](https://github.com/users/Ch1lze/projects/1/views/3)
- [Текущий спринт](https://github.com/users/Ch1lze/projects/1/views/5)
- [Майлстоуны](https://github.com/Ch1lze/project/milestones)
- [PR #20 — загрузка CSV и Excel](https://github.com/Ch1lze/project/pull/20)
- [PR #21 — просмотр таблицы](https://github.com/Ch1lze/project/pull/21)
- [PR #22 — фильтры региона и года](https://github.com/Ch1lze/project/pull/22)
- Замеры и сравнение с планом в Issues [#7](https://github.com/Ch1lze/project/issues/7#issuecomment-6794792751), [#8](https://github.com/Ch1lze/project/issues/8#issuecomment-6794794625) и [#14](https://github.com/Ch1lze/project/issues/14#issuecomment-6794797246).
