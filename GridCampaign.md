# Production of PEC files in Grid

This page provides instructions on how to produce PEC files from multiple datasets in Grid.


## Prerequisites

1. Obtain and install a Grid certificate as explained [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid).
1. Learn how to use [CRAB 3](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCrab). In particular, have a look at the [tutorial](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCRAB3Tutorial).
1. Make sure you are satisfied with the way your life goes.


## Software setup

1. Create a CMSSW developer area and install package PEC-tuples and other required packages as explained in [this page](InstallSoftware).
1. Set up the CMSSW environment executing `cmsenv` from within `$CMSSW_BASE/src/`.
1. Set up the CRAB environment with
```bash
source /cvmfs/cms.cern.ch/crab3/crab.sh
```


## Job submission

Analysis jobs need to use [`MiniAOD_cfg.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/python/MiniAOD_cfg.py) as the `cmsRun` configuration. It can be adjusted using a number of “pycfg” parameters, which are described in the source code. The target runtime for a single job should be about 8h, and `crab submit --dryrun` can helpful to find the optimal number of units (files, luminosity blocks, or events) per job, although its recommendations should not be trusted blindly.

In simple cases CRAB tasks can be submitted for each dataset individually. However, this requires creation of an independent CRAB configuration file (`crabConfig.py` or like) for each dataset, which is annoying when their number is large. As an alternative, script [`crabSubmit.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/scripts/crabSubmit.py) can be used to submit multiple tasks at once. It uses a single CRAB configuration file, which is customized for each task as prescribed by a separate JSON file. The script is executed as
```bash
crabSubmit.py samples.json
```
It looks for file `crabConfig.py` in the current directory and uses it as a template for all tasks. The JSON file must provide a list of entries, one per task, which overwrite fields of the template configuration. At the very minimum it should specify request names and input datasets, but any other field can also be overwritten. Check documentation for the script (in its source code or by executing `crabSubmit.py -h`) for details. An example JSON file might look like this:
```JSON
[
  {
    "name": "SingleMuon-Run2016B_320",
    "dataset": "/SingleMuon/Run2016B-PromptReco-v2/MINIAOD",
    "Data.unitsPerJob": 500,
    "params": ["channels=m"]
  },
  {
    "name": "SingleElectron-Run2016D_320",
    "dataset": "/SingleElectron/Run2016D-PromptReco-v2/MINIAOD",
    "params": ["channels=e"]
  }
]
```
Always check the output of the script carefully to make sure that no error occurred during submission.


## Babysitting

With CRAB 3, tasks need much less babysitting. Status of an individual task can be checked with
```bash
crab status -d $TaskDirectory
```
One might often want to check status of all tasks in a directory with a command like
```bash
for d in `find ./ -maxdepth 1 -name "crab_*"; do crab status -d; done`
```

If some jobs in a task failed due to problems in the computing infrastructure, they can be resubmitted with
```bash
crab resubmit -d $TaskDirectory
```
(this will only affect failed jobs).

It's worth keeping in mind that checking the status of a task frequently does not make it complete any faster.


## Finalizing a task

When a task if completed, produced PEC files and logs (if available) can be retrieved using
```bash
crab out -d $TaskDirectory
crab get -d $TaskDirectory
```
Make sure that you have enough storage space before running this command. Number of processed events and luminosity masks can be obtained with a command like
```bash
crab report -d $TaskDirectory | tee $TaskDirectory/report.txt
```
All these commands can be executed for all tasks in the current directory with
```bash
for d in `find ./ -maxdepth 1 -name "crab_*"`; do crab out -d $d; crab log -d $d; crab report -d $d | tee $d/report.txt; done
```
Check the output very carefully to make sure output of none job is missing.

Afterwards outputs of individual jobs in the same task should be merged into one or more ROOT files. This should be done by executing script [`mergeCrabRes.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/scripts/mergeCrabRes.py) within `$TaskDirectory/results/`. Using the `hadd` utility from ROOT for this purpose is strongly discouraged because it does not deal well with large numbers of input files, and data can be lost without any warning message.

Make sure that `mergeCrabRes.py` did not report any errors and move merged PEC files, together with the luminosity masks (`$TaskDirectory/results/*.json`, mostly needed for collision data) and report files, to the final storage location. It might also be useful to save CRAB and `cmsRun` logs in case a problem is discovered in future.

One can merge output ROOT files and repack logs for all tasks in the current directory by running the following script:
```bash
#!/bin/bash
set -e

for taskName in `find ./ -maxdepth 1 -name "crab_*"`
do
    cd ${taskName}/results/
    mergeCrabRes.py -o merged/
    mv -i merged/*.root ../
    for logFile in `find ./ -maxdepth 1 -name "*.log.tar.gz"`
    do
        tar -xzf $logFile
    done
    tar -czf ../logs.tar.gz *.log *.xml
    mv -i *.json ../
    cd ../..
done
```
If it finishes without errors, all needed files from `$TaskDirectory/results/` have been processed and moved to `$TaskDirectory/`. Then it is safe to remove `$TaskDirectory/inputs/` and `$TaskDirectory/results/` for all tasks.

After everything is done, don't forget to free your CRAB stageout area with `gfal-rm`.


***

May the computing gods be with you!