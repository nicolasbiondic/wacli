# wacli: sync --follow that stays offline

This backs the pull request "fix: bring sync --follow back online when a reconnect fails", from the `fix/reconnect-offline-sync` branch of this fork.

Everything here is loopback: no WhatsApp account or phone took part. The branch was run at `19cdaf9`, and `main` at `3c79bac`.

A local WebSocket server stands in for WhatsApp, and `TestProofOffline` runs the `wacli` CLI against it with `sync --follow`. The CLI is built from the version under test, with the server address and its certificate key replaced. whatsmeow's own reconnect stays on, as in normal use.

Each case takes sync offline in a different way. Then the server accepts connections again, with one message waiting for the account. The test waits up to 180 seconds for sync to come back, looks for that message in `wacli.db`, and runs `send text`. It also records how many connections were open at once. For a refused login it adds when each new login came, counted from the first refusal, and the lines of sync's output that have the code.

- `send`: the device lookup for a `send text` fails, so sync reconnects to try again, and the server refuses that connection.
- `handshake`: the server closes the first connection as its handshake ends. whatsmeow misses that close only if it comes within microseconds, so this case adds a 50 ms pause at that point.
- `515`: the server asks for a reconnect with code 515 and refuses it for 5 seconds.
- `auto-reconnect`: the server drops the connection and refuses new ones for 70 seconds. sync and whatsmeow both keep trying.
- `ban`: a temporary ban that ends after 90 seconds.
- `ban-longer`: a ban of 90 seconds, the same again, and then one of 24 hours, so sync should print two lines. Three of the six runs use `--events`.
- `ban-negative`: a temporary ban whose end is `-1`.
- `outdated`: the server says the client is outdated (405).
- `409`: the server rejects the client, and gives that answer to every login for 5 minutes.
- `400`: the same with code 400.
- `healthy`: nothing happens for 180 seconds.

`--max-reconnect` is left at its default of 5 minutes, so on the branch sync ends before the server accepts it again in `ban-longer`, `409` and `400`. The log then has the exit code and the error. `branch-no-limit.txt` has those three with `--max-reconnect 0`.

In 0.21.0 and earlier, the `send text` at the end brings sync back. The test counts new connections and the waiting message before that send.

Each case runs six times, starting nine seconds apart, so the outage falls at a different point of sync's one-minute check.

## The limit

`TestProofLimit` answers every login with a 400, without end, and waits for sync to give up: with `--max-reconnect 2m` for up to 4 minutes, and with the default of 5 minutes for up to 7. It does the same with a 503 and `2m`. The time counts from the first refusal. Three runs each.

## Ctrl-C while sync reconnects

In `TestProofCtrlC` another client takes the session over. sync closes its connection and makes a new one itself, and whatsmeow doesn't reconnect in this case. The server takes that connection, reads the handshake and never answers. Two seconds later `sync --follow` gets SIGINT. The trace has what sync printed, when the server saw the connection close, the exit code, and the connections of the next 10 seconds. It leaves out the lines about storage limits and app state. Three runs.

## A command stopped during the reconnect

`TestProofStoppedReconnect` covers one more way to go offline. `send react` fails its device lookup, so sync reconnects to try again, and the command is left alone, stopped with Ctrl-C or killed with `kill -9` while sync is dialing. The reaction of a stopped command should not go out. Sync should come back within 90 seconds, send the next `send text` and store a message that comes in after it. whatsmeow's own reconnect is off here. It runs three times. On `main` the stopped cases fail, and the log says FAIL.

## How to run it

The output files come from these commands, on Linux. Save `server_hook.patch.txt` and the four `_proof_test.go.txt` files in an empty folder and run them there. Don't start them with `&` from a script: bash then ignores SIGINT for them, and the Ctrl-C of the last test doesn't reach `send react`.

```
git clone https://github.com/openclaw/wacli
export CGO_CFLAGS=-Wno-error=missing-braces
git -C wacli fetch https://github.com/nicolasbiondic/wacli fix/reconnect-offline-sync
git -C wacli worktree add ../main 3c79bac
git -C wacli worktree add ../branch 19cdaf9
for v in v0.7.0 v0.21.0 v0.22.0; do git -C wacli worktree add ../$v $v; done
git -C wacli checkout 3c79bac
for f in offline limit; do cp ${f}_proof_test.go.txt wacli/internal/wa/${f}_proof_test.go; done
(cd wacli/internal/wa && go test -c -tags sqlite_fts5 -o offline.test)
proof() {
  (export WACLI_SOURCE="$PWD/$1" PROOF_CASES="$2"; cd wacli/internal/wa && ./offline.test -test.timeout 60m -test.parallel 64 -test.v -test.run "${3:-TestProofOffline}") > "${4:-$1}.txt" 2>&1
}
stopped() {
  git -C "$1" apply "$PWD/server_hook.patch.txt"
  for f in stopped_reconnect stopped_waits; do cp ${f}_proof_test.go.txt "$1/internal/wa/${f}_proof_test.go"; done
  (cd "$1/internal/wa" && go test -c -tags sqlite_fts5 -o stopped.test && ./stopped.test -test.timeout 60m -test.count=3 -test.v -test.run TestProofStoppedReconnect) > "stopped-$1.txt" 2>&1
}

proof main
proof branch
PROOF_SYNC_ARGS="--max-reconnect 0" proof branch ban-longer,409,400 TestProofOffline branch-no-limit
for v in main branch; do
  proof $v "" TestProofLimit limit-$v
  proof $v "" TestProofCtrlC ctrl-c-$v
done
for v in v0.7.0 v0.21.0 v0.22.0; do proof $v send,515; done
stopped main
stopped branch
```
