# Existential Kink Skills

A [Claude Code](https://claude.ai/code) skills directory for working with the **Existential Kink** framework by Carolyn Elliott.

## What is Existential Kink?

Existential Kink holds that we unconsciously *desire* the situations we consciously dislike — and that recognizing this hidden pleasure (the "kink") is what actually dissolves the pattern. Not analyzing it. Not fixing it. *Feeling the pleasure in it.*

The framework rests on seven axioms:

1. **Having is evidence of wanting.** If you have something in your life — including what you hate — some part of you wanted it.
2. **We have a choice as to whether we experience a sensation as pleasure or pain.** The sensation is neutral; the frame determines the experience.
3. **It is possible to get off on every "stroke."** Every happening in life is a stroke — something landing on you. You can learn to receive it as pleasure.
4. **The degree of being "turned off" or "turned on" is a factor of approval.** Shame kills sensation. Approval opens it.
5. **Desire evolves through fulfillment, not denial and repression.** The shadow grows when denied. It dissolves when enjoyed.
6. **Shame is the magic killer.** The moment you introduce shame, the kink goes underground and the pattern intensifies.
7. **The truth is sensational.** Truth lands in the body as a felt sense, not an intellectual understanding.

For more, see Carolyn Elliott's book *Existential Kink: Unmask Your Shadow and Embrace Your Power* and her work at [carolynelliott.com](https://carolynelliott.com).

---

## The Skills

This repo uses a **hub-and-spoke architecture**: one master skill that teaches the framework and routes to five sub-skills, each covering a distinct movement of the practice.

```
existential-kink/        ← master hub: framework, axioms, vocabulary, routing
ek-kink-finder/          ← uncover: surface the hidden pleasure in a pattern
ek-lean-in/              ← dwell: actively welcome and stay with difficulty
ek-dirty-talk/           ← speak: generate shadow-embracing affirmations
ek-somatic-guide/        ← feel: body-based somatic reflection
ek-life-domains/         ← apply: EK applied to money, love, happiness, etc.
```

### Skill overview

| Skill | Movement | What it contains |
|---|---|---|
| `existential-kink` | hub | Seven axioms with explanations, key vocabulary, routing guide, session opening guidance, what NOT to do |
| `ek-kink-finder` | uncover | Basic 6-step practice, guilt troubleshooting, all-powerful-being writing exercise, Deepest Fear Inventory, Feel Your Real Feelings (reaction-formation diagnostic) |
| `ek-lean-in` | dwell | Luminous Dark, Beat Yourself Up (The Fun Way), Stop Torturing Others, Not Take Yourself So Seriously |
| `ek-dirty-talk` | speak | What makes EK affirmations work, graduated 5–7 affirmation structure, Get Your Shit Together, Dread the Wonderful |
| `ek-somatic-guide` | feel | Pain vs. suffering distinction, Tonglen 10-cycle practice with full pacing, Havingness Check-In |
| `ek-life-domains` | apply | Stop Being Broke, Not Suck At Love (Demartini method, Six Kinds of Beings), Feel Blissfully Happy, Stop Pretending You're Not Enlightened Already |

---

## Installation

Each skill is self-contained in its `SKILL.md`. Copy any or all skill directories to `~/.claude/skills/`:

```bash
# Install all skills at once
for skill in existential-kink ek-kink-finder ek-lean-in ek-dirty-talk ek-somatic-guide ek-life-domains; do
  cp -r "$skill" ~/.claude/skills/
done
```

Or install individually:

```bash
cp -r existential-kink ~/.claude/skills/
cp -r ek-kink-finder ~/.claude/skills/
# etc.
```

Skills are picked up automatically by Claude Code on next invocation — no restart needed.

---

## Usage

### Starting a session

Invoke the master skill to orient and route:

```
Use the existential-kink skill — I keep ending up in the same pattern at work.
```

Or invoke a sub-skill directly if you know what you need:

```
Use ek-kink-finder — I want to do the basic practice with something specific.
Use ek-dirty-talk — generate affirmations for my money stuff.
Use ek-somatic-guide — full guide mode, I want the Tonglen practice.
```

### Modes

All skills support three modes without re-invocation:

- **Default (personal practice):** First-person, present-tense dialogue. Claude is a practice partner.
- **Full guide mode:** Ask for step-by-step scripted experience with timing cues. Mirrors a guided meditation.
- **Facilitative mode:** Say "I'm working with someone" to shift to third-person facilitative framing.

### What these skills teach Claude to do

- Use EK's own vocabulary without apology (`kink`, `dirty talk`, `getting off on`, `stroke`)
- Ask the one question that locates pleasure, not cause
- Not reassure, pathologize, problem-solve, or introduce "parts" language
- Stay with recognition rather than rushing to solutions
- Treat the shadow as the full self — not a separate "part" to negotiate with

---

## Design notes

These skills were built using the [superpowers](https://github.com/anthropics/claude-code) `writing-skills` TDD methodology: each skill was RED-baseline tested (documented failures without the skill), then GREEN-written to address those specific failures. The master skill was written first; sub-skills follow in dependency order.

The exercise content is drawn from Carolyn Elliott's *Existential Kink* and faithfully represents her framework, including her specific language, exercise structures, and philosophical framing. This is an interpretive implementation for use as an AI assistant skill — not a substitute for the book.

---

## License

MIT — see [LICENSE](LICENSE).

The Existential Kink framework and its exercises are the intellectual work of Carolyn Elliott. This skills directory is an original implementation for use with Claude Code and does not reproduce substantial portions of the book verbatim.
