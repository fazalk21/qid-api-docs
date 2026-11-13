---
title: FAQ
excerpt: Common questions about integrating with the qid Cloud API
---

## Collection Requests

<details>
<summary><strong>1. How do I get the <code>childAccountId</code>?</strong></summary>

> Go to **Child Account → Settings → API Keys** and copy the **Org ID**. Use this value as `childAccountId` when creating a Collection Request. See [Create Request](/docs/create-request).

</details>

<details>
<summary><strong>2. Where do I get the <code>templateId</code>?</strong></summary>

> Go to **Business Dashboard → Forms**, locate the relevant form, and scroll to the bottom to find its ID. Use this value as `templateId` when creating a Collection Request.

</details>

<details>
<summary><strong>3. How do I get the Collection Request ID?</strong></summary>

> Create a Collection Request and read `_id` from the response. Use this ID to read the request and form the complete guest check-in URL. See [Create Request](/docs/create-request) and [Read Request](/docs/read-request).

</details>

<details>
<summary><strong>4. What URL should I send to participants?</strong></summary>

> Send each guest the complete check-in URL for their travelling party's Collection Request. Do not send the Collection Request ID by itself. Members of the same travelling party use the same Collection Request, while separate travelling parties should have separate requests.
>
> See [Create Request](/docs/create-request) for the production and staging guest URL formats.

</details>

<details>
<summary><strong>5. Can someone outside <code>participantList</code> join?</strong></summary>

> Yes, but an admin participant must give them the join link provided by **_qid_** during check-in. Without that link, an unlisted guest cannot join. Additional guests may join only while the total number of participants does not exceed `maximumParticipants`.

</details>

## Shares and Participant Data

<details>
<summary><strong>1. Where do I get the Share ID?</strong></summary>

> The webhook payload includes `shareId` once a Share has been created. If it is missing, the Share does not exist yet. You can also call Read Request with the Collection Request ID and read `shareId` from the response. See [Read Request](/docs/read-request).

</details>

<details>
<summary><strong>2. Where can I get participant data?</strong></summary>

> Call Read Share using the `shareId`. Basic participant details are available under `participants[].accountSnapshot`, and shared document IDs are available under `participants[].sharedDocumentsIds`. See [Read Share](/docs/read-share).

</details>

<details>
<summary><strong>3. How do I know whether an individual or the whole group completed check-in?</strong></summary>

> For an individual participant, check `participants[].participantShareStatus`. A value of `completed` means that participant completed check-in.
>
> For the whole group, check the Share's top-level `status`. The group is complete when this value is `completed`. The webhook reports the overall state as `shareStatus`.

</details>

<details>
<summary><strong>4. What does an <code>open</code> Share mean?</strong></summary>

> An `open` Share means at least one participant in the travelling party has not completed check-in. It remains `open` until every participant associated with that Collection Request has completed. It then changes automatically to `completed`.
>
> `minimumParticipants` and `maximumParticipants` control the allowed group size; they are not completion thresholds.

</details>

<details>
<summary><strong>5. Why is <code>participantShareStatus</code> missing?</strong></summary>

> The `participantShareStatus` field is added only after that participant completes check-in. If the field is absent, the participant has not completed check-in yet. Use the Share's top-level `status` to check the overall group state.

</details>

<details>
<summary><strong>6. How do I read a document shared by a participant?</strong></summary>

> 1. Call Read Share using the `shareId`.
> 2. Find the participant in `participants`.
> 3. Get the required document ID from `sharedDocumentsIds`.
> 4. Pass it as `document_id` to Read Document.
>
> See [Read Share](/docs/read-share) and [Read Document](/docs/read-document).

</details>

## Documents

<details>
<summary><strong>1. How do I create a document?</strong></summary>

> 1. Send the document image to ScanXtract.
> 2. Use the ScanXtract result as the body of Create Document.
> 3. Provide the document owner and document metadata as query parameters.
>
> ScanXtract is required before creating a document. See [ScanXtract](/docs/scan-xtract) and [Create Document](/docs/create-document).

</details>

<details>
<summary><strong>2. Where do I get the document ID?</strong></summary>

> The main source for a participant's shared document IDs is `participants[].sharedDocumentsIds` in the Read Share response. To look up a user's documents directly, call List User Documents and read `data[].document_id`.
>
> See [Read Share](/docs/read-share) and [List User Documents](/docs/list-user-documents).

</details>

## Webhooks

<details>
<summary><strong>1. Why am I not receiving webhooks?</strong></summary>

> Check the following in order:
>
> 1. Confirm that both `webhookUrl` and `webhookSecret` were provided when creating the Collection Request. Both are mandatory for webhook delivery; both may be left blank when webhooks are not needed.
> 2. Confirm that the webhook URL is reachable and accepts JSON `POST` requests.
> 3. Confirm that the Share's state has changed since the Collection Request was created.
> 4. Ensure the endpoint does not redirect, because webhook redirects are not followed.
> 5. Ensure the endpoint responds within five seconds.
> 6. Check firewall, proxy, server, and application logs for rejected requests.
> 7. Confirm that signature verification is not rejecting a valid delivery.
>
> See [Webhook](/docs/webhook) for delivery and signature details.

</details>

<details>
<summary><strong>2. When are webhooks sent?</strong></summary>

> A webhook is sent when the Share's state changes. A Collection Request may therefore produce multiple webhook deliveries. Treat each webhook as a notification and use its `requestId` to fetch the latest state through the API.

</details>

<details>
<summary><strong>3. Does the webhook contain participant data?</strong></summary>

> No. The webhook contains `requestId` and, once a Share exists, `shareId`. Call Read Share with the `shareId` to retrieve participant details and shared document IDs.
>
> See [Read Share](/docs/read-share).

</details>

<details>
<summary><strong>4. The webhook has no <code>shareId</code>. How do I get it?</strong></summary>

> `shareId` is only included once a Share has been created. If it is missing:
>
> 1. Read `requestId` from the webhook.
> 2. Call Read Request using that ID.
> 3. Read `shareId` from the response, if it is there yet.
> 4. Use `shareId` to call Read Share.
>
> See [Read Request](/docs/read-request).

</details>

<details>
<summary><strong>5. How do I match a webhook to my booking or reference?</strong></summary>

> Pass your booking ID or internal reference as `webhookIdentifier` when creating the Collection Request. The same value is included in webhook payloads so you can associate each notification with your own record.

</details>
