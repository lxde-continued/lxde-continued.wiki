The new versioning scheme is: `X.Y.Z.R`.

Where:

* `X` is incremented on major changes. It is decided more on subjective reasons than formal ones.
* `Y` is incremented for feature branches. New features are added, API extended etc.
* `Z` is incremented for bug-fix branches.
* `R` is used in 2 ways:
  * First, `R` can be `a1`, `a2`, `a3`..., `b1`, `b2`, `b3`... which means alpha and beta pre-releases for a branch being developed.
  * Second, `R` can be `r1`, `r2`, `r3`... In that case it means a stable release of the branch. The number after `r` is incremented if it is necessary to make changes that affect the build process. All `r1`, `r2`, `r3`... releases share the same sources code for actual application logic and differ only in code that provides build facilities.

If you run a release version of a package, you always get a `r-something` marker in the version label. If the version looks like `X.Y.Z`, not `X.Y.Z.R`, it means either the code is built directly from git, or it is an older release made before the new scheme was introduced.