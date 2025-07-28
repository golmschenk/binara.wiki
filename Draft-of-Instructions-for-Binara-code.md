The following is a draft, not all information may be correct:

To run binara:

./build/binara 220052771 6 1 0 0 0

where 220052771 is the TIC number

6 is sector

1 is run_id (1 if secular drift flag is set to false or 2 if secular drift flag is set to true, if period is drifting, set in init_data.py)

0 is gmag (0 if not used)

0 is color flag (0 if not used)

0 is secular drift flag (0 if not used)

It will look for data directory which needs the following components:

- a chains directory with the following output: chain_220052771_sector_6_OMP_1.dat which has the lowest likelihood at 100 steps / coldest chain 

- a lightcurves/folded_lightcurves directory with the folded lightcurve as input: 220052771_sector_6.txt where the top line states the number of lines and period

- a lightcurves/mcmc_lightcurves directory with the following output:

  220052771_sector_6_OMP_1.txt which has time, data, model flux best fit, input uncertainty 

  220052771_sector_6_gmag_OMP_1.txt which is the output if gmag is turned on

- a magnitudes directory with the following input: 220052771.txt which is the magnitude file which is used if gmag is set

- a pars directory with the following output: pars_220052771_sector_6_OMP_1.out which has the best fit parameters

- a py_initialize directory which has the following input: 220052771_sector_6_run_1.txt which is the output from init_data.py which sets the gaussian prior etc, and is a combined file with all info and is the main input, top number is number of iterations, sets mcmc parameters