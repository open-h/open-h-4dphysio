# Contributing simulations and related data

Open-H-4DPhysio welcomes data from clinicians, experimentalists, simulation
developers and AI researchers. This page describes what is valuable and how to
propose it. The
[Call for Proposals](../assets/Open-H-4DPhysio_Call_For_Proposals.pdf) (CFP)
defines the requirements.

## Which category fits

The CFP accepts four categories. A proposal may combine them.

| You have | CFP category |
|---|---|
| Time-resolved 3D CT, MRI or ultrasound | Images |
| Segmentations, surfaces, meshes, motion or deformation models derived from images | Derived models |
| Time-resolved cardiac or respiratory motion from a computational model | Simulated motion data |
| Anything else relevant to physiological motion: flow, pressure or electrical simulations, physiological signals, phantom experiments, matched simulations, other modalities or anatomies | Open category |

If you are unsure, send a pre-proposal. It is the quickest way to get feedback
on relevance, category and feasibility.

## What is valuable

A contribution can sit at any of these levels. A small, well-characterized
dataset can be as useful as a large one, especially as a reference.

### Clinical and experimental observations

- Volumetric and time-resolved CT and MRI, including cine MRI
- Echocardiography and other ultrasound, fluoroscopy and other dynamic imaging
- ECG, respiratory traces and other physiological signals
- Pressure, velocity, flow and volume measurements
- Longitudinal imaging and treatment outcomes
- Experimental and physical phantom measurements

### Anatomical representations

- Segmentations and anatomical landmarks
- Surface and volumetric meshes
- Statistical shape models and anatomical correspondences
- Tissue classifications and fiber orientations
- Anatomical variation with age, disease and congenital conditions

### Simulation outputs

- Time-varying geometry, displacement and deformation fields
- Velocity, pressure and flow fields
- Stress and strain distributions
- Electrical activation patterns
- Tissue and material parameters, boundary conditions and external forces
- Simulated device interactions
- Simulated physiological signals and medical images

### Simulation resources

- Reproducible configurations with example inputs and outputs
- Parameterized workflows and data-generation scripts
- Methods for generating synthetic populations
- Conversion utilities and interoperability tools
- Trained surrogate models, proposed through the open category

### Benchmarking resources

- Shared reference anatomies
- Matched simulations of one problem from several computational methods
- Clinical observations that correspond to simulated anatomies
- Evaluation metrics and reference implementations
- Reproducible training and validation splits
- Documented discrepancies between simulations, and failure cases
- Analytic and mathematical reference models with known motion

### When you cannot share everything

Intermediate results are useful on their own. If a full simulation environment
or source image cannot be distributed, consider sharing the meshes,
displacement fields, sampled parameters, boundary conditions or summary
measurements that you do have the rights to release.

## Matched simulations

One of the most valuable contributions is the same physiological problem solved
by several independent methods. Groups can prepare a joint proposal with a
single lead. See
[Matched cross-simulator datasets](cross-simulator-benchmarks.md#matched-cross-simulator-datasets).

## How to propose

1. Read the [CFP](../assets/Open-H-4DPhysio_Call_For_Proposals.pdf). For
   simulated data, §8 lists the details to provide.
2. Optionally submit a **pre-proposal** for early feedback.
3. Submit the proposal through the
   [submission form](https://forms.gle/Y9pUAHhG7xYCWDoD7). Dates are in the
   [README](../README.md#key-dates).
4. Prepare the data, describing each simulation as suggested in
   [Simulation provenance and metadata](simulation-metadata.md).

The repository's layout and verification tools cover the image category. Agree
the delivery format for simulated, derived and open-category data with the
organizers as part of your proposal.

### Counting cases

A case is a patient or a simulated subject, with its associated data. Following
the CFP:

- Report real patients and simulated cases separately.
- State the number of source anatomies behind the simulations. Several
  simulations, time points or renderings of one anatomy are not additional
  patients.
- Propose at least 20 cases for a case-based dataset. For open-category data
  not organized by case, state the amount, the unit of contribution and its
  scientific value.

## Rights and licensing

The dataset and model weights are released under
[OpenMDW](https://openmdw.ai/), for academic and commercial use. Contributors
must hold the rights to release every contributed asset under it. For
simulations, several separate rights are involved, so check each one:

| Right | Question to answer |
|---|---|
| Simulation software license | May you run the software for this purpose? |
| Anatomical model and input-data license | Do the source anatomy, images and parameters allow derived data to be released? |
| Rights in simulation outputs | Who owns the generated results, and does any agreement restrict them? |
| Dataset redistribution | May the outputs, meshes and inputs be redistributed openly? |
| AI training and model redistribution | May the data be used to train models whose weights are released? |
| Commercial and noncommercial terms | Is commercial use allowed for every asset? |

These are independent: the license of a simulator does not by itself settle the
rights in its inputs or outputs. When simulations use patient data, the CFP's
privacy, ethics and approval requirements apply to that data as well. A
pre-proposal can be used to get feedback on licensing feasibility.

## Questions

**Can I contribute results from a commercial or in-house simulator?** Yes. The
initiative is open to commercial, academic, open-source and custom simulation
methods.

**Does my simulator need to be differentiable?** No. Results from any simulator
support training, reference comparisons, surrogate modeling and validation. See
[Personalized physiological modeling](personalized-modeling.md).

**Are analytic or idealized models of interest?** Yes. Mathematical models with
known motion are an important part of a validation strategy, as discussed in
[issue #6](https://github.com/open-h/open-h-4dphysio/issues/6).

**Does a simulation have to match a specific patient?** No. The CFP accepts
simulations based on patient anatomy and on virtual subjects. Distinguish
assigned parameters from measured patient information.

**How will I be credited?** Contributing teams are named co-authors on the
dataset publication and the follow-up foundation-model publication, and may
list a paper to be cited for their data (CFP §8 and §11).

**Where do I ask something else?** See [Contact](../README.md#contact).
