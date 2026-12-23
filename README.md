# opmeow

`opmeow` clears the terminal and fills it with a phrase repeated across the
screen.

```sh
opmeow "hello wassap"
```

## Arch Linux

To build and install from this workspace before the AUR package is published:

```sh
makepkg -si -p PKGBUILD.local
```

After the package is published to the AUR, install it with an AUR helper:

```sh
yay -S opmeow
```

Or build it directly from the AUR:

```sh
git clone https://aur.archlinux.org/opmeow.git
cd opmeow
makepkg -si
```

The AUR is a community repository, not an official pacman repository. `pacman`
installs packages built from AUR recipes through `makepkg` or an AUR helper.

## Publish

The source must be hosted publicly before other people can install the package.

1. Create the public GitHub repository `https://github.com/omioss/opmeow` and push
   `opmeow`, `LICENSE`, and `README.md` to it.
2. Create and push the source tag: `git tag v1.0.0 && git push origin v1.0.0`.
3. The `PKGBUILD` source URLs are already set to `omioss/opmeow`. Update the
   source hashes with `updpkgsums` after the tagged files are online.
4. Generate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`.
5. Create an AUR account, then publish `PKGBUILD` and `.SRCINFO` to the AUR
   repository named `opmeow`.

Once the AUR package is published and the source tag is reachable, Arch users
can install it using either command shown above.