# Notes for Claude sessions

This repository designs and builds the Veer App Kit, a library for making desktop apps in [Veer](https://github.com/Rhyslos/Veer), with the project lead (Rhyslos), who isn't a programmer. Read README.md, DESIGN.md, OPEN.md and DECISIONS.md before any work, and Veer's own RULEBOOK.md for the language.

## The ground rules

- **The Kit is a library, never part of the language.** It adds modules, states, data blocks and events, as a host's library (Veer's rulebook section 18). It never adds words to Veer. A change the Kit needs from Veer is proposed in Veer's own OPEN.md, not worked around here.
- **Built from Veer's own ideas:** screens are assemblies, parts are modules, looks are data blocks, clicks are events. Someone who knows Veer for games should already know most of the Kit.
- **The project lead decides; Claude fills gaps.** A gap goes into OPEN.md as a question with a recommendation, and to the project lead as a question to click, one per choice. Nothing goes into DESIGN.md as decided until it's answered.
- **Mistakes are Veer's best feature.** Every error message the Kit gives says what's wrong in plain words, names the line and the thing, and shows how to write it right.
- **Be honest.** When an idea of the project lead's is weak, or clashes with Veer's rules, say so first and say why.

## Working

- Every decision gets a line in DECISIONS.md (date, decision, reason) in the same change that puts it in DESIGN.md, and its question leaves OPEN.md.
- One change per pull request, never straight to `main`. Merge it yourself once it's ready.
- Plain words in everything, for someone who isn't a programmer.
- Commits end with the session's attribution lines.
