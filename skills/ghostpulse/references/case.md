# Worked example: one real infection, anonymised

Names, dates, the server, accounts and message texts are removed. Times count from the first sign of injected code (T). One phone, one case.

**Device:** an iPhone on an outdated iOS 18.4 beta. **Entry:** a web page in Safari; which one is unknown.

| Time | What the phone's own records show | Source |
|---|---|---|
| T | First JavaScript sample inside `mediaplaybackd`, a system media service | CPU samples |
| T + about 3 s | Safari's graphics process crashes, the only real crash in three days | PowerLog |
| T + about 15 s | The crash-report folder is deleted and recreated | backup index, not part of the tool |
| T + 27 s | First JavaScript sample inside `SpringBoard`, the home screen | CPU samples |
| T + 59 s | First JavaScript sample inside `securityd`, which manages the keychain. The script writes through SQLite | CPU and disk-write samples |
| about the same time | `securityd` writes 24 MB, its highest in three days | PowerLog |
| within about 12 min | `SpringBoard` uploads 8.8 MB. The day before it sent nothing | PowerLog |
| for about 30 h | `SpringBoard` contacts one server every 60 seconds | unified log, packet capture |
| after a normal restart | No JavaScript in these processes, no contact with the server | all sources |

**Before and after**

| Process | Samples with JavaScript, 47 h before | 25 h after |
|---|---|---|
| SpringBoard | 0 of 247 | 41 of 305 |
| mediaplaybackd | 0 of 95 | 54 of 330 |
| securityd | 0 of 76 | 3 of 92 |

**Inference, not proof:** the 24 MB were very likely a copy of the keychain, and the upload very likely held it. The samples show that code ran
and wrote, not what the data was. The behaviour matches public DarkSword reports; who was behind it is unknown.

## Mistakes made on the way

- An AI assistant first concluded that the phone was not hacked. The evidence it had looked at was simply the wrong kind.
- The first theory, a messenger flaw, was wrong. The entry was the browser.
- PowerLog's clock was almost 15 minutes off. Times only fitted after correcting it.
- An offline phone made the check-in interval look different. It was only the retry timer.
