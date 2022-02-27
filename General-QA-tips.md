Assume you are looking to bump `dev-haskell/hmatrix`:

- You can take this opportunity to get familiar with the [`repoman`](https://wiki.gentoo.org/wiki/Repoman) tool. Running `repoman -dx fix` in the package directory (e.g. `dev-haskell/hmatrix/`) will check for QA errors and fix the `Manifest` for you.
- `repoman` [can also commit for you](https://wiki.gentoo.org/wiki/Repoman#Invocation) which will open a text editor and automatically add the package name to the start of the commit message. For instance, a good commit message would be
  ```
  dev-haskell/hmatrix: Bump to 0.20.2
  ```
- Try to have one commit per package that is being modified:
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
- You should also do a bit of testing by trying to build the package on your system and possibly try out different combinations of `USE` flags.
- It may be a good idea to check if related packages will build with the version bump, or if they need a version bump themselves. In this case, these packages should be tested at a minimum:
    - `dev-haskell/hmatrix-gsl-stats`
    - `dev-haskell/hmatrix-gsl`
    - `dev-haskell/hmatrix-vector-sized`
- You can also [check for reverse dependencies](https://github.com/gentoo-haskell/gentoo-haskell/wiki/Useful-snippets#find-reverse-dependencies-of-a-package) and test them. In this case, these packages are reverse dependencies:
    - `dev-haskell/hamilton`
    - `dev-haskell/hstatistics`
    - `dev-haskell/picedit`
    - `dev-haskell/sibe`