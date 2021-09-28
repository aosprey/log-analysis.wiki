Details of the scripts under `scripts/pe_output/`

These operate on a pe_output file from the UM. 

## get_timestep_times ## 

**Inputs**

* pe_output file

**Outputs** 

* `timestep_times.txt`: A list of the time taken for each timestep. 

**Notes** 

The timestep file can be plotted with gnuplot using `plot_times`. 

## plot_times ##

For a quick view of the data, this plots `timestep_times.txt`.  

Run with gnuplot as: 
`gnuplot
load "plot_times"`

## timing_info ## 

**Inputs**

* pe_output file from UM 
* long timestep : Timestep approximately an hour in which is longer than the others (see notes). 
* number of timesteps in file

**Outputs** 

* `timestep_times.txt` : File with list of times for each timestep in run. 
* Report to stdout with the following: 
  * startup time (s)
  * shutdown time (s)
  * mean, median, min and max time per timestep (s) 

**Notes**

The startup time is taken from the time up to the end of the first timestep. The shutdown time includes the time for the final timestep until the end of the run. The remaining timesteps are then taken and some statistics reported. 

It is useful to split up the runtime in this way, to provide insight into where costs differ between configurations or variability in runs. Also, a simple model can be used to predict the time for a long run: `startup time + shutdown time + mean time/ts * num timesteps`. 

To get the number of timesteps in the run, and to determine the long timestep, you can run `get_timestep_times` which just lists the timestep. 

For some of the N1280 test configurations there is a timestep about 1 hour into the run which takes consistentely longer than the others. It is not in all of the runs, and it is not clear what causes this, but it does not occur elsewhere in the run, so we add it to the startup costs. For short timing runs, it is especially important to isolate this from the mean timestep time for an accurate prediction of long run costs. 



