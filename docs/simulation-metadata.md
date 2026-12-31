# Simulation provenance and metadata

Good provenance lets others interpret a simulation, compare it with another
method and train on it with confidence. This page separates what the
[Call for Proposals](../assets/Open-H-4DPhysio_Call_For_Proposals.pdf) (CFP §8)
already asks for from additional information that is recommended.

## Requested by the CFP for simulated motion data

- Number of simulated cases and source anatomies
- Model or solver, and its version
- Input anatomy, material properties, boundary conditions and physiological
  parameters
- Output format, spatial and temporal resolution, and the motion fields or other
  quantities supplied
- Validation evidence and known limitations
- Any patient-derived inputs, and the permissions for them

Simulated output must be clearly distinguished from measured motion, and
assigned parameters from measured patient information.

## Recommended additions

These are suggestions, not submission requirements. Provide what you have. The
items marked with a star matter most for cross-simulator studies.

| Topic | What to record |
|---|---|
| Physics ★ | Governing equations and physical assumptions, such as rigid or deformable walls, or Newtonian flow |
| Anatomy ★ | Source, processing history, and an identifier shared by every simulation of the same anatomy |
| Conventions ★ | Units, coordinate system, anatomical orientation and reference configuration |
| Conditions ★ | Initial conditions, boundary conditions and external forces, with their time courses |
| Material models | Constitutive laws, parameter values and their sources |
| Mesh or grid | Element type, resolution and a mesh quality summary |
| Time | Time step, output interval, simulated cycles and alignment to the cardiac or respiratory phase |
| Solver | Numerical scheme, tolerances and other settings; configuration files where they can be shared |
| Quality | Mesh and time-step convergence, residuals and conservation checks |
| Parameter sampling | Distributions, ranges, correlations and random seeds used to generate a population |
| Observations | Corresponding images, signals or measurements, and how they align with the simulation |
| Simulated images | Image-formation method, acquisition geometry and noise model |
| Rights | License and permitted uses of the inputs and outputs |

## Where to put it

Describe the simulation in your proposal and in the data card, using the
[data card template](../skills/open-h-4dphysio-shared/data-card-template.md).
Include configuration files alongside the data where you can. Shared
machine-readable fields for simulations would be a useful addition to the
submission format; suggestions are welcome through the
[contact address](../README.md#contact).

## Example

An illustrative description of one simulated case:

```yaml
simulator: {name: "<solver>", version: "<version>"}
physics: "Incompressible Newtonian flow, rigid wall"
anatomy: {id: "ANAT-0007", source: "Segmented from contrast CT", shared_with: "3 other simulators"}
conventions: {units: "mm, s, mmHg", coordinates: "RAS"}
conditions: {inlet: "Measured flow waveform", outlets: "Three-element Windkessel"}
mesh: {type: "tetrahedral", elements: 1200000}
time: {step_s: 0.0005, output_every_s: 0.02, cycles_simulated: 5, cycle_supplied: 5}
quality: {mesh_convergence: "Outlet pressure on three meshes, see report.pdf"}
observations: "Phase-contrast MRI at two planes, not used as input"
```
