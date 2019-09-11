Pull requests that are structural are ones that, say, rename or move a directory, or add a new directory that does not yet interact with the rest of the model. By all accounts they _should_ be zero-diff, but this should not be assumed. For example, CMake can often have side-effects if changes to things like build flags are not done properly (i.e., some CMake changes can be public and affect its dependencies).

Thus, structural changes must still obey the [zero diff testing](https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/Zero-diff-changes) paradigm of GEOS.

Examples of structural changes:
* Moved a directory
* Added new directory or external
* ...