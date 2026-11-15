These libraries intend to build drop-in library replacements for Mac OS X Server 1.2v3 (PPC) and Rhapsody OS (Intel), Mac OS X 10.4 (PPC, Intel)

This is done through `#if defined(…)` statements throughout the source code. 

This project defines several of these which you must use in your build command. 
- `-DDistributionRhapsodyOS` 
- `-DDistributionRhapsodiOS`
- `-DDistributionOpenNext` (eqiv to DDistributionRhapsodiOS)
- `-DDistributionMacOSX` (not Mac OS X Server 1, but rather the Mac OS X 10 and macOS era)

These frameworks also expect `__MACH__` and `__WIN32__` and `__MACOS8__` to be defined for those platforms as there was at one point a version of the Rhapsody frameworks that worked on MacOS8/9. These are retained.
 
`DistributionRhapsodyOS`, `DistributionRhapsodiOS`, `DistributionOpenNext` and `DistributionMacOSX` are all `__MACH__`. 