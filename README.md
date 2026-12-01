# bidama-kitei

kitei (既定): defaults — the registry of the rules by which blue picks a default from a fact it holds: per rule the facts it reads, the lever it pulls, the receipt that names it, the switch that turns it off, its state (shipped, folded, refused) and its locks; the table in docs/PERFORMANCE.md, `blue shift --defaults` and the switches the runtime reads are held to it

kitei (既定): a blue bidama: defaults — the registry of the rules by which blue picks a default from a fact it holds

## Use

In a project's Bluefile:

```
source("bidama-kitei", "github:pleme-io/bidama-kitei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kitei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kitei/kitei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kitei` with its history.
