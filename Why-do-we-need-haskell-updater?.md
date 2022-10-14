The GHC ABI is very fragile. The following changes will change the ABI hash of a Haskell library and require the _entire_ reverse-dependency tree to be rebuilt:

1. _Any_ change to the source code, including major version bumps, minor version bumps, and even downstream patches.
2. _Any_ change to the dependencies pulled in by the package, including those triggered by toggling a cabal flag.

Portage does not provide any mechanisms to handle these rebuilds, so we provide `haskell-updater` as a shim to detect broken GHC packages on the system and pass them to `emerge`. However, as _any_ change has the potential to break dependent packages, it is often necessary to run `haskell-updater` in a loop such as:

```bash
until emerge -DUu --complete-graph @world; do
    haskell-updater || break
done
```

Better solutions are being considered but it is a difficult problem.