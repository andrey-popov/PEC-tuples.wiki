# single-top package

**(This page is a draft.)**

The repository defines a subpackage for [CMSSW](https://github.com/cms-sw/cmssw) that performs event filtering and stores all objects needed for an analysis in a [ROOT](https://root.cern.ch) file in a very slim format with a disk space consumption below 1 KiB per event. It targets analyses in l+jets signatures but can probably used for other measurements as well.

The package applies corrections to stored objects when it is meaningful. All information related to same type of objects is aggregated in one place. Unlike the past behaviour, modern versions do not apply top projections or other approaches to eliminate a double counting between collections of objects of different type, and hence the cleaning must be performed by the user. This allows to vary criteria for the cleaning without redoing PEC files; another benefit is that same PEC files can serve several analyses or event selections with drastically different approaches to the cleaning (for instance, working with anti-isolated leptons is not a problem).

The package utilises the [miniAOD](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookMiniAOD) data tier, but in future support of AOD might be added.