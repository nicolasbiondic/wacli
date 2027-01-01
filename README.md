# Evidence: a business's AI mark in wacli

## Real WhatsApp account, December 31, 2026

A linked test device ran `903e486` plus a log of field names, without message text. We wrote to a business that uses Meta's AI.

- The phone showed the answer with "AI ✨" at 4:38 PM (screenshot below). The text of both messages is covered.
- wacli stored that same answer with `"sent_by_ai": "meta"`. It was the only answer.
- The history that came with the pairing had 14,022 messages and no marks.
- The test device was unlinked afterwards.

## Upgrade on copies of real stores

`upgrade-output.txt` is the output of `upgrade-check.py.txt`, with the branch built at `ecd8e21` and the official 0.31.0 and 0.30.0. The script takes each store with SQLite's backup, works on the copy and deletes it. It prints counts only.

    BIN_DIR=<folder with new, v0.31.0 and v0.30.0> STORES='<glob of wacli.db>' python3 upgrade-check.py.txt

It doesn't compare the change journal (`change_state`, `message_changes`), which wacli trims by age whenever it opens a store for writing.

## Going back to 0.31.0 with marked messages

`rollback-output.txt` is the output of a script that runs the branch at `ecd8e21` and 0.31.0 built from its tag. All the data is invented, including the session, which was never linked. 0.31.0 creates a store, the branch upgrades it, and some messages get a mark with SQL. Then 0.31.0 purges a marked message with `messages purge`, and moves a chat from its linked ID to its phone number when `sync` starts. A local proxy refuses the connection. P, L and O are the phone-number chat, its linked-ID chat and another chat.

- The moved messages keep their mark.
- The purged message has `sent_by_ai` NULL in SQLite.
- A message with the same ID in another chat gets no mark.
- The change journal is the same as in a store that did the same without marks.

## Not checked with a real account

- The live answer above with the current build: CLI JSON, webhook, and a retry after restarting `sync --follow`.
- `third_party`.
- Meta's mark in history.

![WhatsApp chat where the business's answer shows AI ✨ next to the time](ai-mark-on-phone.png)
