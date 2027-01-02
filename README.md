# Evidence: a business's AI mark in wacli

## Real WhatsApp account, January 1, 2027, with `ecd8e21`

A linked test device ran `ecd8e21` without extra logs. Five commits came later; they don't change how the mark is read or sent. We wrote twice to the same business. For each answer, a script compared the `sent_by_ai` column, `wacli --read-only --json messages show --chat <CHAT> --id <ID>`, and the POST that `sync --follow --webhook` sent to a receiver on the same machine. `live-run.json` has the values it read, without texts, names, numbers or message IDs.

| Answer (Lima time) | Phone | SQLite | `messages show` | Webhook `SentByAI` |
|---|---|---|---|---|
| 8:06 PM | AI ✨ | `meta` | `meta` | `meta` |
| 8:10 PM, after restarting `sync --follow` | AI ✨ (seen, no screenshot) | `meta` | `meta` | `meta` |

- After the restart, `messages show` still gave `meta` for the 8:06 PM answer.
- **History:** the business's two answers from December 31, at 4:38 PM and 5:38 PM, came in the history of two new pairings, both times as `meta`. The phone shows "AI ✨" on both.
- The device was unlinked and its store deleted.

The screenshot is `ai-mark-january-1.png`. The text of both messages is covered.

## Real WhatsApp account, December 31, 2026

A linked test device ran `903e486` plus a log of field names, without message text. We wrote to a business that uses Meta's AI.

- The phone showed the answer with "AI ✨" at 4:38 PM (`ai-mark-on-phone.png`). The text of both messages is covered.
- wacli stored that same answer with `"sent_by_ai": "meta"`. It was the only answer.
- The history that came with the pairing had 14,022 messages and no marks.
- The test device was unlinked afterwards.

## Upgrade on copies of real stores

`upgrade-output.txt` is the output of `upgrade-check.py.txt`, with the branch built at `62b78da`, and 0.31.0 and 0.30.0 built from their tags. The commit after it doesn't touch the migration. The script takes each store with SQLite's backup, works on the copy and deletes it. It prints counts only.

    BIN_DIR=<folder with new, v0.31.0 and v0.30.0> STORES='<glob of wacli.db>' python3 upgrade-check.py.txt

It doesn't compare the change journal (`change_state`, `message_changes`), which wacli trims by age whenever it opens a store for writing.

## The real CLI against a local server

`demos-output.txt` comes from `run.sh.txt`, which runs `proof_transport_test.go.txt` with the branch at `542c371`. All the data is invented. The build only changes where the CLI connects and the certificate it trusts.

- A marked message arrives, `sync --follow` restarts, and the same message arrives again without its mark. The CLI and the webhook still say `meta`.
- A marked scheduled message isn't visible and sends no webhook until it is released. Then both say `meta`.

## Going back to 0.31.0 with a large chat and scheduled messages

The same script creates a store with 0.31.0, upgrades it with the branch and goes back to 0.31.0, which moves a chat of 100,002 messages, releases one scheduled message and cancels another. A third one waits under the linked ID of a contact whose number isn't known yet: 0.31.0 learns the number, and then releases it. `rollback-journal-output.txt` is the run with `542c371`: the marks are kept, and none is left in the waiting copies. `rollback-journal-before-output.txt` is the same run with `3cf54e2`, where only the third message loses its mark.

To run it, save `run.sh.txt` as `run.sh`, next to `proof_transport_test.go.txt`:

    bash run.sh <wacli checkout> 542c371 3cf54e2

## Going back to 0.31.0 with a purge and a moved chat

`rollback-output.txt` is the output of a script that runs the branch at `ecd8e21` and 0.31.0 built from its tag. All the data is invented, including the session, which was never linked. 0.31.0 creates a store, the branch upgrades it, and some messages get a mark with SQL. Then 0.31.0 purges a marked message with `messages purge`, and moves a chat from its linked ID to its phone number when `sync` starts. A local proxy refuses the connection. P, L and O are the phone-number chat, its linked-ID chat and another chat.

- The moved messages keep their mark.
- The purged message has `sent_by_ai` NULL in SQLite.
- A message with the same ID in another chat gets no mark.
- The change journal is the same as in a store that did the same without marks.

## Not checked with a real account

- `third_party`.
- The same message arriving again without its mark. We can't make WhatsApp do that, so the local server run above covers it.

![Terminal](ai-mark-january-1.png)
![Terminal](ai-mark-on-phone.png)
