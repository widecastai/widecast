# Social API — `/v1/up/...` (upload-post compatible)

**Synchronous, no credit charged, no approval step.** Read and answer comments, send and read DMs, run AutoDM monitors and read page data on the account's connected social profiles. The API is the same as [upload-post](https://docs.upload-post.com): same paths, query parameters, bodies and responses. Code written for upload-post works after changing two things:

| | upload-post | WideCast |
|---|---|---|
| Base URL | `https://api.upload-post.com/api` | `https://widecast.ai/app/dashboard/v1/up` |
| Key | `Authorization: Apikey <upload-post key>` | `Authorization: Bearer wc_live_...` (or `Apikey wc_live_...`) |

Everything after the base URL stays the same: `/uploadposts/comments`, `/uploadposts/dms/send`, `/analytics/{profile_username}` and so on. The upload-post reference describes each endpoint's fields and answers.

| Rule | Value |
|---|---|
| Profile | `user` / `profile_username` / `profile` left out: the account's main profile. A channel group is `<main profile>_<n>`. `GET /v1/up/uploadposts/users` lists the account's own profiles and connected accounts. Another account's profile: `403 widecast_profile_not_allowed` (the answer lists `allowed_profiles`). |
| Limits per plan | Requests per minute / engagement writes per UTC day: Starter **20 / 50**, Pro **40 / 100**, Business **80 / 200**, Enterprise **400 / 1000**. Engagement writes are `comments/create`, `comments/reply`, `comments/public-reply`, `dms/send`, `autodms/start` and `autodms/rules` (create); calls that fail do not count. Over a limit: `429 widecast_rate_limited` / `widecast_daily_limit` with `Retry-After`. |
| Your limits | `GET https://widecast.ai/app/dashboard/v1/up/usage` returns `plan`, `per_minute_limit`, `daily_writes_limit`, `daily_writes_used`, `daily_writes_remaining`, `resets_at`. Every answer also carries `X-RateLimit-Limit` / `-Remaining` / `-Reset` and `X-WideCast-Daily-Writes-Limit` / `-Remaining`. |
| Platform limits | Answers from the platform or upload-post come back unchanged, including `429` codes such as `daily_dm_limit` or `x_daily_write_limit` and their `Retry-After`. |
| Bodies | `application/json` or `multipart/form-data` (as upload-post expects). Other body types: `415 widecast_unsupported_body`. |

---

## Platforms

| Area | Platforms |
|---|---|
| Comments: list, reply (threaded with `comment_id`), delete, hide / unhide / like / unlike / edit | Facebook, Instagram, YouTube, LinkedIn, TikTok, X, Threads, Bluesky |
| Instagram private reply and public reply to a comment | Instagram |
| DMs: send, conversations, media, templates | Instagram, WhatsApp, Bluesky, Telegram (Facebook Messenger is not part of this API) |
| AutoDM: monitor one post, account-wide rules (Instagram) | Instagram, Facebook, TikTok, YouTube, Threads, Bluesky |
| Page and channel reads and settings | Facebook (ratings, tagged, visitor posts, insights, page info), Instagram, YouTube, LinkedIn, X, Threads, Bluesky, Pinterest, Reddit, TikTok, Google Business, Telegram |

---

## Read comments on a post

```bash
curl -sS "https://widecast.ai/app/dashboard/v1/up/uploadposts/comments?platform=facebook&post_id=123456789_987654321" \
  -H "Authorization: Bearer wc_live_REPLACE_ME"
```

Add `comment_id=<id>` to list the replies under one comment, `limit` and `after` to page.

## Reply to one comment

```bash
curl -sS -X POST "https://widecast.ai/app/dashboard/v1/up/uploadposts/comments/create" \
  -H "Authorization: Bearer wc_live_REPLACE_ME" \
  -H "Content-Type: application/json" \
  -d '{"platform": "facebook", "comment_id": "987654321_111", "message": "Thanks for asking! Details are in the link above."}'
```

With `post_id` or `post_url` instead of `comment_id` the comment goes on the post itself.

## Send a DM

```bash
curl -sS -X POST "https://widecast.ai/app/dashboard/v1/up/uploadposts/dms/send" \
  -H "Authorization: Bearer wc_live_REPLACE_ME" \
  -H "Content-Type: application/json" \
  -d '{"platform": "instagram", "recipient_id": "1784...", "message": "Hi! Here is the guide you asked for."}'
```

## Start an AutoDM monitor on one post

```bash
curl -sS -X POST "https://widecast.ai/app/dashboard/v1/up/uploadposts/autodms/start" \
  -H "Authorization: Bearer wc_live_REPLACE_ME" \
  -H "Content-Type: application/json" \
  -d '{"platform": "instagram", "post_url": "https://www.instagram.com/p/ABC123/", "reply_message": "Here is your guide: https://example.com/guide", "trigger_keywords": ["guide"]}'
```

`GET .../autodms/status` lists the account's own monitors. `pause`, `resume`, `stop`, `delete` and `logs` take a `monitor_id` from that list; a monitor of another account answers `404 widecast_not_found`.

---

## Not available on WideCast

These answer `403 widecast_endpoint_not_open`:

- connecting, renaming or removing profiles and social accounts (use WideCast's Connections), connect links (JWT);
- webhooks, notifications, teams and upload-post approvals;
- phone numbers, TikTok Ads, Telegram Stars, gifts and payments, Google Business owner changes;
- uploads and scheduling (publish with [`POST /v1/publish`](publish.md));
- lists that span every account (upload history, scheduled posts, upload status).

Unknown paths answer `404 widecast_endpoint_not_found`, a method the path does not have answers `405 widecast_method_not_allowed`.

## Errors added by WideCast

Same shape as upload-post: `{"success": false, "error": "...", "error_code": "..."}`.

| Status | `error_code` | Meaning |
|---|---|---|
| 403 | `widecast_profile_not_allowed` | The profile named is not one of this account's profiles. |
| 403 | `widecast_no_profile` | The account has no social profile yet. |
| 403 | `widecast_endpoint_not_open` | The endpoint exists on upload-post but is not open on WideCast. |
| 404 | `widecast_endpoint_not_found` | No such endpoint. |
| 404 | `widecast_not_found` | AutoDM monitor or rule not found for this account. |
| 405 | `widecast_method_not_allowed` | The path exists with other methods (see `Allow`). |
| 415 | `widecast_unsupported_body` | Send JSON or multipart/form-data. |
| 429 | `widecast_rate_limited` / `widecast_daily_limit` | WideCast limits above. |
| 502 | `widecast_upstream_unavailable` | The social API did not answer; try again in a minute. |

A missing or invalid WideCast key answers the usual `401` (`missing_api_key`, `invalid_api_key`).
