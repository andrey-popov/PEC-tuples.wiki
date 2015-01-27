# Versioning rules
This page describes the versioning scheme adopted for the package.


## Concept
A versioning is applied to document the progress in development of the package, splitting the continuous process into finite logically bound steps. The package is released therefore more often than it is necessarily required to update users. Instead, users are only expected to utilise selected releases that have been chosen for rare full-scale processing campaigns. The versioning is not intended to reflect the readiness for a processing campaign but only the internal logic of development.

Every normal release is supposed to be complete to a decent level. Pre-releases might be created to mark intermediate states of the package that should not be used in a campaign.

The package produces ROOT files, and an effort is put to minimise changes to their structure. The versioning system reflects its changes.

Development is assumed to be linear, i.e. at each moment only one recommended release can exist. It might change in the future if, for example, there will be a need to maintain separate versions of the package for Run I and Run II analyses.


## Versioning scheme
Versions of normal releases follow the pattern X.Y.Z, where the letters refer to major, minor, and patch versions respectively. The patch version is incriminated when a bug is fixed or a minor feature is introduced. The update must not introduce backward-incompatible changes to the structure of the output ROOT file, unless it was a serious problem in the structure what demanded the update. It is therefore expected that a code designed to work with files produced in release X.Y.Z will be able to read also files produced by releases X.Y.Z' with Z' > Z. At the same time a patch update can add new information to the files, without altering the structure of the old one.

If a backward-incompatible change is introduced into the structure of the output file or if it stays the same but the update in code is deemed important, the minor version is incremented. The major version is updated if the change to the package or the file structure is considered very significant.

An update in the minor version might be preceded by one or more pre-releases named like X.Y.0-preV. The output file structure might be changing significantly between the pre-releases. Users must not use them.


## Deprecated schemes
Until January 2015 releases were named following the pattern 53X.Y.Z. This is now deprecated because the change in the CMSSW release used does not necessarily imply a significant modification of the code of the package or the structure of the output file.
