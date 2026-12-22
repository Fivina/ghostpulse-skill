# Case study: in-memory implant on an iPhone (anonymised)

**Purpose.** This document illustrates how a confirmed finding appears in the evidence. It is not a template: conclusions about another device must rest on that
device's own data.

**Redactions.** Names, dates, attacker infrastructure, affected accounts and message contents have been withheld.

## 1. Scope

| Item | Description |
|---|---|
| Device | One iPhone running an outdated iOS 18.4 beta |
| Evidence | Six sysdiagnoses taken before and after a restart and an iOS update, and two packet captures |
| Entry point | Web page opened in Safari; the site was not identified |
| Affected processes | `mediaplaybackd`, `SpringBoard`, `securityd` |

## 2. Timeline

Times are relative to T, the first sample containing injected code. Execution may have begun shortly before T.

| Time | Observation | Source |
|---|---|---|
| T | First JavaScript sample in `mediaplaybackd` (media service) | CPU samples |
| T + approx. 3 s | Safari's graphics process crashes; the only such crash in three days | PowerLog |
| T + approx. 15 s | Crash-report directory deleted and recreated | Backup index (outside the scope of GhostPulse) |
| T + 27 s | First JavaScript sample in `SpringBoard` (home screen) | CPU samples |
| T + 59 s | First JavaScript sample in `securityd` (keychain service), with writes through SQLite | CPU and disk-write samples |
| Same period | `securityd` writes 24 MB, its highest volume in three days | PowerLog |
| Within approx. 12 min | `SpringBoard` uploads 8.8 MB, with no recorded upload on the preceding day | PowerLog |
| Following approx. 30 h | `SpringBoard` contacts one server every 60 seconds | Unified log, packet capture |
| After an orderly restart | No JavaScript in the affected processes; no further contact with the server | CPU samples, spindump, packet capture |

## 3. CPU sample comparison

| Process | JavaScript samples, 47 h before | JavaScript samples, 25 h after |
|---|---|---|
| `SpringBoard` | 0 of 247 | 41 of 305 |
| `mediaplaybackd` | 0 of 95 | 54 of 330 |
| `securityd` | 0 of 76 | 3 of 92 |
| **Total** | **0 of 418** | **98 of 727** |

## 4. Network findings

| Item | Observation | Source |
|---|---|---|
| Baseline | No recorded `SpringBoard` traffic for 38 hours before the upload | PowerLog |
| Upload | 8.8 MB within minutes of the first injected code; 10.8 MB sent in total | PowerLog |
| Interval | Median 60 to 61 s, with 73 and 118 connections in two separate periods | Unified log |
| Thread | Same thread ID for the connections and for the JavaScript, within one boot session | Unified log, CPU samples |
| DNS | One server name, two addresses in a shared hosting network | Packet capture |
| TLS | Five handshakes at 60 s intervals, TLS 1.2, server name in clear text | Packet capture |
| Volume per contact | 0.8 to 1.2 KB sent, 0.8 to 4.7 KB received | Packet capture |
| Offline | 47 failed attempts recorded; the median interval rose to approximately 4.4 minutes in the longer period | Unified log |
| After restart | No contact with the server in 2,795 packets over five minutes | Packet capture |

**Interpretation.** The upload volume, the fixed interval and the shared thread are separate observations from different sources. None is conclusive alone, since
legitimate services also upload data and connect regularly. Together with JavaScript in the same thread, they link the network activity to the injected code.

**Limits.** The transmitted content was encrypted and is unknown. iOS redacted the server name in the unified log, so the capture was the only source for it.

## 5. Assessment

| Conclusion | Confidence | Basis |
|---|---|---|
| Injected JavaScript executed in three system processes | Confirmed | CPU samples, spindump |
| Data was uploaded and a remote server contacted regularly by the injected code | Confirmed | PowerLog, unified log, packet capture |
| The keychain was copied and included in the upload | Likely | Process, write path and data volumes are consistent; the content was not recovered |
| The tooling belongs to the DarkSword family | Consistent with published reports | Behavioural comparison only |
| Identity of the operator | Unknown | No supporting evidence |

## 6. Lessons for investigators

1. **Absence of indicators is not absence of compromise.** An initial AI-assisted review concluded that the device had not been compromised. It had examined
   evidence in which this type of implant leaves no trace.
2. **Test the initial hypothesis.** A vulnerability in a messaging application was suspected first. The evidence identified the browser as the entry point.
3. **Calibrate clocks before correlating sources.** The PowerLog clock differed from real time by almost 15 minutes.
4. **Account for connectivity.** A change in the contact interval was caused by retries while the device was offline, not by new behaviour.
