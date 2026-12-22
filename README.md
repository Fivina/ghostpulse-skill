# GhostPulse Skill: check an iPhone for DarkSword-type spyware with an AI agent

An agent skill that examines an iPhone sysdiagnose for script-based in-memory spyware, such as DarkSword-type implants. It correlates what the processor
executed with what the device sent over the network, and cites the evidence for each finding. It works with Claude Code and other agents that support the `SKILL.md` format.

The skill is the agent interface to **[GhostPulse](https://github.com/Fivina/ghostpulse)**, an open-source detection tool and investigation playbook.
The analysis requires no jailbreak and no software on the device.

> **Status: early release (0.1.0).** Developed from a single confirmed case. The false-positive rate has not been measured. Results require human review.

## Contents

- [Case summary](#case-summary)
- [Observed signs of compromise](#observed-signs-of-compromise)
- [Network evidence](#network-evidence)
- [Detection method](#detection-method)
- [Capabilities](#capabilities)
- [Comparison with existing tools](#comparison-with-existing-tools)
- [Limitations](#limitations)
- [Installation and use](#installation-and-use)
- [Frequently asked questions](#frequently-asked-questions)
- [References](#references)

## Case summary

GhostPulse originates from the investigation of a compromised iPhone in late 2026. The device ran an outdated iOS 18.4 beta. The compromise came to light
when the owner's WhatsApp account sent payment requests that the owner had not written. 

Established checks produced no evidence of compromise:

- no unknown applications, configuration profiles or processes;
- no anomalies in the shutdown log;
- no match against the public MVT indicators (6,548 domains, 83 process names, 679 application identifiers).

The investigation then turned to the CPU samples that iOS records for power and performance diagnostics. They showed JavaScript executing inside three
Apple system processes: the home screen (`SpringBoard`), a media service (`mediaplaybackd`) and the keychain service (`securityd`).

| Observation period | Samples of these processes containing JavaScript |
|---|---|
| 47 hours before the compromise | 0 of 418 |
| 25 hours after the compromise | 98 of 727 |

Correlation with other device records established the following sequence:

1. The entry point was a web page opened in Safari.
2. Injected code was present in all three processes within one minute.
3. `SpringBoard` uploaded 8.8 MB within approximately 12 minutes. The data very likely included keychain contents.
4. `SpringBoard` contacted a remote server every 60 seconds for approximately 30 hours.
5. A restart removed the implant. Previously stolen sessions remained valid, and two further accounts were misused hours later.

The full timeline, with sources and confidence levels, is documented in the [anonymised case study](skills/ghostpulse/references/case.md).

## Observed signs of compromise

The following signs were observed in this case. Apart from JavaScript in system processes, each also has ordinary causes and does not prove an infection.

| Sign | Visible to the owner | Observed in this case |
|---|---|---|
| Safari froze and the iPhone needed a forced restart | Yes | Shortly before the compromise; a connection is possible but not proven |
| WhatsApp messages the owner did not write, asking contacts for money | Yes | The following day, sent from another device |
| Notifications of new logins or unknown sessions in other accounts | Yes | After the implant had been removed |
| Safari's graphics process crashed | No, only in diagnostic data | Within seconds of the first injected code |
| JavaScript in `SpringBoard`, `mediaplaybackd` and `securityd` | No, only in diagnostic data | In `securityd` for a few seconds during the compromise; in the other two for hours, and still present in a capture shortly before the restart |
| Regular contact between a system process and an unknown server | No, only in diagnostic data | Every 60 seconds |

The implant itself produced no visible warning, unknown app or configuration profile.

## Network evidence

The network records confirmed the CPU finding independently and showed what the implant did after installation.

| Evidence | Finding | Source |
|---|---|---|
| Upload volume | `SpringBoard` had no recorded traffic for 38 hours, then uploaded 8.8 MB within minutes and 10.8 MB in total | PowerLog |
| Beaconing | One server contacted every 60 to 61 seconds: 73 and 118 connections in the two periods examined | Unified log |
| Thread identity | The connections came from the same `SpringBoard` thread that executed the injected JavaScript | Unified log, CPU samples |
| TLS | Five connections in five minutes, 60 seconds apart, all TLS 1.2. The server name was readable in the handshake | Packet capture |
| DNS | The server name resolved to two addresses of a shared hosting network, so blocking the one address contacted would not have been sufficient | Packet capture |
| Data per contact | Approximately 1 KB sent and 1 to 5 KB received, consistent with status checks | Packet capture |
| Offline behaviour | 47 connection attempts recorded while the device was in airplane mode: the implant remained active without a network | Unified log |
| After the restart | No traffic to the server among 2,795 packets in five minutes | Packet capture |

iOS replaced the server name with a placeholder in its own log. The name was obtained only through the packet capture taken while the implant was active.

## Detection method

iOS periodically samples the call stacks of running processes (*microstackshots*) and retains them for several days. Every sysdiagnose includes them.
GhostPulse decodes these samples and identifies JavaScript execution in system processes that do not normally use it. Further methods
examine network activity, crashes, disk use and restarts.

The approach was effective in this case for the following reasons:

- **Behaviour instead of indicators.** Detection does not depend on known domains, file names or process names.
- **Execution cannot be avoided.** DarkSword is reported to use no traditional binary implant [1], which limits file-based detection. Its code must still run.
- **A specific signal.** JavaScript execution in the home screen or keychain service has no known legitimate purpose in the data examined.
- **An internal control.** Browser processes must show JavaScript in the same data. Otherwise the result is reported as inconclusive.
- **A precise timeline.** Individual samples carry their own timestamps, which allows the sequence of events to be reconstructed.
- **Independent confirmation.** Network records can support or challenge the CPU finding.

## Capabilities

| Input available | What can be examined |
|---|---|
| One sysdiagnose | JavaScript in system processes, live and over the preceding days; first and last occurrence; sudden uploads; crashes; restarts |
| Several sysdiagnoses | Comparison before and after a restart or iOS update |
| Unified log export (requires a Mac) | Beaconing and connection attempts while offline |
| Packet capture with process names | Server names, DNS addresses and contact intervals per process |

With the skill, an agent also applies the [playbook](skills/ghostpulse/references/playbook.md): preserving evidence, verifying cited lines, documenting gaps and writing a report for the owner. The
[complete capability list](https://github.com/Fivina/ghostpulse#capabilities) distinguishes automatic from manual steps. The skill does not remove spyware,
monitor a device in real time, decrypt traffic or certify a device as clean.

## Comparison with existing tools

Existing tools address different questions and remain valuable. The table describes why each approach did not, or would not be expected to, identify this implant.

| Approach | Detection basis | Relevance to this case | Basis of assessment |
|---|---|---|---|
| MVT [2] | Published indicators | The server was newly registered and unlisted; the affected processes were genuine Apple software | Public indicators applied: no match |
| iShutdown [3] | Anomalous entries in the shutdown log | The code ran inside genuine processes, so no anomalous path was recorded | Log reviewed manually; script not run |
| EU Sysdiagnose Analysis Framework [4] | Structured parsing and detection rules | No parser for CPU samples | Source code review |
| TraceScan [5] | Published indicators | Documentation lists no process indicators for DarkSword | Documentation review |
| iVerify (commercial) [1] | Not public | Vendor states that its apps detect live DarkSword infections | Not tested |

Assessment date: 22 December 2026. No public tool that decodes these samples for implant detection was identified. Corrections are welcome as issues.

## Limitations

| Limitation | Consequence |
|---|---|
| False-positive rate not measured | Legitimate JavaScript use in some system processes may be reported. The current allowlist is based on one device |
| Script-based implants only | Spyware written in native code is outside the scope of the primary detection rule |
| Limited retention | Samples cover only a few days. Earlier infections may leave no trace |
| Sampling | Code that runs briefly or rarely may not be recorded |
| Network visibility | Beaconing analysis requires a Mac, and server names require a packet capture. Encrypted DNS and QUIC are not analysed |
| Limited version coverage | Evaluated on iOS 18.4 beta and 27.3 only. The sample format is undocumented and may change |
| Evidence integrity | An attacker with sufficient privileges could alter diagnostic data. This was not observed but cannot be excluded |
| Single-case validation | The method was developed and evaluated on the same case. A repeat analysis without knowledge of the case reached the same conclusions, which demonstrates reproducibility, not general accuracy |

A result of `NONE FOUND` applies only to the period covered and does not establish that a device is free of compromise.

## Installation and use

In Claude Code:

```
/plugin marketplace add Fivina/ghostpulse-skill
/plugin install ghostpulse@ghostpulse-skill
```

For other agents, copy `skills/ghostpulse` into the agent's skills directory. The skill requests permission before it downloads the
[GhostPulse](https://github.com/Fivina/ghostpulse) tool, which requires Python 3.12 or newer.

Example request: *"Check this sysdiagnose for spyware."*

## Frequently asked questions

### How can I check whether my iPhone has been hacked?

Create a sysdiagnose and analyse it with this skill or with [GhostPulse](https://github.com/Fivina/ghostpulse) directly. For broader coverage, also run MVT [2],
which checks for published indicators.

### My WhatsApp account sent messages I did not write. Is my iPhone infected?

Not necessarily. Unknown linked devices, a shared verification code or a SIM swap are common causes. Check Settings > Linked Devices in WhatsApp first. An
infected device becomes more plausible if iOS is outdated and no other cause is found. In this case the linked devices showed nothing unusual.

### Can an iPhone be hacked by visiting a website?

Yes, if it runs a vulnerable iOS version. In this case the entry point was a web page in Safari on an outdated iOS 18.4 beta. No app was installed.

### Can iPhone spyware hide without leaving an app or file?

Yes. DarkSword is reported to run inside genuine Apple processes without a traditional binary implant [1]. This is why the skill examines CPU samples.

### What should I do first if I suspect an active infection?

1. Enable airplane mode and disable Wi-Fi. Do not restart the device yet.
2. Create a sysdiagnose and copy it to a computer.
3. Restart the device and install the latest iOS version.
4. From a separate, trusted device, change passwords **and end all active sessions**.

### How is a sysdiagnose created?

Briefly press both volume buttons and the side button together, then wait approximately ten minutes. The file appears under
Settings > Privacy & Security > Analytics & Improvements > Analytics Data.

### Does restarting an iPhone remove spyware?

It removed the implant in this case, which existed only in memory. A restart does not recover stolen data or invalidate stolen sessions.

### Which iOS versions does DarkSword affect?

Google reports support for iOS 18.4 through 18.7 and states that all vulnerabilities were fixed by iOS 26.3 [6].

### Does the skill detect Pegasus?

It is not designed for that purpose. Use MVT [2] and seek specialist assistance.

### Is any data transmitted?

GhostPulse makes no network connections. Content read by an AI agent is, however, processed by the agent's provider, and a sysdiagnose contains extensive
personal data. The tool can be run without an agent.

### Where can people at risk obtain help?

Contact the [Access Now Digital Security Helpline](https://www.accessnow.org/help/) or the national CERT.

## Privacy

Names, dates, message contents, attacker infrastructure and device identifiers have been withheld. **Do not attach a sysdiagnose, report or log excerpt to an issue.**

## References

1. iVerify, [*Inside DarkSword: A New iOS Exploit Kit Delivered Via Compromised Legitimate Websites*](https://iverify.com/blog/darksword-ios-exploit-kit-explained), March 2026.
2. [Mobile Verification Toolkit (MVT)](https://github.com/mvt-project/mvt).
3. Kaspersky, [iShutdown](https://github.com/KasperskyLab/iShutdown); method described in [*A lightweight method to detect potential iOS malware*](https://securelist.com/shutdown-log-lightweight-ios-malware-detection-method/111734/), January 2024.
4. European Commission, EC DIGIT CSIRC, [Sysdiagnose Analysis Framework](https://github.com/EC-DIGIT-CSIRC/sysdiagnose).
5. [TraceScan](https://github.com/iAnonymous3000/tracescan).
6. Google Threat Intelligence Group, [DarkSword iOS exploit chain](https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain), March 2026.

## Licence

Apache-2.0. This project is not affiliated with Apple, Anthropic or the organisations named above.
