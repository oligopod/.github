# Counterfactual analysis in R

[Oligopod home](https://oligopod.github.io/) · [Package guide](https://oligopod.github.io/ioverse/) · [Merger case studies](https://oligopod.github.io/ioverse/case-studies.html) · [Economic proofs](https://oligopod.github.io/ioverse/lean/)

<img align="right" width="310" src="https://raw.githubusercontent.com/oligopod/ioverse/main/assets/standard-oil.jpg" alt="Standard Oil as an octopus reaching across industries and government buildings">

**Oligopod** brings together seven R packages for counterfactual analysis in industrial organization. Together they form the **ioverse**.

Would entry offset a merger’s effect on prices? Who bears a tariff after two suppliers merge? How much does the answer depend on whether firms compete in prices or quantities?

Start with an observed market, change one assumption at a time, and compare prices, quantities, profits and consumer welfare with the original market or the previous scenario.

<br clear="right">

<sub>Illustration · Udo J. Keppler, <a href="https://www.loc.gov/item/2001695241/"><em>Next!</em></a>, Puck, 1904. Library of Congress.</sub>

[![Installation and examples](https://github.com/oligopod/ioverse/actions/workflows/ordinary-use.yml/badge.svg?branch=main)](https://github.com/oligopod/ioverse/actions/workflows/ordinary-use.yml)
[![Lean economic identities](https://github.com/oligopod/ioverse/actions/workflows/lean.yml/badge.svg?branch=main)](https://github.com/oligopod/ioverse/actions/workflows/lean.yml)
[Package builds](https://oligopod.r-universe.dev/builds) · [Published versions](https://oligopod.r-universe.dev/packages)

## Choose a package

| Package | Research question | Worked example |
| --- | --- | --- |
| [antitrust](https://oligopod.github.io/antitrust/) | How do entry, exit, repositioning or cost changes affect a horizontal merger? | [Compare market scenarios](https://oligopod.github.io/antitrust/articles/Workflow.html) |
| [coordination](https://oligopod.github.io/coordination/) | Does a merger make coordinated pricing easier to sustain? | [Price leadership and coordination](https://oligopod.github.io/coordination/articles/coordination.html) |
| [trade](https://oligopod.github.io/trade/) | How do tariffs, quotas and subsidies change prices and trade flows? | [Who pays a tariff?](https://oligopod.github.io/trade/articles/Reference.html) |
| [vertical](https://oligopod.github.io/vertical/) | How does a divestiture upstream or downstream change a merger’s effects? | [A linked supply chain](https://oligopod.github.io/vertical/articles/linked-supply-chain-merger.html) |
| [financial](https://oligopod.github.io/financial/) | How does pooling liquidity change firms’ exposure to default? | [Debt and default risk](https://oligopod.github.io/financial/articles/debt-default-merger.html) |
| [antitrustBayes](https://oligopod.github.io/antitrustBayes/) | How sensitive are merger predictions to uncertainty about demand and conduct? | [Simulate a bank merger](https://oligopod.github.io/antitrustBayes/articles/pnb-merger.html) |
| [competitiontoolbox](https://oligopod.github.io/competitiontoolbox/) | How can I explore a merger or trade policy interactively and reproduce it in R? | [From the app to R code](https://oligopod.github.io/competitiontoolbox/articles/gui-to-r-merger.html) |

**Try a combined analysis.** Fit a market in `antitrust`, then use `trade` to compare a tariff alone, a merger alone and both together. Comparing the combined outcome with the merger alone isolates the tariff’s effect after consolidation.

## Install the ioverse

For development versions, run the [shared installer](https://github.com/oligopod/ioverse/blob/main/tools/README.md) in a fresh R session. Preview the proposed changes before installing all seven packages.

```r
source("https://raw.githubusercontent.com/oligopod/ioverse/main/tools/install_ioverse.R")
ioverse_install_plan()
install_ioverse()
```

For prebuilt packages where available, see the [R-universe installation instructions](https://github.com/oligopod/ioverse#install-from-r-universe). Running Stan models also requires CmdStan and a C++ toolchain.

## How we check the models

[Cross-package tests](https://github.com/oligopod/ioverse/blob/main/ci/README.md) check that packages work together. We also vary the order of counterfactuals and check intermediate outcomes so a correct final price cannot hide a missed policy change.

[Lean proofs](https://github.com/oligopod/ioverse/blob/main/lean/README.md) verify selected economic identities in exact arithmetic. Numerical tests check their implementation in R. These proofs do not establish convergence of every equilibrium solver.
