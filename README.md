# wacli #684: does whatsmeow #1437 keep the history notification until its messages are stored?

Everything here is loopback: no WhatsApp account or phone took part. The runs on a real account are in the `proof/684-peer-receipt` branch of this fork.

wacli `main` at `89c53c4c`, changed only in its test files, with two SDK versions:

- **current SDK**: whatsmeow `a05cc9d48b9a`, the one `main` and v0.31.0 use.
- **with 1437**: the same version plus the diff of whatsmeow #1437 at `f6d9ae7f`.

## What the test does

A local WebSocket server stands in for WhatsApp, and the test runs the real `wacli` binary against it. One on-demand history notification for a linked device (`category=peer`) is waiting. The server drops it after the first receipt, as WhatsApp did on the real account. The notification points to an encrypted chunk with one message, which wacli downloads from a local HTTP server.

Each case runs three processes in a row. Only the first one changes:

- `standalone`: `send text`, which leaves history for `sync`.
- `failed_insert`: `sync --once` with a SQLite trigger that rejects inserts into `messages`.
- `killed`: `sync --once`, killed with SIGKILL while the chunk downloads.

The other two are a normal `sync --once`. The first process must send no receipt. The second must store the message and then send one `hist_sync` and one `peer_msg`. The third must have nothing left to confirm.

## Run it

The test and the small patch it needs are in this branch. The two output files come from these commands.

```
git clone https://github.com/tulir/whatsmeow
git -C whatsmeow checkout a05cc9d48b9a
git -C whatsmeow fetch origin pull/1437/head
git -C whatsmeow diff a05cc9d48b9a...f6d9ae7f | git -C whatsmeow apply

git clone https://github.com/openclaw/wacli
cd wacli
git checkout 89c53c4c
git apply ../harness-patch.txt
cp ../peer_history_storage_test.go.txt internal/wa/peer_history_storage_test.go
export CGO_CFLAGS=-Wno-error=missing-braces
go test -tags sqlite_fts5 -count=5 -v -run TestPeerHistoryNotLost github.com/openclaw/wacli/internal/wa > ../current-sdk.txt

go mod edit -replace go.mau.fi/whatsmeow=../whatsmeow
go test -tags sqlite_fts5 -count=5 -v -run TestPeerHistoryNotLost github.com/openclaw/wacli/internal/wa > ../with-1437.txt
```

## Result

Five runs of each, on Linux.

| Case | Current SDK | With 1437 |
|---|---|---|
| `standalone` | `peer_msg` sent first, message not stored by either `sync` | passes |
| `failed_insert` | `peer_msg` sent first, message not stored by either `sync` | passes |
| `killed` | `peer_msg` sent first, message not stored by either `sync` | passes |

## Not tested

- A failed insert or a killed process on a real account.
- The history the phone sends right after linking.
- Several notifications waiting at once, or `sync --follow`.
- A power cut. After SIGKILL the operating system still finishes the writes it already has.
