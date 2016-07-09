```sh
sudo pacman -S mingw-w64-gcc
sudo pacman -S wine
git clone https://aur.archlinux.org/binfmt-wine.git
cd binfmt-wine/
makepkg -sri
```

```sh
rustup target list
rustup target add x86_64-pc-windows-gnu
```

```sh
cat ~/.cargo/config
[target.x86_64-pc-windows-gnu]
linker = "/usr/bin/x86_64-w64-mingw32-gcc"
ar = "/usr/x86_64-w64-mingw32/bin/ar"
```

```sh
cargo build --target 'x86_64-pc-windows-gnu'
cargo test --target 'x86_64-pc-windows-gnu'
```