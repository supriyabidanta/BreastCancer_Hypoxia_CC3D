# Breast tumour hypoxia model in CompuCell3D

A 2D cellular Potts model of how low oxygen changes the state of breast tumour cells. Oxygen diffuses in from the edges, cells use it up, and each cell's type depends on the oxygen around it.

| Oxygen field | Cell types |
|---|---|
| ![Oxygen is lowest in the middle of the tumour](Images/oxygen_field.png) | ![Cells coloured by type](Images/cell_types.png) |

The images are from a simulation of about 1.5 days, made before the fixes listed below. They need to be made again with the current model.

## Rules

Each step reads the oxygen level at the cell's centre.

| Oxygen (mmHg) | What happens |
|---|---|
| Under 5 | The cell becomes necrotic. It stops moving and dividing, and does not recover |
| 5 to 6 | GFP+ (hypoxic), no new proliferation signal |
| 6 to 10 | On entering this range, half the cells switch to the `Hypoxia` type for good. The others are GFP+ and able to turn Ki67+ |
| 10 and over | DsRed+ (normal oxygen), able to turn Ki67+ |

Ki67+ cells divide at a fixed rate, and both daughter cells start Ki67−. DsRed+, GFP+ and `Hypoxia` cells move by chemotaxis, with a larger strength for GFP+ cells.

The run starts with a disc of DsRed+ cells, 250 µm in radius, in a 3 × 3 mm field with 45.94 mmHg oxygen.

## Run it

1. Install [CompuCell3D](https://compucell3d.org) 4.4 or later.
2. Open `BC_Hypoxia.cc3d` in the CompuCell3D player and press run.

The time step is very small to keep diffusion stable, so a full run (78 million steps, 5.4 days of model time) is slow.

## What was fixed

Short runs on a small grid showed these problems in the first version:

- Oxygen did not enter from the edges, because the boundary was also marked as periodic. The whole field slowly ran out of oxygen.
- Cells stayed Ki67+ after dividing, so growth sped up without limit.
- Necrotic cells moved and could come back to life. Some runs crashed when that happened.
- The switch to the `Hypoxia` type was meant to be permanent but was drawn again at every step.
- Oxygen diffused twice as fast as intended (100,000 µm²/min is 2.5 px² per step at 2 µm per pixel, not 5).

The corrected model has only been checked in short runs. A full run has not been done yet.

## Limitations

- The DsRed and GFP protein amounts are not modelled yet. Their rates are defined but not used.
- GFP+ cells turn back to DsRed+ when oxygen rises. Only the `Hypoxia` type is permanent.
- Chemotaxis has almost no effect. Its strengths are cell speeds (about 0.00001 per step), which are tiny next to the model temperature of 10, so they need to be calibrated.
- The rate of turning Ki67+ does not depend on oxygen above 6 mmHg.
- Persistence time and migration bias are defined but not used.
- There is no contact energy between cells, so cells do not adhere to each other.
- Results have not been compared with experiments.

## Files

- `Simulation/BC_Hypoxia.xml`: domain, oxygen diffusion, chemotaxis and starting layout
- `Simulation/BC_HypoxiaSteppables.py`: oxygen thresholds, Ki67 switching and division
- `Simulation/BC_Hypoxia.py`: registers the steppables

## Authors

Supriya Bidanta and bue (see the commit history)
