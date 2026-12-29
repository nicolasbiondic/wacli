# wacli: a message whose command is stopped

This backs the pull request "fix: keep a message in the chat when you stop the command that sent it", from the `fix/keep-started-write` branch of this fork.

Everything here is loopback: no WhatsApp account or phone took part.

A local WebSocket server stands in for WhatsApp, and the tests run the `wacli` CLI against it. The CLI is built from the version under test, with the server address and its certificate key replaced and automatic reconnection turned off. `sync --follow` runs, and the commands hand it their messages. A command is left alone, stopped with Ctrl-C or killed with `kill -9`.

**`TestProofStoppedCommand`: a message that has gone out.** The command is `send text`, `messages edit`, `messages delete`, `send react` or a `send text` to a group. It is stopped once the server has the message. Half a second later the server accepts it, and the test looks for it in `wacli.db` for 3 seconds. It should be stored. In the group, the server refuses the encryption keys of every device, so whatsmeow sends the message without saving a session.

**`TestProofStoppedUpload`: an upload.** The command is `send file`, `send voice`, `send sticker` or a `send text` with a link, whose preview has a thumbnail. A local HTTPS server takes the upload and serves the linked page. Stopped during the upload, the message should never reach the server. Stopped once the server has the message, it should be stored.

**`TestProofStoppedLookup`: a lookup before the message.** The server holds its answer to a lookup until the command is gone. For `send file` that is the recipient's device list, asked for after the upload. For `send location` it is the check that the number is registered. For `send react` it is the device list again, and the answer is an error that makes sync reconnect and try once more. A stopped command's message should never reach the server, and its failed lookup should not make sync reconnect.

**`TestProofStoppedAfterStored`: a send that is already stored.** `send text --post-send-wait 30s` is stopped once its message is in `wacli.db`. Another `send text --timeout 5s` follows and should go out.

**`TestProofStoppedName`: the group's name.** `send text` to a group is stopped once the server has the message. The server accepts it, but never answers when sync then asks for the group's name. The message should be stored within 3 seconds and the chat should keep its name. Another `send text --timeout 5s` follows and should go out. Left alone, the command gets its answer and the chat takes the new name.

**`TestProofStoppedMute`: a chat change.** This one isn't about the fix. A `chats mute` is stopped while the server holds its answer, and the server keeps the change. The chat should end up muted in `wacli.db` too, after another `chats mute` or after sync restarts.

**`TestProofQueries`: what each send asks WhatsApp.** No command is stopped here. Each kind of send goes to a phone number, to a group that addresses its members by LID and to one that uses phone numbers. The test counts the queries that reach the server before the message and after it. `sync first` and `sync second` are two sends in a row through the same sync, and `direct first` runs without one. In `number, answered as phone` the registration check returns no LID. `privacy/tokens` is sent by whatsmeow on its own and can land on either side of the message. The results are in `queries-main.txt` and `queries-branch.txt`.

`v0.30.2.txt`, `main.txt` and `branch.txt` come from these commands, on Linux. Save `server_hook.patch.txt` and the seven `_proof_test.go.txt` files in an empty folder and run them there. The first two versions fail some cases, and their logs say FAIL. v0.30.2 already canceled a delete whose command was gone, so it fails that case too.

```
git clone https://github.com/openclaw/wacli
cd wacli
export CGO_CFLAGS=-Wno-error=missing-braces
proof() {
  git apply ../server_hook.patch.txt
  for f in stopped_command stopped_waits stopped_upload stopped_lookup stopped_name stopped_mute; do
    cp ../${f}_proof_test.go.txt internal/wa/${f}_proof_test.go
  done
  go test -tags sqlite_fts5 -count=3 -timeout 30m -v -run TestProofStopped github.com/openclaw/wacli/internal/wa > "../$1.txt" 2>&1
  git checkout -q -- . && git clean -fdq internal
}

queries() {
  git apply ../server_hook.patch.txt
  for f in stopped_waits query_count; do
    cp ../${f}_proof_test.go.txt internal/wa/${f}_proof_test.go
  done
  go test -tags sqlite_fts5 -count=1 -timeout 10m -v -run TestProofQueries github.com/openclaw/wacli/internal/wa > "../queries-$1.txt" 2>&1
  git checkout -q -- . && git clean -fdq internal
}

git checkout v0.30.2 && proof v0.30.2
git checkout 3c79bac && proof main && queries main

git fetch https://github.com/nicolasbiondic/wacli fix/keep-started-write
git checkout 0a67a6c && proof branch && queries branch
```
