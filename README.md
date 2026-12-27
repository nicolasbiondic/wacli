# wacli: user info lookups when sending

This backs the pull request "fix: stop 429 warnings when messaging someone wacli already knows", from the `fix/send-lookup` branch of this fork.

## Lookups per send

Everything here is loopback: no WhatsApp account or phone took part.

A local WebSocket server stands in for WhatsApp, and the test runs the real `wacli` binary against it. The server answers the registration lookup with a LID and refuses the user info lookup with `429: rate-overlimit`. The test sends three texts to the same new number, counts the lookups of each one, and checks that all three messages are addressed to the LID.

`main.txt` and `branch.txt` come from these commands:

```
git clone https://github.com/openclaw/wacli
cd wacli
git checkout 89c53c4c
cp ../send_lookup_proof_test.go.txt internal/wa/send_lookup_proof_test.go
export CGO_CFLAGS=-Wno-error=missing-braces
go test -tags sqlite_fts5 -count=1 -v -run TestProofSendLookups github.com/openclaw/wacli/internal/wa > ../main.txt

git fetch https://github.com/nicolasbiondic/wacli fix/send-lookup
git checkout FETCH_HEAD
go test -tags sqlite_fts5 -count=1 -v -run TestProofSendLookups github.com/openclaw/wacli/internal/wa > ../branch.txt
```

`device list` is whatsmeow's own lookup. It doesn't change.

## Delivery on real accounts

`delivery.mjs.txt` is the script behind the first table in the pull request. It only reads, and it needs Node 24. Its header explains how it matches a refusal to a message and what counts as delivered.

It ran on three accounts whose logs and stores I can't share. `delivery.txt` has the totals, without the lines for each account.
