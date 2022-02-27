## Use upstream `cabal` revision from Hackage
```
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
```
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