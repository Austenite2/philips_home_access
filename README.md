# Philips Home Access (Home Assistant Integration)

Home Assistant custom integration for Philips Home Access WiFi locks.

This integration allows you to monitor and control Philips Home Access locks directly from Home Assistant.

> **Austenite2's fork** builds on [swils23/philips_home_access](https://github.com/swils23/philips_home_access),
> itself a fork of [rjbogz/philips_home_access](https://github.com/rjbogz/philips_home_access).
> swils23 added shared-account control, activity events, and PIN/sharing management
> (see [Fork additions](#fork-additions)). Austenite2 added a fix for the options
> dialog on current Home Assistant, reliable activity events and a "Last unlocked by"
> sensor (see [Austenite2's changes](#austenite2s-changes)), and has offered both
> changes to swils23 as pull requests.

## Features

- Lock and unlock your Philips Home Access lock
- View lock status
- Monitor battery level
- Monitor WiFi signal strength
- Automatic session expiration detection
- Repair flow support for re-authentication
- **Works from a shared account** — control the lock without logging the owner out
- **Activity events** — fire Home Assistant events on unlock/lock/alarm for notifications
- **PIN and sharing services** — create PINs, delete credentials, add/remove shares

## Austenite2's changes

### Options dialog works on Home Assistant 2025.12 and later

Opening the integration's **Configure** dialog gave a 500 error from Home
Assistant 2025.12, which no longer lets an options flow assign `config_entry`
itself. The options flow now leaves that to Home Assistant. The minimum Home
Assistant version is now 2024.11.

### Every activity record fires

The Activity event entity used to fire only the newest operation record per poll.
The lock auto-locks within seconds, so an unlock followed by a lock between two
polls produced only the lock event, and who unlocked was lost. Every new record
now fires, oldest first.

Records are classified from their numeric codes, confirmed against the Philips
app's Activities screen:

| Field | Value | Meaning |
|---|---|---|
| `eventCode` | 1 / 2 | locked / unlocked |
| `eventSource` | 4 | fingerprint |
| `eventSource` | 8 | remote command from the app or Home Assistant, fired as `app_unlock` |
| `eventSource` | 9 | inside handle, fired as `manual_unlock` |
| `userId` | 254 (with source 4) | master fingerprint |

The `user` and `pin_nickname` attributes carry the credential's name as set in
the Philips app (for example "Rose"), or "Master fingerprint". Previously `user`
showed the app account that enrolled the credential, usually an email address.
For a remote unlock, `user` is "App - " followed by the part of the sending
account before the @ (for example "App - alex" for alex@example.com), and the full account is in
an `account` attribute. The cloud labels remote unlocks with a placeholder PIN
name, "PIN code 01", which is ignored. The events also carry `user_id` and `time`.

### "Last unlocked by" sensor

Each lock gets a **Last unlocked by** sensor. Its state is the credential name of
the latest unlock: a name from the Philips app, "Master fingerprint", "Inside
handle", `App - <account>` for an unlock from the app or Home Assistant, or
"Unknown". Attributes: `method` (fingerprint, pin, inside handle, app or other),
`unlocked_at`, `user_id` and `record_id`, plus `account` (the full sending
account) for remote unlocks.

Use the sensor as an automation condition or on a dashboard, and the Activity
event entity as the trigger.

### Shared accounts and gateways

If your lock connects through a Wi-Fi gateway (for example a DDL505 lock paired to
a DDL208 gateway), share **the gateway as well as the lock** with the account the
integration uses. Without the gateway, status and activity still work, but lock
and unlock commands from Home Assistant never reach the lock.

Austenite2 tested these changes with a DDL505 lock through a DDL208 gateway.

## Fork additions

These are swils23's additions to the original integration.

### Shared-account control

The upstream note "you can not be logged in to the app and this integration at
the same time" is about a single account: logging in one place invalidates the
other's session. The fix is to share the lock to a **second** account in the
Philips app and configure the integration with that shared account — the owner's
app session then stays alive. Device discovery was made to see shared devices
(they arrive under a different key in the API), and lock/unlock works
identically from the shared account.

### Sharing management (working)

Services `philips_home_access.add_share` and `remove_share` (see `services.yaml`)
share a lock with another account and revoke it, using the North America
datacenter host (`api.homeaccesstech.com`) that ships as the default `app_host`.
Verified live. Removing a share only revokes the `shareId` you pass — existing
shares are left alone.

### Activity events (working)

Each lock gets an `event` entity that fires when a new operation record appears
(`POST /v3/device/operation-list`), so you can notify on activity — e.g. when the
door is unlocked. The cloud's event codes aren't fully documented, so the entity
exposes them raw (`event_code`, `event_type_code`, `event_source`, plus
`pin_nickname` when a PIN was used) for automations to match on precisely.

### Credential (PIN/fingerprint) services

Full PIN CRUD, verified live end to end:

- **List** — `POST /v3/device/key-list` returns `pwdList` (PINs) and
  `fingerprintList` (fingerprints), among other types.
- **Create** — `create_pin` service adds a numeric PIN (`insert-pwd` device
  programming + `ble-add-key-list` registry + `update-key-nickname`). The registry
  step replaces the whole credential set as one list, so create reads the current
  PINs **and fingerprints** and resends them all (PINs and fingerprints are
  distinguished by a type code) plus the new PIN — nothing is wiped. The new PIN
  takes the lowest free slot. Create still refuses on locks with credential types
  not yet supported (faces, cards, etc.) rather than wipe them.
- **Delete** — `delete_credential` service removes a credential by its slot
  number (`num` from the list). Targeted — it cannot affect any other slot.

The reverse-engineering that made this safe (the full-list-replace hazard, the
encrypted device step, the write signing/headers) is in
[`docs/reverse-engineering-notes.md`](docs/reverse-engineering-notes.md).

### The `tools/` and `../android-re/` helpers

`tools/` holds the discovery probes used to reverse-engineer the API; the shared
`android-re/` workbench (a rooted-emulator + mitmproxy + Frida setup usable by
other projects) is for capturing the one request needed to finish the
activity/PIN/sharing features. Both are documented in the RE notes.

## Supported Devices

rjbogz originally tested with:

- Philips Home Access WiFi Locks
  - This also includes locks that are controlled through a wifi gateway

rjbogz invites reports of which locks work, and help adding support for others.

## Notes

- You can not be logged in to the Philips Home Access app and this integration at the same time with the same account. Logging in to one will sign you out of the other. Use a second, shared account for the integration (see [Shared-account control](#shared-account-control)).
- rjbogz added only basic sensors at first, and was open to adding more support (getting other data about the lock, adjusting settings, etc.)
- This integration is a work in progress. rjbogz tested with only 1 lock, so testing was limited.
- The polling interval can be changed later from the integration's menu in Home Assistant.

## Installation

### Option 1: Install via HACS (recommended)

1. Open HACS in Home Assistant
2. Go to **Integrations**
3. Click the three-dot menu → **Custom repositories**
4. Add this repository: https://github.com/Austenite2/philips_home_access
5. Select category: **Integration**
6. Click **Install**
7. Restart Home Assistant

---

### Option 2: Manual installation

1. Copy the folder: custom_components/philips_home_access
2. Restart Home Assistant

---

## Configuration

1. Go to: Settings → Devices & Services → Add Integration
2. Search for: Philips Home Access
3. Enter:

- Username (email)
- Password
- Region

4. Click Submit

---

## Authentication Handling

This integration automatically detects when your session becomes invalid.

If you log in through the official Philips app, Home Assistant may require re-authentication. A Repair notification will appear allowing you to enter updated credentials.

---

## Entities Created

For each lock:

- Lock entity
- Battery sensor
- WiFi signal strength sensor
- Auto-Lock toggle
- Auto-Lock delay (10s-180s)
- Activity event entity (idle until the datacenter host is configured)
- Last unlocked by sensor


For each gateway:

- WiFi signal strength sensor

---

## Known Limitations

- Requires Philips cloud access
- Polling interval is configurable from 1 to 60 minutes
- Internet connection required

---

## Debug Logging

Add to `configuration.yaml`:

```
logger:
  logs:
    custom_components.philips_home_access: debug
```
