---
title: Quick Start
excerpt: Configure the API and authenticate your first request
---

## Base URL

Use the base URL that matches your **_qid_** environment:

| Environment | Base URL |
| --- | --- |
| **Production** | `https://api.qidpro.xyz` |
| **Staging** | `https://staging.qidpro.xyz` |

All endpoint paths in this documentation are relative to the base URL above. For example, creating a share in production:

```bash
curl --request POST 'https://api.qidpro.xyz/di/share'
```

## Authenticate requests

To use **_qid_** Cloud APIs, you need to generate Auth Keys from your organization dashboard.

1. Go to **Settings > API Keys > Create Key**.
2. You will be provided with a Token ID and Secret Key.
3. Save the Secret Key securely; it cannot be retrieved again from the dashboard.
4. Include the key in the request header for each request.

## Required headers

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer <Secret Key>` |
| `tokenId` | Yes | Token ID from the dashboard |

## Example

Production:

```bash
curl 'https://api.qidpro.xyz/di/document/list?email=user%40example.com' \
  --header 'Authorization: Bearer your-secret-key' \
  --header 'tokenId: your-token-id'
```

Staging:

```bash
curl 'https://staging.qidpro.xyz/di/document/list?email=user%40example.com' \
  --header 'Authorization: Bearer your-secret-key' \
  --header 'tokenId: your-token-id'
```

## Get started

After authenticating your requests, choose the guide for the workflow you want to build.

| Guide | What you'll do |
| --- | --- |
| [Documents](documents/documents.md) | Create, read, list, and scan identity documents |
| [Collection Request](collection-request/collection-request.md) | Create and Read collection requests |
| [Share](share/share.md) | Get the guest data shared with **_qid_** |
| [Webhook](webhook/webhook.md) | Receive real-time event notifications |
