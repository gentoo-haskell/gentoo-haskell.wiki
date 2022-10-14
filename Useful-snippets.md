## Find reverse dependencies of a package

From the root of the `gentoo-haskell` repository:
```bash
# Replace ${package_name} with the category/package name, e.g. 'dev-haskell/stack'
find -name '*.ebuild' -print0 | xargs -0 grep "\W${package_name}\W"
```

---

## Merge current package

From the directory of the package you want to merge
```bash
hackport merge "$(basename "$PWD")"
```