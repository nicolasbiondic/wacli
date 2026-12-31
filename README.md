# Evidence: a business's AI mark in wacli

## Real WhatsApp account, December 31, 2026

A linked test device ran `903e486` plus a log of field names, without message text. We wrote to a business that uses Meta's AI.

- The phone showed the answer with "AI ✨" at 4:38 PM (screenshot below). The business's text is covered.
- wacli stored that same answer with `"sent_by_ai": "meta"`. It was the only answer.
- The history that came with the pairing had 14,022 messages and no marks.
- The test device was unlinked afterwards.

## Upgrade on copies of real stores

`upgrade-output.txt` is the output of `upgrade-check.py.txt`, with the branch built at `0cb66f5` and the official 0.31.0 and 0.30.0. The script takes each store with SQLite's backup, works on the copy and deletes it. It prints counts only.

    BIN_DIR=<folder with new, v0.31.0 and v0.30.0> STORES='<glob of wacli.db>' python3 upgrade-check.py.txt

It doesn't compare the change journal (`change_state`, `message_changes`), which wacli trims by age whenever it opens a store for writing.

## Not checked with a real account

- `third_party`.
- Meta's mark in history.

![Terminal](ai-mark-on-phone.png)
