---
name: tl-autodl-cnn-search
description: Use when editing or reviewing this repository's reusable workflow consumer, pinned validator reference, or syntax-only CNN search validation documentation.
---

# tl-autodl-cnn-search

Use this skill for work on the small GitHub Actions consumer in this repository. Its documented purpose is to call the reusable Transfer-Learning validator for `Transfer-Learning/python/autodl/cnn_search.py`; the check is `python -m py_compile`, which validates syntax/bytecode only. It does not import the file, execute its function, or establish behavior.

## Task workflow

1. Read `README.md` and inspect only the relevant workflow/configuration files before proposing a change. Treat the README as the repository's contract; do not infer an API or behavior not documented there or by the upstream reusable workflow.
2. Keep changes focused on the consumer workflow, the validator reference, or its documentation. If the task depends on the upstream workflow's inputs, outputs, or availability, check its published definition and cite the exact evidence rather than guessing.
3. Preserve manual `workflow_dispatch` triggering while the documented reusable workflow is unavailable. Before dispatching against a published workflow, replace a provisional `@main` reference with the immutable commit SHA that contains that workflow. Reconfirm current upstream status and ref instead of assuming README details have not changed.
4. Match verification to the change. For syntax-only updates, use static checks such as reviewing the diff and parsing/validating YAML; do not describe those checks as runtime tests. `python -m py_compile` is the documented validator's syntax check, not a test of CNN search results or functional correctness.
5. Report precisely what changed and what was checked. Name the relevant files and commands/results, distinguish local static checks from a dispatched workflow, and state when upstream availability or other evidence was not verified.

## Boundaries and safe verification

- Do not broaden this consumer into implementation or runtime validation of CNN architecture search. Do not claim that compilation proves correctness, successful imports, model behavior, or search results.
- Do not dispatch a workflow, change its trigger, or update a mutable upstream reference without the task requiring it and the required upstream evidence.
- Avoid training, architecture searches, benchmarks, and other costly or hardware-affecting workloads unless explicitly asked. If performance work is requested, first clarify its scope and avoid launching expensive runs by default.
- Do not invent workflow interfaces, tests, or hardware validation. If the README and available upstream documentation are insufficient, identify the missing evidence and limit the change or recommendation accordingly.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
