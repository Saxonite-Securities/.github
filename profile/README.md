<p align="center">
    <img src="assets/saxonite-logo.jpeg" alt="Saxonite Securities" width="720">
</p>

# Saxonite Securities

**Independent Canadian engineering and research**  
Advanced computing · Machine learning infrastructure · Security research · Computational science

Saxonite Securities is the professional engineering and research identity of Daine W. Ball. The focus is native compute infrastructure, reliable software systems, authorized security research and reproducible scientific investigation.

## Selected engineering work

### GoFireStorm — machine learning and accelerated computing

An independently developed, Go-native machine learning and compute ecosystem encompassing model construction, automatic differentiation, training, inference, accelerator integration and deployment.

| Component | Focus |
| --- | --- |
| GoSpark | Tensor computation, automatic differentiation and native mathematical kernels |
| GoIgnite | Model training, evaluation and checkpoint management |
| GoInferno | Model inference and serving |
| GoBlaze | Accelerator integration and Kubernetes device management |
| PodBro | Kubernetes workload lifecycle management |
| PHIPPS | Optional, independently versioned module |

The project includes native HIP and CUDA backend development, Docker packaging and Kubernetes integration. Numerical correctness, explicit resource ownership and reproducible validation guide development. Distributed execution and additional accelerator support are development directions, not claims of completed production qualification.

**Proprietary project. Source code and implementation details are not publicly distributed.**

### Upstream engineering

Selected contributions by [Daine W. Ball](https://github.com/daineball) to the ROCm ecosystem. The original upstream records preserve authorship, context and current review status.

| Contribution | Upstream record | Role |
| --- | --- | --- |
| CI workflow cancellation conflict handling | [TheRock #10617](https://github.com/ROCm/TheRock/pull/10617) | Pull request author |
| MIOpen BatchNorm tensor datatype documentation | [rocm-libraries #17546](https://github.com/ROCm/rocm-libraries/pull/17546) | Pull request author |
| TensileLite bias factor-dimension handling | [rocm-libraries #17443](https://github.com/ROCm/rocm-libraries/pull/17443) | Reviewer |
| OpenBLAS OpenMP host build | [TheRock #10500](https://github.com/ROCm/TheRock/pull/10500) | Reviewer |
| TensileLite GEMM operand descriptor correction | [rocm-libraries #17259](https://github.com/ROCm/rocm-libraries/pull/17259) | Reviewer |
| gfx12 hardware queue configuration investigation | [rocm-systems #17696](https://github.com/ROCm/rocm-systems/issues/17696) | Issue participation |

Upstream activity does not imply vendor affiliation, endorsement or acceptance of a pending contribution.

### Computational science

Independent theoretical and computational research exploring feedback-specific causal persistence, physical information and reproducible analytical controls.

- [The Coalescence of Thought and The Ledger of Thought — Zenodo record 22659382](https://zenodo.org/records/22659382)
- [The Theory Of A Macro Biological Universe — Zenodo record 20057118](https://zenodo.org/records/20057118)
- [Computational companion and experimental-data sandbox](https://github.com/daineball/cern-landauer-analysis)

The computational companion uses published experimental records and analytical controls. It is independent research, not research conducted on behalf of CERN or a claim of new CERN experimental results.

### Vesuvius Challenge — joint research and recognized contribution

In collaboration with Ryan Gurganious (DarthCeltic), as Team Cinder Covenant, Daine W. Ball contributed to ARGUS research on CT-to-surface workflows, ink detection, and reproducible scientific validation. Their single-pass Hecate inference optimization received a **$250 Vesuvius Challenge Progress Prize**, with an approximately 35% reduction in measured processing time on the documented paired-output workload.

- [Official Vesuvius Challenge winners](https://scrollprize.org/winners)
- [Hecate contribution](https://huggingface.co/scrollprize/hecate/discussions/1)
- [ARGUS source and evidence](https://github.com/DarthCeltic/argus/tree/main/docs/september_2026)
- [Joint research baselines](https://huggingface.co/darthceltic85/argus-research-baselines) and [research resources](https://huggingface.co/datasets/darthceltic85/argus-research-resources)

The recognition concerns an engineering optimization, not a confirmed unread-scroll reading or a validated improvement in ink detection accuracy.

### Security and systems engineering

Authentication and authorization, API security, vulnerability research, remediation and responsible disclosure. Testing is performed only on systems for which the relevant authorization exists. Public disclosures are limited to material cleared for publication.

## Engineering principles

- Correctness before performance; evidence before claims.
- Reproducible tests and explicit qualification boundaries.
- Native execution and clear ownership of system resources.
- Least privilege, scoped authorization and coordinated disclosure.
- Respect for upstream maintainers, authorship and intellectual property.

## Contact and attribution

**Daine W. Ball — Saxonite Securities**  
[GitHub profile](https://github.com/daineball) · [Organization](https://github.com/Saxonite-Securities)
