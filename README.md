# wacli: a change whose command is stopped

This backs the pull request "fix: keep a message in the chat when you stop the command that sent it", from the `fix/keep-started-write` branch of this fork.

Everything here is loopback: no WhatsApp account or phone took part.

A local WebSocket server stands in for WhatsApp, and the test runs the `wacli` CLI against it. The CLI is built from the version under test, with the server address and its certificate key replaced and automatic reconnection turned off.

`sync --follow` runs, and one of these commands hands it a change: `send text`, `messages edit`, `send react` or `chats mute`. Once the server has the change, the test leaves the command alone, stops it with Ctrl-C or kills it with `kill -9`. When the command is gone, the server waits half a second and accepts the change. Then the test looks for it in `wacli.db` for 3 seconds.

`v0.30.2.txt`, `main.txt` and `branch.txt` come from these commands, on Linux. Save `server_hook.patch.txt` and `stopped_command_proof_test.go.txt` in an empty folder and run them there:

```
git clone https://github.com/openclaw/wacli
cd wacli
export CGO_CFLAGS=-Wno-error=missing-braces
proof() {
  git apply ../server_hook.patch.txt
  cp ../stopped_command_proof_test.go.txt internal/wa/stopped_command_proof_test.go
  go test -tags sqlite_fts5 -count=3 -v -run TestProofStoppedCommand github.com/openclaw/wacli/internal/wa > "../$1.txt" 2>&1
  git checkout -q -- . && git clean -fdq internal
}

git checkout v0.30.2 && proof v0.30.2
git checkout b33b373 && proof main

git fetch https://github.com/nicolasbiondic/wacli fix/keep-started-write
git checkout 7d1296f && proof branch
```
