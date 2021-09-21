Details of the analysis scripts under `N1280/analyse_data`

We use the [CPMIP](https://gmd.copernicus.org/articles/10/19/2017/) definitions of performance metrics. 

## performance_stats.py 

### Overview

Generates performance statistics for all the N1280 suites we have data for. 

### Inputs

* `../files/suite_info_N1280.csv` : Summary information on the runs to process
* `../files/processed/` : CSV file with information on each of the UM atmos tasks run by the suite. This includes submission time, start time, run time etc. 

### Outputs 

* `../files/suite_perf_N1280.csv` : Performance metrics for each suite, plus some of the run information from the suite info file. 

  * **Mean run time (h)** : averaged over all cycles 
  * **Mean queue time (h)**
  * **Run time (days) / SY**
  * **Queue time (days) / SY**
  * **Run + queue time (days) / SY** : An ideal time per SY, discounting any slow down due to machine, model or workflow. 
  * **SYPD** : Simulated Years Per Day, a key metric for model speed. 
  * **ASYPD inc down** : Actual Simulated Years Per Day, a measure of workflow speed. How fast we are actually getting model output per SY. Measured from the time the first task is submitted until last output file is archived. This is the CPMIP definition. 
  * **ASYPD inc wait** : An ideal workflow speed. How fast the simulation could run just based on the model speed, and HPC queue time, assuming all other tasks running in parallel and no downtime. 
  * **Cores used** : The number of parallel tasks used by the model, assuming 1 core per task. So the MPI processes times OpenMP threads. 
  * **Cores allocated** : The number of cores charged to the model. On the HPC systems used here, we pay for exclusive use of a full nod, so this is the number of nodes times cores per node. If we are running underpopulated this will differ to the cores used. We use this number to calculated the cost metrics, because we are charged for a full node. 
  * **CHSY** : Core Hours per Simulated Year
  * **NHSY** : Node Hours per Simulated Year 

### Procedure

The metrics are calculated based on averaging over all tasks listed in the csv log files. In some cases we do not have data for every completed cycle. For run time statistics, we exclude any failed tasks, since these may not have run a full cycle. For queue time, we do include failed tasks. We determine failed tasks by ignoring all except the last job per cycle. In the case of one of the Archer2 suites (`u-cf432_1`), we have some jobs that go past the last cycle listed in the suite information file, so these are also filtered out for run time. This job changed the number of nodes mid-way through which is why we split it up. 

Ignoring failed jobs, however, does not give a true account of the cost for the simulation. For the XCS suites, the failed jobs were already filtered out in the inital processing script and we no longer have the raw cylc files. For Archer and Archer2 suites we look at the costs with and without failed jobs in `archer_archer2_costs.py`. 

The code also reads in additional data from the Archer SAFE logs, and XCS PBS epilogues. This includes information like memory and energy usage, and file I/O, but we don't use this data here. There is probably a way to get this data from Archer2 slurm logs too. 

## archer_archer2_costs.py

### Overview 

Calculates the costs for the Archer and Archer2 runs, including and excluding failed cycles. For these runs failures are due to machine issues and model instabilities. Looking at the costs with and without failures, shows the inefficiencies inherent to running an unstable configuration. 

We could potentially work out which failures were machine or other issues, and which were model instabilties. But this might need to be done at least semi-manually. 

### Inputs 

* `../files/suite_info_N1280.csv` : Summary information on the runs to process
* `../files/processed/` : CSV file with information on each of the UM atmos tasks run by the suite. 

### Outputs 

* `../files/suite_perf_N1280_Archer_Archer2.csv` : Cost metrics, including and excluding failed tasks, for each run. 

  * **Failed jobs** : The total number of failed jobs for the whole run.  
  * **CHSY** : Core Hours per Simulated Year, for the whole run including failures.
  * **CHSY exc fail** : 
  * **NHSY** : Node Hours per Simulated Year, including failures. This should relate directly to CHSY by dividing by the number of cores per node.  
  * **NHSY exc fail** :  
  * **MAU/SY** : Cost in terms of Archer allocation units MAUs. 
  * **MAU/SY exc fail** 
  * **CU/SY** : Cost in terms of Archer2 allocation units CUs. 
  * **CU/SY exc fail** : 

### Procedure 

We work out which tasks succeeded based on method described [[above|Analysis-scripts#procedure]], and then calculate metrics using either the full set of tasks, or just the succeeded ones. We have a full set of logs for the Archer and Archer2 runs, plus all the raw cylc files, so these costs can be considered accurate. 

The costs in terms of Archer and Archer2 allocation units are calculated using the published rates
* For [[Archer|https://www.archer.ac.uk/access/au-calculator/]] this is 0.36 kAU per node hour. 
* For [[Archer2|https://www.archer2.ac.uk/support-access/cu-calc.html]] it is 1 CU per node hour. 
For Archer suites, we calculate the MAU cost first, then convert to CUs; and for Archer2 suites we do the converse and calculate CUs then convert to MAUs. The conversion is done using the [[rate|https://www.archer2.ac.uk/support-access/onboarding-data-migration]] 1.5156 kAU to 1 CU. 

## runtime_variability.py

### Overview 



### Inputs 



### Outputs 



### Procedure 



## queue_variability.py

### Overview 



### Inputs 



### Outputs 



### Procedure 


