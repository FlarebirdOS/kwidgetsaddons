pkgname=kwidgetsaddons
pkgver=6.19.0
pkgrel=1
pkgdesc="Addons to QtWidgets"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'python-build'
    'python-pyside6'
    'python-setuptools'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(622a96f697f83b8cf0e2abe870b3648afce10150cbebfb46cb3769b77a69867a)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
        -D BUILD_PYTHON_BINDINGS=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
