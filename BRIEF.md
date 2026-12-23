# Project 2: organ segmentation to Geant4

Research only, not treatment planning.
(The bolus and its dose-prediction ML are project 1, in [project1-bolus](https://github.com/SabianMoraPanjaitan/project1-bolus).)

## Idea

DICOM viewer -> MONAI segments the organs -> clean up the organs -> Geant4 with a linac beam -> dose per organ.

## Problem

Exported organs can look bad (stair-steps from the voxels), so they need smoothing.

## Research question

Does smoothing the organs change the dose, or does it only look nicer?

## What we compare

0. Raw MONAI -> Geant4 (baseline)
1. Algorithm -> Geant4
2. Pretrained model -> Geant4
3. Pretrained model + algorithm -> Geant4

Correct answer to compare against: expert organ outlines on the same CT.

## Checks after smoothing (starting targets)

- Organ volume changes by less than about 1% (small organs may fail this)
- Surface stays within about 1 voxel (1.5 mm) of the original

## Data

Public chest CT, in DICOM, with expert organ outlines (RTSTRUCT or SEG). Start looking on TCIA.
Use pydicom to read the scanner: brand, model, KVP, kernel, slice thickness, pixel spacing.

## Geant4

- Geometry: the patient CT as voxels, cropped to the chest, kept at 1.5 mm (3 mm would hide the smoothing differences).
- Beam: linac photons, energy not decided yet.

| | Main | Pilot |
|---|---|---|
| Materials | From HU | One per organ |
| CTs | All of them | Just 1 |
| Geant4 runs | 1 per CT, then count the dose for each version | 5 (raw, 3 methods, expert) |
| Tells us | If smoothing changes the dose counted in each organ | If smoothing changes the dose itself |

- HU to density: use a published curve close to the scanner and KVP, and cite it. Not having the scanner's own curve is a limitation.
- Pilot: anything MONAI didn't label is soft tissue inside the body and air outside.

## To-do

- [ ] Research phase
  - [ ] Dataset
  - [ ] Smoothing algorithm
  - [ ] Pretrained model
  - [ ] HU to density curve
