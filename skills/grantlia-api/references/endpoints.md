# Endpoints

All paths start with `https://api.grantlia.com/v1`. **Write** means the key needs read-and-write access.

| Request | What it does | Key |
| --- | --- | --- |
| `GET /key` | Check a key | Read |
| `POST /links` | Create a link | Write |
| `GET /links` | List links | Read |
| `GET /links/{linkId}` | Get a link | Read |
| `POST /links/{linkId}/revoke` | Revoke a link | Write |
| `POST /links/{linkId}/remind` | Send a reminder | Write |
| `GET /link-templates` | List templates | Read |
| `POST /link-templates` | Create a template | Write |
| `GET /link-templates/{templateId}` | Get a template | Read |
| `PATCH /link-templates/{templateId}` | Change a template | Write |
| `DELETE /link-templates/{templateId}` | Delete a template | Write |
| `GET /clients` | List clients | Read |
| `GET /clients/{clientId}` | Get a client | Read |
| `PATCH /clients/{clientId}` | Change a client | Write |
| `GET /clients/{clientId}/help-requests` | List help requests | Read |
| `GET /activity` | List activity | Read |
| `GET /activity/export` | Export activity | Read |
| `GET /access` | List granted access | Read |

## Filters

Combine filters with `&`. An item must match all of them. `q` searches names, and needs encoding. `from` and `to` are UTC days, as `YYYY-MM-DD`, both included.

### GET /links

- `q`
- `status`: `waiting`, `draft`, `closed`
- `platform`
- `sort`: `newest`, `expiry`, `progress`
- `clientId`
- `page`: a whole number

### GET /clients

- `q`
- `view`: `active`, `archived`
- `page`: a whole number
- `handledBy`
- `health`: `needs_you`, `waiting`, `all_set`, `no_open_link`

### GET /activity

- `kind`: `links`, `access`, `clients`, `accounts`, `team`, `webhooks`, `support`
- `who`
- `from`
- `to`
- `q`
- `clientId`
- `page`: a whole number
- `limit`: a whole number

### GET /activity/export

- `kind`: `links`, `access`, `clients`, `accounts`, `team`, `webhooks`, `support`
- `who`
- `from`
- `to`
- `q`
- `clientId`

### GET /access

- `clientId`
- `platformId`
