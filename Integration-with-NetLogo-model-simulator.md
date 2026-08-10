This page presents the integration of MultiVeStA with [NetLogo](https://www.netlogo.org/), a very popular framework for the modeling and analysis of agent-based models (aka multi-agent systems).
- This integration has been presented in the following scientific publication: Statistical Model Checking of NetLogo Models. Marco Pangallo, Daniele Giachini, Andrea Vandin.

The tool-chain can be tested by downloading the archive available in [this permanent archive on Zenodo](https://doi.org/10.5281/zenodo.21878754)
- This archive contains replicability material for the paper.

The archive contains
- `notesOnHowToRun.txt`
   - Detailed instructions on how to run the different analyses supported. Please note, the toolchain shall be run from command line
- `MultiQuaTEx`
   - A folder containing 'queries' to be analyzed by MultiVeStA. Indeed, the user should specify properties of interest to be analyzed using MultiVeStA's query language
- `NetLogo`
   - NetLogo models used in the draft. 
   - A user could simply add new NetLogo models here. 
   - As of the time of writing this page, MultiVeStA has been integrated with NetLogo 6.3.0. This means that it supports NetLogo models saved with such a version of NetLogo. This is actually not a hard constraint. If interested in integrating MultiVeStA with more recent versions of NetLogo, just write to us (andrea.vandin@santannapisa.it)
- `mvNetLogo.jar`
   - An executable Java archive containing the actual toolchain MultiVeStA-NetLogo.
- executables:
  - `runWolfSheepGrass.sh` (simple test)
     - An executable bash file, for Mac o Linux, to perform simple analyses on the classic Wolf Sheep Grass model. 
       - This should work on both mac and linux machines
     - By running it from terminal, it will estimate the expected value of wolves/sheeps/grass in all time steps 0, 10, 20, ... 1000
     - A plot like the one below will be shown
  - `runWolfSheepGrass.bat`  (simple test)
     - Same as the .sh file, but for windows systems
  - `runMac.sh`
     - This sh file contains a number of commands to run different analyses. Decomment the one of interest removing the \# symbol
     - This file contains one command per _type_ of analysis in the draft, allowing to replicate directly a relevant part of the analyses in the draft. The user can replicate all experiments by updating the scripts with different parameterizations.
  - `License`
     - The license of MultiVeStA

# Plot for analysis on Wolves-Sheep-Grass
- Estimation of the expected values (we show only the confidence intervals centered on the estimations)
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/NetLogo/WSG/meansAndCIs.png" width="500" alt="The analyses results for the wolf-sheep-grass model">

- Number of simulations necessary to get 95% confidence intervals of width at most 10
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/NetLogo/WSG/samples.png" width="500" alt="The number of simulations necessary for the wolf-sheep-grass model">


# Plot for analysis on Anasazi
- Estimation of the expected values (we show only the confidence intervals centered on the estimations)
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/NetLogo/Anasazi/meansAndCIs.png" width="500" alt="The analyses results for the Anasazi model">

- Number of simulations necessary to get 95% confidence intervals of width at most 20 (for the blue ones) and 10 (for the red ones)
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/NetLogo/Anasazi/samples.png" width="500" alt="The number of simulations necessary for the anasazi model">


--- 

This project arises from a Bachelor project from 2022 at DTU Technical University of Denmark, supervised by Andrea Vandin and Marco Pangallo. 
The integration has then been re-performed and re-engineered leading to the current integration of MultiVeStA with [NetLogo](https://www.netlogo.org/). This led to a scientific paper on the integration of the two frameworks.