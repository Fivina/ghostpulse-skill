# Implantrace Skill

Agent skill for examining an iPhone or iPad sysdiagnose for script-based in-memory spyware, such as DarkSword-type implants. It works with Claude Code and other
agents that support the `SKILL.md` format.

This repository contains agent instructions only. The detection tool, documentation, case study and tests are in
**[implantrace](https://github.com/Fivina/implantrace)**.

> **Status: early release (0.2.0).** The false-positive rate has not been measured. Results require human review.

## Contents

| File | Purpose |
|---|---|
| [`skills/implantrace/SKILL.md`](skills/implantrace/SKILL.md) | Entry point: when to use the skill, order of steps, rules |
| [`references/playbook.md`](skills/implantrace/references/playbook.md) | Full investigation procedure, from evidence preservation to reporting |
| [`references/methods.md`](skills/implantrace/references/methods.md) | Scope and known weaknesses of each method |

## Installation

In Claude Code:

```
/plugin marketplace add Fivina/implantrace-skill
/plugin install implantrace@implantrace-skill
```

For other agents, copy `skills/implantrace` into the agent's skills directory.

## Requirements

- Python 3.12 or newer
- The [implantrace](https://github.com/Fivina/implantrace) repository. The skill asks for permission before it downloads it
- A sysdiagnose, supplied by the owner of the device

## Further information

- [Case study](https://github.com/Fivina/implantrace/blob/main/docs/case-study.md): the anonymised investigation behind the method
- [Validation](https://github.com/Fivina/implantrace/blob/main/docs/validation.md): tests and their limits
- [Capabilities](https://github.com/Fivina/implantrace#capabilities) and [limitations](https://github.com/Fivina/implantrace#limitations)

Content read by an AI agent is processed by the agent's provider, and a sysdiagnose contains extensive personal data. **Do not attach a sysdiagnose, report or log
excerpt to an issue.**

## Licence

Copyright 2026 Fivina. Licensed under the Apache License 2.0, see [LICENSE](LICENSE). This project is not affiliated with Apple or Anthropic.
