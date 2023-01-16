When patching `.cabal` files, there are several things to keep in mind:

1. Patching a `.cabal` file may create changes that could be used by `hackport` when generating the ebuild. It is best to download/extract the lastest version from Hackage, apply the patch, then use `hackport make-ebuild` and point to the patched `.cabal` file.
2. Previous versions of a Gentoo package may already have a patch ready. It may be possible to apply this to later versions.
3. You can make a temporary git repo in the tree of the newest version which can help keep track of changes and export good-looking `.patch` files.

## Real-world example

This was a real workflow used when adding an `examples` flag to `dev-haskell/beam-automigrate-0.1.3.0`:

1. Update Cabal databases

   ```bash
   cabal update
   ```

2. Download/unpack the package

   ```bash
   cd /tmp
   cabal get beam-automigrate
   cd beam-automigrate-0.1.3.0
   ```

3. Initialize a temporary git repo in it

   ```bash
   git init
   git add -A
   git commit -m 'Initial commit'
   ```

4. Make changes

   ```bash
   patch -p1 < \
       ${gentoo-haskell}/dev-haskell/beam-automigrate/files/beam-automigrate-0.1.2.0-add-examples-flag.patch
   vi beam-automigrate.cabal
   ```

   _Note_: When possible, try to keep changes near to content in the cabal file
   that aren't likely to change. This will help `patch` find the correct
   location even if other contents change:
   
   - 
     ```diff
     +flag examples
     +  description: Build example executables
     +  default:     False
     +  manual:      True
     +
      executable beam-automigrate-examples
     +  if !flag(examples)
     +    buildable: False
     +
     ```

   - 
     ```diff
     -executable readme
     +executable beam-automigrate-readme-example
     +  if !flag(examples)
     +    buildable: False
     +
     ```

5. Add and commit changes (write a good commit message explaining the changes and why)

   ```bash
   git add beam-automigrate.cabal
   git commit -s
   ```

   ```
   Add examples flag

   Examples will be automatically installed, otherwise

   Rename 'readme' example to 'beam-automigrate-readme-example'

   Signed-off-by: hololeap <hololeap@users.noreply.github.com>
   ```

6. Export the commit as a patch file

   ```bash
   git format-patch --stdout @~ > \
       ${gentoo-haskell}/dev-haskell/beam-automigrate/files/beam-automigrate-0.1.3.0-add-examples-flag.patch
   ```

7. Use `hackport` to create an ebuild

   ```bash
   hackport make-ebuild dev-haskell beam-automigrate.cabal
   ```

8. Make sure the ebuild uses the patch

   ```diff
   diff --git a/dev-haskell/beam-automigrate/beam-automigrate-0.1.3.0.ebuild b/dev-haskell/beam-automigrate/beam-automigrate-0.1.3.0.ebuild
   index c7e72e5dc2..af13cdec46 100644
   --- a/dev-haskell/beam-automigrate/beam-automigrate-0.1.3.0.ebuild
   +++ b/dev-haskell/beam-automigrate/beam-automigrate-0.1.3.0.ebuild
   @@ -16,6 +16,10 @@ SLOT="0/${PV}"
    KEYWORDS="~amd64 ~x86"
    IUSE="examples ghcipretty werror"

   +PATCHES=(
   +       "${FILESDIR}/${PN}-0.1.3.0-add-examples-flag.patch"
   +)
   +
    RDEPEND=">=dev-haskell/aeson-1.4.4:=[profile?] <dev-haskell/aeson-2.2:=[profile?]
           >=dev-haskell/beam-core-0.9:=[profile?] <dev-haskell/beam-core-0.10:=[profile?]
           >=dev-haskell/beam-postgres-0.5:=[profile?] <dev-haskell/beam-postgres-0.6:=[profile?]
   ```
