# Character Animation

**Keyframe animation craft: the 12 principles, blocking to polish, timing and spacing, body mechanics, acting, lip sync, graph editor, mocap clean-up.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(3D animation). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Scripts tested against Blender 5.2 LTS (layered actions supported).

## What's inside

```
character-animation/
├── SKILL.md        # when to use it, method, rules (loaded first)
├── scripts/        # small standard-library Python calculators (run with --help)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/acting-lipsync.md` | Acting and lip sync |
| `references/body-mechanics.md` | Body mechanics |
| `references/graph-editor-nla.md` | Graph editor, F-curves and NLA |
| `references/mocap-cleanup.md` | Mocap and AI-mocap clean-up |
| `references/principles.md` | The 12 principles in 3D — with checks |
| `references/sources.md` | Sources |

| Script | What it does |
|---|---|
| `scripts/frame_calc.py` | Frames <-> seconds <-> timecode, and music beats in frames. |
| `scripts/key_interpolation.py` | Switch keyframe interpolation for blocking/spline passes: stepped (CONSTANT), BEZIER, LINEAR. |
| `scripts/offset_chain.py` | Overlap / follow-through: offset the keys of a bone chain progressively (e.g. tail, hair, antenna, |
| `scripts/spacing_chart.py` | Spacing chart: where each inbetween sits between two keys (0 = first key, 1 = second key). |
| `scripts/walk_cycle_timing.py` | Walk/run cycle timing: contact, down, passing, up frames for any frames-per-step and fps, |

Every script uses only the Python standard library, makes no network calls and has a `--selftest` flag.

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/character-animation ~/.claude/skills/character-animation
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/character-animation .claude/skills/character-animation
```

**Claude.ai / Claude desktop app**: download [`dist/character-animation.skill`](dist/character-animation.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Animate a natural walk cycle for this character.

> This jump feels floaty — what's wrong?

> Switch my blocking to stepped keys, then spline it.

> Clean up this jittery AI mocap.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
