# Crew — AI idea room

🇹🇷 [Türkçe README](README.tr.md)

Crew is a prompt-only "idea room" that runs on [OpenCode](https://opencode.ai). You post a topic; one moderator agent and 13 persona agents debate it in three structured turns (thesis → objection → final word), then write a decision draft. The personas argue with each other by name rather than taking turns in isolation.

The room itself speaks Turkish. The persona files are self-contained prompts, so you can translate or adapt them to your own language and needs.

## What it is, and what it isn't

**It is:** a working room layout. The moderator manages speaker order, turn phases, the room transcript (`channels/`), persona memory (`memory/`) and session decisions. Personas only speak; they never write files.

**It isn't:** a library or a product. There is no code; the output is the transcript written to files. The card view targets the OpenChamber UI; in standard OpenCode, replies arrive as plain Markdown.

## How it works

- Each turn has three phases: **THESIS** (first position), **OBJECTION** (answer to earlier speakers by name, challenge or build on them), and **FINAL WORD** (a one-sentence position).
- Speakers are called one at a time. Each persona speaks in a **fresh sub-session**, and the last 12 room messages are added verbatim to its prompt.
- Every reply must reference at least one earlier speaker by name, and the same test may not be proposed twice.
- Persona replies end with a line `DURUŞ: <position> | EMİNLİK: <high|medium|low>` (stance | confidence). If a `HAFIZA:` line is present, the moderator stores it as a dated entry in that persona's memory file.
- İkiz (the core memory persona) reminds the user of their own past. If nothing is on record, it says so instead of making things up.
- A session closes with `bitir` (finish). The moderator writes the decisions to `memory/oda.md` and presents the worth-keeping items as an "Özümse?" (absorb?) list for approval. Nothing is written to any memory tool without your approval.

## Setup

1. Clone this repository.
2. Open the folder in OpenCode. Project agents in `.opencode/agents/` load automatically; the default agent is `moderator`.
3. Model: the `model:` lines in the persona files and the moderator's calls are tied to a single model name. Change them to a model you have access to (keep them all the same).
4. (Optional) If the second-brain MCP is installed, İkiz uses it for deep memory. Otherwise İkiz works from the local file `memory/ikiz.md`.
5. (Optional) If you use OpenChamber, persona replies appear as cards. Without it, the moderator falls back to plain Markdown.

That's all. `channels/` and `memory/` start empty and fill up as you run sessions.

## Usage

Commands are typed in Turkish, as the room is Turkish-speaking:

| You type | What happens |
|---|---|
| (a plain topic) | New session: the moderator assigns the topic to 3–4 core members |
| `@hepsi` ("@everyone") | All 5 core members in order: Eleştirmen (critic), Motivasyon (motivator), Fikirci (idea generator), Jobs, İkiz |
| `@fikirci`, `@munger`, ... | Only that persona, a single call |
| `devam` ("continue") | Next turn |
| `bitir` / `özet` ("finish" / "summary") | Session closes; decisions are written to `memory/oda.md` and the "Özümse?" list appears |
| `1`, `1,3`, `hepsini özümse` ("absorb all") | Approved items are saved to the memory tool |
| `hayır` / `özümseme` ("no" / "don't absorb") | Nothing is saved |

Roster: **core 5** (Eleştirmen, Motivasyon, Fikirci, Jobs, İkiz) + **reserve 8** (Esprici, Feynman, Munger, Rams, Watts, Sokrates, Pragmatist, Tarihçi). Roles, tones and colors are tabulated in `team.md`. Esprici (the joker) is not a core member; it is called only via `@esprici` or as one reserve guest per turn.

## File layout

```
AGENTS.md                      room rules (read this first)
team.md                        roster: 13 personas, aliases, sources
opencode.json                  default agent: moderator
.opencode/agents/moderator.md  full moderator protocol
.opencode/agents/*.md          13 persona definitions (source + license comment at the top of each)
channels/                      room transcripts: one file per topic, YYYY-MM-DD-<slug>.md (not committed)
memory/                        per-persona memory + oda.md session decisions (not committed)
examples/                      a sample room turn and a sample memory file
docs/ab-test-notu.md           fresh vs persistent sub-session measurements
```

## Example

`examples/ornek-oda-turu.md` is a sanitized session that shows the format and turn phases of a real room. The topic is fictional; personal content and records have been removed. `examples/ornek-hafiza-elestirmen.md` shows the format of a `memory/<agent>.md` file.

Your real room records (your ideas, session decisions, İkiz's observations) stay in `channels/` and `memory/`. `.gitignore` keeps both folders out of the repository.

## Measurement: fresh or persistent?

Is it better to call personas in a fresh sub-session every turn, or in a persistent session? We ran a single-variable A/B test on the same topic; time, token, cost and conversation-feel measurements are in `docs/ab-test-notu.md`. Short version: fresh calls are the default. A persistent session is about 45% cheaper but carries a risk of half-finished answers.

## For AI agents

If you are an agent reading this repository, read in this order:

1. `AGENTS.md` — room rules and the contract personas must follow.
2. `.opencode/agents/moderator.md` — the full orchestration protocol (state file format, call template, message classification).
3. `.opencode/agents/<persona>.md` — identity, voice and output contract of the persona you're interested in.
4. `examples/ornek-oda-turu.md` — the format, in action.

If rules conflict, the closer file wins: persona file > `AGENTS.md` > this README.

## Sources

Persona files were not written from scratch. The `<!-- Kaynak: ... -->` (source) comment at the top of each one lists its basis:

- [jacob-bd/the-ai-counsel](https://github.com/jacob-bd/the-ai-counsel) — `backend/personas.py` (MIT): Eleştirmen, Motivasyon, Fikirci, Pragmatist, Tarihçi, and the counter-view pattern of İkiz.
- [alchaincyf/steve-jobs-skill](https://github.com/alchaincyf/steve-jobs-skill) (MIT): Jobs.
- [0xNyk/council-of-high-intelligence](https://github.com/0xNyk/council-of-high-intelligence) — `agents/council-*.md` (MIT): Feynman, Munger, Rams, Watts, Sokrates.
- [f/prompts.chat](https://github.com/f/prompts.chat) "Motivational Coach" (CC0): the initial skeleton of Motivasyon.

Real people (Jobs, Feynman, Munger, Rams, Watts, Sokrates) are free-role characters — representations of "what would they say". Invented quotes are never presented as real quotations.

## Honest notes

- The room speaks Turkish. Persona files can be translated into other languages, but their voice rules were written around Turkish rhythm.
- This is a measured layout, not an untested "philosophy": the call strategy was chosen by A/B testing, but claims such as the room producing better ideas than starting projects alone have not been tested.
- It works without second-brain; İkiz then only reads `memory/ikiz.md`, and its knowledge is limited to what that file holds.
- Model names reflect the setup at the time of writing; change them in one line for your own setup.

## License

[MIT](LICENSE). You may reuse the persona files, keeping the source comments and attributions above intact.
