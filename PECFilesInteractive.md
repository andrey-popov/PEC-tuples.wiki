# Reading PEC files interactively

It is possible to read PEC files in an interactive session of ROOT, just like with the [FWLite](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookFWLite).

In order to read PEC files, setup the CMSSW environment and open a ROOT session. Type in the following commands:
```C++
gSystem->Load("libFWCoreFWLite.so");
AutoLibraryLoader::enable();
gSystem->Load("libUserCodeSingleTop.so");
```
Now you can open a PEC file in a `TBrowser`. Note that not only can you read data members (which is possible even in plain ROOT, without the dictionaries loaded) but also execute methods of PEC objects.

If you also load headers for PEC classes (`#include "..."`), you can create create objects of these types and perform the lower-level reading with `TTree::SetBranchAddress` and `TTree::GetEntry`.