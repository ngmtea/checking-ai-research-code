# Checking AI-written research code

Early materials from a project that teaches student researchers to produce evidence that AI-assisted research code is correct, and teaches supervisors to ask for it.

**Status:** first drafts, December 2026. The course, the casebook and the final checklist are planned for April to September 2027.

## Why

In many university labs the people who write research software are students, and nobody is employed to check their code. With AI assistants a student produces more code than a supervisor can read, and checking is the step that gets dropped.

In December 2026 we surveyed 51 students who write code for theses, course projects and research. Their answers are self-reported:

- 50 had used an AI assistant for this code in the previous four weeks, and 40 said that assistants wrote or edited at least half of it.
- 41 had at least once found that AI-written code which ran and looked correct gave wrong results.
- Of the 50 who use AI-written code, 32 usually check it with tests that an assistant wrote, and 7 write tests themselves.
- 13 said that a supervisor or someone else always looks at their code before its results are used.

Full tables are in [survey/results-2026-12-18.md](survey/results-2026-12-18.md).

## What is here

| Path | Content |
| --- | --- |
| [survey/questionnaire.md](survey/questionnaire.md) | The questionnaire as fielded in Vietnamese, with an English translation |
| [survey/results-2026-12-18.md](survey/results-2026-12-18.md) | Aggregate results by respondent group, with limitations |
| [survey/results-2026-12-18.csv](survey/results-2026-12-18.csv) | The same counts in a table for reuse |
| [cases/case-template.md](cases/case-template.md) | Draft template for documenting a failure or a near miss ([Vietnamese](cases/case-template.vi.md)) |
| [checklist/lab-checklist-draft.md](checklist/lab-checklist-draft.md) | Draft checklist of one page for supervisors ([Vietnamese](checklist/lab-checklist-draft.vi.md)) |

Individual survey answers are not published. The form promised that results would be used only in aggregate.

## What is planned

1. **A short course** of six modules, in Vietnamese and English, on checking research code written with an AI assistant: how assistants fail and when not to use one, reading code against a written specification, tests an assistant does not think of, independent checks, reruns from a clean copy, and deciding what evidence to keep.
2. **A casebook** of at least 30 cases from student research code. A case is a defect in code that an assistant wrote or changed for a real project. Each case is reduced to a small example that others can rerun.
3. **A one-page lab checklist** that tells a supervisor what evidence to ask for before AI-assisted code produces a number for a paper.

## Contributing a case

If an AI assistant wrote or changed code in your research project and the code was wrong in a way that mattered, we would like to hear about it. Copy [cases/case-template.md](cases/case-template.md), fill it in and open an issue or a pull request. Remove names, and leave out anything from unpublished research that the minimal example does not need.

## Related open lessons

- The Carpentries Incubator, [Developing Research Software with Generative AI](https://carpentries-incubator.github.io/software-development-with-genai)
- CodeRefinery, [Responsible Use of Generative AI in Assisted Coding](https://coderefinery.github.io/coding-with-ai)

These lessons teach how to use AI coding tools responsibly. Our materials add cases from student research code, a checklist for supervisors and Vietnamese versions.

## Who

Maintained by Tra Nguyen, Institute for Digital Technology and Economy (BKFintech), Hanoi University of Science and Technology. For questions and corrections, please open an issue.

## License

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code, when added: MIT. See [LICENSE.md](LICENSE.md).
