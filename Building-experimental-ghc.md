## Preparation

Newer versions of GHC are masked until they are deemed stable. There are files in the `scripts/package.unmask/` directory which provide a convenient way to unmask a GHC branch and any related packages. For instance, to unmask `ghc-9.10`:


```console
# ln -svf /var/db/repos/haskell/scripts/package.unmask/ghc-9.10 /etc/portage/package.unmask/ghc-9.10
```

## Choose an installation type

There are three different installation types that will be described here. Choose one and read its section before continuing.

- **Normal**
  
  - Uses prebuilt binaries (either sourced from upstream or compiled by the developers) to bootstrap `ghc`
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

**NOTE: This is currently only supported on `amd64`**

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc -ghcbootstrap -binary
    ```

- Add your desired ghc symlink into `/etc/portage/package.unmask/`:

  ```console
  $ ln -svf /var/db/repos/haskell/scripts/package.unmask/ghc-9.8 /etc/portage/package.unmask/ghc-9.8
  ```

- Install `ghc` with:

  ```
  emerge -a dev-lang/ghc
  ```

## Bootstrap install

- Complete a normal install of a previous version of GHC. You should try to use the latest release from the previous major version branch (for instance, install `ghc-9.8.2` normally before attempting to bootstrap `ghc-9.10.1`)

- Unmask your desired version of hadrian:

  ```console
  $ echo '=dev-haskell/hadrian-9.10*' >> /etc/portage/package.unmask/hadrian-9.10
  ```

- Install `hadrian` and `alex`:

  ```console
  $ emerge dev-haskell/hadrian dev-haskell/alex
  ```

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc ghcbootstrap -binary
    ```

- Remove any other ghc-related symlinks from `/etc/portage/package.unmask/`:

  ```console
  $ rm /etc/portage/package.unmask/ghc-9.8
  ```

- Add your desired ghc symlink into `/etc/portage/package.unmask/`:

  ```console
  $ ln -svf /var/db/repos/haskell/scripts/package.unmask/ghc-9.10 /etc/portage/package.unmask/ghc-9.10
  ```

- Install the new version of `ghc` and rebuild all Haskell packages with `haskell-updater`:

  ```console
  $ emerge --oneshot --nodeps --ask dev-lang/ghc app-admin/haskell-updater && haskell-updater
  ```

## Binary install

**NOTE: This is currently not supported on any existing configurations for `>=ghc-9.4`**

- Add the following to your configuration files:

  - `/etc/portage/package.use/haskell`

    ```
    dev-lang/ghc -ghcbootstrap binary
    ```

- Install `ghc` with:

  ```
  emerge dev-lang/ghc
  ```