# Backend API

All endpoints are mounted at `/v2` (API Gateway route `ANY /v2/{proxy+}` on the `$default` stage). Authentication via Cognito JWT unless noted.

Module layout matches `src/app/`:

```
app.include_router(auth_router,   prefix="/v2/auth")
app.include_router(offers_router, prefix="/v2/offers")
app.include_router(user_router,   prefix="/v2/user")
```

## Conventions

| Rule          | Value                                       |
| ------------- | ------------------------------------------- |
| Auth header   | `Authorization: Bearer <cognito_jwt>`       |
| Content-Type  | `application/json`                          |
| Error format  | `{ "detail": "..." }` (FastAPI default)     |
| Pagination    | Cursor-based (`cursor`, `limit`)            |
| Rate limiting | Redis fixed window, one counter per path    |

## Auth — `/v2/auth`

Sign up and sign in happen in the PWA via Cognito directly. Only account deletion goes through the backend. On sign-up confirmation, a Cognito **post-confirmation** trigger provisions the backend `Users` record (default preferences), activates default market cells, and schedules the first match — so there is no client-facing "create account" endpoint. A lazy get-or-create on the first authenticated request is the fallback.

### Cognito JWT

Protected routes depend on `get_current_user` (`HTTPBearer` → `CognitoJwtVerifier`). `GET /v2/health` and `GET /v2/offers/{cell_id}/{offer_id}` do not.

The verifier accepts a Cognito **ID token** or **access token** for `COGNITO_APP_CLIENT_ID`.

| Check | Rule |
| ----- | ---- |
| Issuer | `https://cognito-idp.{AWS_REGION}.amazonaws.com/{COGNITO_USER_POOL_ID}` (`AWS_REGION` defaults to `eu-central-1`) |
| Signing key | JWKS at `{issuer}/.well-known/jwks.json`. Keys are cached on the verifier instance. An unknown `kid` fetches JWKS once more, then fails if the key is still missing. The cache is dropped when the container rebuilds clients for a new event loop. |
| Algorithm | `RS256` |
| Required claims | `exp`, `sub`, `token_use` |
| ID token (`token_use=id`) | `aud` must equal `COGNITO_APP_CLIENT_ID` |
| Access token (`token_use=access`) | `client_id` must equal `COGNITO_APP_CLIENT_ID` |
| Other `token_use` | Rejected (`refresh` included) |

PyJWT is called with `verify_aud` off. The ID-token `aud` check and the access-token `client_id` check in the table are the audience rules that run, which is why an access token (no `aud` claim) can pass. The dependency returns `sub`. The shared `httpx` client timeout is 15 seconds, so a slow JWKS fetch fails inside that budget.

| Situation | Status | `detail` |
| --------- | ------ | -------- |
| Missing `Authorization`, empty credentials, or a scheme other than `Bearer` | `401` | `Not authenticated`, with `WWW-Authenticate: Bearer` |
| Bad signature, expiry, issuer, `kid`, `token_use`, audience, or client id | `401` | Verifier message, for example `Invalid token: ...`, `Invalid token audience`, `Invalid token client_id`, `Invalid token_use claim` |
| JWKS request fails (HTTP error or timeout) | `401` | `Unable to fetch Cognito JWKS: ...` |
| `COGNITO_USER_POOL_ID` or `COGNITO_APP_CLIENT_ID` unset | `500` | `COGNITO_USER_POOL_ID is not configured` or `COGNITO_APP_CLIENT_ID is not configured` |

A JWKS outage is the same `401` as a bad token. There is no clock leeway on `exp`. After a successful check, the dependency schedules a session touch and does not await it (see [pipeline.md](pipeline.md#session-touch)).

### `DELETE /v2/auth/account`

Delete the authenticated user's account.

**Side effects:**

1. Delete Cognito user.
2. Delete `Users` record.
3. Delete all `UserOffers` for user.
4. Decrement market cell `activation_count` for user's cells.
5. Delete Redis keys `user:{id}:*`.

**Response:** `204 No Content`

---

## User — `/v2/user`

### `GET /v2/user/preferences`

Return current preferences.

**Response `200`:**

```json
{
  "countries": ["GR", "IT", "ES", "TR", "EG"],
  "departure_airports": [],
  "date_from": null,
  "date_to": null,
  "adults": 2,
  "children": [],
  "board": "all-inclusive",
  "min_stars": 2,
  "min_rating": 0,
  "duration_min": 5,
  "duration_max": null
}
```

### `PATCH /v2/user/preferences`

Update preferences. Saves immediately; triggers a debounced match via EventBridge Scheduler.

**Request body:** partial update (same fields as GET).

**Response `200`:** full preferences object.

**Side effects:** market cell activation updated; one-time schedule `match-{user_id}` upserted for `at(now + 15s)` (see [pipeline.md](pipeline.md#preference-debouncing-eventbridge-scheduler)).

### `POST /v2/user/push/enable`

Register Web Push subscription.

**Request:**

```json
{
  "subscription": {
    "endpoint": "...",
    "keys": { "p256dh": "...", "auth": "..." }
  }
}
```

**Response:** `204 No Content`

### `POST /v2/user/push/disable`

Disable push notifications.

**Response:** `204 No Content`

---

## Offers — `/v2/offers`

Read-only feed. No per-offer seen tracking.

### `GET /v2/offers`

Paginated, sortable offer list. Served from Redis (lazy sort ZSET) with DynamoDB hydration.

**Query parameters:**

| Param     | Default          | Values                                                                                   |
| --------- | ---------------- | ---------------------------------------------------------------------------------------- |
| `sort`    | `attractiveness` | `attractiveness`, `departure_date`, `price_total`, `price_per_day`, `rating`, `duration` |
| `order`   | `desc`           | `asc`, `desc`                                                                            |
| `limit`   | `20`             | 1–50                                                                                     |
| `cursor`  | —                | Opaque cursor from previous response                                                     |
| `country` | —                | ISO 3166-1 alpha-2 (for example `GR`). Must be a supported country code                  |
| `new`     | `false`          | `true` returns offers matched since the user's session boundary (`Users.new_since`)     |

`country` and `new=true` cannot be combined (`400`, detail `Cannot combine country and new filters`). An unsupported `country` is also `400`.

`country` filters on `MarketCells.country` (the cell's ISO code), not the display name in `offers[].country` (the first segment of `location`, such as `Greece`).

`new=true` keeps offers whose `UserOffers.matched_at` is greater than or equal to `Users.new_since`. A missing user record uses the request time as the cutoff, which returns an empty page. See [pipeline.md](pipeline.md#user-activity-and-inactivity).

Examples:

```
GET /v2/offers?country=GR&sort=price_total&order=asc
GET /v2/offers?new=true
```

Sold offers (`available = false`) are excluded from this feed under every filter. They remain on `GET /v2/offers/favorites` until the offer TTL expires.

**Response `200`:**

```json
{
  "offers": [
    {
      "offer_id": "a1b2c3...",
      "hotel_name": "Kakkos Terra Blue",
      "country": "Greece",
      "location": "Greece/Crete/Ierapetra",
      "departure_airport": "WAW",
      "departure_date": "2026-04-26",
      "return_date": "2026-05-03",
      "duration": 7,
      "board": "all-inclusive",
      "stars": 5,
      "rating": 4.2,
      "review_count": 544,
      "price_total": 6148,
      "price_per_person": 3074,
      "referral_url": "https://...",
      "image_urls": ["https://i.wakacje.pl/no-index/hotel/..."],
      "share_url": "https://wakacje-travelis.pl/offer/a1b2c3.../a1b2c3...",
      "favorited": false
    }
  ],
  "next_cursor": "eyJzY29yZSI6...",
  "feed_version": 42,
  "total_count": 125
}
```

`feed_version` lets the client detect feed changes (e.g. for in-app "new offers" badge). `total_count` indicates the total number of matched offers in the user's feed.

### `GET /v2/offers/{offer_id}`

Single offer detail for an offer in the user's feed.

**Behavior**: The backend looks up the `cell_id` associated with this `offer_id` in the `UserOffers` table for the authenticated user. If a match exists, it retrieves the offer from the `Offers` table using `(cell_id, offer_id)`.

**Response `200`:**

```json
{
  "offer_id": "a1b2c3...",
  "provider": "wakacje_pl",
  "external_offer_id": "916232",
  "hotel_name": "Kakkos Terra Blue",
  "country": "Greece",
  "region": "Crete",
  "location": "Greece/Crete/Ierapetra",
  "departure_airport": "WAW",
  "departure_date": "2026-04-26",
  "return_date": "2026-05-03",
  "duration": 7,
  "board": "all-inclusive",
  "stars": 5,
  "rating": 4.2,
  "review_count": 544,
  "price_total": 6148,
  "price_per_person": 3074,
  "price_per_day": 439,
  "attractiveness_score": 0.92,
  "available": true,
  "referral_url": "https://...",
  "image_urls": ["https://i.wakacje.pl/no-index/hotel/..."],
  "share_url": "https://wakacje-travelis.pl/offer/cell123/a1b2c3...",
  "favorited": false,
  "sources": [
    {
      "provider": "wakacje_pl",
      "external_offer_id": "916232",
      "price_total": 6148,
      "tour_operator": "Grecos"
    },
    {
      "provider": "wakacje_pl",
      "external_offer_id": "916240",
      "price_total": 6350,
      "tour_operator": "Itaka"
    }
  ],
  "scraped_at": "2026-04-20T06:00:00Z",
  "updated_at": "2026-04-20T06:00:00Z"
}
```

**Response `404`:** offer not in user's feed or does not exist.

### `GET /v2/offers/favorites`

Retrieve a list of the authenticated user's favorited offers.

**Query parameters:**

| Param    | Default | Values                               |
| -------- | ------- | ------------------------------------ |
| `limit`  | `20`    | 1–50                                 |
| `cursor` | —       | Opaque cursor from previous response |

**Response `200`:**
Same response schema as `GET /v2/offers` (returns a paginated list of favorited offers).

---

### `PUT /v2/offers/{offer_id}/favorite`

Mark an offer as favorited by the authenticated user.

**Query parameters:**

| Param     | Required | Description                                                                                         |
| --------- | -------- | --------------------------------------------------------------------------------------------------- |
| `cell_id` | No       | The market cell ID of the offer. Required if the offer is not currently in the user's matched feed. |

**Response `204`:** No Content

**Response `400`:** `cell_id` is missing and the offer is not in the user's matched feed (required for shared offer favoriting).

**Response `404`:** Offer detail not found in DB.

---

### `DELETE /v2/offers/{offer_id}/favorite`

Remove an offer from the authenticated user's favorites.

**Behavior**: If the offer is still in the user's matched feed, the `favorited` attribute is set to `false`. If the offer is no longer matched by preferences, the `UserOffers` row is deleted immediately.

**Response `204`:** No Content

**Response `404`:** Offer is not favorited or does not exist.

---

### `GET /v2/offers/{cell_id}/{offer_id}`

Single offer detail by cell and offer ID. Used for shared offer lookups (e.g. from the custom `share_url` format `/offer/{cell_id}/{offer_id}`). Does not require the offer to be in the calling user's personal matched feed.

**Behavior**: Fetches directly from the `Offers` table using `(cell_id, offer_id)`. Can be queried by unauthenticated requests (if sharing is public) or authenticated requests.

**Response `200`:** Same response schema as `GET /v2/offers/{offer_id}` above.

**Response `404`:** offer does not exist (expired or invalid).

---

## System

### `GET /v2/health`

**Response `200`:**

```json
{ "status": "ok" }
```

No authentication required.

## Middleware & Rate Limiting

Three separate mechanisms sit in front of route handlers:

1. **CORS:** Restricts API consumption to whitelisted origins (e.g. the PWA).
2. **JWT validation:** `get_current_user` on protected routes (see [Cognito JWT](#cognito-jwt)).
3. **Redis rate limiter:** A per-route FastAPI dependency (`RateLimiter`). It fails open.

### Redis key

```
rate_limit:{identifier}:{path}
```

`path` is `request.url.path` (no query string). Each path has its own counter, so `GET /v2/user/preferences` and `PATCH /v2/user/preferences` do not share the 10/minute budget.

`identifier` is chosen before signature verification:

1. When `Authorization` starts with `Bearer ` and the payload decodes with signature checks off and contains `sub`, the key is `user:{sub}`.
2. Otherwise the key is `ip:{request.client.host}`, or `ip:unknown` when the ASGI client is missing.

On API Gateway HTTP API (payload `2.0`), Mangum sets that host from `requestContext.http.sourceIp`. Callers behind one NAT share an IP bucket.

The user bucket is chosen from `sub` before `get_current_user` checks the signature, so a token that verification will reject still occupies `user:{sub}`. On `GET /v2/offers/{cell_id}/{offer_id}` (no JWT dependency), the 60/minute IP bucket applies when the request has no decodable `sub`.

The window is fixed. The limiter `INCR`s the key and reads `TTL`. When the count is `1` or the key has no expiry (`TTL == -1`), it sets `EXPIRE` to the route window (60 seconds on every limited route). `INCR` and `EXPIRE` are separate commands, so two concurrent first hits can each refresh the expiry. Over the limit, the response is `429` with `detail` `Too many requests. Please try again later.` and `Retry-After` set to the remaining TTL in seconds.

The limiter allows the request when `RATE_LIMITING_ENABLED` is false (default true), when `redis_client` is missing, or when the Redis commands raise.

### Configured Rate Limits

| Endpoint Group           | Route                                                                           | Rate Limit   |
| ------------------------ | ------------------------------------------------------------------------------- | ------------ |
| **Authentication**       | `DELETE /v2/auth/account`                                                       | 3 / minute   |
| **User Preferences**     | `GET /v2/user/preferences`<br>`PATCH /v2/user/preferences`                      | 10 / minute  |
| **User Notifications**   | `POST /v2/user/push/enable`<br>`POST /v2/user/push/disable`                     | 10 / minute  |
| **Offers Feed**          | `GET /v2/offers`                                                                | 100 / minute |
| **Offer Details**        | `GET /v2/offers/{offer_id}`                                                     | 100 / minute |
| **Favorites Feed**       | `GET /v2/offers/favorites`                                                      | 100 / minute |
| **Favorite Action**      | `PUT /v2/offers/{offer_id}/favorite`<br>`DELETE /v2/offers/{offer_id}/favorite` | 50 / minute  |
| **Shared Offer Details** | `GET /v2/offers/{cell_id}/{offer_id}`                                           | 60 / minute  |
| **System**               | `GET /v2/health`                                                                | No limit     |

## HTTP status codes

| Code  | Usage                                                                      |
| ----- | -------------------------------------------------------------------------- |
| `200` | Successful read or update                                                  |
| `204` | Successful delete / no body                                                |
| `400` | Validation error                                                           |
| `401` | Missing bearer token, or JWT rejected (including a failed JWKS fetch)     |
| `404` | Resource not found                                                         |
| `429` | Rate limited (`Retry-After` is the remaining window)                       |
| `500` | Internal error, including unset Cognito pool or app client id              |
