# Existential Kink Skills

A Claude Code skills directory for the Existential Kink (EK) framework by Carolyn Elliott.

## What is Existential Kink?

EK holds that we unconsciously desire the situations we consciously dislike — and that recognizing this "kink" dissolves shame and reclaims agency. The seven axioms:

1. Having is evidence of wanting
2. We have a choice as to whether we experience a sensation as pleasure or pain
3. It is possible to get off on every "stroke", and every happening in life is a "stroke"
4. The degree of being "turned off" or "turned on" is a factor of approval
5. Desire evolves through fulfillment, not denial and repression
6. Shame is the magic killer
7. The truth is sensational

## Skills

| Skill | Movement | What it does |
|---|---|---|
| `existential-kink` | hub | Framework overview, axioms, routing |
| `ek-kink-finder` | uncover | Surfaces unconscious participation in "don't-like" situations |
| `ek-lean-in` | dwell | Exercises for actively welcoming and dwelling in difficulty |
| `ek-dirty-talk` | speak | Generates shadow-embracing, shame-dissolving affirmations |
| `ek-somatic-guide` | feel | Body-based somatic reflection practice |
| `ek-life-domains` | apply | EK applied to specific life domains (money, love, happiness, etc.) |

## Installation

Copy any skill directory to `~/.claude/skills/`. Each skill is self-contained in its `SKILL.md`.

```bash
cp -r existential-kink ~/.claude/skills/
cp -r ek-kink-finder ~/.claude/skills/
# etc.
```

## Usage

Invoke the master skill to start: `"Let's use the existential-kink skill"` or just describe your situation and Claude will route appropriately. Sub-skills can also be invoked directly by name.

**Modes:**
- Default: framework + prompts (guided dialogue)
- Full guide: ask for step-by-step scripted version
- Facilitative: say "I'm working with someone" to shift to facilitative mode
