_Note:_ These snippets dealing with Hackage revisions will soon be automatically added to ebuilds by `hackport`. In the meantime, you can make your ebuilds forward-compatible by:

1. Placing `CABAL_HACKAGE_REVISION` _above_ `inherit haskell-cabal`
2. Changing `MY_P`, `MY_PN`, etc. to `CABAL_P`, `CABAL_PN`, etc. and place them _above_ `inherit haskell-cabal`.

## Use upstream `cabal` revision from Hackage
```bash
CABAL_HACKAGE_REVISION="3" # Change this to the latest revision number
SRC_URI="https://hackage.haskell.org/package/${P}/${P}.tar.gz
	https://hackage.haskell.org/package/${P}/revision/${CABAL_HACKAGE_REVISION}.cabal -> ${PF}.cabal"

BDEPEND="app-text/dos2unix"

src_prepare() {
	# pull revised cabal from upstream
	cp "${DISTDIR}/${PF}.cabal" "${S}/${PN}.cabal" || die

	# Convert to unix line endings
	dos2unix "${S}/${PN}.cabal" || die

	# Apply patches *after* pulling the revised cabal
	default
}
```

### Variant that uses `${CABAL_P}` (formerly `${MY_P}`)

```bash
CABAL_HACKAGE_REVISION="2" # Change this to the latest revision number
SRC_URI="https://hackage.haskell.org/package/${CABAL_P}/${CABAL_P}.tar.gz
	https://hackage.haskell.org/package/${CABAL_P}/revision/${CABAL_HACKAGE_REVISION}.cabal -> ${PF}.cabal"

BDEPEND="app-text/dos2unix"

src_prepare() {
	# pull revised cabal from upstream
	cp "${DISTDIR}/${PF}.cabal" "${S}/${CABAL_PN}.cabal" || die

	# Convert to unix line endings
	dos2unix "${S}/${CABAL_PN}.cabal" || die

	# Apply patches *after* pulling the revised cabal
	default
}
```

---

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