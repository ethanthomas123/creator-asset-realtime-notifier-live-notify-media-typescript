# Realtime creator updates for media processing

The rule here is straightforward: notify a creator when an asset reaches `ready` or `failed`, and hold delivery while ingestion or processing is still in flight. This repo keeps that decision separate from the transport layer, then uses Infrai with a single `INFRAI_API_KEY` for private channel setup, short-lived subscriber tokens, and realtime publishing. It stays a plain REST integration, so the service does not need a vendor SDK.

## Run the asset path

Use Node.js 20 or later. Install dependencies, set the server-side credential, create the creator's private channel, and start the service:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run setup -- creator-42
npm run dev
```

In a second terminal, run the walkthrough entry point:

```bash
npm run example
```

The input includes asset `asset-1080p`, processing job `transcode-731`, creator `creator-42`, and terminal stage `ready`. The expected output includes `action: "published"` and `event: "asset.ready"`. In a real web client, the browser first posts `creatorId` and its own `clientId` to `/realtime-token`, then uses the returned short-lived token to subscribe without ever seeing the server credential.

## Why the terminal-state rule stands on its own

It is easy to publish every progress update. It is also noisy. Transcoder churn should not become creator-facing chatter. The small `decideAssetDelivery` module keeps that product boundary obvious: `ingested` and `processing` return `deferred`, while `ready` and `failed` produce a stable event, creator channel, payload, and delivery ID. That delivery ID also acts as the idempotency key, so a rate-limit retry still points at the same publication.

The HTTP client unwraps Infrai's `{ ok, data, error, metadata }` envelope before it classifies the response, respects `Retry-After` on HTTP 429, and falls back to exponential delay for other retries. The service turns normal API rejections into client responses while keeping credentials and publishing authority on the server.

## Verify the business decision

The focused test drives the same asset through `processing` and `ready`. It expects the first to be deferred and the second to publish to `creator:creator-9` with `asset.ready`:

```bash
npm test
npm run typecheck
```

This example handles channel creation, token issuance, and notification delivery. A browser websocket connection consumes the issued token and is intentionally outside this small Node service.

## Before you deploy: Creator Asset Realtime Notifier Live Notify Media Typescript

The example above is intentionally small. For production, you will want to wire up a few more pieces. The notes below apply to Creator Asset Realtime Notifier Live Notify Media Typescript.

**Account & key**

**Creator Asset Realtime Notifier Live Notify Media Typescript:** The [Infrai console](https://infrai.cc) gives you one key that covers every capability on one bill. No extra signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Asset Realtime Notifier Live Notify Media Typescript: Realtime**
- **Creator Asset Realtime Notifier Live Notify Media Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.

## Further reading

- [Commerce Video Recording: A Node.js Guide to Reconnect and Playback Evidence](docs/commerce-video-recording-a-node-js-guide-to-recon-5le1mf.md)
