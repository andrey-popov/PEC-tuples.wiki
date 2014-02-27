# Installation of CMSSW and single-top package

Normally, in a process of installation of CMSSW a release area is created and certain subpackages are checked out explicitly to update them to recommended versions. However, it is no longer possible to check out subpackages with the old `addpkg` command because CERN has switched off the CVS service. Despite the fact that an effort was made to read any CSV tag with the help of `git-cms-cvs-history import`, not all of relevant tags have been imported into the Git repository. Some packages can be checked out from the read-only instance of CVS (following [these instructions](http://cms-sw.github.io/cmssw/usercode-faq.html#how_do_i_checkout_a_file_from_the_readonly_cvs_repository)), but the `UserCode` area is not accessible.

I (Andrey) see no other feasible way to reproduce the CMSSW setup except for copying the source code from my working area. The code has been cleaned up and packed into an archive. It is expected to be equivalent to the result of execution of the [tags.sh](https://github.com/andrey-popov/single-top/blob/master/tags.sh) script if it were able to run.

In order to install the software, simply execute shell commands from the recipe below.

```bash
# Setup environment for access to CVS
export CVSROOT=:ext:`whoami`@lxplus.cern.ch:/afs/cern.ch/user/c/cvscmssw/public/CMSSW

# Create release area
scramv1 project CMSSW CMSSW_5_3_11
cd CMSSW_5_3_11/src
eval `scramv1 runtime -sh`

# Download and unpack required updated CMSSW packages
curl http://aapopov.web.cern.ch/aapopov/sources/cmssw-setup-53X.02.01.tar.gz | tar -xz

# Download large weight files for electron MVA ID
cd EgammaAnalysis/ElectronTools/data/
cat download.url | xargs wget 
cd -

# Check out jet pile-up ID package
cvs co -r V00-03-04 UserCode/CMG/CMGTools/External
mv UserCode/CMG/CMGTools .

# Hack the jet pile-up ID package a bit
sed -i 's/reader_ = new TMVA::Reader("!Color:!Silent");/reader_ = new TMVA::Reader("!Color:Silent");/1' \
CMGTools/External/src/PileupJetIdAlgo.cc

# Download and unpack a package to communicate with luminosity database
mkdir -p RecoLuminosity
curl https://codeload.github.com/cms-sw/RecoLuminosity-LumiDB/tar.gz/V04-02-10  | tar -xz -C RecoLuminosity
mv RecoLuminosity/RecoLuminosity-LumiDB-* RecoLuminosity/LumiDB

# Download and unpack single-top package to create PEC files
mkdir -p UserCode
curl https://codeload.github.com/andrey-popov/single-top/tar.gz/53X.02.05 | tar -xz -C UserCode
mv UserCode/single-top-* UserCode/SingleTop

# Compile everything
scram b -j 10
```