# Breast tumour hypoxia model in CompuCell3D

A 2D cellular Potts model of how low oxygen changes the state of breast tumour cells. Oxygen diffuses in from the edges, cells use it up, and each cell's type depends on the oxygen around it.

| Oxygen field | Cell types |
|---|---|
| ![Oxygen is lowest in the middle of the tumour](Images/oxygen_field.png) | ![Cells coloured by type](Images/cell_types.png) |

The images are from a simulation of about 1.5 days.

## Rules

Each step reads the oxygen level at the cell's centre.

| Oxygen (mmHg) | What happens |
|---|---|
| Under 5 | The cell becomes necrotic and stops dividing |
| 5 to 6 | GFP+ (hypoxic), no new proliferation signal |
| 6 to 10 | Half the time GFP+ and able to turn Ki67+, otherwise the `Hypoxia` type |
| 10 and over | DsRed+ (normal oxygen), able to turn Ki67+ |

Ki67+ cells divide at a fixed rate. DsRed+, GFP+ and `Hypoxia` cells move by chemotaxis, with a larger strength for GFP+ cells.

The run starts with a disc of DsRed+ cells, 250 µm in radius, in a 3 × 3 mm field with 45.94 mmHg oxygen.

## Run it

1. Install [CompuCell3D](https://compucell3d.org) 4.4 or later.
2. Open `BC_Hypoxia.cc3d` in the CompuCell3D player and press run.

The time step is very small to keep diffusion stable, so a full run (78 million steps, 5.4 days of model time) is slow.

## Limitations

- The DsRed and GFP protein amounts are not modelled yet. Their rates are defined but not used.
- Cell type is set again at every step, so hypoxic cells can turn back to DsRed+. A lasting memory of hypoxia is not modelled.
- Persistence time and migration bias are defined but not used.
- There is no contact energy between cells, so cells do not adhere to each other.
- Results have not been compared with experiments.

## Files

- `Simulation/BC_Hypoxia.xml`: domain, oxygen diffusion, chemotaxis and starting layout
- `Simulation/BC_HypoxiaSteppables.py`: oxygen thresholds, Ki67 switching and division
- `Simulation/BC_Hypoxia.py`: registers the steppables

## Authors

Supriya Bidanta and bue (see the commit history)
