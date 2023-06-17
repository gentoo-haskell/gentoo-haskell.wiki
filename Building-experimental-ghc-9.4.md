# `ghc-9.4`

**NOTE: `ghc-9.4` is currently considered experimental! Many packages will either need to be version-bumped or may not work at all!**

## Preparation

Since `ghc-9.4` is _unkeyworded_, some configuration is needed to allow it to build. Add the following to your configuration files:

- `/etc/portage/package.accept_keywords/haskell`

  ```
  # Testing ghc-9.4
  <dev-lang/ghc-9.5 ** 
  <dev-haskell/hadrian-9.5 **
  ~dev-haskell/binary-0.8.9.1 **
  ~dev-haskell/cabal-3.8.1.0 **
  ~dev-haskell/exceptions-0.10.5 **
  ~dev-haskell/parsec-3.1.16.1 **
  ~dev-haskell/stm-2.5.1.0 **
  ~dev-haskell/text-2.0.1 **
   
  # Testing cabal-install-3.8
  ~dev-haskell/cabal-install-3.8.1.0 **
  ~dev-haskell/cabal-install-solver-3.8.1.0 **
  ```

## Choose an installation type

There are three different installation types that will be described here. Choose one and read its section before continuing.

- **Normal**
  
  - Uses prebuilt binaries (compiled by the developers) to bootstrap `ghc`
  - Does not require an existing version of `ghc` or `hadrian` on the system
  - Will build the new `ghc` (that will be installed to the system) from source

- **Bootstrap**

  - Uses an existing version of `ghc` and `hadrian` already installed to the system to bootstrap `ghc`
  - Does not depend on any prebuilt binaries
  - Will build the new `ghc` (that will be installed to the system) from source

- **Binary**
  - Uses prebuilt binaries (compiled by the developers) to bootstrap `ghc`
  - Does not require an existing version of `ghc` or `hadrian` on the system
  - Installs the binary `ghc` directly, which means _it does not have to compile_

## Normal install

**NOTE: This is currently only supported by `ghc-9.4.5` on `amd64`**

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc -ghcbootstrap -binary
    ```

- Install `ghc` with:

  ```
  emerge dev-lang/ghc
  ```

## Bootstrap install

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc ghcbootstrap -binary
    ```

- **SKIP THIS IF YOU ARE BOOTSTRAPPING FROM `ghc-9.4` (as opposed to a previous version)**
  - Disable newer versions of bundled packages temporarily:

    - `/etc/portage/package.mask/haskell-ghc-9.4-temp`

      ```
      >=dev-haskell/binary-0.8.9.1
      >=dev-haskell/cabal-3.7
      >=dev-haskell/exceptions-0.10.5
      >=dev-haskell/parsec-3.1.16.1
      >=dev-haskell/stm-2.5.1.0
      >=dev-haskell/text-2.0.1
      ```

- Install `hadrian` and `ghc`:

  ```
  emerge dev-haskell/hadrian dev-lang/ghc
  ```

- Re-enable newer versions of bundled packages:

  ```
  rm /etc/portage/package.mask/haskell-ghc-9.4-temp
  ```


## Binary install

**NOTE: This is currently only supported by `ghc-9.4.5` on `amd64`**

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc -ghcbootstrap binary
    ```

- Install `ghc` with:

  ```
  emerge dev-lang/ghc
  ```