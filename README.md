# wacli #522: live run of `chats delete --through` with two controlled accounts

2026-12-26, a clean build of `d4737c2c` with Go 1.27.5.

- **Account A**: WhatsApp Business on an iPhone. A temporary linked device with its own store, no `sync --follow` on it.
- **Account B**: sent the test messages.
- The chat can be lost. It already had 8 older rows.

All times are UTC. `B` stands for B's phone number.

## 1. The author's steps

The five steps larskluge posted on the PR on 2026-12-23 and edited on 2026-12-24, six times in a row, each with the previous `new N` as the last old message and a further one sent while no wacli was running on the store.

| Attempt | `--through` | Waiting message | Answer |
|---|---|---|---|
| 1 | `old 2` | `new 1` | `newer_messages` |
| 2 | `new 1` | `new 2` | `newer_messages` |
| 3 | `new 2` | `new 3` | `newer_messages` |
| 4 | `new 3` | `new 4` | `newer_messages` |
| 5 | `new 4` | `new 5` | `newer_messages` |
| 6 | `new 5` | `new 6` | `newer_messages` |

Nothing was deleted. The waiting message was stored before the command read the range every time.

Two differences from the steps: the delete ran 4 to 5 s after the message was sent, without checking first that it showed on A's phone, and a `sync --once` ran between attempts. It stored 0 messages each time.

## 2. The delete

To have a newer message that the store does not know and the phone does:

1. B sent `old 3` and `old 4`. `sync --once`. Copied `wacli.db`.
2. B sent `new 7`. `sync --once` received it, so nothing was left waiting on the server.
3. Put the copy of `wacli.db` back. `session.db` was not touched. The store ended at `old 4` again.
4. `chats delete --chat B --through 2026-12-26T01:06:31Z`, the time of `old 4`. It answered `deleted` after 1.9 s, exit code 0. `last_message_id` was the stored ID of `old 4`.

```
wacli --store DIR --json sync --once --idle-exit 8s     # stores old 3 and old 4
cp DIR/wacli.db before.db                               # with no wacli.db-wal left in DIR
wacli --store DIR --json sync --once --idle-exit 8s     # stores new 7
rm -f DIR/wacli.db-wal DIR/wacli.db-shm
cp before.db DIR/wacli.db
wacli --store DIR --json --timeout 60s chats delete --chat B --through 2026-12-26T01:06:31Z
```

Steps 1 to 3 ran from 01:06 to 01:07 and the delete at 04:40. In between, a `sync --once` at 04:21 stored messages of other chats, and until 04:40 the device ran an unrelated test (#684). `wacli.db` was put back to its 04:21 copy before the delete. A later message stored in this chat would have answered `newer_messages`.

## 3. What was left on the phone

Nobody looked at the screen. `phone-history.sh` asks the phone for the chat's history from a made-up message dated now, on a store without the chat's rows, so it lists what the phone still has:

```
bash phone-history.sh.txt ./wacli DIR B@s.whatsapp.net
```

The last check ran the file exactly as published here. The ones before ran earlier versions that send the same request; the labels of the Spanish ones are translated.

| When | Rows through `old 4` | `new 7` |
|---|---|---|
| just before | 18 | there |
| 33 s, 1, 3, 6 and 13 min after | 18 | there |
| 10 h 20 min to 10 h 35 min after, 6 checks | 1 | there |

The row that stays is WhatsApp's own encryption notice, dated when the chat began. A log line added to a local build shows its type, `E2E_ENCRYPTED`, and that it has no content. wacli stores it as `(message)`.

`wacli.db` itself kept its 18 rows of the chat, counted at 15:14 with `messages list`. The command is at the end of `transcript.txt`.

`messages_added` in `phone-answers.txt` also counts messages of other chats that were waiting for the device.

## Not covered

- A newer message still waiting on the server when the delete is sent. Here the device had already received it.
- When the phone applied the delete between 13 minutes and 10 hours, and whether someone opening WhatsApp on it had to do with that.
- The chat on the screen, or after a restart of WhatsApp.
- Media saved on the phone.
