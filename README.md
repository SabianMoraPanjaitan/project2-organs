# project2-organs

Does smoothing AI-segmented organs change the radiation dose in Geant4, or does it only look nicer? This project segments organs from a CT, cleans them up in different ways, and compares the dose.

Research only, not for treatment planning.

**Status:** planning. The code here is still the Geant4 B1 example, set up as a starting point.

The full plan is in [BRIEF.md](BRIEF.md).

## Build and run

Needs Geant4 11.4 with visualization.

```bash
mkdir -p build && cd build
cmake ..
make -j4
./organs macros/run1.mac
```

## Credit

The starter code comes from the Geant4 basic example B1, copyright of the Geant4 Collaboration, under the [Geant4 Software License](http://cern.ch/geant4/license).
