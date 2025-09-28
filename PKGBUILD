pkgname=roc-toolkit
pkgver=0.4.0
pkgrel=1
pkgdesc="Real-time audio streaming over the network"
arch=('x86_64')
url="https://github.com/roc-streaming/roc-toolkit/"
license=(
    'CC0-1.0'
    'MPL-2.0'
)
depends=(
    'glibc'
    'gcc-libs'
    'libunwind'
    'libuv'
    'openssl'
    'openfec'
    'speexdsp'
)
makedepends=(
    'alsa-lib'
    'cpputest'
    'gengetopt'
    'libpulse'
    'python-scons'
    'ragel'
    'sox'
)
source=(https://github.com/roc-streaming/roc-toolkit/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(60501dfdc8c0de385898dbd1eb8239d93ef962667ddb064ad796b887a41a1a46)

build() {
    cd ${pkgname}-${pkgver}

    local scons_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --enable-tests
        --enable-examples
    )

    scons "${scons_args[@]}"
}

package() {
    cd ${pkgname}-${pkgver}

    local scons_args=(
        --prefix=/usr
        --libdir=/usr/lib64
    )
    scons DESTDIR=${pkgdir} "${scons_args[@]}" install
}
