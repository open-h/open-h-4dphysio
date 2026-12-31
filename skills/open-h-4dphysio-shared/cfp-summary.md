# Open-H-4DPhysio CFP summary

Condensed from `assets/Open-H-4DPhysio_Call_For_Proposals.pdf`. The PDF is
authoritative; this is what the skills read so they do not have to parse it.

> **Licence and section numbers.** The CFP releases the dataset and model weights
> under **OpenMDW** (§3, §12). Other files in this repository, including the layout
> specification, data card template, evaluation dimensions and verifier messages,
> still name CC BY 4.0 and use section numbers from an earlier version of the CFP.
> If the difference matters to a decision, raise it with the organizers rather
> than choosing one.

## What Open-H-4DPhysio is

A collaborative collection of **4D cardiac and respiratory data**, building on
the Open-H-Embodiment initiative. The goal is **20,000 total cases** of cardiac
and/or respiratory motion, including real patient cases and simulated cases, used
to train and validate physics-informed and generative AI models of physiological
motion.

NVIDIA sponsors Open-H-4DPhysio by pre-processing all submissions and enabling
free and open access to the dataset, foundation model weights, and training code.

Released on Hugging Face under **OpenMDW**, for academic and commercial use.

## Scope (§7)

Teams may propose data for one or both task groups, **cardiac motion** and **lung
respiratory motion**, in these categories:

- **Images** (preferred) — time-resolved 3D CT, MRI or ultrasound with relevant
  patient metadata.
- **Derived models** — image-derived segmentations, surfaces or meshes, and motion
  or deformation models. May be proposed when source images cannot be shared,
  provided the contributor holds the rights and approvals to release them.
- **Simulated motion data** — time-resolved cardiac or respiratory motion from
  computational models, based on patient anatomy or virtual subjects. Simulated
  outputs must be clearly distinguished from measured motion.
- **Open category** — other data relevant to physiological motion, such as paired
  3D CT and ultrasound, complementary measurements, other modalities or other
  anatomies.

A **case** is a patient or simulated subject with its associated data. Real
patients and simulated cases are reported separately, and several time points or
representations of one patient are not additional patients.

## Targets (§6, §8)

- 20,000 cases: about 80% images (16,000), 10% derived models (2,000) and 10%
  simulated motion data (2,000).
- Within images, about 40% CT, 40% MRI and 20% ultrasound.
- About 50/50 between lung and cardiac.

These are corpus-level planning targets that may be adjusted to the proposals
received. They are **not** a bar any individual submission is evaluated against.

## What a proposal must contain (§8)

**Executive summary** — 500 words or less, plus a table giving: organ or anatomy;
clinical or scientific purpose; imaging protocol, derivation method or simulation
approach; number of real patient cases and simulated cases, separately; typical
number of time points; and typical spatial and temporal resolution.

**Data details** — numbers of real patients, derived-model cases and simulated
cases, with overlaps and the number of source anatomies used for simulations. At
least 20 cases for case-based datasets; open-category data not organized by case
states its amount, unit of contribution and scientific value.

**Imaging data** — format, number of time points, coverage of the organ of
interest (full or partial), contrast (yes/no), annotations, and:

| Modality | Required |
|---|---|
| CT | low dose yes/no; in-plane resolution 1 mm or less; slice spacing 2 mm or less (cardiac), 3 mm or less (lung) |
| MRI | protocol, resolution, other |
| Ultrasound | source: 4D TEE, 4D percutaneous, or other |

**Derived models** — asset type, format, anatomical coverage, units and
coordinates, time points or phases, relationship to source images; source modality
and cohort, software and version, method, quality checks and known limitations.

**Simulated motion data** — number of simulated cases and source anatomies, model
or solver and version, input anatomy, material properties, boundary conditions and
physiological parameters; output format, resolution, quantities supplied,
validation evidence and known limitations; patient-derived inputs and permissions.
`docs/simulation-metadata.md` lists further recommended (not required) items.

**Open-category data** — type, quantity and unit, format, acquisition or generation
method, quality checks, relevance to physiological motion, and how the data
complements the other categories.

**Patient information**, where applicable and available — demographics; disease
state; vital signs at acquisition; relevant treatment history; reason for scan.
For simulated cases, distinguish assigned parameters from measured patient
information.

**Approvals** — privacy safeguards; IRB/ethics and institutional approval status
for acquisition *and* release; confirmation that assets can be released for
academic and commercial use under OpenMDW, with the data owner and any
third-party permissions identified.

**Team qualifications, author list and citation, schedule.**

Pre-proposals are welcome for early feedback. Full proposals are PDF, at most 5
pages excluding CVs.

## Review criteria (§8)

Completeness, uniqueness, data quality, size and consistency, suitability for
physiological-motion foundation models, and feasibility of obtaining approvals and
delivering on schedule. Open-category proposals are assessed on scientific value
and compatibility with the release requirements.

## Governance, ethics and compliance (§12)

- **Patient privacy** — all human-subject data must be de-identified to **HIPAA
  Safe Harbor** standards or equivalent.
- **Regulatory** — proposers are responsible for IRB/ethics and institutional
  approvals. Approvals may be pending in a proposal but must be in place before
  data transfer and release.
- **Licensing** — final datasets and model weights are released under OpenMDW.
  Contributors must hold the rights to release each asset under it, including
  original images, derived models, simulation outputs and open-category data.

## Contribution benefits (§11)

Contributing teams are named co-authors on both the dataset publication and the
follow-up foundation-model publication. They also receive early access to
evaluation checkpoints and to the dataset itself, plus recognition at the joint
releases.

## Eligibility (§10)

Academic institutions, startups and industrial healthcare firms. International
participation encouraged. Consortia may submit a joint proposal with a single
lead.

## Steering group (§2)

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

## Timeline (§9)

| Milestone | Date |
|---|---|
| CFP released | September 27, 2026 |
| Proposal submission deadline | January 15, 2027 |
| Data collection window | January 15 – March 1, 2027 |
| Data cleanup and standardization | March 1 – May 1, 2027 |
| Model training and validation | May 1 – July 1, 2027 |
| First public dataset and model release | August 2027 |

## Contact

- Technical questions: `openh.data+4d@gmail.com`
- Administrative questions: `saylward@nvidia.com`

The proposal submission form is at https://forms.gle/Y9pUAHhG7xYCWDoD7.
