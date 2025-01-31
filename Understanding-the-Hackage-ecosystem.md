# Preface

Anyone using `gentoo-haskell` will eventually run into errors similar to the following:

```
setup: Encountered missing or private dependencies:
bytestring >=0.9 && <0.11
```

This article will attempt to explain the basics of Haskell libraries and the [Hackage](https://hackage.haskell.org/) (Haskell's package repository) ecosystem.

# Core GHC libs

There are a number of Haskell libraries that are required for building GHC and therefore come bundled with the `dev-lang/ghc` package. Of these, the libraries that are linked by GHC's main library require special consideration. The main thing to keep in mind is that these libraries cannot safely be upgraded or changed in any way, except to upgrade them in the `dev-lang/ghc` ebuild and then rebuild GHC. They are also unique in that they should not be packaged for Gentoo as this creates a backdoor to upgrade them, causing the potential for confusing errors later on.

_Note: Currently (2024-04-06) some of these libraries have Gentoo packages available, however they are in the process of being phased out. See [#1386](https://github.com/gentoo-haskell/gentoo-haskell/issues/1386) for more info._

Currently, the libraries that are linked to GHC's main library (and therefore cannot be upgraded except via GHC's ebuild) are:

- `array`
- `base`
- `binary`
- `bytestring`
- `containers`
- `deepseq`
- `directory`
- `exceptions`
- `file-io` (`>=ghc-9.12`)
- `filepath`
- `ghc-bignum`
- `ghc-boot`
- `ghc-boot-th`
- `ghc-compact`
- `ghc-experimental` (`>=ghc-9.10`)
- `ghc-heap`
- `ghc-internal` (`>=ghc-9.10`)
- `ghc-prim`
- `ghci`
- `hpc`
- `integer-gmp`
- `mtl`
- `os-string` (`>=ghc-9.10`)
- `pretty`
- `process`
- `rts`
- `semaphore-compat` (`>=ghc-9.8`)
- `stm`
- `template-haskell`
- `terminfo`
- `time`
- `transformers`
- `unix`

Other libraries that come bundled with GHC but are not linked to GHC's main library:

- `Cabal-syntax` (`>=ghc-9.4`)
- `Cabal`
- `ghc-platform` (`>=ghc-9.10`)
- `ghc-toolchain` (`>=ghc-9.10`)
- `haddock-api` (`>=ghc-9.12`)
- `haddock-library` (`>=ghc-9.12`)
- `haskeline`
- `parsec`
- `text`
- `xhtml`

## Build-time-only GHC dependencies

There are a few other libraries that are bundled with GHC, but are only used during the build process. In theory, these libraries should be able to be upgraded, and therefore there are Gentoo packages available for them. (There are some technical issues surrounding this, however. See [#1464](https://github.com/gentoo-haskell/gentoo-haskell/issues/1464) for more info.) These packages are:

- `cabal-syntax` (since ghc-9.4)
- `cabal`
- `haskeline`
- `parsec`
- `text`
- `xhtml`

# `.cabal` files

Any package on [Hackage](https://hackage.haskell.org/) (and therefore available via [hackport](https://github.com/gentoo-haskell/hackport#readme)) will have a `.cabal` file that includes the libraries that are needed to build the package. (More info on `.cabal` files [here](https://cabal.readthedocs.io/en/stable/cabal-package.html#package-descriptions).)

A cabal file _may_ include dependencies such as `bytestring` which come bundled with GHC. This is both expected and necessary if the package requires the bundled library's functionality.

Example:

```cabal
library
  default-language:  Haskell2010
  hs-source-dirs:    src
  ghc-options:       -Wall
  exposed-modules:   Hasktags
  other-modules:     Tags, DebugShow
  build-depends:
    utf8-string,
    base >= 4.8 && < 5,
    bytestring >= 0.9 && < 0.11,
    directory >= 1.2.6 && < 1.4,
    filepath,
    json >= 0.5 && < 0.11,
    microlens-platform >= 0.3.8.0 && < 0.5
```
[(Source)](https://hackage.haskell.org/package/hasktags-0.71.2/hasktags.cabal)

## Upper version bounds on dependencies

You may notice that the dependencies tend to carry an upper bound on the versions of dependencies that are accepted. (For example, `< 0.11` is the _upper bound_ on `bytestring` in the example shown above.)

This is because the developers are following the guidance given in the [Haskell Package Versioning Policy](https://pvp.haskell.org/) which states:
   
> When publishing a Cabal package, you SHALL ensure that your dependencies in the build-depends field are accurate. This means specifying not only lower bounds, but also upper bounds on every dependency.
> 
> At some point in the future, Hackage may refuse to accept packages that do not follow this convention. The aim is that before this happens, we will put in place tool support that makes it easier to follow the convention and less painful when dependencies are updated.

This means that the package may reject the dependency on the system if it falls outside of the bounds given in the cabal file. (This check is part of the `Cabal` library and will be run during the `configure` phase of an ebuild.)

This often happens when the package was written with an old version of a dependency in mind, and the ecosystem has since moved on. When this happens, it is necessary to update the cabal file so that it allows newer versions of the dependency. There are three ways this is done:

1. New version of the package throwing the error:

   A package maintainer will generally update the list of dependencies when a new version of their package is released. Oftentimes, this will include new version ranges for accepted dependencies. 

2. Hackage revision:

   Package maintainers are allowed to submit [revisions](https://github.com/haskell-infra/hackage-trustees/blob/master/revisions-information.md) for existing versions in order to update small details such as upper bounds for dependencies.

3. `CABAL_CHDEPS`:

   This is a mechanism for manually editing `.cabal` files (through the ebuild) in the event that the package has stagnated and the maintainers have not updated the upper bounds for its dependencies.

## Hackage revisions

Package maintainers are allowed to submit [revisions](https://github.com/haskell-infra/hackage-trustees/blob/master/revisions-information.md) for existing versions in order to update small details such as upper bounds for dependencies. You can see existing revisions on the Hackage page for a specific Haskell package/version. The link to the package description (`.cabal` file) will look like:

> Package description (revised from the package)

The [`hackport`](https://github.com/gentoo-haskell/hackport#readme) utility supports these revisions and will automatically use the latest revision available for a package. This means that getting the new revision is as simple as:

1. Run `hackport update` to get the latest Hackage repository info
2. Run `hackport merge PACKAGE` to get the latest version/revision of a package
3. Check to make sure that anything that was manually added to the previous ebuild is kept intact (with a few exceptions, such as `CABAL_CHDEPS` definitions which may not be valid after the new Hackage revision is applied).
4. Use a [revision bump](https://devmanual.gentoo.org/general-concepts/ebuild-revisions/index.html) if the `RDEPEND` has changed.

You will see a new revision in the generated ebuild:

```
CABAL_HACKAGE_REVISION=6
```

## `CABAL_CHDEPS`

This variable can be defined anywhere in the ebuild. It is a bash array that holds pairs of strings:

1. The original string found in the `.cabal` file (match string, needs to be exact)
2. The new string that will replace the match string

If it is defined, `sed` will be called during the `prepare` phase of the ebuild to modify the cabal file before continuing.

For example, the following would loosen the `bytestring` dependency and allow any version above `0.9`:

```ebuild
CABAL_CHDEPS=(
	'bytestring >= 0.9 && < 0.11' 'bytestring >= 0.9'
)
```

If _any_ of the changed dependencies are referenced elsewhere in the ebuild (such as `RDEPEND` or `DEPEND`), these dependencies _must_ also be changed to reflect the edited cabal file. This ensures that the Gentoo package manager (portage most likely) is aware that new versions of the dependencies are allowed.

As with a Hackage revision change, a [revision bump](https://devmanual.gentoo.org/general-concepts/ebuild-revisions/index.html) is necessary if the `RDEPEND` has changed in the ebuild.