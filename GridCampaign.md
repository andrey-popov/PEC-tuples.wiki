# Production of PEC files in Grid

This page provides instructions on how to produce PEC files from multiple datasets in Grid.


## Prerequisites

1. Obtain and install a Grid certificate as explained [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid).
1. Learn how to use [CRAB 3](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCrab). In particular, have a look at the [tutorial](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCRAB3Tutorial).


## Software setup

1. Create a CMSSW developer area and install package PEC-tuples and other required packages as explained in [this page](InstallSoftware).
1. Set up the CMSSW environment executing `cmsenv` from within `$CMSSW_BASE/src/`.
1. Set up the CRAB environment with
   ```sh
   . /cvmfs/cms.cern.ch/crab3/crab.sh
   ```


## Job submission

Analysis jobs use [`MiniAOD_cfg.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/python/MiniAOD_cfg.py) as the `cmsRun` configuration. It can be adjusted using a number of “pycfg” parameters, which are described in the source code. The target runtime for a single job should be about 8h, and `crab submit --dryrun` can helpful to find the optimal number of units (files, luminosity blocks, or events) per job, although its recommendations should not be trusted blindly.

In simple cases CRAB tasks can be submitted for each dataset individually. However, this requires creation of an independent CRAB configuration file (`crabConfig.py` or like) for each dataset, which is annoying when their number is large. As an alternative, script [`crabSubmit.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/scripts/crabSubmit.py) can be used to submit multiple tasks at once. It uses a single CRAB configuration file, which is customized for each task as prescribed by a separate JSON file. The script is executed as

```sh
crabSubmit.py samples.json
```

It looks for file `crabConfig.py` in the current directory and uses it as a template for all tasks. The JSON file must provide a list of entries, one per task, which overwrite fields of the template configuration. At the very minimum it should specify request names and input datasets, but any other field can also be overwritten. Check documentation for the script (in its source code or by executing `crabSubmit.py -h`) for details. An example JSON file might look like this:

```json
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

```sh
crab status -d $task_directory
```

If needed, status of all tasks in a directory can be checked with a command like

```sh
find -name "crab_*" -exec crab status -d {} \;
```

If some jobs in a task failed due to problems in the computing infrastructure, they can be resubmitted with

```sh
crab resubmit -d $task_directory
```

(this will only affect failed jobs).

It's worth keeping in mind that checking the status of a task frequently does not make it complete any faster.


## Finalizing a task

When a task if completed, produced PEC files and logs (if available) can be retrieved using

```sh
crab out -d $task_directory
find -name "crab_*" -exec crab out -d {} \;
```

Make sure that you have enough storage space before running this command. Number of processed events and luminosity masks can be obtained with a command like

```sh
crab report -d $task_directory | tee $task_directory/report.txt
```

All these commands can be executed for all tasks in the current directory with

```sh
find -name "crab_*" -exec crab out -d {} \;
find -name 'crab_*' -exec echo "Processing task {}" \; -exec sh -c "crab report -d {} > {}/report.txt" \;
```

Check the output very carefully to make sure that results of all tasks have been collected.

Afterwards outputs of individual jobs in the same task should be merged into one or more ROOT files. This should be done by executing script [`mergeCrabRes.py`](https://github.com/andrey-popov/PEC-tuples/blob/master/scripts/mergeCrabRes.py) within `$task_directory/results/`. Using the `hadd` utility from ROOT for this purpose is strongly discouraged because it does not deal well with large numbers of input files, and data can be lost without any warning message.

Make sure that `mergeCrabRes.py` did not report any errors and move merged PEC files, together with the luminosity masks (`$task_directory/results/*.json`, mostly needed for collision data) and report files, to the final storage location. It might also be useful to save CRAB and `cmsRun` logs in case a problem is discovered in future.

One can merge output ROOT files for all tasks in the current directory by running the following script:

```sh
#!/bin/bash
set -e

for task_name in `find ./ -maxdepth 1 -name "crab_*"`
do
    cd ${task_name}
    echo -e "\e[1;34mProcessing task ${task_name}\e[0m"

    if [ -e "DONE" ]
    then
        echo "  Skipping the task as already done"
    else
        cd results/

        mergeCrabRes.py -o merged/ -n 1
        mv -i merged/*.root ../

        find -name "*.json" -exec mv -i {} ../ \;
        cd ../

        touch DONE
    fi

    cd ../                                                                                                                                         echo ""                                                                                                                                    done
```

If it finishes without errors, all needed files from `$task_directory/results/` have been processed and moved to `$task_directory/`. Move them to the permanent storage.

After everything is done, don't forget to free your CRAB stageout area with `gfal-rm`.


## Luminosity and pileup profiles

Integrated luminosity is computed using the [BRIL work suite](https://cms-service-lumi.web.cern.ch/cms-service-lumi/brilwsdoc.html). Installation instructions are provided in the linked page; the software can only be used from `lxplus.cern.ch`. The integrated luminosity corresponding to mask `lumi.json` (as created by `crab report`) can be found with a command like

```sh
brilcalc lumi \
    --normtag /cvmfs/cms-bril.cern.ch/cms-lumi-pog/Normtags/normtag_PHYSICS.json \
    -i lumi.json -u /pb
```

To get the luminosity collected with a specific trigger, add the dedicated option, e.g. `--hltpath HLT_IsoMu24_v*`. In CMSSW several scripts to manipulate with luminosity masks are provided (`mergeJSON.py`, `filterJSON.py`, and others).

The pileup profile for luminosity mask `lumi.json` and (potentially prescaled) trigger `$trigger` is constructed as follows:

```sh
brilcalc lumi --byls -i lumi.json \
    --normtag /cvmfs/cms-bril.cern.ch/cms-lumi-pog/Normtags/normtag_PHYSICS.json \
    --hltpath $trigger -o lumi.csv
pileupReCalc_HLTpaths.py -i lumi.csv \
    --inputLumiJSON /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/PileUp/pileup_latest.txt \
    --runperiod Run2 -o pileup.json
pileupCalc.py -i lumi.json --inputLumiJSON pileup.json \
    --calcMode true --minBiasXsec 69200 --maxPileupBin 100 --numPileupBins 1000 \
    pileup_${trigger}.root
```

Produced file `pileup_${trigger}.root` will contain a single ROOT histogram with the pileup profile corresponding to the effective cross section of 69200 &mu;b. If the trigger was unprescaled, the first two commands can be omitted:

```sh
pileupCalc.py -i lumi.json \
    --inputLumiJSON /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/PileUp/pileup_latest.txt \
    --calcMode true --minBiasXsec 69200 --maxPileupBin 100 --numPileupBins 100 \
    pileup.root
```