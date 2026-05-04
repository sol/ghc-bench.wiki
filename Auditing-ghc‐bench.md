- Use `--dry-run` to see what exact actions `ghc-bench` will perform ([latest dump](https://github.com/sol/ghc-bench/blob/main/test/dry-run)).
- Look at [`src/SystemInfo.hs`](https://github.com/sol/ghc-bench/tree/main/src/SystemInfo.hs#L109) to understand how system information discovery works (this is not included in `--dry-run`).
- Look at [`src/Benchmark`](https://github.com/sol/ghc-bench/tree/main/src/Benchmark) for benchmark recipes.
- Look at [`src/Benchmark/Type.hs`](https://github.com/sol/ghc-bench/tree/main/src/Benchmark/Type.hs) to understand what benchmark recipes can and cannot do.
- [search for`Command.`](https://github.com/search?q=repo%3Asol%2Fghc-bench+%22Command.%22&type=code) to see all places that call external commands.
  Also convince yourself that:
  - `Command` is only ever imported qualified
  - `Command` is the only module that imports `System.Process`