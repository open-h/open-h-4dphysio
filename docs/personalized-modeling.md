# Personalized physiological modeling

Medical images show an individual's anatomy, and sometimes its motion. Many of
the quantities that govern physiology, such as tissue stiffness, contractility
or vascular resistance, are rarely measured directly. Personalized modeling
estimates them, by finding the simulation whose predictions best match what was
observed in that patient.

Open-H-4DPhysio can support this research by bringing together observations,
anatomy and simulations with known parameters.

## From images to a personalized simulation

```mermaid
flowchart TD
    A["Build patient anatomy from images"] --> B["Estimate initial parameters<br/>from learned models or populations"]
    B --> C["Simulate physiology"]
    C --> D["Form synthetic images and signals"]
    D --> E["Compare with the patient's<br/>images and signals"]
    E -->|adjust parameters| C
    E --> F["Evaluate against independent observations"]
    F --> G["Explore other conditions and interventions"]
```

1. Construct a patient-specific anatomical model from medical imaging.
2. Estimate initial physiological parameters using learned models or
   population-level information.
3. Simulate physiological behavior.
4. Generate the corresponding synthetic observations through image or signal
   formation.
5. Compare them with the patient's measured images and signals.
6. Adjust the parameters, using gradients or other optimization methods, and
   repeat.
7. Evaluate the personalized model against independent observations.
8. Explore alternative physiological conditions or interventions.

## Differentiable image and signal formation

A simulation predicts motion, pressure or activation. A scanner records
something else: echoes, projections, k-space samples or voltages. An
image-formation or signal-formation model connects the two, so that a simulation
can be compared with the measurement itself.

When that model is differentiable, the mismatch between predicted and measured
data indicates how to change each parameter to reduce it. This makes it practical
to adjust many parameters together, and to train AI models directly on patient
images and signals.

Gradients can also come from a differentiable simulator or from an AI surrogate
trained on simulations. **Conventional, non-differentiable simulators remain
just as valuable**: they supply training data, reference comparisons, the basis
for surrogate models, and independent validation.

## What paired data makes possible

Simulations paired with observations, real or synthetic, support research into
estimating:

- tissue stiffness and other material properties;
- cardiac contractility;
- respiratory mechanics;
- vascular resistance and compliance;
- pressure and flow boundary conditions;
- electrical activation parameters;
- patient-specific motion; and
- physiological changes associated with disease.

Especially useful contributions include:

| Contribution | What it enables |
|---|---|
| Simulations with known parameters and matching synthetic images or signals | Testing whether a method recovers the right parameters |
| Patient images with independent pressure, flow or strain measurements | Validating a personalized model on data it did not use |
| Several modalities, or views, of the same subject | Measuring what each observation adds |
| Observations before and after an intervention | Evaluating predicted responses |

The related [benchmarks](cross-simulator-benchmarks.md#proposed-benchmark-framework)
are sparse-observation personalization, physiological parameter recovery and
intervention prediction.

## Tools and frameworks

The data is intended for any modeling or AI framework.
[MONAI-Physio](https://github.com/Project-MONAI/monai-physio) is one open-source
platform pursuing this workflow. Its
[roadmap](https://github.com/Project-MONAI/monai-physio/blob/main/ROADMAP.md)
includes
[differentiable image formation](https://github.com/Project-MONAI/monai-physio/issues/235),
[training across simulators](https://github.com/Project-MONAI/monai-physio/issues/236)
and
[inference from sparse observations](https://github.com/Project-MONAI/monai-physio/issues/237),
and its
[personalized simulation guide](https://github.com/Project-MONAI/monai-physio/blob/main/docs/personalized_simulation.rst)
introduces the underlying mathematics. The
[README](../README.md#relationship-with-monai-physio) describes how the two
projects relate.
