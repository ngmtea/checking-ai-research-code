# Case template

Draft 0.1, December 2026. [Tiếng Việt](case-template.vi.md)

A case is a defect in code that an AI assistant wrote or changed for a real research project. It is a **failure** if it affected a result and a **near miss** if it was caught first. Each case is reduced to a small example that someone else can rerun.

Copy this file, name it `YYYY-NNN-short-title.md` and fill in every field. Write "unknown" where you do not know. Do not include names.

## 1. Summary

- Title (one line that says what went wrong):
- Type: failure / near miss
- Field and kind of code (for example: erasure coding library, training script, simulation):
- Language, and size of the change:

## 2. What was asked

- Task given to the assistant, in one or two sentences:
- Prompt or instructions (paste them if the author agrees, otherwise summarise):
- Tool, model and version:
- Date:
- How the assistant was used: chat / completion in the editor / agent that edits files and runs commands

## 3. What went wrong

- The defect, and where it is:
- Why the code still looked right (it ran, tests passed, the output was plausible):
- Effect on results. Which number, figure or claim would have been wrong, and by how much if known:
- Closest bug pattern, after Tambon et al. (2024): misinterpretation / syntax error / silly mistake / prompt-biased code / missing corner case / wrong input type / hallucinated object / wrong attribute / incomplete generation / non-prompted consideration / other

## 4. How it was caught

- The check that caught it (a test written from the specification, a published test vector, a hand calculation, a second implementation, a rerun from a clean copy, review by another person, chance):
- Who caught it. Give the role only (author, another student, supervisor, reviewer):
- Time between writing the code and catching the defect:
- Checks that were done earlier and did not catch it:

## 5. Minimal example

- Files:
- How to run it, with one command if possible:
- Expected output:
- Actual output:
- The check that catches the defect, included as a test or a script:

## 6. Rerun record

- Rerun by (role), date and environment (operating system, language version, dependencies):
- Result: reproduced / not reproduced
- On current models. Date, tool and model, and whether the same request still produces the defect: yes / no / a different defect

## 7. Lesson

- What would have caught this earlier, in one or two sentences:
- Related course module or checklist item:

## 8. Consent and privacy

- [ ] The author of the code agrees to the publication of this case.
- [ ] Names are removed.
- [ ] Nothing from unpublished research is included beyond the minimal example.

---

Text is licensed under CC BY 4.0 and code under the MIT License.

Reference: F. Tambon, A. Moradi Dakhel, A. Nikanjam, F. Khomh, M. C. Desmarais, G. Antoniol. Bugs in Large Language Models Generated Code: An Empirical Study. arXiv:2403.08937, 2024.
