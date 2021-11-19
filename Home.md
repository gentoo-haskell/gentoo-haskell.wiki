## What is this?

The `gentoo-haskell` repository is the primary source of development of Haskell packages for Gentoo. Packages are generally pulled from [Hackage](https://hackage.haskell.org/) and built using the [Cabal](https://www.haskell.org/cabal/) util (using so-called `v1` commands, technically `Setup.hs`).

## How do I use it?

You can enable the `haskell` repository (also referred to as `::haskell`) using [layman](https://wiki.gentoo.org/wiki/Layman) or [`app-eselect/eselect-repository`](https://wiki.gentoo.org/wiki/Eselect/Repository). Some packages have also made their way into the main `::gentoo` repository.

## Where do I ask for help?

If you are looking for software to be added, please submit a pull request or file a new issue.

For general help and bug reports, you can contact us at `libera.chat` in the `#gentoo-haskell` channel or file a new issue.

## How do I contribute?

First, `fork the GitHub repo`[https://github.com/gentoo-haskell/gentoo-haskell/fork]. **Do not use the repo installed from layman or eselect-repository!** It is a fork of the main `::haskell` repo and cannot be used for pull requests.

Contributing requires knowledge of both `cabal` and `ebuild` files. Portage does not support `cabal` files, so they must be converted to `ebuild` files before being included in the repository. There is a util, [`app-portage/hackport`](https://github.com/gentoo-haskell/hackport) that automates this to some degree, but it still requires some manual review to create high-quality packages. Please read the following links to get some preliminary knowledge before submitting a PR:

* [Contributing HOWTO](https://github.com/gentoo-haskell/gentoo-haskell/blob/master/projects/doc/HOWTO-contribute.rst)
* [Ebuild hacking tips](https://github.com/gentoo-haskell/gentoo-haskell/blob/master/projects/doc/hacking-tips.rst)
* [Haskell ebuild maintaining tips](https://github.com/gentoo-haskell/gentoo-haskell/blob/master/projects/doc/maintaining-tips.rst)

It is also a good idea to reference the [Gentoo developer's manual](https://devmanual.gentoo.org/index.html#contents) as a guide for writing `.ebuild` files in general. This can also be installed locally with the `app-doc/devmanual` package. (You can find the root HTML file installed by this package with `qlist devmanual | grep -F html/index.html`)