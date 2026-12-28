# wacli: a change whose command is stopped

This backs the pull request "fix: keep a message in the chat when you stop the command that sent it", from the `fix/keep-started-write` branch of this fork.

Everything here is loopback: no WhatsApp account or phone took part.

A local WebSocket server stands in for WhatsApp, and the tests run the `wacli` CLI against it. The CLI is built from the version under test, with the server address and its certificate key replaced and automatic reconnection turned off. `sync --follow` runs, and the commands hand it their changes.

**`TestProofStoppedCommand`: a change that has started.** The command is `send text`, `messages edit`, `send react` or `chats mute`. Once the server has the change, the test leaves the command alone, stops it with Ctrl-C or kills it with `kill -9`. When the command is gone, the server waits half a second and accepts the change. Then the test looks for it in `wacli.db` for 3 seconds. It should be stored.

**`TestProofStoppedWhileWaiting`: a change that is waiting.** The server holds its answer to `chats unarchive`, so a `chats mute` waits its turn in sync. One second later the test leaves the mute alone or stops it. Then the server answers. A stopped mute should never reach the server.

**`TestProofStoppedAfterStored`: a send that is already stored.** `send text --post-send-wait 30s` is stopped once its message is in `wacli.db`. Another `send text --timeout 5s` follows and should go out.

**`TestProofStoppedUpload`: an upload.** The command is `send file`, `send voice`, `send sticker` or a `send text` with a link, whose preview has a thumbnail. A local HTTPS server takes the upload and serves the linked page. The command is stopped while that server holds its answer, or later, while the WhatsApp server holds its answer to the message. Stopped during the upload, the message should never reach the server. Stopped after that, it should be stored.

`v0.30.2.txt`, `main.txt` and `branch.txt` come from these commands, on Linux. Save `server_hook.patch.txt` and the three `_proof_test.go.txt` files in an empty folder and run them there. The first two versions fail some cases, and their logs say FAIL.

```
git clone https://github.com/openclaw/wacli
cd wacli
export CGO_CFLAGS=-Wno-error=missing-braces
proof() {
  git apply ../server_hook.patch.txt
  for f in stopped_command stopped_waits stopped_upload; do
    cp ../${f}_proof_test.go.txt internal/wa/${f}_proof_test.go
  done
  go test -tags sqlite_fts5 -count=3 -v -run TestProofStopped github.com/openclaw/wacli/internal/wa > "../$1.txt" 2>&1
  git checkout -q -- . && git clean -fdq internal
}

git checkout v0.30.2 && proof v0.30.2
git checkout 3c79bac && proof main

git fetch https://github.com/nicolasbiondic/wacli fix/keep-started-write
git checkout d6c54c2 && proof branch
```
