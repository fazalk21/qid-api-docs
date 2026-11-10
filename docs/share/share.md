---
title: Share
excerpt: Data exchange between qid accounts
---

A **Share** is a record of data exchanged between two or more **_qid_** accounts.

## What is shared

Data can include:

- Documents
- Form fields
- Signatures
- Selfies
- Other identity-related data

## **_qid_** Account

A **_qid_** Account can be a user or an organisation.

## Properties

| Property | Description |
| --- | --- |
| `templateId` | Form Id under which the share was created. Sent as `templateId`; returned as `template`. |
| `participants` | Accounts involved in the share |
| `status` | Current share status |

### Status values

| Status | Description |
| --- | --- |
| `open` | Share is active and accepting data |
| `completed` | All required data has been exchanged |
| `closed` | Share has been cancelled. Cannot be set when creating a share. |

## Participant

Any account involved in a share — whether as a receiver or sharer — is called a **participant**.

Each participant can have one or more roles:

| Role | Description |
| --- | --- |
| **Organiser** | The person organizing the share. For example, in a hotel check-in, the hotel acts as the organiser. |
| **Admin** | Participants who can add data. For example, in a group check-in, the guest submitting data on behalf of everyone has the admin role. |
| **Sharer** | Any participant who shares their data, such as ID, form fields, photos, etc. |

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/di/share` | [Create Share](/docs/create-share) |
| `GET` | `/di/share/{id}` | [Read Share](/docs/read-share) |
