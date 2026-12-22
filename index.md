---
title: Friday — Privacy Policy
---

# Friday: a personal assistant for one person

**Friday** is a personal Telegram and voice assistant that its owner runs on the owner's own computer. It is not a public service, it has no sign-up, and it is used by the owner and a few people the owner invites. This page is the app's home page and privacy policy.

(OAuth consent screen name: "영수증 가계부". It is the same Google Cloud project, shared with another personal app of the same owner.)

## What Friday accesses in Google

Friday asks for two Gmail permissions, only for the owner's own Gmail account:

- `gmail.readonly` — to search and read mail when the owner asks, for example "find the verification code from ChargePoint" or "summarize today's mail".
- `gmail.send` — to send a message only when the owner asks for it.

Friday does not request any other Google data.

## How the data is used

- Mail is read only in response to the owner's own request.
- The text is processed by a language model that runs on the owner's own server. It is not sent to any outside AI service.
- Mail content is not sold, shared, or used for advertising, and it is not used to train any model.
- Friday does not give mail to anyone other than the owner. Other people who use the assistant do not get access to the owner's mailbox.
- Parts of a mail that Friday read can remain in the conversation history stored on the owner's server. The owner can delete that history at any time.

## Storage and security

The OAuth refresh token and the app's credentials are kept in a private configuration file on the owner's server. They are not published or transmitted anywhere other than to Google's own OAuth and Gmail endpoints.

## Google API Services User Data Policy

Friday's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Revoking access

The owner can revoke Friday's access at any time at <https://myaccount.google.com/permissions>. Revoking stops all access immediately.

## Contact

Open an issue at <https://github.com/dennis2lee/friday-privacy/issues>.

*Last updated: 2026-12-21*
