Quick pointers for auditing the `ghc-bench` Live ISO image.

# Sources

The ISO image is based on [`archiso`](https://wiki.archlinux.org/title/Archiso).

- source diff vs official Arch Linux ISO image: https://github.com/sol/ghc-bench/compare/c6a2c56b4d35c58cd158423ee9bb0dbde9e9b00a...iso-image

# Build definition

The ISO image is built via a GitHub Actions workflow.

- workflow definition: https://github.com/sol/ghc-bench/blob/iso-image/.github/workflows/mkarchiso.yml

# Build output

- latest successful runs: https://github.com/sol/ghc-bench/actions/workflows/mkarchiso.yml?query=is%3Asuccess

- verify: `sha256sum ghc-bench-live-latest-x86_64.iso` matches the calculated hash in the workflow logs

# Trust model

- Sources, build steps, and logs are inspectable
- Artifacts are verifiable via `sha256sum`
- Remaining trust: GitHub Actions runner environment

If that’s not acceptable, build from source.
