---
title: List User Documents
excerpt: List documents for a user by email or phone
---

```
GET /di/document/list
```

## Query parameters

| Param | Required | Description |
| --- | --- | --- |
| `email` | One of email/phone | User email |
| `phone` | One of email/phone | Phone number (e.g. `919606406404`) |
| `docType` | No | Comma-separated document types (e.g. `ADHAR` or `ADHAR,PANCR`) |

## Example request

```bash
curl 'https://api.qidpro.xyz/di/document/list?email=user%40example.com&docType=ADHAR%2CPANCR' \
  --header 'Authorization: Bearer your-secret-key' \
  --header 'tokenId: your-token-id'
```

## Example response

```json
{
  "code": 303,
  "message": "Documents found",
  "data": [
    {
      "document_id": "65c86902b4c369711588d027",
      "sidKeyName": "ADHAR",
      "sidName": "Aadhaar",
      "documentCreateTime": "2024-02-11T06:28:18.348Z",
      "access_id": null,
      "accessCreateTime": null
    }
  ]
}
```

## Response codes

| Code | Message |
| --- | --- |
| `3001` | No user found with the provided email or phone |
| `3002` | User does not have the required document |
| `3003` | Documents found |
