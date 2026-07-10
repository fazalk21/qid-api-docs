---
api:
  file: openapi.yaml
  operationId: createCollectionRequest
hidden: false
title: Create Request
excerpt: |
  Create a multi-participant data collection request.

  After creation, share the guest check-in URL with participants:

  - **Production:** `https://collect.oneqid.com/request/:requestId`
  - **Staging:** `https://devcollect.oneqid.com/request/:requestId`

  Replace `:requestId` with the `_id` from the create response.
---

