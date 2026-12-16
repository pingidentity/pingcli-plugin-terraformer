### BUG FIXES

[e6c2353](https://github.com/pingidentity/pingcli-plugin-terraformer/commit/e6c2353) Fixed the Homebrew cask quarantine-removal hook targeting a nonexistent `pingcli-terraformer` file. The hook now targets the architecture-specific downloaded artifact name, allowing cask installation to complete on macOS ARM64 and Intel. [#179](https://github.com/pingidentity/pingcli-plugin-terraformer/pull/179)
