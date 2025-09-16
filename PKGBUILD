pkgname=cargo-c
pkgver=0.10.15
pkgrel=1
pkgdesc="A cargo subcommand to build and install C-ABI compatible dynamic and static libraries"
arch=('x86_64')
url="https://github.com/lu-zero/cargo-c/"
license=('MIT')
depends=(
    'rust'
    'curl'
    'gcc-libs'
    'glibc'
    'openssl'
    'sqlite'
    'zlib'
)
options=('!lto')
source=(https://github.com/lu-zero/cargo-c/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    https://github.com/lu-zero/cargo-c/releases/download/v${pkgver}/Cargo.lock)
sha256sums=(59fe45092141f59b4d34948423a8e535ea8a2f0802a7436fb31e6c6663afa46a
    abc0ffb7128aa01704d63800d7a6accb8138a6f561696b19cd1cb1e3f9547e86)

prepare() {
    cd ${pkgname}-${pkgver}

    cp ${srcdir}/Cargo.lock .

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')" --manifest-path="Cargo.toml"
}

build() {
    cd ${pkgname}-${pkgver}

    export CFLAGS+=' -ffat-lto-objects'
    export RUSTUP_TOOLCHAIN='stable'
    export CARGO_TARGET_DIR="target"
    
    [ ! -e /usr/include/libssh2.h ] || export LIBSSH2_SYS_USE_PKG_CONFIG=1
    [ ! -e /usr/include/sqlite3.h ] || export LIBSQLITE3_SYS_USE_PKG_CONFIG=1

    cargo build --release --frozen --manifest-path="Cargo.toml"
}

package() {
    cd ${pkgname}-${pkgver}

    find "target/release" -maxdepth 1 -type f -executable -exec install -D -m755 -t ${pkgdir}/usr/bin {} +
}
