# Changelog

## 1.2.0 (2026-07-31)

- The default Tailwind CSS version is now v4.3.3 (was v4.1.18).
- Binaries are cached per Tailwind version, in `~/.m2/tailwindcss/<version>/`. Changing `tailwind.version` now downloads the right binary instead of reusing the old one.
- Turning minification off no longer passes an empty argument to the Tailwind CLI.

## 1.1.0 (2026-02-06)

- New `tailwind:init` goal that creates `input.css`.
- `tailwind:compile` tells you to run `tailwind:init` when the input file is missing.

## 1.0.0 (2026-02-05)

- First release, with the `compile`, `watch` and `download` goals.
