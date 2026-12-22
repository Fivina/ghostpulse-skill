# GhostPulse Skill: let an AI agent check an iPhone for spyware

**Is my iPhone hacked? This skill lets Claude Code, or another agent that reads `SKILL.md`, look for in-memory spyware such as DarkSword-type
implants in an iPhone sysdiagnose, and cite the evidence for every claim.** No jailbreak, no app on the phone.

It is the agent side of **[GhostPulse](https://github.com/Fivina/ghostpulse)**, the open-source detector and playbook.

> Early version, built from one infected iPhone. It has not been tested on clean iPhones yet, so nobody knows how often it raises a false alarm.

## The story: every standard check found nothing

In late 2026 my WhatsApp account asked my closest contacts for money. I had not written those messages. Nobody paid.

The first AI assistant I asked told me my phone was not hacked. I did not believe it. We looked for unknown apps and profiles: none. Unknown
programs: none. The shutdown log: nothing suspicious. The public spyware indicators from MVT, 6,548 domains, 83 process names and 679 app IDs:
no match.

Hours in, I asked a different question: **if malware runs on my phone, does the processor leave a trace?**

It does. To manage battery life, iOS keeps small samples of what the processor is doing, for several days. In them, the home screen, a media
service and the service that guards the keychain were all running JavaScript. In the 47 hours before the attack, that was true for **0 of 418**
samples. In the 25 hours after, for **98 of 727**.

From there the phone told the rest itself:

- a web page in Safari had broken into my outdated iOS;
- within a minute the code sat in three Apple system processes;
- within about 12 minutes 8.8 MB had left the phone, very likely including my saved logins;
- for about 30 hours the home screen reported to a server every 60 seconds.

A restart removed the implant. The stolen sessions kept working: hours later, two more of my accounts were misused. The timeline with its sources is
in [the anonymised case](skills/ghostpulse/references/case.md).

## Why the usual tools did not show it

They are good tools that answer other questions. This implant left nothing for those questions to find.

| Approach | What it looks for | Why it was silent here | Did we run it? |
|---|---|---|---|
| [MVT](https://github.com/mvt-project/mvt) | Known indicators: domains, process names, app IDs | The server was about a month old and on no list. The process names were Apple's own | Its public indicators, yes: no match |
| [iShutdown](https://github.com/KasperskyLab/iShutdown) | Suspicious programs in the shutdown log | The code lived inside genuine Apple programs, so no foreign path appeared | We read the log the same way, not with the script |
| [EU Sysdiagnose Analysis Framework](https://github.com/EC-DIGIT-CSIRC/sysdiagnose) | Turns a sysdiagnose into structured data and applies rules | It has no parser for the CPU samples | No, from its source code |
| [TraceScan](https://github.com/iAnonymous3000/tracescan) | Known indicators in shutdown logs, crashes and process lists | Its README lists no process indicators for DarkSword | No, from its README |
| Commercial apps | Varies, not public | iVerify [says](https://iverify.com/blog/darksword-ios-exploit-kit-explained) its apps detect live DarkSword infections | No |

Tools checked on 22 December 2026. We found no public tool that decodes these CPU samples to detect implants. If you know one, please open an issue.

## Why this method worked

- **It looks at behaviour, not names.** A new server or a deleted crash report changes nothing.
- **Code cannot avoid the processor.** iVerify describes DarkSword as having no traditional binary implant, so there is no program file to find. It still has to run.
- **The question is simple.** JavaScript has no business inside the home screen or the keychain service. Seeing it there means something.
- **It has a built-in control.** Browsers must show JavaScript in the same data. If they do not, the check proves nothing and says so.
- **It gives a timeline**, to the millisecond of each sample, instead of only yes or no.

## Blind spots

- **False alarms are unmeasured.** Some Apple processes use JavaScript normally. Our list of them comes from one phone.
- **Native-code spyware is not covered.** The deciding rule finds script-based implants only.
- **Short memory.** The samples reach back a few days. An old infection may leave nothing.
- **Samples, not a recording.** Code that runs rarely or briefly can be missed.
- **Few iOS versions.** Tried on 18.4 beta and 27.3. The file format is undocumented and may change.
- **A strong enough attacker could tamper with the records.** We have not seen it, but cannot rule it out.
- **One case.** The method was built from the case it was tested on. Repeating the analysis with an agent that did not know the story found the same
  chain, which shows the instructions work here, not that they work everywhere.

"None found" is therefore never "clean".

## Install

In Claude Code:

```
/plugin marketplace add Fivina/ghostpulse-skill
/plugin install ghostpulse@ghostpulse-skill
```

Or copy the folder `skills/ghostpulse` into the skills folder of your agent. The skill asks before it downloads the
[GhostPulse](https://github.com/Fivina/ghostpulse) tool.

Then ask, for example: *"Check this sysdiagnose for spyware"*.

## Questions

**My iPhone may be infected right now. What first?** Airplane mode on, Wi-Fi off, and do not restart yet. Make a sysdiagnose, copy it off, then restart
and update iOS. Change passwords **and end all sessions** from another device.

**How do I make a sysdiagnose?** Press both volume buttons and the side button together briefly and wait about ten minutes. It appears under
Settings > Privacy & Security > Analytics & Improvements > Analytics Data.

**Does a restart remove it?** It removed this one, which lived only in memory. It does not bring back stolen data or end stolen sessions.

**Which iPhones does DarkSword affect?** [Google](https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain) reports iOS 18.4 to
18.7, with all flaws fixed by iOS 26.3. Update.

**Does it detect Pegasus?** Do not rely on it for that. Use MVT and expert help.

**Is my data sent anywhere?** The tool uses no network. But what your AI agent reads goes to its provider, and a sysdiagnose is full of personal data.
You can also run [the tool](https://github.com/Fivina/ghostpulse) without an agent.

**I think I am being targeted.** Contact [Access Now's helpline](https://www.accessnow.org/help/) or your national CERT.

## What was left out

Names, dates, message texts, the attacker's server and all device identifiers. **Never post a sysdiagnose or a report in an issue.**

## Licence

Apache-2.0. Not affiliated with Apple, Anthropic or the projects named above.
