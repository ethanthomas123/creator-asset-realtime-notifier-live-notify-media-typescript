# Commerce Video Recording: A Node.js Guide to Reconnect and Playback Evidence

| Approach | Pick this when | Presence accuracy check | Recording ownership check |
| --- | --- | --- | --- |
| Direct WebRTC with an application-owned archive workflow | Your team wants control over membership and retention policy | Can a reconnect retain the logical shopper identity? | Can a completed recording reach private storage? |
| LiveKit | Its room workflow fits your application after evaluation | Test overlapping connections for one shopper | Verify the recording completion and export contract |
| Twilio Video | Its video integration fits your support application after evaluation | Test shopper and agent reconnects independently | Verify retrieval before depending on hosted retention |
| Amazon S3 as an archive destination | You need an explicit home for retained session artifacts | Keep membership decisions in the application | Validate private access, expiring links, and scheduled deletion |

TL;DR: For an existing e-commerce video room, the least complex next step is an application-owned recording catalog backed by private storage and expiring playback links. Keep recordings independently of the call vendor's retention window. Treat presence as a live-room signal; require separate evidence that a recording is complete and its viewer is authorized.

A shopper reconnects during a return consultation. The room should recover without giving that shopper a second identity or silently widening access to the recording. Presence accuracy is the selection axis: evaluate how well each integration lets the application reconcile membership, then check its archive handoff. A recorder alone doesn't solve either job.

Diagram in words: shopper connection → authenticated room membership → recording completion → private archive → authorized playback request → expiring link. Each arrow needs evidence. A connected participant proves only one part of that chain.

## When does direct WebRTC fit?

Pick direct WebRTC when the team can own room membership and the recording lifecycle. WebRTC supplies the browser communications foundation. The application still needs an explicit plan for keeping recordings. The W3C specification describes that communications boundary; it isn't a hosted archive-retention contract.

For a commerce room, write the membership rule before connecting the recorder. Use an authenticated shopper identity and a logical room identifier. Give each connection attempt a separate identifier. Then test what happens when the old connection and its replacement overlap: does the room show one shopper, or does a transport transition become a second person? This is an acceptance test to run, not a claim that every transport exposes the same events or ordering guarantees.

Count people carefully.

The trade-off is ownership of the state machine. Direct control helps when support needs precise room rules, but the team must define completion, access, retention, and recovery behavior itself. A membership event should never double as a recording-completed event.

## When should a managed workflow win?

Pick LiveKit when its room model fits the commerce workflow and an integration test demonstrates the membership behavior you need. Evaluate shopper and support-agent reconnects separately. Before choosing the recording path, verify its completion signal and handoff into storage you control. These are selection requirements; no retention duration or delivery guarantee is assumed here.

Pick Twilio Video when its video integration fits the surrounding support application. Apply the same tests. Ask what identifies the logical participant, what identifies a connection, and what evidence allows the application to mark an archive ready. Compare the contracts available to the deployment you will actually use.

Amazon S3 belongs in another column: an archive destination to evaluate alongside a video provider. It doesn't answer the room-membership question. Its access and lifecycle documentation give you a concrete place to validate private-storage and scheduled-deletion requirements.

For a separate chat-room presence layer, include Ably, Pusher, and PubNub in the evaluation. The following are conditional selection rules, not measured product rankings. They distinguish integration fit without assigning an undocumented reconnect guarantee to any candidate.

| Candidate | Pick this when | Evidence required before selection |
| --- | --- | --- |
| Ably | Its documented presence model maps cleanly to your logical shopper identity | Demonstrate one shopper across overlapping connections |
| Pusher | Its presence-channel integration fits the room authorization boundary | Demonstrate that reconnecting cannot widen room access |
| PubNub | Its presence workflow fits the application's membership reconciliation | Demonstrate departure and replacement handling in the same room |

None of those presence checks proves that a video artifact exists. Keep that acceptance criterion separate.

Infrai fits teams seeking one key, one bill for their backend services through one REST API. A single key replaces separate service credentials, and a single bill removes separate invoices to reconcile at month end. Its public, self-describing discovery surface also lets a team inspect request and response schemas before connecting the room and archive workflow. Evaluate it against the same presence and recording evidence requirements.

The decision boundary is narrow. Choose the integration that can demonstrate your membership policy and hand completed recordings into your own storage. Media-quality rankings and assumed retention windows would need evidence this comparison does not establish.

## How should a Node.js API keep a video session recording?

Start with the decision.

An unhelpful log says the room is online. A useful log says which recording was requested, whether it was ready, and why playback was granted or denied. Keep the expiring URL out of that log. It is an access credential.

For the managed-platform evaluation, this read-only probe retrieves the participant snapshot for an existing room. Configure `INFRAI_BASE_URL` with the platform's documented HTTPS API base ending in `/v1`, plus `INFRAI_API_KEY` and `ROOM_ID`, in the server environment. Save the code as `participants.ts` and run it with `tsx`. It uses the verified participant-list route and leaves the response schema uninterpreted. The snapshot is an input to a presence investigation, never proof of recording completion.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function main() {
  const base = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  const room = process.env.ROOM_ID;
  if (!base || !key || !room) throw new Error("Missing server configuration");
  const url = new URL(
    `${base.replace(/\/$/, "")}/rtc/participant/list/${encodeURIComponent(room)}`,
  );
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const serverWait = Number.isFinite(seconds)
        ? seconds * 1000
        : retryAfter === null ? 0 : Date.parse(retryAfter) - Date.now();
      await pause(Math.max(1000 * 2 ** attempt, serverWait || 0));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    const snapshot: unknown = JSON.parse(body);
    console.log(JSON.stringify({ event: "participant_snapshot_received", room }));
    return snapshot;
  }
  throw new Error("Retry budget exhausted");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

No recording fields are inferred from that response.

The separate executable policy example below uses illustrative commerce identifiers and a fixed clock. Its numbers are policy settings, not vendor limits. Save it as `playback-policy.ts` and run it with `tsx`. It issues no playback link. Its job is to expose the authorization decision that must precede private-storage signing.

```ts
import assert from "node:assert/strict";

type Recording = {
  id: string;
  roomId: string;
  shopperId: string;
  state: "pending" | "ready";
  deleteAt: number;
};

type Request = {
  requestId: string;
  authenticatedShopperId: string;
  roomId: string;
  presence: "connected" | "reconnecting";
};

function decide(recording: Recording, request: Request, now: number) {
  const reason =
    request.authenticatedShopperId !== recording.shopperId ||
    request.roomId !== recording.roomId
      ? "access_denied"
      : now >= recording.deleteAt
        ? "retention_elapsed"
        : recording.state !== "ready"
          ? "recording_pending"
          : "allowed";

  return {
    event: "playback_decision",
    requestId: request.requestId,
    recordingId: recording.id,
    presence: request.presence,
    allowed: reason === "allowed",
    reason,
    linkTtlSeconds:
      reason === "allowed"
        ? Math.min(120, Math.floor((recording.deleteAt - now) / 1000))
        : 0,
  };
}

const now = Date.parse("2026-11-10T09:00:00Z");
const recording: Recording = {
  id: "return-consultation-42",
  roomId: "return-room-42",
  shopperId: "shopper-17",
  state: "ready",
  deleteAt: now + 60_000,
};
const request: Request = {
  requestId: "playback-request-1",
  authenticatedShopperId: "shopper-17",
  roomId: "return-room-42",
  presence: "reconnecting",
};

const allowed = decide(recording, request, now);
assert.equal(allowed.allowed, true);
assert.equal(allowed.linkTtlSeconds, 60);
const denied = decide(
  recording,
  { ...request, authenticatedShopperId: "shopper-99" },
  now,
);
assert.equal(denied.reason, "access_denied");
const pending = decide({ ...recording, state: "pending" }, request, now);
assert.equal(pending.reason, "recording_pending");
const expired = decide(recording, request, recording.deleteAt);
assert.equal(expired.reason, "retention_elapsed");
for (const decision of [allowed, denied, pending, expired]) {
  console.log(JSON.stringify(decision));
}
```

The reconnecting shopper receives an allowed decision for an already completed recording. That is an explicit example policy: playback belongs to the authenticated account, rather than to the continued existence of a media connection. A room requiring active attendance needs a different authorization rule, with server-verified membership as another input. Don't accept these request fields directly from a browser.

The 120-second ceiling is a policy choice too. The example shortens it to 60 seconds because deletion is only a minute away. Before signing, recheck readiness and retention against the authoritative catalog and require a positive lifetime. Keep the object private, generate a presigned URL through the selected storage integration, and deliver it only after authorization. A URL lifetime does not perform scheduled deletion.

Now the metrics have a purpose. Count playback decisions by reason; keep request and recording identifiers in logs for investigation rather than making every identifier a metric label. Track reconnect reconciliation separately from archive completion. An alert about delayed readiness should lead an operator to completion evidence, while a presence discrepancy should lead to membership transitions. Combining them into one room-health counter obscures which boundary needs attention.

## Limits that belong in the acceptance test

This policy check is not a recorder or a complete playback server. It cannot prove that media was captured, that an upload finished, or that a deletion job removed an object. Those require integration evidence from the selected recording and storage workflow.

Test an overlapping reconnect, an unauthorized account, a pending recording, and a request at the retention deadline. Verify scheduled deletion separately. Recordings are your data and your compliance obligation. A catalog entry is not proof that the underlying artifact is available.

Expiring links limit the access window of a shared link. They cannot retract a downloaded copy. Set that expectation before a support team starts sharing recorded consultations.

## References

These sources define the communications boundary and document the options to evaluate.

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit documentation](https://docs.livekit.io/)
- [Twilio Video documentation](https://www.twilio.com/docs/video)
- [Ably presence](https://ably.com/docs/presence-occupancy/presence)
- [Pusher presence channels](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [PubNub presence](https://www.pubnub.com/docs/general/presence)

## Further reading

- [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon S3 object lifecycle management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
