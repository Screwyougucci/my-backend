# GC Hub Backend

Source snapshot for the Vercel backend used by the Neocities frontend.

## Routes

- `GET /api/chat` — returns the most recent 100 chat messages as `[{ "name": "...", "text": "..." }]`.
- `POST /api/chat` — accepts JSON `{ "name": "...", "text": "..." }`; validates inputs, rate-limits posts, stores messages in Redis, and publishes a chat event.
- `GET /api/events` — short-lived Server-Sent Events connection to the Redis `gc:chat` channel. It closes after 15 seconds so EventSource can reconnect instead of leaving a Vercel function running until timeout.
- `GET /api/videos?q=...` — searches the configured Piped instances and returns `{ results, providers }`. Thumbnails are direct `i.ytimg.com` URLs rather than the blocked Piped thumbnail proxy.
- `GET|HEAD /api/proxy?id=...&provider=...` — streams MP4 media with HTTP Range support. It tries YouTube's Android player API first and then Piped as a fallback.

## Environment variables

Required for chat and events:

- `KV_REST_API_URL`
- `KV_REST_API_TOKEN`

The code also accepts `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` as fallbacks.

Optional:

- `GC_MESSAGES_KEY` — overrides the Redis list key. Production defaults to `gc:messages`; Vercel Preview currently uses `gc:messages:preview-test` to keep preview tests away from production chat history.

No Blob storage token is required by this version.

## Data compatibility

The existing `gc:messages` Redis key is a Redis list. The chat handler uses `LRANGE`, `LPUSH`, and `LTRIM` so existing messages remain intact and the newest 100 messages are retained. API output is reversed into chronological display order for the current frontend.

## Known external limitation

Some YouTube videos return `LOGIN_REQUIRED` ("Sign in to confirm you're not a bot") from YouTube's player API and Piped. Those videos cannot be streamed by this server-side proxy until the upstream provider allows playback. The frontend's Direct mode remains separate from this Vercel proxy mode.
