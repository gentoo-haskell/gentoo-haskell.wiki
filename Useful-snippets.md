## Use upstream `cabal` revision from Hackage
```bash
HACKAGE_REV="3" # Change this to the latest revision number
SRC_URI="https://hackage.haskell.org/package/${P}/${P}.tar.gz
	https://hackage.haskell.org/package/${P}/revision/${HACKAGE_REV}.cabal -> ${PF}.cabal"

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

### Variant that uses `${MY_P}`
```bash
HACKAGE_REV="2" # Change this to the latest revision number
SRC_URI="https://hackage.haskell.org/package/${MY_P}/${MY_P}.tar.gz
	https://hackage.haskell.org/package/${MY_P}/revision/${HACKAGE_REV}.cabal -> ${PF}.cabal"

BDEPEND="app-text/dos2unix"

src_prepare() {
	# pull revised cabal from upstream
	cp "${DISTDIR}/${PF}.cabal" "${S}/${MY_PN}.cabal" || die

	# Convert to unix line endings
	dos2unix "${S}/${MY_PN}.cabal" || die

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