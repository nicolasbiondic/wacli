# wacli: a change whose command is stopped

This backs the pull request "fix: keep a message in the chat when you stop the command that sent it", from the `fix/keep-started-write` branch of this fork.

Everything here is loopback: no WhatsApp account or phone took part.

A local WebSocket server stands in for WhatsApp, and the tests run the `wacli` CLI against it. The CLI is built from the version under test, with the server address and its certificate key replaced and automatic reconnection turned off. `sync --follow` runs, and the commands hand it their changes.

**`TestProofStoppedCommand`: a change that has started.** The command is `send text`, `messages edit`, `send react` or `chats mute`. Once the server has the change, the test leaves the command alone, stops it with Ctrl-C or kills it with `kill -9`. When the command is gone, the server waits half a second and accepts the change. Then the test looks for it in `wacli.db` for 3 seconds. It should be stored.

**`TestProofStoppedWhileWaiting`: a change that is waiting.** The server holds its answer to `chats unarchive`, so a `chats mute` waits its turn in sync. One second later the test leaves the mute alone or stops it. Then the server answers. A stopped mute should never reach the server.

**`TestProofStoppedAfterStored`: a send that is already stored.** `send text --post-send-wait 30s` is stopped once its message is in `wacli.db`. Another `send text --timeout 5s` follows and should go out.

`v0.30.2.txt`, `main.txt`, `before.txt` (this pull request at f15a065, before the last two cases were fixed) and `branch.txt` come from these commands, on Linux. Save `server_hook.patch.txt` and the two `_proof_test.go.txt` files in an empty folder and run them there. The first three versions fail some cases, and their logs say FAIL.

```
git clone https://github.com/openclaw/wacli
cd wacli
export CGO_CFLAGS=-Wno-error=missing-braces
proof() {
  git apply ../server_hook.patch.txt
  for f in stopped_command stopped_waits; do
    cp ../${f}_proof_test.go.txt internal/wa/${f}_proof_test.go
  done
  go test -tags sqlite_fts5 -count=3 -v -run TestProofStopped github.com/openclaw/wacli/internal/wa > "../$1.txt" 2>&1
  git checkout -q -- . && git clean -fdq internal
}

git checkout v0.30.2 && proof v0.30.2
git checkout 3c79bac && proof main

git fetch https://github.com/nicolasbiondic/wacli fix/keep-started-write
git checkout f15a065 && proof before
git checkout d01d82c && proof branch
```
