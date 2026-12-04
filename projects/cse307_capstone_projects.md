# CSE 307 Capstone Projects

Automated software testing and program analysis

## Part 1. Submission and assessment

### Groups and tools

Work in three groups of 2, 2, and 3, with one project per group. Use an AI coding assistant where it helps with setup, scripting, or analysis. Check its output and save the prompts and responses you rely on. You can run any of the three projects on a CPU.

### Brightspace submission

**Due Sunday, December 13, 2026, at 11:59 a.m. Korea Standard Time (KST).**

One group member uploads `project_submission.txt` to Brightspace. Put the group's GitHub repository URL on the first line and the full name of each group member on a separate line below it. Give the instructor access if the repository is private.

Include these three items at the root of your GitHub repository.

- `README.md` gives the setup, build, and test instructions. List the tool and model versions and give the commands needed to reproduce your results from a fresh clone.
- `report.pdf` states your project question and method. Include a comparison table, explain your findings and limitations, and list each member's contribution. Identify the files in the repository that support each main result.
- `code/` contains your implementation, build and test scripts, test inputs, output logs, and relevant AI prompts and responses.

### Presentation and questions

Wednesday, December 16, 2026

Groups are numbered in the order they are declared. The first declared group is Group 1, the second is Group 2, and the third is Group 3.

| Group | Time slot |
| --- | --- |
| Group 1 | 3:15 to 4:00 PM |
| Group 2 | 4:00 to 4:45 PM |
| Group 3 | 4:45 to 5:30 PM |

Use 10 to 15 minutes to present your group's project. Explain how you ran the experiment, then walk through a saved run or test case and show how it supports a finding in your report.

Allow 10 to 30 minutes for questions. The instructor may direct questions to individual group members. Be ready to explain a code path, justify a test, or discuss a limitation.

### Grading rubric (100 points)

| Component | Points | Criteria |
| --- | ---: | --- |
| Reproducible repository and report | 25 | Clear setup instructions and versions (8), commands that reproduce the main results (10), and a PDF report that identifies the supporting files (7). |
| Experimental evidence and comparative analysis | 25 | Comparable test conditions (8), results that agree with the saved evidence (10), and an explanation of what the comparison shows and where it is limited (7). |
| Group presentation and demonstration | 25 | Clear explanation of the question and setup (8), a walkthrough of a prepared example (10), and an explanation of how the example supports a finding (7). |
| Individual oral understanding | 25 | Explain relevant code or an experimental step (10), justify a choice of test or method (8), and interpret a result or limitation (7). |
| **Total** | **100** | |

Each student earns their own oral understanding score. The other 75 points are shared by the group. You can earn full credit for a comparison in which a method finds no discrepancies or misses the target. Document what you tested and explain what the results support.

## Part 2. Projects

### Project 1. Automated input generation and LLM code review on parsers

Compare coverage-guided input generation, static analysis, and LLM code review using cJSON v1.7.19 (C) and TinyXML-2 11.0.0 (C++). Write a local test driver for the two parsers and include it with your build and test scripts. If you use Docker, include the `Dockerfile` and give the container setup instructions in your README.

Use small catalog documents as a common test input for both parsers. Generate well-formed cases from templates. Vary the number of items, whitespace, field or attribute order, and integer quantities. Include empty catalogs. Keep generated cases that cover a branch you have yet to exercise. Use fixed rejection tests, such as a JSON document with a missing closing delimiter and an XML document with mismatched tags.

Run compiler diagnostics or a static analyzer on the driver. Have an LLM review the driver and test plan, then test its claims where possible. Allow up to 10 minutes per method per parser, excluding setup. Start each method from the same fixed cases. For each method, report the additional branches it covered in the parser, the distinct edge cases it exercised, and any differences from expected behavior. For each review method, give the fraction of resolved claims you refuted and the number still unresolved. Use `N/A` for the fraction when there are no resolved claims.

#### Resources

- Parser source releases. [cJSON v1.7.19](https://github.com/DaveGamble/cJSON/tree/v1.7.19) and [TinyXML-2 11.0.0](https://github.com/leethomason/tinyxml2/tree/11.0.0)
- Clang guides. [Source-based coverage](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html) and [Clang Static Analyzer](https://clang.llvm.org/docs/ClangStaticAnalyzer.html)
- Docker environment and dependency setup. [OSS-Fuzz Dockerfile guide](https://github.com/google/oss-fuzz/blob/master/docs/getting-started/new_project_guide.md#dockerfile)

### Project 2. Cross-language code generation and semantic verification

Use the same model and prompt template to generate one program per task in each of Python, C, and OCaml. Each program takes the task name and its tokens as command-line arguments. Print exactly one result line.

| Task | Shared specification | Example |
| --- | --- | --- |
| `rle` | Read signed integers. Print each consecutive run as `value:count`, separated by one space. For empty input, print an empty line. | `rle 2 2 -1` prints `2:2 -1:1`. |
| `rpn` | Evaluate a postfix expression with integer literals and the binary operators `+`, `-`, and `*`. For an operator, the right operand is popped first. Print `ERROR` for an unknown token, too few operands, or a final stack size other than one. | `rpn 7 2 -` prints `5`. `rpn 1 +` prints `ERROR`. |

Use at most 30 input tokens after the task name. Choose inputs whose literals and intermediate results fit in a signed 32-bit integer. Build C with `cc` and OCaml with `ocamlc`, and run Python with `python3`. You can write the test harness in Python using the standard library. Start with the examples above, then generate at least 50 seeded cases per task. Use the same cases in all three languages. Include empty lists, repeated runs, valid nested expressions, and malformed expressions.

Compare the three outputs with each other and with expected results from hand-checked cases or a small independent reference implementation. Check whether decoding the RLE result recovers the original list. Save an input and the corresponding outputs for any mismatch. Report initial build or runtime errors and test pass counts before and after up to two AI-assisted repairs per program.

### Project 3. Testing a C neural network controller

Use the `lunarlander_15` case from NeuroCodeBench. The benchmark tests a plain C neural network for a simulated lunar lander. It takes eight floating-point inputs and returns four output scores. The question is whether any input within the stated bounds makes output 3 less than or equal to output 0, using zero-based indices. That outcome violates the benchmark property.

Use the input bounds and comparison from the property file to write a local checker for the C network. Use the same checker for every method. Record the compiler and flags. The project requires only CPU inference.

Compare three ways of finding an input that violates the property.

1. Use a conventional method such as AFL++ or seeded random sampling within the bounds.
2. Give an LLM the code and property in a chat and ask it to propose inputs. Check those inputs with your local checker.
3. Use a coding assistant to help write or revise a test script. Review its changes and run the script locally.

Allow up to 10 minutes per method after setup. Record elapsed time, how many valid inputs you checked, and whether the checker confirmed a violation. If you find one, save the exact input, the two output scores, and the script that verifies the result. Report any method that reaches the time limit without a confirmed violation. Explain what each method achieved within the budget and what part of the search required your input.

#### Resources

- [Pinned `lunarlander_15` property and input bounds](https://github.com/emanino/plain_c_nn_benchmark/blob/92901329b63d2efcb3b06305c7c3cf0d4192eae3/benchmarks/reinforcement_learning/safety_properties/lunarlander/lunarlander_15_unsafe.c)
- [Pinned LunarLander C network](https://github.com/emanino/plain_c_nn_benchmark/blob/92901329b63d2efcb3b06305c7c3cf0d4192eae3/benchmarks/reinforcement_learning/c_networks/lunarlander.c)
- [NeuroCodeBench paper](https://arxiv.org/abs/2309.03617)
