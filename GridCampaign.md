# Instructions on production of PEC files

This page explains how to run the single-top package over Grid and perform necessary post-processing of produced results. Instructions are adapted for _2012Bravo_ campaign.


## Prerequisites

1. Obtain and install a Grid certificate as explained [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid).
1. Study [CRAB tutorial](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCRABTutorial).
1. Make sure you are satisfied with the way your life goes.


## Software setup

1. Install CMSSW and single-top package as explained in [this page](InstallSoftware).
1. Make sure to set up the CMSSW environment with commands `cmsenv` or ``eval `scramv1 runtime -sh` `` from within `$CMSSW_BASE/src/`.
1. Setup the LCG and CRAB environment, unless already done:
```bash
source /afs/cern.ch/cms/LCG/LCG-2/UI/cms_ui_env.(c)sh
source /afs/cern.ch/cms/ccs/wm/scripts/Crab/crab.(c)sh
```


## Creating and submitting jobs

1. Make sure a significant amount of storage (O(15) GiB or more) is available to you.
1. Create CRAB configurations, unless already done. Number of events or luminosity blocks per one job should be chosen such that the job runs for about two hours. In the current configuration it corresponds to about 10k events or about 10 luminosity blocks per job.
1. Usually a task is configured for `multicrab`. Jobs within such task can be created with a command
```bash
multicrab -create
```
Note that the scheduler cannot handle more than 5k jobs in one task, and CRAB will refuse to create that many jobs.
1. The above command will create a dedicated subdirectory for each task described in the configuration file. Submit jobs in each task:
```bash
crab -c $TaskName -submit
```
However, CRAB will not submit more than 500 jobs in one time. Therefore, you might need to execute the command below several times.
```bash
crab -c $TaskName -submit 500
```
It might be worth submitting in a loop:
```bash
for i in {1..$NumBlocks}
do
  crab -c $TaskName -submit 500
done
```


## Babysitting jobs

1. From time to time check the status of a task with a command
```bash
crab -c $TaskName -status
```
1. Results of terminated (completed) jobs can be retrieved with
```bash
crab -c $TaskName -get
```
1. If some jobs were aborted or failed, but the reported error code suggests a problem at server side, they should be resubmitted:
```bash
crab -c $TaskName -resubmit $ListOfJobs
```
1. Keep in mind that checking status of a task frequently does not make it complete faster.


## Finalising a task

1. When a task is completed, make sure it really is. All jobs must have an exit code 0 and must have been retrieved (running `crab -get` just in case is not a bad idea).
1. Prepare a report on the task:
```bash
crab -c $TaskName -report > $TaskName/report.txt
```
1. Navigate into `$TaskName/res/` directory and run `checkCrabRes.py` script in there (the script is a part of the single-top package and can be found in the [`scripts/`](https://github.com/andrey-popov/single-top/blob/master/scripts/) directory).
```bash
cd $TaskName/res
checkCrabRes.py
```
Note that the script requires `python 2.7`, and you might need to set an appropriate environment in a dedicated copy of terminal (CMSSW uses an older python, and you do not want to alter its environment):
```bash
export PATH=/afs/cern.ch/sw/lcg/external/Python/2.7.3/x86_64-slc5-gcc47-opt/bin/:$PATH
```
Inspect the output of the script and make sure that:
    1. All jobs are reported as `Ok`.
    1. The total number of jobs matches their actual number (can be found in `../report.txt`, for example).
    1. The number of processed events equals the number of events in file `../report.txt`.

   If a problem is spotted at this step, affected jobs should be resubmitted and the report file should be removed.
1. If everything is fine, merge the ROOT files produced by all jobs. In order to do it, run script `mergeCrabRes.py` (located in the same directory `scripts/`). It will write names of produced merged files and the total number of events they contain. Make sure that this number equals the number of passed events reported by `checkCrabRes.py`.
1. Move merged files into directory `$TaskName/`, i.e. one level up from your current location.
1. Pack log files into archives:
```bash
tar -czf CMSSW.tar.gz CMSSW_*; tar -czf crab_fjr.tar.gz crab_fjr_*
```
The current directory contains several JSON files. Move them as well as the archives into directory `$TaskName/`.
1. Navigate up to directory `$TaskName/` and verify that it contains the following files:
    1. `report.txt`,
    1. `CMSSW.tar.gz` and `crab_fjr.tar.gz`,
    1. `lumiSummary.json` and possibly other JSON files,
    1. one or more merged ROOT files.

    If it is the case, remove directories within `$TaskName/` as they are no longer needed:
```bash
rm -r job log res share
```
1. You will be hosting the merged ROOT files permanently, unless you were told the opposite. Move these files to an appropriate public location on AFS. Notify me (Andrey) that the task is completed and send me paths to the ROOT files and the `$TaskName/` directory. I will copy the report file, the archives, and the JSON files from there and will let you know that the directory can be deleted completely. I will not copy the ROOT files but create a soft link to them only.


***

**May the computing gods be with you!**