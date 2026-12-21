---
sidebar_position: 26
description: Connect an agent's WhatsApp channel to a waxum session over a WebSocket, using the bridge_url JSON frame protocol (PicoClaw and compatible clients).
keywords:
  - WhatsApp bridge
  - WebSocket
  - PicoClaw
  - bridge_url
  - agent channel
---

# Messaging Bridge

**Since v0.18.0.**

Some agents (PicoClaw and other "claws") have a WhatsApp channel that does not
link a device itself. It dials a `bridge_url` over a WebSocket and exchanges
small JSON frames with whatever is on the other end. Waxum can be that other
end, so the agent shares a session you already paired instead of linking its
own device.

```
GET /api/v1/sessions/{session_id}/bridge/ws
```

## Connecting

Point the agent's `bridge_url` at the session:

```
ws://localhost:3451/api/v1/sessions/my-session/bridge/ws?token=YOUR_TOKEN
```

These clients dial a bare URL and cannot send an `Authorization` header, so
this route, and only this route, also accepts the bearer token as a `token`
query parameter. A client that can send headers should keep using
`Authorization: Bearer ...`.

:::warning Use a session-scoped token
A token in a URL ends up in places a header does not, such as proxy access
logs and waxum's own request log at `DEBUG` level. Mint a
[token scoped to this one session](./tokens) for the bridge rather than using
the superadmin token, and use `wss://` when the agent is on another machine.
:::

## Inbound frames

Every message the session receives that has text (or a caption) is pushed as
one text frame:

```json
{
  "type": "message",
  "from": "628123456789@s.whatsapp.net",
  "chat": "628123456789@s.whatsapp.net",
  "content": "hello",
  "id": "3EB0D7A57AA45E7D72FE2B",
  "from_name": "Budi"
}
```

| Field | Meaning |
|---|---|
| `from` | Who wrote it. In a direct chat it equals `chat`. |
| `chat` | The chat it arrived in. Differs from `from` only in a group, where it is the `@g.us` JID. |
| `content` | The text, or the caption of a media message. |
| `id` | WhatsApp message id. |
| `from_name` | The sender's display name; omitted when WhatsApp sent none. |

Not forwarded: the session's own messages, reactions, edits, deletes, poll
votes, and media without a caption. Use [webhooks](./webhooks) if you need
those.

## Outbound frames

Write a frame to send a text message:

```json
{ "type": "message", "to": "628123456789@s.whatsapp.net", "content": "hi there" }
```

`to` takes a phone number or a JID, exactly like
[`POST /messages/text`](./messages). Reply to a group by sending to the
`chat` value of the inbound frame. Frames whose `type` is not `message` are
ignored.

When a send fails, the socket stays open and the bridge answers with:

```json
{ "type": "error", "to": "628123456789@s.whatsapp.net", "error": "Session not connected" }
```

## Notes

- Any number of clients may connect to one session; each receives every
  inbound message.
- A client that reads too slowly skips events rather than stalling the
  session. Nothing is replayed after a reconnect.
- An unknown session id is refused with `404` before the upgrade.
