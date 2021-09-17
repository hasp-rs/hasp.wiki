For every binary managed by `hasp`, a shim will be installed in `.hasp/bin`, similar to how `rustup` uses shims for `cargo`.

Version resolution will follow [the same rules as `rustup`](https://rust-lang.github.io/rustup/overrides.html). In descending order:
1. Command-line overrides
2. Environment overrides
3. Directory overrides
4. `Hasp.lock` and `Hasp.toml`
5. The default version selected.

`hasp show`, `hasp toolchain list` and `hasp which` will work like the corresponding `rustup` commands.

## Command-line overrides

TODO: Need to specify this -- not all commands will be designed to be ok with the first parameter being `+` -- can malfunction with e.g. filenames starting with `+`.

## Environment overrides

TODO

## Directory overrides

TODO: state will be stored in `.hasp/settings.toml`.

## Hasp.toml and Hasp.lock

See [[Hasp.toml and Hasp.lock]] for more.

## Default version

TODO: probably have no version by default, but let people activate some version