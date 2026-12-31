# Sample event bodies

Made-up data. `data.link.url` is shortened here. The real one opens the client's page, so treat it like a password.

## link.created

A link is created, from the dashboard, the API or an AI assistant.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "link.created",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "active",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    }
  }
}
```

## link.opened

The client opens the link for the first time. Sent once per link.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "link.opened",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "active",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    }
  }
}
```

## grant.confirmed

The client confirms access to a platform. `platformId` says which one.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "grant.confirmed",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "active",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    },
    "platformId": "google"
  }
}
```

## client.stuck

The client has been on one step for two minutes. `platformId` says where. A good moment to offer help.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "client.stuck",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "active",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    },
    "platformId": "meta"
  }
}
```

## link.completed

Every platform on the link is done or skipped. Sent once per link, usually right after the last `grant.confirmed`.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "link.completed",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "completed",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    }
  }
}
```

## link.revoked

Someone in your agency revokes the link.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "link.revoked",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "revoked",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    }
  }
}
```

## grant.revoked

Grantlia looked again, about every six hours, and the access isn't there. Only for access it can check on the platform. `assetId` says which kind of account.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "grant.revoked",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {
    "link": {
      "id": "link_01mb5en1r1e04vpspmde3ey4t8",
      "url": "https://connect.grantlia.com/…",
      "status": "completed",
      "clientId": "cli_01mb5en1r1e04vpspf5vjyhz3s",
      "clientName": "Brightline Coffee",
      "clientEmail": "emma@brightline.example",
      "platformIds": [
        "google",
        "meta"
      ],
      "createdAt": "2026-12-22T09:02:11.000Z",
      "expiresAt": "2027-01-05T09:02:11.000Z"
    },
    "platformId": "google",
    "assetId": "google.ga4_property"
  }
}
```

## ping

Only when you select **Send test event**. `data` is empty.

```json
{
  "id": "evt_01mb5epjeae04vpt2fcxf9cwm1",
  "type": "ping",
  "createdAt": "2026-12-22T14:20:03.000Z",
  "data": {}
}
```
