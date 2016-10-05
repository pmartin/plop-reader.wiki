To release a new version of the application, several steps are to be followed:

 * Ensure no critical issue remains opened, see [issues](https://github.com/pmartin/plop-reader/issues)
 * Update `PLOP_VERSION_STR` and `PLOP_VERSION_NUM` in [`src/defines.h`](https://github.com/pmartin/plop-reader/blob/master/src/defines.h) + commit
 * Build the app **in release mode and not debug** (see `Makefile`): `make clean && make`
 * Create a sub-directory named as the version in `docs/releases/` and add+commit the binary there
 * Create a new post in `docs/_posts/` to announce the new version, linking to the binary
 * Update the following pages on the site:
    * [`docs/features.md`](https://github.com/pmartin/plop-reader/blob/master/docs/features.md)
    * [`docs/install.md`](https://github.com/pmartin/plop-reader/blob/master/docs/install.md)
 * Tag the release: `git tag -a vX.Y.Z -m "Version X.Y.Z"` and `git push --tags`