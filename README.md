<div align="center">

<img src="assets/open-h-4dphysio-header.png" alt="Open-H-4DPhysio" width="100%">

# Open-H-4DPhysio

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=for-the-badge)](LICENSE)
[![Data](https://img.shields.io/badge/Data-OpenMDW-green.svg?style=for-the-badge)](https://openmdw.ai/)

*An open, community-built collection of 4D medical images, clinical data and
simulations for learning, personalizing and predicting human physiology.*

</div>

---

## Vision

What if we could learn how an individual patient's heart beats and lungs breathe
from the medical images already acquired during routine care?

Open-H-4DPhysio brings together the medical imaging, computational physiology and
scientific AI communities to create the shared datasets and benchmarks needed to
develop personalized physiological digital twins. By combining real-world
observations with simulations from diverse computational methods, we aim to train
AI models that learn physiological principles, generalize across simulation
environments and patients, and ultimately help researchers explore how an
individual may respond to disease and treatment.

- **Learn physiology.** Learn how anatomy, motion, tissue properties,
  physiological processes and disease relate, from diverse clinical, experimental
  and simulated data.
- **Personalize physiology.** Estimate patient-specific physiological parameters
  and behavior from routinely acquired images, measurements and signals.
- **Predict physiology.** Predict the physiological changes associated with
  disease progression, interventions, medical devices and treatment alternatives.

No single source of data is enough. Clinical observations show what happens in
real patients. Diverse anatomies show how people differ. Simulations supply
quantities that are difficult to measure, and different simulators bring
different and complementary descriptions of the same physiology.

```mermaid
flowchart TD
    A["Clinical observations + experimental measurements + diverse simulations"]
    A --> B["Shared physiological datasets and representations"]
    B --> C["AI training, inverse modeling and personalization"]
    C --> D["Cross-simulator and clinical evaluation"]
    D --> E["Personalized physiological prediction and digital twins"]
```

**Have data or simulations to share?** See [how to participate](#how-to-participate).

## About

Open-H-4DPhysio is an [Open-H.org](https://open-h.org) initiative that is initially
focusing on collecting **20,000 cases** of cardiac and/or respiratory motion, including
real patient as well as simulated cases. Building on Open-H-Embodiment, it aligns
leading institutions around a single openly licensed corpus. 4D CT, MRI and
ultrasound images are prioritized; derived data, simulated motion data and other
relevant data are also accepted through an open proposal category.

The collected datasets will be freely available for academic and commercial use,
and used to train and validate physics-informed and generative AI models of
physiological processes. Beyond physiological motion modelling, this initial
data collection suits detecting imaging biomarkers that inform patient-specific
physics parameters, training diagnostic models, and simulating clinical signals
such as EKG and spirometry as well as motion artifacts in 3D images.

NVIDIA sponsors Open-H-4DPhysio by pre-processing all submissions and enabling free,
open access to the dataset, foundation model weights and training code on project
completion.

Released on Hugging Face under the [**OpenMDW**](https://openmdw.ai/) license.

## This repository

Tooling for preparing and checking an Open-H-4DPhysio contribution, and the normative
specification of what a submission looks like.

| | |
|---|---|
| [`skills/open-h-4dphysio-shared/layout-spec.md`](skills/open-h-4dphysio-shared/layout-spec.md) | **The submission layout specification.** Start here. |
| [`skills/`](skills/) | Agent skills for organizing, converting, verifying and evaluating submissions |
| [`src/open_h_4d_physio/`](src/open_h_4d_physio/) | The Python package every skill invokes |
| [`examples/`](examples/) | Three worked examples that each build a complete submission |
| [`docs/`](docs/README.md) | Guides to contributing simulations, cross-simulator benchmarks, simulation metadata and personalized modeling |

## How to participate

1. **Review the CFP** — [Call for Proposals](assets/Open-H-4DPhysio_Call_For_Proposals.pdf)
   for scope, eligibility, data requirements and review criteria.
2. **Submit a proposal** — describing the data you would contribute, per CFP §8,
   via the [submission form](https://forms.gle/Y9pUAHhG7xYCWDoD7). Pre-proposals
   are welcome for early feedback on data relevance, open-category contributions
   and approval or licensing feasibility. Full proposals are PDF, at most 5 pages
   excluding CVs, and propose at least 20 cases for case-based datasets.
3. **Prepare your data** — using the tooling here. The
   [layout specification](skills/open-h-4dphysio-shared/layout-spec.md) is the contract.
4. **Co-author the release** — contributing teams are named co-authors on both
   the dataset publication and the follow-up foundation-model publication, receive
   early access to evaluation checkpoints and the dataset itself, and are
   recognized in the joint releases and public announcements.

## Scope

Contributions may be proposed for either or both task groups:

- **cardiac motion**
- **lung respiratory motion**

in the following categories:

- **Images** (preferred) — time-resolved 3D CT, MRI or ultrasound sequences with
  relevant patient metadata.
- **Derived models** — segmentations, anatomical surfaces or meshes, and motion or
  deformation models; may be proposed when source images cannot be shared,
  provided the contributor holds the required rights and approvals.
- **Simulated motion data** — time-resolved motion from computational models,
  clearly distinguished from measured motion.
- **Open category** — other relevant data, such as paired 3D CT and ultrasound,
  complementary measurements, other modalities or other anatomies.

Planning targets: 20,000 cases, about 80% images (16,000), 10% derived models
(2,000) and 10% simulated motion data (2,000). Within images, about 40% CT, 40%
MRI and 20% ultrasound, and about 50/50 between lung and cardiac. These guide
steering-group priorities and may be adjusted to the proposals received; they are
not a bar any individual submission is measured against.

The tooling in this repository currently covers the image category.

The categories leave room for many kinds of contribution, from a set of patient
scans to a parameterized simulation workflow or a phantom experiment, and a
small, well-characterized dataset can be scientifically valuable. See
[Contributing simulations and related data](docs/contributing-simulations.md).

## Learning Physiology Across Simulators

Simulation environments differ in their assumptions about anatomy, material
properties, governing equations, boundary conditions, numerical approximations
and physiological behavior. An AI model trained on one simulator may learn
characteristics specific to that simulator. Training and evaluating across many
of them is an opportunity to find relationships that generalize across
computational methods and, ultimately, to real patients.

**Cross-simulator generalization is a central research objective of this
initiative**, to be measured with shared data and reproducible benchmarks:

- Can a model trained using one simulator predict behavior generated by another?
- Does training across several simulators improve performance on an unseen one?
- Which learned relationships reflect shared physiology, and which depend on
  particular modeling assumptions?
- Can clinical observations help resolve disagreements among simulations?
- How much simulation diversity is needed to generalize to real patients?

Disagreement among simulators is itself valuable scientific information. One
especially useful contribution is a **matched dataset**: the same physiological
problem solved with several independent methods. The full set of questions,
example matched datasets and a proposed benchmark framework are in
[Learning physiology across simulators](docs/cross-simulator-benchmarks.md).

## Contributions from the Computational Physiology Community

Developers and users of commercial, academic, open-source and in-house
simulation platforms are all invited to contribute. These examples illustrate
the range of relevant approaches. The list is not exhaustive, and a listing does
not imply an existing integration, partnership or endorsement.

| Approach | Examples | Potential contribution |
|---|---|---|
| **Anatomical phantoms** | [XCAT](https://cvit.duke.edu/resources) | Computational anatomy across body types, with cardiac and respiratory motion |
| **Cardiac simulation** | [CardioForger](https://github.com/Ahus-AIM/CardioForger), [CardioMechanics](https://github.com/KIT-IBT/CardioMechanics), [Chaste](https://chaste.github.io), [openCARP](https://opencarp.org), [PyAnsys-Heart](https://github.com/ansys/pyansys-heart) | Electrophysiology, activation, mechanics, circulation and synthetic cardiac images |
| **Tissue and device mechanics** | [FEBio](https://febio.org), [FEBio-Warp](https://github.com/JolleyLab/FEBio-Warp-Python), [SOFA](https://www.sofa-framework.org) | Tissue deformation, contact, device interaction and interactive simulation |
| **Blood and air flow** | [CRIMSON](https://www.crimson.software), OpenFOAM ([.org](https://openfoam.org), [.com](https://www.openfoam.com)), [SimVascular](https://github.com/SimVascular/SimVascular) and [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics), [XLB](https://github.com/Autodesk/XLB) | Pressure, velocity, transport and fluid-structure interaction |
| **Numerical frameworks** | [FEniCS and FEniCSx](https://fenicsproject.org), [Newton](https://github.com/newton-physics/newton), [NVIDIA Warp](https://github.com/NVIDIA/warp) | Custom physiological models, GPU-accelerated and differentiable simulation |
| **Image and signal formation** | [ASTRA](https://astra-toolbox.com), [Field II](http://field-ii.dk), [JEMRIS](https://github.com/jemris/jemris), [k-Wave](http://www.k-wave.org), [MRzero](https://github.com/MRsources/MRzero-Core), [MUST](https://www.biomecardio.com/MUST/), [OpenGATE](https://github.com/OpenGATE), [TIGRE](https://github.com/CERN/TIGRE) | Synthetic CT, MRI, ultrasound and nuclear images that link simulations to observations |
| **AI development frameworks** | [MONAI](https://github.com/Project-MONAI/MONAI), [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo), [PyTorch](https://pytorch.org) | Surrogate models and physics-informed learning |
| **Custom research simulators** | Yours | Novel physiological models, numerical approaches, analytic references and experimental methods |

### Why Contribute?

- **Extend your impact.** Increase the visibility, reuse and citation of your
  simulation software, datasets and methods.
- **Learn from comparison.** Have your methods evaluated independently, compare
  predictions across complementary approaches, and find the physiological
  conditions where models disagree.
- **Reach AI and clinical researchers.** Put simulation outputs to work in
  scientific AI, including accelerated surrogate models, alongside clinical
  researchers and AI developers.
- **Publish together.** Contributing teams are named co-authors on the dataset
  and foundation-model publications, and shared benchmarks create further
  opportunities for joint papers and challenges.

You keep your scientific identity: name the authors to be credited and the paper
to be cited for your data in your proposal.

**Your next step:** contribute an existing dataset, propose a shared benchmark, or
join others in generating matched simulations. Start with the
[contribution guide](docs/contributing-simulations.md), then send a pre-proposal
or proposal through the [submission form](https://forms.gle/Y9pUAHhG7xYCWDoD7).

## Toward personalized digital twins

A simulation becomes personal when its parameters are adjusted until the images
and signals it predicts match those measured in one patient. Data that pairs
simulations with observations lets researchers develop and test methods for this,
including differentiable image and signal formation, and estimate quantities such
as tissue stiffness, contractility and vascular resistance. Simulators do not
need to be differentiable to contribute. See
[Personalized physiological modeling](docs/personalized-modeling.md).

## Relationship with MONAI-Physio

[MONAI-Physio](https://github.com/Project-MONAI/monai-physio) and Open-H-4DPhysio
are independent, complementary projects.

| Open-H-4DPhysio: shared data and evaluation | MONAI-Physio: computational tools |
|---|---|
| Community-contributed clinical, experimental and simulated observations | Available: statistical shape models, AI training and inference for cardiac and respiratory motion, and GPU-accelerated aortic blood-flow simulation |
| Shared physiological representations | [Roadmap](https://github.com/Project-MONAI/monai-physio/blob/main/ROADMAP.md): differentiable image formation and parameter estimation, training across simulators, and exchange with other simulation frameworks |
| Reproducible evaluation datasets, with proposed cross-simulator and simulation-to-clinical benchmarks | |

MONAI-Physio is one consumer and contributor in a broader open research
ecosystem. Researchers using other AI frameworks and simulation environments are
equally welcome.

## Submission layout in one screen

One 4D study per directory, named by patient identifier with a letter suffix that
always starts at `A`:

```
<submission-root>/
├── README.md              the data card (Hugging Face renders it)
├── LICENSE                OpenMDW
├── manifest.json          generated index
├── STAN-0001A/            one 4D study
│   ├── study.json
│   └── t0000.nii.gz …     one volume per time point
│       (or dicom/t0000/ … per-phase DICOM, or a single image4d.nii.gz)
├── STAN-0001B/            a second study from the same patient
├── STAN-0001_ehr/         auxiliary patient information
│   └── patient.json       demographics, disease state, vitals, reason for scan
└── STAN-0002A/ …
```

Images are `.nii.gz` or DICOM. The letter suffix starts at `A` even for a patient
with one study, so adding a second later never renames the first. The full rules,
including the sidecar schemas and the CFP conformance thresholds, are in the
[layout specification](skills/open-h-4dphysio-shared/layout-spec.md).

## Quickstart

```bash
git clone https://github.com/open-h/open-h-4dphysio
cd open-h-4dphysio
uv sync
python scripts/bootstrap_skills.py      # makes the skills discoverable
```

Build a complete example submission — no network, a few seconds:

```bash
uv run python examples/synthetic-4d/build_example.py --out /tmp/oh4d-synthetic
```

Check your own data:

```bash
uv run python -m open_h_4d_physio.verify_layout <your-submission-root>
```

Exit 0 means compliant.

### Preparing a submission

| Starting point | Command |
|---|---|
| A DICOM export | `python -m open_h_4d_physio.dicom_index <src> --out plan.json` then `python -m open_h_4d_physio.organize_dicom --plan plan.json --out <root> --id-prefix <PREFIX> --apply` |
| Organized DICOM | `python -m open_h_4d_physio.convert_dicom <root>/<STUDY>` |
| NRRD, Slicer sequence, or per-phase NIfTI | `python -m open_h_4d_physio.convert_nrrd <src> --out <root>/<STUDY>` |
| Anything, to check it | `python -m open_h_4d_physio.verify_layout <root>` |

`dcm2niix` is downloaded, version-pinned and cached automatically on first use.

If you work with an AI coding assistant, the [`skills/`](skills/) directory walks
through each of these interactively, including the parts that need a human
judgement rather than a command.

## Setup

Uses [`uv`](https://docs.astral.sh/uv/) for environment and dependency
management. Install once:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh          # Linux / macOS
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"   # Windows
```

Then `uv sync` for the runtime, or `uv sync --extra test` to run the tests. Plain
pip works too:

```bash
pip install -e .
```

**Windows, Linux and macOS are all supported natively.** No WSL, no compiler, no
GPU.

### Skill discovery

`python scripts/bootstrap_skills.py` makes the skills in `skills/` visible to
Claude Code by populating `.claude/skills/`. It is idempotent, needs no admin
rights and no Developer Mode, and is required once per clone — `.claude/skills/`
is generated rather than committed, because a committed copy cannot survive a
native-Windows clone intact. See [`AGENTS.md`](AGENTS.md).

## De-identification

All human-subject data must be de-identified to **HIPAA Safe Harbor** standards
or equivalent (CFP §12). The obligation is the contributing institution's.

**The tooling here verifies de-identification; it does not perform it.** Use a
mature implementation — RSNA CTP, or any DICOM PS3.15 Basic Application Level
Confidentiality Profile implementation — and then check:

```bash
python -m open_h_4d_physio.phi_scan <source-dir>
```

On top of that, Open-H-4DPhysio adds defense in depth: `organize_dicom` refuses to run
on obviously identified data, and any DICOM it retains is stripped to a
conservative tag allowlist. Neither is a substitute for de-identifying properly.

The identifier crosswalk is written **outside** the submission by design, and the
verifier rejects any submission containing one. See
[`skills/open-h-4dphysio-shared/phi-checklist.md`](skills/open-h-4dphysio-shared/phi-checklist.md).

## Key dates

| Milestone | Date |
|---|---|
| CFP released | September 27, 2026 |
| Proposal submission deadline | January 15, 2027 |
| Data collection window | January 15, 2027 – March 1, 2027 |
| Data cleanup and standardization | March 1 – May 1, 2027 |
| Model training and validation | May 1 – July 1, 2027 |
| First public dataset and model release | August 2027 |

A public information meeting for prospective proposers is planned approximately
one month after MICCAI 2026; the date will be announced separately.

## Steering group

| Role | Name | Affiliation |
|---|---|---|
| Academic Lead | Alison Marsden, PhD | Stanford |
| Generative AI Lead | Can Zhao, PhD | NVIDIA |
| Industry Lead | Mark Palmer, MD, PhD | Ansys, part of Synopsys |
| Co-Chair | Mathias Unberath, PhD | Johns Hopkins University |
| Clinical Lead | Matthew Jolley, MD | Children's Hospital of Philadelphia |
| Academic Lead | Paul Segars, PhD | Duke University |
| Academic Lead | Qi Dou, PhD | The Chinese University of Hong Kong |
| Co-Chair | Stephen Aylward, PhD | NVIDIA |

Founding members: Jeff Bodner (Medtronic); Ryan Moore, MD (Cincinnati Children's
Hospital); Xiaoxiao Li, PhD (UBC).

## Development

```bash
uv sync --extra test
python scripts/bootstrap_skills.py
uv run ruff format --check . && uv run ruff check .
uv run pytest tests/ -m "not heavy"      # ~30 s, no network
uv run pytest tests/ -m heavy            # the real datasets, ~3.3 GB of downloads
```

Continuous integration runs the light suite on Windows, Linux and macOS for every
pull request — "runs natively on all three" only stays true if it is checked.

## Contact

- **Technical questions** — [openh.data+4d@gmail.com](mailto:openh.data+4d@gmail.com)
- **Administrative questions** — [saylward@nvidia.com](mailto:saylward@nvidia.com)

## License

Code in this repository is licensed under the [Apache License 2.0](LICENSE). The
released dataset and model weights are licensed under
[OpenMDW](https://openmdw.ai/).
