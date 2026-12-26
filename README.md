# wacli #684: is a history notification sent again after an early `peer_msg`?

Real WhatsApp Business account with a temporary linked device, 2026-12-26 04:26 to 04:47 UTC. Nothing here comes from the loopback server.

Two builds of wacli `main` at `89c53c4c`:

- **pinned**: whatsmeow `a05cc9d48b9a`, the version `main` and v0.31.0 use.
- **with 1437**: the same source plus the diff of whatsmeow #1437 at `f6d9ae7f`.

## Build

```
git clone https://github.com/tulir/whatsmeow
git -C whatsmeow checkout a05cc9d48b9a
git -C whatsmeow fetch origin pull/1437/head
git -C whatsmeow diff a05cc9d48b9a...f6d9ae7f | git -C whatsmeow apply

git clone https://github.com/openclaw/wacli
cd wacli
git checkout 89c53c4c
git apply ../diagnostic-patch.txt
cp ../wirelog_diag.go.txt internal/wa/wirelog_diag.go
go build -tags sqlite_fts5 -o ../wacli-pinned github.com/openclaw/wacli/cmd/wacli
go mod edit -replace go.mau.fi/whatsmeow=../whatsmeow
go build -tags sqlite_fts5 -o ../wacli-1437 github.com/openclaw/wacli/cmd/wacli
```

The patch does two things:

- With `WACLI_DIAG_LOG=FILE` it logs peer messages, their receipts and the server's acks. Message IDs are the first 6 hex digits of their SHA-256. Accounts appear as `own` or `other`; `WACLI_DIAG_OWN=PHONE,LID` says which are `own`.
- With `WACLI_DIAG_EXIT_AFTER_REQUEST=1`, `history backfill` exits as soon as the server accepts the request, so the phone's answer waits on the server.

## Each run

```
WACLI_DIAG_EXIT_AFTER_REQUEST=1 wacli history backfill --chat CHAT --count 10 --requests 1 --wait 20s
sleep 15
wacli groups info --jid GROUP        # standalone: receives the notification and defers it
sleep 3
wacli sync --once --idle-exit 8s
sleep 2
wacli sync --once --idle-exit 8s
```

`CHAT` already has messages in the store. The oldest one is where the request starts from.

## Result

| Build | During `groups info` | Next `sync --once` | `messages_stored` | New rows in the chat |
|---|---|---|---|---|
| pinned, 3 runs | `peer_msg` sent | not redelivered | 0, 0, 0 | 0, 0, 0 |
| with 1437, 3 runs | no receipt | same notification redelivered | 10, 10, 10 | 10, 10, 9 |

- In the pinned runs, `peer_msg` was the only receipt sent for the notification. The server's ack for it is in the log of run 2. In runs 1 and 3 `groups info` exited before an ack was logged.
- With 1437, `hist_sync` and `peer_msg` went out after the chunk was stored, the second one to the account's LID. The server acked both, and the last `sync --once` received nothing.
- All runs used one store and one session, in this order: pinned normal sync, pinned 1, 1437 1, pinned 2, 1437 2, 1437 3, pinned 3. A pinned run added no rows, so the next request started from the same oldest message. The two requests made after a notification that was not redelivered, both with the 1437 build, returned 10 messages each.
- `later-check.txt`: two more `sync --once`, 8 and 15 minutes after the last of those notifications. None of the three (`898df0`, `2ba58b`, `5f333e`) came back.
- `pinned-sdk-normal-sync.txt` is a first attempt with `doctor --connect` in place of `groups info`. It disconnected before the server sent the queue, so `sync --once` received the notification. The pinned build sent `peer_msg` 299 ms before the `history chunk stored` entry, and the server acked it 96 ms before that entry.

## Reading the logs

- Lines that start with `--` are step labels from the test script, translated from Spanish.
- `e3b0c4` is the hash of an empty ID: a note that belongs to no message.

## Not tested

- The history the phone sends right after linking.
- A crash or a failed insert during `sync`.
- An early `peer_msg` sent to the LID. 1437 changes both when the receipt goes out and where it goes.
- Other peer messages, such as recovered placeholders.
