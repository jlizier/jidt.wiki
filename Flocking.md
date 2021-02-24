_Scripts to generate transfer entropy between pairs in flocks_

[Demos](Demos) > Flocking/Swarming scripts

## Flocking/swarming transfer entropy scripts

This demo, distributed at `demos/octave/FlockingAnalysis`, provides a set of scripts to compute (pairwise) transfer entropy between pairs of individuals in a swarm or flock. The analysis takes samples from pairs of individuals who are within a given radius of eachother at specific time steps (assuming that interactions only occur within such a radius). We assume that all individuals in the flock/swarm are homogeneous agents, and therefore bring all of the sample interactions into a single calculation, providing an average transfer entropy for a representative pair interaction. The scripts also compute local transfer entropies for every observed within-radius interaction within the data. Active information storage is also computed.

This method of computing transfer entropy for a flock/swarm is detailed in the following papers:
1. X.R. Wang et al., ["Measuring Information Storage and Transfer in Swarms"](http://lizier.me/joseph/publications/2011-Wang-MeasuringInfoStorageTransferInSwarms.pdf), in _Proc. Eleventh European Conference on the Synthesis and Simulation of Living Systems (ECAL 2011)_, Paris, 2011. Published in Advances in Artificial Life, ECAL 2011, by Massachusetts Institute of Technology, ISBN 978-0-262-29714-1, 2011, pp. 838-845 -- _then_
1. X.R. Wang et al., ["Quantifying and Tracing Information Cascades in Swarms"](http://dx.doi.org/10.1371/journal.pone.0040084), _PLoS ONE_, vol. 7, no. 7, e40084, 2012; doi: 10.1371/journal.pone.0040084 -- _then_
1. E. Crosato et al., ["Informative and misinformative interactions in a school of fish"](http://doi.org/10.1007/s11721-018-0157-x), _Swarm Intelligence_, vol. 12, no. 4, pp.283-305, 2018; doi:10.1007/s11721-018-0157-x (or preprint [arXiv:1705.01213](https://arvix.org/1705.01213)) -- _which is the final definitive version_

We have used this method, and in particular these scripts, to analyse tracking data from fish in the following papers (and more):
* A. Ward et al., ["Cohesion, order and information flow in the collective motion of mixed-species shoals"](https://doi.org/10.1098/rsos.181132), _Royal Society Open Science_, vol. 5, no. 12, 181473, 2018; doi:10.1098/rsos.181132.
* M. Kent et al., ["Speed-mediated properties of schooling"](https://doi.org/10.1098/rsos.181482), _Royal Society Open Science_, vol. 6, no. 2, 181482, 2019. doi:10.1098/rsos.181482
* M.J. Hansen et al., ["The effect of predation risk on group positioning behaviour and information flow during repeated collective decisions"](https://doi.org/10.1016/j.anbehav.2021.01.005), _Animal Behaviour_, in press, 2021; doi:10.1016/j.anbehav.2021.01.005 -- _contains some more technical details than the others in this list_.

### Background

Swarm/flocking data has many differences to regular multivariate time series, and it doesn't make a lot of sense to treat them as a standard time series. These issues include:
* Each individual may only be tracked for a short period out of the total tracking time series. This leads to missing data if you try to compute transfer entropy between time series for any two individuals.
* You could select shorter parts of the time series when pairs of individuals are in frame, although they are usually only within interaction range for a few frames out of the whole time they are together in view. When they are far apart, it doesn't make sense to examine a potential interaction.
* You could select shorter time series when pairs are both in frame and within interaction range. But you'll be left with very little data for each pair.
* The relevant information for an interaction between two individuals in a flock/swarm is not directly in their absolute position/velocity (which is the raw tracking data we usually have). Instead, the relevant information sits in other derived variables -- i.e. relative headings, relative distances, etc. Think of how one individual in the swarm updates it's heading/speed in a 3-zone model -- it uses relative headings and velocities of its near neighbours, not their absolute headings / velocities. 

Our approach, as detailed in the papers above:
1. Extracts sample observations of source-target interactions from all observed pairs with a given range in the tracking view at each timestep, extracting the relative headings / velocities and heading updates (as detailed above). This pulls the relevant variables for examining how relative information from the source adds predictive information about the target individual's state update.
1. Uses all of those sample observations -- across all sampled source-target interactions -- to make a single information-theoretic calculation of transfer entropy. This assumes that all individuals are behaving in a homogeneous fashion when presented with a relative  source individual, allowing us to hone in on the relevant information and combine across all pairs to increase statistical power (i.e. avoid the issue of having too few time samples for any pair).

This approach is used to return an average transfer entropy across all sample source-target interactions in the data set, and also a local transfer entropy for each of these samples.

### Step 1 -- obtain some data

We will do this using the [NetLogo](https://ccl.northwestern.edu/netlogo/) script contained in the folder `demos/octave/FlockingAnalysis/NetLogoExample`. This is just an example to generate some data -- you can use your own data from other sources; see info on how to change how this is loaded in step 2 below.

Start NetLogo (it works in NetLogo v6, may need some minor tweaks for NetLogo v5 - I can point you to those if required), and click the go continuous button. This will write files positionsx.txt, positionsy.txt and headings.txt, with data for every member of the flock (each row is one time step, each column is for one individual in the flock - read the NetLogo code to see more details on the format). It will stop appending to these files after 4000 time steps, so you can stop the simulation after that (That will be an awful lot of data anyway, you don't need it to run that long). The data might be of better quality if we have multiple shorter runs (from different initial conditions). To do that, you can stop the simulation after say 300 time steps, then rename those files to e.g. positions1x.txt, positions1y.txt and headings1.txt, then setup the simulation and click go again to generation new data files. Keep looping on stopping the simulation and moving the files until you have say 5 repeat runs of 300 time steps each. Again, this is still a lot of data. To see if you have it working, try just one file with say 50 time steps.

### Step 2 -- run the transfer entropy analysis


In Matlab or Octave, run all of the following from the subfolder NetLogoExample. These types of analysis should always be run from where the loadProperties.m file for the particular experiment is located. That file contains all of the parameter settings your analysis needs - you shouldn't need to tweak any of the code at this point in your project. (Ideally the data will be in the same location, but if not that can be set in the loadProperties.m file.). Have a look through the loadProperties.m file to see what parameters you can change -- all of those are documented in some way.

0. At the Matlab prompt, manually add the location of the analysis scripts (which are at demos/octave/FlockingAnalysis) using addPath, e.g. the scripts should still be in the folder above:
   addpath('..');

1. Check the properties are all ok in the loadProperties.m file for this experiment.
For you, probably the most important when you change to running your own analysis later on will be how the data files are named, e.g., if you have several data files here instead of just one, you will need to change the properties.files line to be, e.g.:
properties.files = {'positions1%s.txt', 'positions2%s.txt', 'positions3%s.txt', 'positions4%s.txt', 'positions5%s.txt'};
And also, you can point the workflow to an arbitrary file loading function, so that you can use whatever input data format you want -- the loading scripts all need to return the loaded data in a common format (see the example loaders for what that return format is, and what input formats are currently supported)

2. Load in the properties for this experiment by running the loadProperties.m file. You will need to rerun this whenever you change any parameters so that they take effect.
   loadProperties

3. Calculate the information theoretic quantities and save them to the results file named in loadProperties:
   runAnalysis(properties)
This will finish by printing out an average transfer entropy across all interacting pairs.

4. Read the results from the file and plot the local TEs against relative source-target position:
   plotLocalTEs()
That plotting file makes a visualisation of the average transfer entropy with respect to relative position of the source to a target. That's a different type of visualisation to those in our paper with the Theraulaz group (lead author Crosato). You should be able to follow how that plot file is reading the local transfer entropies from the results file though if you want to make any other type of visualisation, such as videos of local TE like our PLOS One paper 2012.