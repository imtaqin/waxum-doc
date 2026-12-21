---
sidebar_position: 4
description: Waxum's built-in web console. See every WhatsApp session, link a number with a QR code, manage webhooks and call any endpoint from the API explorer.
keywords:
  - console
  - dashboard
  - QR code
  - API explorer
  - web UI
---

# Console

Waxum ships with a web console inside the binary. There is nothing extra to
install or deploy: start waxum and open

```
http://localhost:3451/
```

![Console overview](/img/console/overview.png)

## Signing in

The console asks for the superadmin token, the same value as
`SUPERADMIN_TOKEN`. If you did not set one, waxum printed a generated token
in its log on first start.

The token is kept in an HTTP-only cookie for 30 days. **Sign out** in the
sidebar clears it.

![Sign-in page](/img/console/login.png)

## Overview

The overview is the state of the whole gateway:

| Part | What it shows |
|------|---------------|
| Status tiles | Sessions connected, waiting to be linked, disconnected, and webhook health |
| Sessions | One row per session: channel, phone number, webhooks and live status |
| Activity | The most recent events across all sessions |

The page refreshes on its own every few seconds. A disconnected session
shows a **Connect** button in its row; click anywhere else on the row to
open the session.

## Creating a session

**New session** opens a panel with the two kinds of session:

- **WhatsApp Web**: link a phone by scanning a QR code. Works with any
  number and supports groups, calls and contacts.
- **Cloud API**: a number registered in a Meta app. Needs the WABA ID,
  phone number ID, access token, app secret and a webhook verify token.

![New session panel](/img/console/new-session.png)

## Linking a phone

A new WhatsApp Web session opens on its own page with a QR code:

1. Open WhatsApp on the phone.
2. Go to **Linked devices** and tap **Link a device**.
3. Point the camera at the code. It refreshes on its own.

No camera at hand? Expand **Link with the phone number instead**, enter the
number in international format, and type the code WhatsApp shows on the
phone.

![Linking a session](/img/console/session.png)

The buttons at the top of the page:

| Button | Effect |
|--------|--------|
| Connect | Brings a disconnected session back. A linked session reconnects; an unlinked one shows a new QR |
| Disconnect | Closes the connection and keeps the login |
| Log out | Removes waxum from the phone's linked devices. The session, its webhooks, settings and messages are kept |
| Delete | Removes the session and everything stored for it |

:::tip Session shows as disconnected after a restart
Sessions that were logged in reconnect on their own when waxum starts. A
session that was still waiting for its QR scan does not; it shows as
**Disconnected** and one click on **Connect** brings the QR back.
:::

## Webhooks and limits

Below the connection panel:

- **Webhooks**: add or remove the URLs this session's events are delivered
  to, and see which ones are suspended after failed deliveries.
- **New chats**: how many conversations the session started with numbers it
  never talked to, and an optional ceiling. See [Operations](/docs/api/operations).

## API explorer

Every endpoint the session supports is listed at the bottom of its page,
grouped the same way as this documentation. Pick one, fill in the
parameters and press **Send**; the response appears next to it. **Copy
curl** gives you the same request for a terminal.

![API explorer](/img/console/explorer.png)

## Light and dark

The console follows your system theme. The button in the top bar switches
it and remembers the choice in the browser.

![Dark theme](/img/console/overview-dark.png)
