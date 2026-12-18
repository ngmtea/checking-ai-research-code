# Lab checklist for AI-assisted research code

Draft 0.1, December 2026. [Tiếng Việt](lab-checklist-draft.vi.md)

For supervisors. Use it before a result from code that an AI assistant wrote or changed goes into a report, a thesis or a paper. Every item asks for evidence that you can open and inspect. A tick without evidence does not count.

This is a draft and has not been tested. We will test it in our own group and with supervisors outside it in 2027.

| # | Ask the student | Evidence to look at |
| --- | --- | --- |
| 1 | Which parts of this code did an assistant write or change, and with which tool? | A note or commit messages that mark those parts, with the tool, the model and the date. |
| 2 | What is the code supposed to compute? | A specification written by the student: formulas, inputs, outputs and edge cases. One paragraph can be enough. |
| 3 | Which tests did you write from that specification yourself? | At least one test that the assistant did not write, covering an edge case or an adversarial case. The student shows the test failing on a version of the code that was broken on purpose. |
| 4 | Which independent check agrees with the result? | A published test vector, a hand calculation on a small case, or a second implementation, with the two results side by side. |
| 5 | Can someone else rerun it? | The log of a run from a fresh copy of the repository in a clean environment, started with one command, with versions recorded. |
| 6 | Which results depend on this code? | The list of numbers, tables and figures that would change if the code were wrong. |
| 7 | What has not been checked? | A short list of open doubts, with the reason each is acceptable or what will be done about it. |

**Decision:** accept / accept with stated limits / return to the student. Record the decision and a link to the evidence next to the result.

**Not evidence:**

- The code runs.
- Tests that the assistant wrote for its own code pass.
- The output looks plausible.
- The assistant says that the code is correct.

In our survey of December 2026, 32 of the 50 students who use AI-written code said they usually check it with tests that an assistant wrote, and 7 said they write tests themselves. See [the results](../survey/results-2026-12-18.md).

---

Licensed under CC BY 4.0.
