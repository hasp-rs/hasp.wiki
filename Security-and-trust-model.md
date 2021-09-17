Given a particular binary, how does the user trust that it was built from the correct sources, and that it isn't malicious?

## Initial version

As part of publishing a binary crate to `crates.io`, `hasp` will:
* expect that users will build binaries in CI, with `cargo build --release`, and upload them to (e.g.) GitHub releases (GH actions templates will be provided for this)
  * TODO: provide a `hasp build-release` command for this? need to handle different feature sets, etc
* in a separate job, download the artifacts, then create a `hasp` metadata file containing:
  * the name of the file
  * the platforms it runs on (will support both target triples and `cfg()` expressions, basically anything supported by [`target-spec`](https://docs.rs/target-spec/))
  * a hash of the file
  * where it can be downloaded from
  * the binaries it installs

* this `hasp` metadata file will be added to the binary crate that gets uploaded to `crates.io`.

When downloading binaries, `hasp` will:
* first, fetch the crate using `cargo`
* look at the `hasp` metadata
* if binary artifacts are available for the current platform, download them from there
* if binary artifacts are not available, build them from `cargo`

### Guarantees this provides
* Binaries cannot be replaced by a malicious actor after the crate is uploaded to `crates.io`.

### Guarantees this does not provide
* This does *not* prevent the CI job from inserting malicious code during the initial build process.

## `--build-locally`

A user may choose to not rely on cached artifacts and instead build them locally. An option `--build-locally` will be provided for that, with three values:
* `always`: always build locally
* `auto`: default behavior described above
* `never`: if a cached binary isn't available, fail

## Reporting vulnerabilities

TODO

## Future directions

In the future it would be cool to have a build queue that builds binaries after downloading them from crates.io. That is a *significant* amount of work to create and harden, so `hasp` is not going to try and do it for a while. Externalizing the costs of this onto crate authors seems reasonable for now -- `hasp` will provide templates and scripts to make it as easy as possible.