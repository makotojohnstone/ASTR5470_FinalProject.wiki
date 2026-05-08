The file **source.py** contains the source code. You can clone this GitHub repository and import the code as a python module. 

This Monte Carlo program works by creating an object of the class "SNe_pop" (i.e., supernova population). This class object will store the positions, diameters, and luminosities of each supernova or supernova remnant in the modeled population. The properties will be sampled from the empirical functions presented in [Varenius et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...623A.173V/abstract) but can also be manually defined according to user inputs. See the tutorial (**tutorial.ipynb**) available in the GitHub repository to see how to adjust these parameters.

For each simulated population, the program will place a circular aperture of a user-inputted radius throughout the modeled region and measure the full range of luminosities recovered by the aperture. The program then outputs three values: the set of luminosity measurements, the number of non-redundant measurements above a user inputted threshold, and the SNe pop class object. 

In principle, running the simulation should only require one function: `run_mc()`

The inputs are as follows:

`iterations` (int): the number of iterations to run the Monte Carlo simulation

`n_jobs` (int): the number of jobs to use for parallelization

`rate` (float): the supernova rate of the galaxy

`lumin_range` (float array): the luminosity range of the supernovae and supernova remnants in the galaxy

`criteria` (float): the program will "count" all measurements above this luminosity threshold 

`FOV`(int): the field of view of the model in parsecs

`dist` (string): 'exp' (exponential disk), 'gauss' (gaussian), or 'uniform' (uniform) distributions for the positions of the supernovae/supernova remnants

`scale_height_pc` (int): the scale height in parsecs, only required if using an exponential disk distribution (otherwise `NoneType`).

`step_pc` (int): the distance in parsecs between the centers of each circular aperture. 

`A` (float or int): the scaling factor for the luminosity-diameter relation (described in more detail in tutorial.ipynb; default = 40)

`alpha` (float or int): the power law index for the luminosity-diameter relation  (described in more detail in tutorial.ipynb; default = -4/9)

`beta` (float or int): the power law index for the luminosity function (described in more detail in tutorial.ipynb; default = -2.19) 

`visualize` (bool): if True, generates a .png image of the simulated population. We recommend `visualize=False` when multiple iterations are being run.

`savecsv` (Bool): if True, then a csv file will be written with number of non-redundant measurements above the user-inputted criteria for each iteration.