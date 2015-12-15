# Installation

First create a work area in a recent CMSSW release and check out additional subpackages if needed. Do this by executing script [cmssw.sh](https://github.com/andrey-popov/PEC-tuples/blob/master/cmssw.sh). Then check out the subpackage `PEC-tuples` and compile everything:

```bash
# (From $CMSSW_BASE/src)
mkdir Analysis
cd Analysis/
git clone git@github.com:andrey-popov/PEC-tuples.git PECTuples
cd ..
scram b -j 10
```

Download additional data files, which are not stored under the version control system:

```bash
# (From $CMSSW_BASE/src)
cd Analysis/PECTuples/data/
./download.sh
cd -
```
