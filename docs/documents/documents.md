---
title: Documents
excerpt: Identity document types and endpoints
---

## SID

System IDs, or SID for short, are essentially "Document Types".

| SID Name | SID Key Name (`docType`) |
| --- | --- |
| Aadhaar | `ADHAR` |
| PAN | `PANCR` |
| Driving License | `DRVLC` |
| Voter Id | `VTRID` |
| Passport | `PSPRT` |
| Visa | `VISA` |

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/di/document/` | [Create Document](create-document.md) |
| `GET` | `/di/document-access/read` | [Read Document](read-document.md) |
| `GET` | `/di/document/list` | [List User Documents](list-user-documents.md) |
| `POST` | `/di/scanxtract` | [ScanXtract](scan-xtract.md) |

