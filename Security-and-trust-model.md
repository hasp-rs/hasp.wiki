Given a particular binary, how do we trust that it was built from the correct sources, and that it isn't malicious?

## Initial version

As part of publishing a binary crate to `crates.io`, `hasp` will:
* expect binaries to already have been built and available as artifacts
* expect that the CI job that builds the binaries will also upload zipped versions to (e.g.) GitHub Releases as artifacts
* add a file containing metadata:
  * the name of the file
  * the platforms it runs on (anything supported by [`target-spec`](https://docs.rs/target-spec/))
  * a hash of the file
  * where it can be downloaded from
  * the binaries it installs
* when downloading binaries, `hasp` will:
  * first, fetch the crate using `cargo`
  * look at the `hasp` metadata
  * if binary artifacts are available, download them from there
  * if binary artifacts are not available, download them from `cargo`

This prevents binaries from being replaced by a malicious actor later. This does *not* prevent the CI job from inserting malicious code during the initial build process.

TODO: how things should look like in the future.