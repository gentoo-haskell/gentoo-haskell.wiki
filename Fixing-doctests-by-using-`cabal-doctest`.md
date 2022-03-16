Sometimes doctests will fail due to ambiguous modules. This stems from `doctests` having no knowledge of the proper environment for the build and pulling in _all_ installed modules.

Currently, a good workaround is to implement `cabal-doctest` for the package.

An example of how to do this is in [this commit][1].

At some point this can be solved by constricting the build environment by using [something like this][2].

[1]: https://github.com/gentoo-haskell/gentoo-haskell/commit/e0f5c39cc335228f692d46b6cf01b0839ff2608e
[2]: https://wiki.gentoo.org/wiki/Google_Summer_of_Code/2022/Ideas/Portage_constructed_build_environments_and_circular_dependency_solver