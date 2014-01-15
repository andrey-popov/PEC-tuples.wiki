```bash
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

# Download and unpack a package to communicate with luminosity database
mkdir -p RecoLuminosity
curl https://codeload.github.com/cms-sw/RecoLuminosity-LumiDB/tar.gz/V04-02-10  | tar -xz -C RecoLuminosity
mv RecoLuminosity/RecoLuminosity-LumiDB-* RecoLuminosity/LumiDB

# Download and unpack single-top package to create PEC files
mkdir -p UserCode
curl https://codeload.github.com/andrey-popov/single-top/tar.gz/53X.02.02 | tar -xz -C UserCode
mv UserCode/single-top-* UserCode/SingleTop

# Compile everything
scram b -j 10
```