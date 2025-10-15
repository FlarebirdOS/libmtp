pkgname=libmtp
pkgver=1.1.22
pkgrel=1
pkgdesc="Library implementation of the Media Transfer Protocol"
arch=('x86_64')
url="http://libmtp.sourceforge.net"
license=('LGPL-2.1-or-later')
depends=(
    'glibc'
    'libgcrypt'
    'libusb'
)
makedepends=('doxygen')
source=(https://downloads.sourceforge.net/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(c3fcf411aea9cb9643590cbc9df99fa5fe30adcac695024442973d76fa5f87bc)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-udev=/usr/lib/udev
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # Install man page
    install -Dm644 doc/man/man3/*.3 -t ${pkgdir}/usr/share/man/man3/
}
