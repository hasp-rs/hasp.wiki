`hasp` will expect binaries uploaded to `crates.io` to follow [semantic versioning](https://semver.org/), with the following special rules (keywords as defined by [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119)):

* The public API SHOULD consist of the command-line interface. What is exposed at the library level is not relevant to `hasp`.
  * The library interface SHOULD be kept as small as possible (possibly just one or two functions) to avoid downstream consumers depending on the details.
  * Since CLIs tend to change less often than libraries, breaking changes are expected to happen more rarely. In general, an append-only CLI model is RECOMMENDED.
  * Some crates may wish to continue with their existing versioning scheme: such crates, if they decide to recommend `hasp`, SHOULD suggest using version specifiers like `>=2.4`.
* Obsolete commands MAY be deprecated, following the same rules as semver (must require at least a minor version bump for non-0.x versions). Deprecated commands MUST NOT be removed in a minor or patch version.
* Experimental commands or options MAY be added, if gated behind a clearly-documented --experimental flag or environment variable. These commands will not be considered part of the public API. Developers MAY change experimental commands or options at will.