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

The source is public at https://github.com/omioss/opmeow. The AUR recipe has
not been published yet, so `yay -S opmeow` will not work until the submission is
completed. After that, install it with an AUR helper:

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

## AUR publication

The source repository and `v1.0.0` tag are already public. The remaining step is
to publish `PKGBUILD` and `.SRCINFO` to the AUR repository named `opmeow`. AUR
publishing requires an AUR account and an SSH key registered with that account.
Once the recipe is available there, Arch users can install with `yay -S opmeow`
or clone `https://aur.archlinux.org/opmeow.git` and run `makepkg -si`.