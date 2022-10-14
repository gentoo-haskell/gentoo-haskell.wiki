See https://devmanual.gentoo.org/ebuild-maintenance/git

There is an example PR you can reference:
https://github.com/hololeap/gentoo-haskell/pull/1

---

_Assume you are looking to bump `dev-haskell/hmatrix`:_

### Repoman

You can take this opportunity to get familiar with the [`repoman`](https://wiki.gentoo.org/wiki/Repoman) tool. Running `repoman -dx fix` in the package directory (e.g. `dev-haskell/hmatrix/`) will check for QA errors and fix the `Manifest` for you.

`repoman` [can also commit for you](https://wiki.gentoo.org/wiki/Repoman#Invocation) which will open a text editor and automatically add the package name to the start of the commit message. For instance, a good commit message would be

```
dev-haskell/hmatrix: Bump to 0.20.2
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
- Update the ebuild with `hackport merge $(basename $PWD)` to pull in any upstream changes. You can use e.g. `git difftool --staged` to compare changes if your ebuild gets overwritten.

---

### Testing

You should also do a bit of testing by trying to build the package on your system and possibly try out different combinations of `USE` flags.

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

If you have a hard time getting tests to build or there are issues such as tests trying to make network calls, you can disable them for a package by removing `test-suite` from `CABAL_FEATURES` and adding `RESTRICT="test"`:

```bash
CABAL_FEATURES="lib profile haddock hoogle hscolour" # test-suite
inherit haskell-cabal
RESTRICT="test" # Add a comment explaining why the test is disabled
```

If the tests seem to work in general but are causing issues specific to your system (extra sandboxing, limited RAM, etc), you can disable them just on your system:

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

There is also the option to [mask the package](https://devmanual.gentoo.org/profiles/use.mask/index.html). You will need to mask the entire tree of reverse dependencies as well (our `repoman` Github action will detect this if you miss one). Use a separate commit to mask the package:

```
profiles/package.mask: Mask `dev-haskell/hmatrix`
```