---
title: Collection Request
excerpt: Multi-participant data collection flows
---

A collection request initiates a multi-participant data collection flow. When participants complete the process, a Share is created linking the collected data.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/di/collection-request/` | [Create Request](/docs/create-request) |
| `GET` | `/di/collection-request/{id}` | [Read Request](/docs/read-request) |

When a collection request changes state, **_qid_** sends a webhook notification to your configured URL.
