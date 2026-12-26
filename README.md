# RGANO-Hailo

**Original research and engineering by [sustilliano](https://github.com/sustilliano), within the PlaneKey ecosystem.**

RGANO-Hailo investigates how locally owned AI models can be adapted to resource-constrained accelerators without making the surrounding application dependent on a particular model or cloud provider. The immediate target is a Raspberry Pi 5 with Hailo-10H.

This repository is a public research overview, not an SDK, model release, or downloadable Hailo build. Development source and experimental assets are maintained separately.

## What the project is building

- Model conversion and numerical equivalence tools, with explicit separation between reference weights, graph transformations, and device-specific execution.
- A host/accelerator partition that can preserve state and precision where a fully accelerated graph is not supported.
- A local, model-independent runtime that can use different providers without changing the application interface.
- Evidence-driven development and reproducible checkpoints that distinguish documented, software-tested, and device-verified capabilities.

## Development record

| Date | Milestone | Evidence status |
| --- | --- | --- |
| 2026-12 | Original RGANO-Hailo converter and model transformation experiments in Planetary Almanac | CPU research implementation; no claim of a converted large language model on Hailo |
| 2026-12-25 | Local OpenFrogNano agent baseline and initial stateful-operator conversion experiments | x86 CPU software evidence, Raspberry Pi and accelerator validation pending |
| 2026-12-26 | Real-weight token-mixer experiments using the OpenFrogNano-4B checkpoint | Pinned model revision, weighted reference graph, 1,024 calibration pairs |
| 2026-12-26 | Local restart/continuity checkpoint | 8,512 token-mixer positions, nine process segments, eight restarts; packaged segment-end hashes match the continuous reference |

## Current status

The current research has established an offline numerical reference for one weighted token mixer and a CPU-hosted state continuity path. An experimental mixed-precision boundary has also exhibited errors exceeding its tolerance: this is an open issue, not an accepted accelerator result.

**No verified OpenFrogNano HEF, full accelerator execution, or Raspberry Pi hardware qualification has been achieved.** A licensed, compatible Hailo compiler environment and a physical-device validation run remain outstanding. The model-independent runtime can advance separately from these hardware gates.

## Related upstream work

- [Microsoft FrogNano](https://github.com/microsoft/FrogNano)
- [Tiiny OpenFrogNano-4B](https://huggingface.co/Tiiny/OpenFrogNano-4B)
- [Hailo Model Zoo GenAI](https://github.com/hailo-ai/hailo_model_zoo_genai)

Upstream model and runtime work remains attributed to its respective authors. RGANO-Hailo is an independent project; it does not imply endorsement by Raspberry Pi, Hailo, Microsoft, or Tiiny. This overview does not redistribute proprietary SDKs, model weights, or private source.

_Last updated: 2026-12-26._
