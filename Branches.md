# Branches

Currently the package is supported for two series of CMSSW: `76X` and `80X`. Following branches are used:
 * `80X`: Developments specific to the `80X` series and not compatible with `76X`.
 * `76X`: Developments specific to the `76X` series, which will not be ported to `80X`. This branch is only expected to be updated rarely, mostly with bug fixes.
 * `master`: Common developments for the two releases. They are expected to be integrated regularly into both `76X` and `80X` branches.

Eventually, the `80X` branch will be merged into `master`, while `76X` will be kept until the corresponding version of CMSSW is used in CMS. Series `3.1.X` of the `PEC-tuples` package is reserved for `76X`, the first release for `80X` will be `3.2.0`.
