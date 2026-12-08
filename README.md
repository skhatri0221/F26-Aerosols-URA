This repo contains the openFOAM files and data processing python files to run and process data for aerosol particles. 
Main focus is on modelling particle transport in a sampling line and studying the particle ramp up at the outlet.

Step Up:
This is where scripts for processing the simulation data for the particle step-up case is located. 

Silicone_tube_loss_scalar_transport:
This is the openfoam folder in which the CFD is ran. 

docs (RTD findings website):
A one-page summary of the residence-time distribution (RTD) and front-smearing study.
- Covers first-order (Euler) smearing, the second-order schemes, and the recommended setup: backward + SuperBee at
  Courant number 0.085, dt 5e-5 s, 962 x 1000 cells.
- Open docs/index.html in a browser, or the GitHub Pages site if it is enabled (Settings > Pages > main /docs).

Ready-to-run packages are in docs/downloads/. Each zip has its own README.
- ring_model_SuperBee_RTD_4p9mm_300mm.zip: the C ring model. `bash run.sh` takes about 2 min and needs gcc and awk.
- openfoam_SuperBee_RTD_4p9mm_300mm.zip: the OpenFOAM 9 case. `bash Allrun` takes about 1.7 h on 6 cores.

Website: https://skhatri0221.github.io/F26-Aerosols-URA/
