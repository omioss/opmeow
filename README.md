# opmeow

`opmeow` clears the terminal and fills it with a phrase repeated across the
screen.

```sh
opmeow "hello wassap"
```

## Arch Linux

Build and install the pacman package from the public GitHub repository:

```sh
git clone https://github.com/omioss/opmeow.git
cd opmeow
makepkg -si
```

This requires the `base-devel` package group. The source is public at
https://github.com/omioss/opmeow. `yay -S opmeow` will work after the recipe is
published to the AUR.

After AUR publication, install with an AUR helper:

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