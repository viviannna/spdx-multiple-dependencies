# spdx-multiple-dependencies

Five direct npm dependencies, none of which have dependencies of their own:

| Package | License |
| --- | --- |
| `@types/lodash@4.14.202` | MIT |
| `caniuse-lite@1.0.30001600` | CC-BY-4.0 |
| `dayjs@1.11.10` | MIT |
| `lodash@4.17.21` | MIT |
| `ms@2.1.3` | MIT |

**Tests:** every dependency appears once with its own SPDX ID and a root `DEPENDS_ON` relationship, a non-MIT license comes through, and the scoped package gets a valid SPDX ID and an encoded purl (`pkg:npm/%40types/lodash@4.14.202`).
