# Agentic Katas

A collection of coding katas designed to be solved with agentic AI tools.

Think of it like a code retreat for agentic coding. Code retreats gave teams a set of exercises to practice TDD, pairing, and design. This gives teams a set of exercises to practice working *with* an AI agent — using it as a thinking partner, not just autocomplete.

## What's in here

- **[Participant Guide](participant-guide.md)** — How to approach any kata. The rules, the process, and the mindset.
- **[Facilitator Guide](facilitator-guide.md)** — How to run a session. Timing, checkpoints, what to watch for, and how to run the retro.
- **[Katas/](Katas/)** — The kata briefs. Each one is a self-contained problem with deliberate ambiguity, a privacy constraint, and an extra credit extension.

## The point

The thing you build doesn't matter. The process you use to build it does.

Every kata follows the same loop:

```
Explore → Plan → Set Up Context → Build → Verify
```

The key rule: **you are not allowed to choose a programming language or framework until you've had a conversation with your AI tool about what the best approach is.** This forces the shift from autocomplete ("build me X in TypeScript") to encoding ("I need to solve this problem — what are my options?").

## The katas

| Kata | Core challenge |
|---|---|
| [Audio Transcriber](Katas/brief-audio-transcriber.md) | Speech-to-text with timestamps and speaker diarisation |
| [Background Remover](Katas/brief-background-remover.md) | Image segmentation and background removal/replacement |
| [Meme Generator](Katas/brief-meme-generator.md) | Text rendering and positioning on arbitrary images |
| [Thumbnail Ranker](Katas/brief-thumbnail-ranker.md) | Image analysis and scoring for visual appeal |

## Running a session

1. Pick a kata (or let participants choose).
2. Hand out the [Participant Guide](participant-guide.md) and the kata brief.
3. Follow the [Facilitator Guide](facilitator-guide.md) for session flow and timing.
4. Run the retro. This is the most important part.

A session takes about 90 minutes. See the facilitator guide for details.

## What you'll need

- An agentic coding tool (Claude Code, GitHub Copilot in agent mode, Cursor, Windsurf, etc.)
- A terminal and the ability to install packages
- Test data appropriate to the kata

## License

See [LICENSE](LICENSE).
