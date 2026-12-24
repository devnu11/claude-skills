---
name: laser-job
description: Take a two-color drawing (black engraves, red cuts) to a checked G-code program for a hobby CNC with a diode laser and a MASSO controller, simulating it at several sizes first. Use when the user says "laser cut this", "laser engrave this", "make an ornament", "make G-code for the laser", "simulate this burn", "will the detail survive at 3 inches", or "get this ready for the CNC", or wants a sign, tag, ornament or gift engraved or cut on their laser. Not for router toolpaths or 3D printing.
---

# laser-job

Art in, one checked program and a run sheet out. The generators, simulator and
machine notes live in the user's own laser repo; this skill is the order of work.
Settings, checks and failure modes are in `reference/settings.md` next to this
file. Read it before choosing any number.

## Steps

1. **Find the laser repo.** It holds `lib/gcodeworks/gcode_sim.py`. Look in the
   working folder, then `gh repo list`; ask if it isn't obvious. Clone it if needed,
   fetch, and branch from `main`, which holds the shared tools and all lessons. Check
   for open pull requests too. Read its `CLAUDE.md` first; it overrides this skill.
2. **Ask once, together:** material, exact thickness, finished size, whether there
   is scrap for a test, and what will be underneath. Skip what is already known.
3. **Check the art** against "Art rules" in the reference. Render it and look at it.
4. **Simulate about four sizes** with the repo's
   `./run projects/ornament/src/build_ornament.py` (`--width`, `--out` a scratch folder). Compare detail loss, thin strips and
   small cut-outs. Recommend one size and name each art change with its reason.
5. **Agree on the settings.** Say which numbers were burned before on this material
   and which are guesses. Mention engraving depth: the simulator can't see it.
6. **Build one program** with a stop at X0 Y0 and a stop before every cut pass. Add
   any height change right before a stop. The builder must print `PASS`, and you
   must look at the picture it draws.
7. **Hand over** one file, its picture and the run sheet from the reference, filled in
   with this job's sizes, clearances and times. Remove or name superseded files so the
   wrong one can't be loaded.
8. **Afterwards, ask how it went** and record it in the laser repo: settings, material,
   thickness, passes used, what didn't cut, what came loose. Give the job its own
   folder in `projects/`, add it to `regression/check.py`, run
   `./run regression/check.py`, and open a pull request to `main`.

## Rules

- **Shared code changes must not alter existing projects.** The regression check has to
  pass before a merge. Use `--approve` only for a change the user agreed to.
- **Never invent a machine or material number.** Use the repo's notes, the maker's
  published figures, or call it a guess.
- **Changed art means a full rebuild and re-check**, including the comparison of the
  finished cuts with the red lines.
- **Don't change the G-code dialect** for something unproven without saying so and
  asking for a dry run with the laser's power supply off.
- **Never suggest leaving a burn unattended.**
