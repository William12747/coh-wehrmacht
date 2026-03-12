# CoH Wehrmacht Voice Pack

Company of Heroes 1 Wehrmacht (German) voice pack for [peon-ping](https://github.com/PeonPing/peon-ping).

68 voice lines extracted from Relic Entertainment's *Company of Heroes* — Axis infantry units including Volksgrenadiere, Stormtroopers, Wehrmacht, HQ Staff, and Knight's Cross holders.

## Install

```bash
peon packs install-local /path/to/this/repo
peon packs use coh-wehrmacht
```

Or clone and install:

```bash
git clone https://github.com/William12747/coh-wehrmacht.git
cd ~/.claude/hooks/peon-ping
bash peon.sh packs install-local /path/to/coh-wehrmacht
bash peon.sh packs use coh-wehrmacht
```

## Categories

| Category | Sounds | Voice Context |
|----------|--------|---------------|
| session.start | 8 | Unit selected — "Bereit!" |
| task.acknowledge | 14 | Order confirmed + Firestorm/Blitz ability calls |
| task.progress | 8 | Moving / building / deploying |
| task.complete | 10 | Point captured / upgrade complete / Tiger & Incendiary deploy |
| task.error | 6 | Abort / retreat / casualty |
| input.required | 4 | Awaiting orders |
| resource.limit | 4 | Warning — under fire |
| session.end | 4 | Retreat |
| user.spam | 10 | Attack orders — "Feuer!" |

## Credits

Voice lines are property of Relic Entertainment / SEGA. Extracted for personal notification use only.

## Technical

Extracted from `WW2AxisSpeechEnglish.sga` (SGA v4 format) using a custom Python parser. SMF files converted from WAV (12-byte `fssm` header stripped) to MP3 via ffmpeg.
