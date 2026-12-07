# Sceyt Call SDK

JavaScript SDK for real-time voice and video calls with WebRTC. This SDK works alongside the [SceytChat SDK](https://www.npmjs.com/package/sceyt-chat) to provide calling functionality.

## Table of Contents

* [Installation](#installation)
* [Prerequisites](#prerequisites)
* [Quick Start](#quick-start)
* [Client Settings](#client-settings)
* [Media Flow Types](#media-flow-types)
* [Call Methods](#call-methods)
* [Error Handling](#error-handling)
* [Call Events](#call-events)
* [Client Events](#client-events)
* [Call Management](#call-management)
* [Several Calls](#several-calls)
* [Remote Participant Control](#remote-participant-control)
* [Call Permissions](#call-permissions)
* [Call History (CDR)](#call-history-cdr)
* [Participant States](#participant-states)
* [Logging](#logging)
* [TypeScript Support](#typescript-support)
* [Source repository checks](#source-repository-checks)
* [License](#license)

## Installation

```bash
npm install sceyt-call
# or
yarn add sceyt-call
```

## Prerequisites

The Sceyt Call SDK requires the [SceytChat SDK](https://www.npmjs.com/package/sceyt-chat) to be installed and connected before initializing the call client. The chat client handles authentication and signaling for calls.

```bash
npm install sceyt-chat
```

```typescript
import SceytChat from 'sceyt-chat';

const chatClient = new SceytChat('{apiUrl}', '{appId}', '{clientId}');
await chatClient.connect('{accessToken}');
```

For detailed chat client setup, see the [sceyt-chat documentation](https://www.npmjs.com/package/sceyt-chat).

## Quick Start

```typescript
import SceytCallClient, { MediaFlow } from 'sceyt-call';

// Initialize call client with connected chat client
const callClient = new SceytCallClient(chatClient);

// Listen for incoming calls
callClient.on('invitedToCall', ({ call }) => {
  console.log(`Incoming call from ${call.createdBy}`);
  call.sendRinging();
  // Show incoming call UI...
});

// Start a call — prepare first, then join
const result = callClient.prepareCall('call-123', {
  mediaFlow: MediaFlow.P2P,
  participantIds: ['user1', 'user2'],
});
const call = result.data;
// Connecting at once; resolves once the server replies to the JOIN
const joined = await call?.join({ audioSettings: { publishAudio: true } });
if (!joined?.success) console.error('Join failed', joined?.error);

// Handle call events
call.on('callStateChanged', ({ state }) => {
  console.log(`Call state: ${state}`);
});

call.on('participantStateChanged', ({ participant, state }) => {
  console.log(`${participant.id} is now ${state}`);
});
```

## Client Settings

Pass the settings to change as the client's second argument (`CallClientConfig`); the others keep their defaults, which are the same on the Android, iOS and Web SDKs.

```typescript
const callClient = new SceytCallClient(chatClient, {
  maxVideoBitrateBps: 1_000_000,
  joinTimeoutMs: 30_000
});
```

| Setting | Default | What it does |
|---|---|---|
| `maxVideoBitrateBps` | 600 000 | The most the camera video may use, in bits per second |
| `maxScreenShareBitrateBps` | 750 000 | The most a screen share may use, in bits per second |
| `cameraFps` | 20 | The camera's highest frame rate |
| `screenShareFps` | 20 | The screen share's highest frame rate |
| `joinTimeoutMs` | 60 000 | How long `join()` waits for the server's reply before it ends the call and reports a timeout (code 9902) to its `errorCallback`; `null` waits as long as it takes |
| `signalMaxRetries` | 10 | How many times a signal that failed with an error worth retrying is sent again |
| `recoveryRetryDelayMs` | 4 000 | How long to wait between attempts to recover a dropped media connection |
| `recoveryTimeoutMs` | `null` | How long to keep recovering a dropped media connection before marking the participant disconnected; `null` keeps trying while the user is in the call |

## Media Flow Types

| Type | Description | Best For |
|------|-------------|----------|
| `MediaFlow.P2P` | Direct peer-to-peer connection | 1:1 calls |
| `MediaFlow.SFU` | Server-routed media (Selective Forwarding Unit) | Group calls |
| `MediaFlow.S2W` | SIP-to-WebRTC media processing | 1:1 calls |

## Call Methods

```typescript
// Audio controls
call.mute(true);       // Mute microphone
call.mute(false);      // Unmute (blocked if hard-muted by host or call audio is locked)
call.hold(true);       // Put on hold
call.hold(false);      // Resume: makes this the active call and holds the others (see Several Calls)
call.sendDtmf('1');    // Keypad tones (DTMF) to a phone menu in an S2W call (P2P and SFU don't negotiate them)

// Video controls
await call.enableVideo(true);
await call.startScreenShare();          // With the screen's audio when the browser gives it (mixed into the mic)
await call.startScreenShare(undefined, { shareDeviceAudio: false }); // Screen only
await call.stopScreenShare();

// Device selection
const cameras = await call.getAvailableVideoDevices();
await call.selectVideoDevice(cameras[0].deviceId);

const mics = await call.getAvailableAudioDevices();
await call.selectAudioDevice(mics[0].deviceId);

// Capture health is separate from the signaled mute state.
// After permission denial, an SDK-captured microphone is retried when browser
// microphone permission changes to granted. Retry remains available otherwise.
call.on('localAudioCaptureStatusChanged', ({ status, error }) => {
  if (status === 'failed') showMicrophoneError(error);
});
if (call.localAudioCaptureStatus === 'failed') {
  await call.retryLocalAudio();
}

// Participants: each resolves with the server's reply
const invited = await call.addParticipants(['user3', 'user4']);  // listed as Idle once the server accepts
const kicked = await call.kickParticipants(['user3']);
await call.switchToSFU();  // Upgrade P2P to SFU
```

## Error Handling

All methods return `CallClientResult<T>` with structured error information instead of throwing exceptions:

### Pattern 1: Check Result Success

```typescript
const result = await call.enableVideo(true);
if (!result.success) {
  console.error('Error:', result.error?.message);
  console.error('Code:', result.error?.code);
}
```

### Pattern 2: Use Error Callback

Some methods support optional error callbacks for real-time error feedback:

```typescript
const handleError = (result) => {
  if (result.error) {
    console.error(result.error.message, result.error.code);
  }
};

// Synchronous methods — check return value
const prepareResult = callClient.prepareCall('call-123', { mediaFlow: MediaFlow.P2P });
if (!prepareResult.success) console.error(prepareResult.error?.message);

// Join — await the JOIN reply; the error callback also gets the failure
const joinResult = await call.join({ audioSettings: { publishAudio: true } }, handleError);
if (!joinResult.success) console.error(joinResult.error?.message);

// Create without joining — await the result for errors
await call.create();

// Ringing notification — optional async signal error callback
call.sendRinging(handleError);

// Reject — optional async signal error callback
call.reject('busy', handleError);

// Async methods — await result + optional async signal error callback
const videoResult = await call.enableVideo(true, handleError);
await call.startScreenShare(handleError);
await call.stopScreenShare(handleError);
call.mute(true, handleError);
await call.switchToSFU(handleError);
```

**Methods Supporting Error Callbacks:**
- `callClient.prepareCall(callId, options?)` — check return value
- `call.join(options, errorCallback?)` — the call becomes Connecting at once; the promise resolves once, with the call when the server's JOIN reply makes it Connected, or with the error: at once for a closed call; otherwise when the server refuses the JOIN, after `joinTimeoutMs` with no reply (microphone capture included, also while signaling is offline), or when the join ends first (left, closed, kicked, not answered). The callback is called once with `{ error }` for each failure. On a call already Connecting or Connected it resolves with the call at once. A microphone that can't be captured doesn't stop the join; `localAudioCaptureStatus` becomes `failed`
- `call.create()` — await result for server CREATE errors
- `call.sendRinging(errorCallback?)` — signal error delivered via callback
- `call.reject(reason?, errorCallback?)` — signal error delivered via callback
- `call.enableVideo(enabled, errorCallback?)` — camera/signal errors via callback
- `call.startScreenShare(errorCallback?, options?)` — screen share errors via callback; `options.shareDeviceAudio` (default true) asks for the screen's audio too, mixed into the microphone so `mute()` and `hold()` silence both
- `call.stopScreenShare(errorCallback?)` — signal errors via callback
- `call.mute(mute, errorCallback?)` — signal errors via callback; returns error immediately if hard-muted
- `call.switchToSFU(errorCallback?)` — await the server's reply; errors also via callback
- `call.addParticipants(ids, errorCallback?)`, `call.kickParticipants(ids, errorCallback?)` — await the server's reply; errors also via callback
- The owner controls (below) — await the server's reply; errors also via callback
- `call.leave()` — no callback, check return value

**Commands that wait for the server's reply** (`addParticipants`, `switchToSFU`, `kickParticipants` and the owner controls) return a promise that settles exactly once: with the reply, with a call-state error at once, or with a `BadRequest` (4006) if the join ends before the reply. `addParticipants` and `switchToSFU` made before the call has a session are sent after the JOIN reply. `kickParticipants` and the owner controls are sent once, with no retry: while signaling is offline they fail at once with a `NetworkError` (9901), one still waiting to be sent when signaling drops fails the same way, and a server error goes straight to the app. `kickParticipants` on a call with no session yet is refused at once (4006). `create()` and `callClient.fetchCall()` are sent once the same way.

**All Error Codes:**

| Code | Error Type | Cause | Solution |
|------|-----------|-------|----------|
| 4000 | `BadSignal` | Invalid signal format | Check signal parameters |
| 4001 | `CallNotFound` | Call not found in system | Verify call ID exists |
| 4002 | `ParticipantNotFound` | Participant not in call | Check participant exists |
| 4003 | `NotAllowed` | Operation not allowed in state | Verify call state |
| 4004 | `ParticipantAlreadyExists` | Participant already in call | Don't add duplicates |
| 4005 | `NotAllowed` | Permission denied by user | Enable in browser settings |
| 4006 | `BadRequest` | Invalid request parameters, or an action the call state doesn't allow | Fix parameters, or wait for the call state the action needs (below) |
| 5001 | `InternalError` | Server-side error | Retry (resendable) |
| 9901 | `NetworkError` | Network connectivity lost | Check connection (resendable) |
| 9902 | `Timeout` | Operation timed out | Retry (resendable) |
| 9903 | `NetworkError` | Network error occurred | Check connection (resendable) |
| 9904 | `NetworkError` | Network error occurred | Check connection (resendable) |

**Call states each action needs:**

An action called in a call state that doesn't allow it changes nothing and sends no signal. It returns `{ success: false, error }` with a 4006 `BadRequest` error, which is also passed to its `errorCallback`. A closed call allows none of them.

| Action | Allowed while the call is |
|---|---|
| `reject()` | `idle` |
| `sendRinging()` | `idle` or `connecting` |
| `leave()`, `mute()`, `hold()`, `enableVideo()`, `startScreenShare()`, `addParticipants()` | `connecting` or `connected` |
| `switchToSFU()`, `sendDtmf()` | `connected` |
| `muteRemoteParticipant()`, `muteAllRemoteParticipants()`, `disableRemoteParticipantVideo()`, `disableAllRemoteParticipantsVideo()`, `updateCallPermissions()`, `updateParticipantPermissions()` | `idle`, `connecting` or `connected` |

`join()` on a closed call is refused the same way. On a call that is already `connecting` or `connected`, it returns `{ success: true, data: call }` and sends no second JOIN.

## Call Events

```typescript
call.on('audioTrackAdded', ({ participant, track }) => {
  // Play participant's audio
  const audio = new Audio();
  audio.srcObject = new MediaStream([track]);
  audio.play();
});

call.on('videoTrackAdded', ({ participant, track }) => {
  // Display participant's video
  videoElement.srcObject = new MediaStream([track]);
});

call.on('videoTrackRemoved', ({ participant, track }) => {
  // The track ended, was replaced (its replacement comes in videoTrackAdded), or the participant's tracks were cleared
  const stream = videoElement.srcObject;
  if (stream instanceof MediaStream && stream.getTracks().includes(track)) videoElement.srcObject = null;
});

call.on('participantEvent', ({ participant, event, changedBy }) => {
  // event: 'Mute' | 'Unmute' | 'Hold' | 'VideoEnabled' | 'VideoDisabled' |
  //        'ScreenSharingStarted' | 'ScreenSharingStopped' | etc.
  // changedBy: userId of whoever triggered the change (e.g. a host muting a participant)
});

call.on('activeSpeakersChanged', ({ activeSpeakers }) => {
  // Handle active speaker detection
});

call.on('sessionRenewed', ({ call, sessionId }) => {
  // Fired when the server assigns a new sessionId to an existing call
});

call.on('callPermissionsUpdated', ({ call, permissions }) => {
  // Fired when the host updates call-level audio/video permissions
  console.log('Audio allowed:', permissions.allowPublishAudio);
  console.log('Video allowed:', permissions.allowPublishVideo);
});

call.on('participantPermissionsUpdated', ({ call, participant, permissions }) => {
  // Fired when a participant's individual permissions are updated by the host
  console.log(`${participant.id} canPublishAudio: ${permissions.canPublishAudio}`);
  console.log(`${participant.id} canPublishVideo: ${permissions.canPublishVideo}`);
});
```

Each track event carries its track, for remote participants and the local one alike. A participant's tracks are reported removed when they leave, when recovery gives up on their connection, and when the call ends for this device.

## Client Events

```typescript
callClient.on('invitedToCall', ({ call }) => {
  // Handle incoming call
});

callClient.on('ongoingCallsUpdated', ({ calls }) => {
  // Handle call list updates
});

callClient.on('activeCallChanged', ({ call }) => {
  // The call the user is talking in changed; null when none is
});
```

## Call Management

```typescript
// Prepare a call (placed in prepareCalls, no media yet)
const result = callClient.prepareCall('call-123', {
  mediaFlow: MediaFlow.SFU,
  participantIds: ['user1'],
});
const call = result.data;

// Join — moves call from prepareCalls to ongoingCalls; resolves with the JOIN reply
await call?.join({ audioSettings: { publishAudio: true } });

// Create without joining (sends invites to participants)
await call?.create();

// Accept an incoming call
callClient.on('invitedToCall', ({ call }) => {
  call.join({ audioSettings: { publishAudio: true } });
});

// Reject / leave
call?.reject('busy');
call?.leave();

// All calls in progress
const ongoingCalls = callClient.ongoingCalls;

// The one the user is talking in, or null
const activeCall = callClient.activeCall;

// Active speakers on a call (updated via 'activeSpeakersChanged' event)
const speakers = call?.activeSpeakers;

// Fetch a call by ID (local first, then server)
const { data } = await callClient.fetchCall('call-id');
```

## Several Calls

A user can be in several calls at once, but talks in only one: the **active call**, `callClient.activeCall`.

- Joining a call makes it the active call. The client's other ongoing calls that aren't on hold are put on hold (`hold(true)`: HOLD is sent, their microphone is off and their remote audio is silent).
- `call.hold(false)` on a held call makes it the active call, and puts the active one on hold.
- `call.hold(true)` on the active call, or ending it (leave, kick, close), leaves no call active. The held calls stay on hold until the app unholds or joins one.
- A JOIN that fails leaves the active call as it was.

`activeCallChanged` reports each change.

```typescript
callClient.on('activeCallChanged', ({ call }) => {
  showCallScreen(call); // null when no call is active
});

// Switch back to a held call
heldCall.hold(false);
```

## Remote Participant Control

Host participants can mute, disable video, or update permissions for other participants in the call. Each method returns a promise of the server's reply (`CallClientResult<boolean>`) and accepts an optional error callback. They are sent once: while signaling is offline they fail at once.

### Mute / Unmute Remote Participants

```typescript
// Mute a specific participant (soft-mute — they can unmute themselves)
const result = await call.muteRemoteParticipant('user1');
if (result.error) showError(result.error);

// Mute all participants at once
call.muteAllRemoteParticipants();
```

### Disable Video for Remote Participants

```typescript
// Disable video for a specific participant
call.disableRemoteParticipantVideo('user1');

// Disable video for all participants
call.disableAllRemoteParticipantsVideo();
```

### Update Participant Permissions

```typescript
import type { IParticipantPermissions } from 'sceyt-call';

// Grant or revoke individual publish permissions
call.updateParticipantPermissions('user1', {
  canPublishAudio: true,
  canPublishVideo: false,
});
```

## Call Permissions

The host can lock audio or video at the call level, preventing all participants from publishing.

```typescript
import type { ICallPermissions } from 'sceyt-call';

// Update call permissions
call.updateCallPermissions({ allowPublishAudio: false, allowPublishVideo: true });
```

Current call-level permissions are exposed on the `call.permissions` property:

```typescript
console.log(call.permissions?.allowPublishAudio); // boolean | undefined
console.log(call.permissions?.allowPublishVideo); // boolean | undefined
```

### Participant-level media state

Each participant now exposes a structured `mediaState` object instead of the old flat `muted`, `videoEnabled`, and `screenSharing` boolean fields:

```typescript
const p = call.participants[0];

console.log(p.mediaState?.audio.enabled);           // mic on/off
console.log(p.mediaState?.video.enabled);           // camera on/off
console.log(p.mediaState?.screenShare.enabled);     // screen share on/off

// changedBy tells you who last changed the state (e.g. a host action)
console.log(p.mediaState?.audio.changedBy);

// Individual publish permissions assigned by the host
console.log(p.permissions?.canPublishAudio);
console.log(p.permissions?.canPublishVideo);
```

## Call History (CDR)

```typescript
import { CDRRequestOrder } from 'sceyt-call';

const query = new callClient.RecentCallQueryBuilder()
  .setOrder(CDRRequestOrder.DESC)
  .limit(20)
  .build();

const { records, hasNext } = await query.loadNextPage();

records.forEach(record => {
  console.log(`Call: ${record.callId}`);
  console.log(`Duration: ${record.endedAt - record.startedAt}ms`);
  console.log(`Participants: ${record.participants.length}`);
});
```

## Participant States

| State | Description |
|-------|-------------|
| `Idle` | Not actively participating |
| `Ringing` | Device is ringing |
| `Joined` | In the call |
| `Left` | Left the call |
| `Declined` | Declined invitation |
| `Kicked` | Removed by another user |
| `NoAnswer` | Did not answer |

## Logging

```typescript
callClient.onLog((entry) => {
  console.log(`[${entry.level}] ${entry.prefix}: ${entry.message}`);
});
```

## TypeScript Support

Full TypeScript support with exported types:

```typescript
import type {
  Call,
  Participant,
  JoinCallOptions,
  CreateCallOptions,
  CallEventMap,
  CallClientEventMap,
  ICallDetailRecord,
  ICallPermissions,
  IParticipantPermissions,
  IParticipantMediaState,
  IMediaState,
  ParticipantState,
  CallState,
  MediaFlow
} from 'sceyt-call';
```

## Source repository checks

GitHub Actions and GitLab CI run lint, unit tests, TypeScript checks, and a production build. Pull requests and merge requests require 80% coverage of changed executable SDK lines and of the branches on them. The build also compares bundled TypeScript declarations with the reviewed public API snapshot. Backend integration tests run separately in GitHub Actions; browser-specific media behavior still needs testing in real browsers.

## License

See the [LICENSE](LICENSE) file for details.
