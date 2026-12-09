# Contributors

WPI CS/DS 541 Deep Learning, Fall 2026, team ULTRON. Each member's responsibilities below follow the final report (Appendix J) and the code in this repository.

| Member | GitHub | Directory | Responsibilities |
|---|---|---|---|
| **Mohammed Mubashir Uddin Faraz** (team lead) | [`machackgo`](https://github.com/machackgo) | `mubashir_27b/` | 27B ULTRON models: S, D1 and D2-pilot QLoRA training of Qwen3.8-27B; the distillation infrastructure; the evaluation harness and sandboxed grader; the exploratory 27B comparison; model release on Hugging Face; assembly of the team report and this repository |
| **Sandhia Maheshwari** | [`Sandhia21`](https://github.com/Sandhia21) | `` in [Sandhia's repository](https://github.com/Sandhia21/d1) | Paired D1 coding-efficiency pilot (Qwen2.5-Coder-1.5B student, 7B teacher): baseline inference, distillation data preparation, teacher generation, student training workflow, distilled inference, paired output audit, EvalPlus scoring preparation and sandbox isolation testing. Functional correctness was not yet scored. |
| **Janhavi Gajanan Belnekar** | [`Janhavi30052002`](https://github.com/Janhavi30052002) (see note) | `` in Janhavi's course code package (not public) | 0.6B and 1.7B experiments (T0, S, D1, verification-only D2) with the shared Qwen3-8B teacher; Part 1 Qwen2.5-Coder baseline; paired-bootstrap statistics; D2 analysis; independent re-grading of Mina's saved 4B T0/S/D1 answers with her shared grader |
| **Mina Fahmy** | [`minakfahmy`](https://github.com/minakfahmy) | `` in [Mina's repository](https://github.com/minakfahmy/verl-x-termination-distillation) | 4B experiments on Qwen3-4B-Thinking-2507: T0, S, D1 and revised-D2 training and evaluation; teacher scoring; candidate stopping-point inspection and probing; the shared 50-task MBPP file |

## How the GitHub identities were verified
- **machackgo:** the repository owner.
- **minakfahmy:** profile name "Mina K. Fahmy". This account owns `minakfahmy/verl-x-termination-distillation`, which is the source of `` in [Mina's repository](https://github.com/minakfahmy/verl-x-termination-distillation), and invited the team lead to it.
- **Sandhia21:** the account the team lead gave. Profile name "Sandhia Maheshwari"; owner of `Sandhia21/d1`, which is the source of `` in [Sandhia's repository](https://github.com/Sandhia21/d1). Her commits in that repository are linked to a second account, `sandhia2024`.
- **Janhavi30052002 (note):** profile name "Janhavi Belnekar", with an M.S. in AI at Worcester Polytechnic Institute in the profile README. Janhavi has not yet confirmed this username herself.

## Commit history and attribution
- This public repository contains the 27B implementation and the team documentation. **Teammates' code is not copied here.** It stays in their own repositories, which hold their own commit histories:
  - Mina: https://github.com/minakfahmy/verl-x-termination-distillation
  - Sandhia: https://github.com/Sandhia21/d1
  - Mubashir: https://github.com/machackgo/ULTRON-VERLX
  - Janhavi: a course code package, not public.
- GitHub's Contributors graph counts only commits made in this repository. Teammates are welcome to open pull requests, for example to edit the description of their track.
- No commit here is attributed to anyone who did not make it.

`mubashir_27b/PROVENANCE.md` records the exact source, commit and file-level exclusions of the 27B code.
