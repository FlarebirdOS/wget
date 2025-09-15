pkgname=wget
pkgver=1.25.0
pkgrel=1
pkgdesc="Network utility to retrieve files from the web"
arch=('x86_64')
url="https://www.gnu.org/software/wget/wget.html"
license=('GPL-3.0-or-later')
depends=(
    'ca-certificates'
    'glibc'
    'zlib'
    'libidn2'
    'util-linux-libs'
    'libpsl'
    'openssl'
    'pcre2'
    'nettle'
)

makedepends=(
    'autoconf-archive' 
    'gperf'
    'perl'
)
backup=(etc/wgetrc)
source=(https://ftp.gnu.org/gnu/wget/${pkgname}-${pkgver}.tar.gz)
sha256sums=(766e48423e79359ea31e41db9e5c289675947a7fcf2efdcedb726ac9d0da3784)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --with-ssl=openssl
        --disable-static
        --enable-ipv6
        --disable-rpath
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
