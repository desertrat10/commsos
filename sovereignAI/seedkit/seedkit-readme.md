# The OS Seed Kit — DIY

A bare frame for building a personal operating system: three folders, three files, one rule. Fork it, fill it, reshape it. No tutorial, no video, no hand-holding. If you are comfortable in a repo and a text editor, this is everything you need.

## What an OS is here

A folder of plain markdown you own, structured so that an AI can work inside it without taking the material from you. Not an app. Not a database. Not a note-taking system with opinions. A vault, a frame, and a discipline about what stays raw.

The frame does one thing: it separates material you have not decided about yet from material you are playing with from material you are keeping. Everything else is downstream of that separation.

## The frame

```
your-vault/
├── README.md                          ← orientation
├── START-HERE--purpose-freewrite.md   ← do this first
├── source-manifest.md                 ← the running index
├── 00-inbox/                          ← raw material, untouched
├── sandbox/                           ← experiment, draft, break things
└── core/                              ← what you are keeping
```

**`00-inbox/`** — the inbox. Raw material lands here — notes, captures, unsorted files — and you don't file it. Filing at the moment of capture is the thing that kills these systems; on a busy week you'll produce more than you can sort, and then you stop capturing. So drop it here and move on.

Later, you bring in an AI to sort the inbox: it proposes where things go, you approve, it moves them. That's the one automation the frame assumes. The line it doesn't cross: your material gets moved, never rewritten. Nothing here is summarized, cleaned, or improved on its way through. A file in the wrong folder costs you thirty seconds. A file that got quietly edited costs you the ability to check yourself against what you actually said.

**`sandbox/`** — the play space. Nothing here is precious. Let the AI generate something uncertain. Delete it if it does not work.

**`core/`** — the keep. Real, decided pieces. Starts as one folder. Nesting is earned.

**`source-manifest.md`** — a four-column running index (what / where / status / notes). You read it to remember what you have. Any AI you bring in reads it to learn what the vault holds. Roughly current beats perfect and abandoned.

**`START-HERE--purpose-freewrite.md`** — a timed, unstructured brainstorm that produces the seed of why your OS exists. Do it before you build anything. The frame gets drawn from your own purpose, not from a template.

## The one rule

Keep the frame small. Resist the twenty-folder system. Add structure only when the project demonstrably needs it — never before.

A small, used operating system beats a big, abandoned one. That is the standard the whole thing is measured against.

## Material lifecycle

```
raw capture ──────────► 00-inbox (untouched)
                              │
                    triage (human decision)
                        ↙            ↘
                    core            sandbox
                  (kept)          (experiment)
                                       │
                              ┌────────┴────────┐
                          worked out          didn't
                              │                  │
                        → 00-inbox           delete
```

`00-inbox` and `sandbox` are not a one-way pipeline into `core`. Material loops back through triage more than once before it gets kept or dropped. This is circulation, not filing.

## Install

1. Clone or download this repo.
2. Copy the seed kit contents into a new or empty Obsidian vault. Any markdown editor works; Obsidian is assumed, not required.
3. Open `START-HERE--purpose-freewrite.md` and write.
4. Point your AI at the free-write and let it help you shape the frame around what you actually wrote.

## Where seeds grow

The bare frame is generic on purpose. Most people fork it toward something specific:

- **A voice OS** — how you actually sound, extracted from your real writing rather than described. Grows toward comms, community, and devrel systems.
- **A writers OS** — a human-only source zone, an analysis layer that runs after publication, and a hard boundary between them. Grows toward scholar, student, and artist systems.
- **A healing OS** — a longitudinal record of a health situation that holds the through-line across appointments, in language you own. Usually stays personal.

Each of those forks adds a small amount of architecture to this frame and a prompt sequence to build it. Working those out yourself from this repo is entirely legitimate and is the reason the frame is here.

## What is not in this repo

The fork prompts, the architecture notes, and the walkthrough videos where the creator explains the how and why. Those are the paid kits. `[shelf URL — verify before publish]`

The community is free either way. Ask questions, look at what other people built, take what is useful. `[community URL — verify before publish]`

The full methodology this frame comes from is open and documented at [commsos.org](https://commsos.org).

## License and attribution

Licensed CC BY-SA 4.0. Fork it, change it, teach it, charge for your own work built on it. Share derivatives under the same license and keep the attribution line.

Built on the CommsOS methodology, co-created by Crystal Street and Taylor Kendal, documented at commsos.org. CommsOS is stewarded by Factland Foundation and you can learn and explore resources and support in our [Factland EDU](https://factland-edu.circle.so/factland-edu) community. 
