
## General QA tips

___Assume you are looking to bump___ __`dev-haskell/hmatrix`:__

---

### `pkgdev`/`pkgcheck`

You can take this opportunity to get familiar with the [`pkgdev`](https://wiki.gentoo.org/wiki/Pkgdev) and [`pkgcheck`](https://wiki.gentoo.org/wiki/Pkgcheck) tools:

* `pkgdev manifest` will fix the `Manifest` file for you.
* `pkgcheck scan` in the package directory (e.g. `dev-haskell/hmatrix/`) will check for QA errors.
* `pkgdev commit` will commit changes. It will attempt to automatically create a commit message based off staged changes in the working `git` tree, and it will bring up an editor if it cannot:

    ```
    dev-haskell/hmatrix: add 0.20.2, drop 0.20.0.0
    ```

---

### Commits

Try to have one commit per package that is being modified:

- ❌
  ```
  - Giant commit that changes 20 different packages
  ```
- ❌
  ```
  - Make changes to hmatrix
  - More changes to hmatrix
  ```
- ✔️
  ```
  - dev-haskell/hmatrix: Bump to 0.20.2
  - dev-haskell/hmatrix-gsl-stats: Bump to 1.23.4
  - dev-haskell/hmatrix-gsl: Bump to 2.34.5
  ```

---

### Keeping stuff up-to-date

- Make sure `hackport` is up-to-date and consider using the live `-9999` version
- Make sure the package list used by `hackport` is fresh by running `hackport update` periodically
- Update the ebuild with `hackport merge ${pkgname}` to pull in any upstream changes. You can use e.g. `git difftool --staged` to compare changes if your ebuild gets overwritten.

---

### Testing

You should also do a bit of testing by trying to build the package on your system and possibly try out different combinations of `USE` flags. 

_Consider setting up a dedicated build environment_ [1][ajak-systemd-nspawn] [2][systemd-nspwan-btrfs] [3][l29ah-reflink-snapshots].

It may be a good idea to check if related packages will build with the version bump, or if they need a version bump themselves. In this case, these packages should be tested at a minimum:

- `dev-haskell/hmatrix-gsl-stats`
- `dev-haskell/hmatrix-gsl`
- `dev-haskell/hmatrix-vector-sized`

You can also [check for reverse dependencies](https://github.com/gentoo-haskell/gentoo-haskell/wiki/Useful-snippets#find-reverse-dependencies-of-a-package) and test them. In this case, these packages are reverse dependencies:

- `dev-haskell/hamilton`
- `dev-haskell/hstatistics`
- `dev-haskell/picedit`
- `dev-haskell/sibe`


Make sure a package does not try to downgrade any other packages when you try building it.


---

### Upstream tests

Upstream tests are important to check for consistency in the Gentoo ecosystem. When possible, run these tests before committing. You can enable tests for the entire `gentoo-haskell` repository:

- `/etc/portage/env/test`
  ```
  FEATURES="${FEATURES} test"
  ```
- `/etc/portage/package.env/haskell`
  ```
  */*::haskell test
  ```
- `/etc/portage/package.use/haskell`
  ```
  */*::haskell test
  ```

If you have a hard time getting tests to build or there are issues such as tests trying to make network calls, you can disable them for a package by adding `RESTRICT="test"`:

```bash
RESTRICT="test" # Add a comment explaining why the test is disabled
```

If the test suite fails to build, remove `test-suite` from `CABAL_FEATURES` and any `test? ( ... )` blocks from `DEPEND`/`RDEPEND`.

```bash
CABAL_FEATURES="lib profile haddock hoogle hscolour" # test-suite"
```

```bash
DEPEND="${RDEPEND}
	>=dev-haskell/cabal-3.0.0.0
"
#	test? (
#		>=dev-haskell/base-orphans-0.6
#		dev-haskell/hunit
#		>=dev-haskell/quickcheck-2.9 <dev-haskell/quickcheck-2.15
#		dev-haskell/random
#		dev-haskell/tasty
#		dev-haskell/tasty-hunit
#		dev-haskell/tasty-quickcheck
#	)
```

If the tests seem to work in general but are causing issues specific to your system (due to extra sandboxing, limited RAM, etc), you can disable them just on your system:

- `/etc/portage/env/notest`
  ```
  FEATURES="${FEATURES} -test"
  ```
- `/etc/portage/package.env/haskell`
  ```
  # These tests eat up all my RAM!
  dev-haskell/somepkg notest
  ```
- `/etc/portage/package.use/haskell`
  ```
  # These tests eat up all my RAM!
  dev-haskell/somepkg -test
  ```

(Note that `package.env` needs to use `notest` whereas `package.use` uses `-test`)

---

### Latest version fails to build

If the latest version of a package fails, there is the option to [patch it](https://devmanual.gentoo.org/ebuild-writing/misc-files/patches/index.html). It is often a good idea to submit a PR to upstream and then use the [Github generated patch](https://stackoverflow.com/a/6188624).

There is also the option to [mask the package](https://devmanual.gentoo.org/profiles/use.mask/index.html). You will need to mask the entire tree of reverse dependencies as well (our `pkgcheck` [Github action](https://github.com/pkgcore/pkgcheck-action#readme) will detect this if you miss one). Use a separate commit to mask the package:

```
profiles/package.mask: Mask `dev-haskell/hmatrix`
```

## See also:

*  https://devmanual.gentoo.org/index.html
* There is an example PR you can reference:

    https://github.com/hololeap/gentoo-haskell/pull/1
* https://wiki.gentoo.org/wiki/User:Ajak/systemd-nspawn_for_Development_and_Update_Automation
* https://idle.nprescott.com/2022/systemd-nspawn-and-btrfs.html
* https://wiki.gentoo.org/wiki/Reflink-based_snapshots_for_fun_and_profit

[devmanual]: https://devmanual.gentoo.org/index.html
[example-pr]: https://github.com/hololeap/gentoo-haskell/pull/1
[ajak-systemd-nspawn]: https://wiki.gentoo.org/wiki/User:Ajak/systemd-nspawn_for_Development_and_Update_Automation
[systemd-nspwan-btrfs]: https://idle.nprescott.com/2022/systemd-nspawn-and-btrfs.html
[l29ah-reflink-snapshots]: https://wiki.gentoo.org/wiki/Reflink-based_snapshots_for_fun_and_profit