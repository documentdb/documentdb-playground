# Compatibility status

The latest attempt is separate from the last conclusive compatibility evidence.

Latest workflow attempt: [48649859630, attempt 1](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1), started **2026-12-10 21:18:31 UTC**, workflow conclusion **failure**.

## beanie

| Client / DocumentDB | Profile | Evidence | Verified cases | Last conclusive | Latest attempt | Attempted at | Details |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2.2.0 / v0.117-0 | python312-linux-x64-beanie | Working | 17/17 | 2026-12-10 21:19:46 UTC | Working | 2026-12-10 21:19:46 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |
| 2.2.0 / v1.2-0 | python312-linux-x64-beanie | Working | 17/17 | 2026-12-10 21:19:39 UTC | Working | 2026-12-10 21:19:39 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |

## mongoose

| Client / DocumentDB | Profile | Evidence | Verified cases | Last conclusive | Latest attempt | Attempted at | Details |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 9.11.0 / v0.117-0 | node24-linux-x64-mongoose | Stale | 17/17 | 2026-12-09 19:24:55 UTC | Not tested | 2026-12-10 21:21:00 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |
| 9.11.0 / v1.2-0 | node24-linux-x64-mongoose | Working | 17/17 | 2026-12-10 21:19:48 UTC | Working | 2026-12-10 21:19:48 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |

<a name="nodejs"></a>

## mongodb-node

| Client / DocumentDB | Profile | Evidence | Verified cases | Last conclusive | Latest attempt | Attempted at | Details |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 7.7.0 / v0.117-0 | node24-linux-x64-async | Working | 17/17 | 2026-12-10 21:19:37 UTC | Working | 2026-12-10 21:19:37 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |
| 7.7.0 / v1.2-0 | node24-linux-x64-async | Working | 17/17 | 2026-12-10 21:19:33 UTC | Working | 2026-12-10 21:19:33 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |

## pymongo

| Client / DocumentDB | Profile | Evidence | Verified cases | Last conclusive | Latest attempt | Attempted at | Details |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4.18.0 / v0.117-0 | python312-linux-x64-sync | Working | 17/17 | 2026-12-10 21:19:48 UTC | Working | 2026-12-10 21:19:48 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |
| 4.18.0 / v1.2-0 | python312-linux-x64-sync | Working | 17/17 | 2026-12-10 21:19:39 UTC | Working | 2026-12-10 21:19:39 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |

<a name="spring_data_mongodb"></a>

## spring-data-mongodb

| Client / DocumentDB | Profile | Evidence | Verified cases | Last conclusive | Latest attempt | Attempted at | Details |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5.2.0 / v0.117-0 | java21-linux-x64-spring-data | Not tested | 0/17 | Never | Not tested | 2026-12-10 21:19:30 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |
| 5.2.0 / v1.2-0 | java21-linux-x64-spring-data | Working | 17/17 | 2026-12-10 21:19:48 UTC | Working | 2026-12-10 21:19:48 UTC | [Run](https://github.com/documentdb/documentdb-playground/actions/runs/48649859630/attempts/1) |

Timestamps describe executions, not dashboard refreshes. Intentional-failure demonstrations are excluded. Freshness follows the registry and execution-input digests.

The JSON snapshot is available in [status.json](status.json). Detailed reports and diagnostics are retained as artifacts of the linked runs.
