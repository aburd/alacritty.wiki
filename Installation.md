Currently Alacritty offers packages for a limited number of Linux distributions. The instructions to compile Alacritty from source are provided for all other supported platforms.

## Package Manager

### openSUSE

```
# zypper in alacritty
```

### Void Linux

```
# xbps-install alacritty
```

### Arch Linux

```
$ git clone https://aur.archlinux.org/alacritty-git.git
$ cd alacritty-git
$ makepkg -isr
```

### Gentoo

A Gentoo package is available from the `slyfox` overlay.
```
# emerge alacritty
```

## Manual Installation

### Installing dependencies

The name of dependencies might vary based on your operating system. If the dependencies for your OS are incorrect or incomplete, please file an issue on the [Alacritty issue tracker](https://github.com/jwilm/alacritty/issues).

##### Arch Linux
```
# pacman -S cmake freetype2 fontconfig pkg-config make xclip
```

##### Debian/Ubuntu
```
# apt-get install cmake libfreetype6-dev libfontconfig1-dev xclip
```

##### Fedora
```
# dnf install cmake freetype-devel fontconfig-devel xclip
```

##### CentOS/RHEL 7
```
# yum install cmake freetype-devel fontconfig-devel xclip
# yum group install "Development Tools"
```

##### openSUSE
```
# zypper install cmake freetype-devel fontconfig-devel xclip
```

##### Void Linux
```
# xbps-install cmake freetype-devel freetype expat-devel fontconfig xclip
```

##### Solus
```
# eopkg install fontconfig-devel
```

##### Slackware
https://slackbuilds.org/repository/14.2/misc/xclip/?search=xclip

##### FreeBSD
```
# pkg install cmake freetype2 fontconfig xclip pkgconf
```

##### NixOS/Nixpkgs
The following command will give you a shell with all development dependencies.
```
# nix-shell -A alacritty '<nixpkgs>'
```

### Installing Rust

Alacritty requires the most recent stable Rust compiler, this can be installed from [rustup.rs](https://rustup.rs/). If you already have the latest version of the Rust compiler installed, this step can be skipped.

### Building

To build Alacritty from source, you'll need access to Alacritty's source code. This requires having `git` installed on your machine.
```
$ git clone https://github.com/jwilm/alacritty.git
$ cd alacritty
```

#### Debian/Ubuntu

On Debian-based systems it is possible to build a `deb` file and allow the package manager to maintain Alacritty.
```
cargo install cargo-deb
cargo deb --install
```

#### Linux

The application can be built with the following command. This might take a while, so be patient.
```
$ cargo build --release
```
The resulting binary will be at `./target/release/alacritty`.

You can then also install the desktop file to get a desktop entry.
```
# cp target/release/alacritty /usr/local/bin # or anywhere else in $PATH
# desktop-file-install alacritty.desktop
# update-desktop-database
```

#### MacOS
To build Alacritty for macOS you can make use of the existing Makefile.
```
$ make app
$ cp -r target/release/osx/Alacritty.app /Applications/
```

#### Building with cargo
You can use `cargo` directly for installing Alacritty without having to clone the repository.
```
cargo install --git https://github.com/jwilm/alacritty
```
This will install the binary in `~/.cargo/bin`, so you will need to add this directory to your path. You will still need to clone the repository if you want to access the manual page, completions or desktop file.

## Auxillary Files

When installing Alacritty through the system package manager or `cargo deb` these will be installed automatically, but they may improve your experience when performing a local installation.

### Manual page
Installing the manual page requires the additional dependency `gzip`.
```
# mkdir -p /usr/local/share/man/man1
# gzip -c alacritty.man > /usr/local/share/man/man1/alacritty.1.gz
```

### Shell completions

##### Zsh

To install the completions for zsh, you can place the `alacritty-completions.zsh` as `_alacritty` in any directory referenced by `$fpath`.

If you do not already have such a directory registered through your `~/.zshrc`, you can add one like this:

```sh
mkdir -p ${ZDOTDIR:-~}/.zsh_functions
echo 'fpath+=${ZDOTDIR:-~}/.zsh_functions' >> ${ZDOTDIR:-~}/.zshrc
```

Then copy the completion file to this directory:

```sh
cp alacritty-completions.zsh ${ZDOTDIR:-~}/.zsh_functions/_alacritty
```

##### Fish
```
# cp alacritty-completions.fish $__fish_datadir/vendor_completions.d/alacritty.fish
```

##### Bash
To install the completions for bash, you can `source` the `alacritty-completions.bash` in your `~/.bashrc` file.

If you do not plan to delete the Alacritty source folder, you can directly link to the completions in the source folder.
```
$ echo "source $(pwd)/alacritty-completions.bash" >> ~/.bashrc
```

Alternatively you can copy the completions to the `~/.bash_completions` folder and source it from there.
```
$ mkdir -p ~/.bash_completion
$ cp alacritty-completions.bash ~/.bash_completion/alacritty
$ echo "source ~/.bash_completion/alacritty" >> ~/.bashrc
```