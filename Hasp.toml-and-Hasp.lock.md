Repositories may wish to specify particular versions of tools managed by `hasp`. `hasp` will provide `Hasp.toml` and `Hasp.lock` files, akin to `Cargo.toml` and `Cargo.lock`.

## `Hasp.toml`

```toml
# format is similar to Rust
[binary-dependencies]
cargo-x = "0.4"
# will cause ripgrep to be built with `pcre2`
ripgrep = { version = "13", features = ["pcre2"] }

# This also supports `cfg()` syntax through target-spec
[target.x86_64-unknown-linux-gnu.binary-dependencies]
linux-tool = "0.1"
```

The `version` field uses semantic versioning, with behavior similar to Cargo. For more, see [[Semantic versioning for binaries]]. Specifiers like `version = "*"` or `version = ">=13"` may be used.

In the future, `hasp` may also add support for optional dependencies.

```toml
[binary-dependencies]
bat = { version = ">=0.18.3", optional = true }
ripgrep = { version = "13", optional = true }

# Format is similar to Cargo.toml's [features], except this is called [profiles] because it is stateful.
# (The state will be maintained in `.hasp/settings.toml`, similar to rustup.)

[binary-profiles]
# The `dep:` syntax from Cargo's namespaced features is always required.
dev = ["dep:bat"]
dev-complete = ["dev", "dep:ripgrep"]

# TODO: also support binary dep features? ugh, maybe, will figure this one out later.
```

## `Hasp.lock`

Similar to `Cargo.lock`, this will contain resolved versions of `hasp` binaries.

```toml
version = 1

[[binary]]
name = "ripgrep"
version = "13.0.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
# checksum field contains a hash of the source crate, similar to cargo
checksum = "..."
# TODO: do we need to store features here?
```

`Hasp.lock` may be checked in or may be left floating -- downstream projects are free to make a case-by-case decision.

TODO: add support for unpinned versions? Some binaries may be pinned and others not, could use a `Hasp.unpinned.toml` file and a `pinned = false` option for this.