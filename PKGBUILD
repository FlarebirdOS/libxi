pkgname=libxi
pkgver=1.8.2
pkgrel=1
pkgdesc="X11 Input extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org"
license=(
    'MIT-open-group'
    'SMLNJ'
    'MIT'
)
depends=(
    'glibc'
    'libx11'
    'libxext'
    'libxfixes'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXi-${pkgver}.tar.xz)
sha256sums=(d0e0555e53d6e2114eabfa44226ba162d2708501a25e18d99cfb35c094c6c104)

build() {
    cd libXi-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXi-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXi-${pkgver}

    make DESTDIR=${pkgdir} install
}

