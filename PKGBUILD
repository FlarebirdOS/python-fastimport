pkgname=python-fastimport
pkgver=0.9.16
pkgrel=1
pkgdesc="VCS fastimport/fastexport parser"
arch=('x86_64')
url="https://github.com/jelmer/python-fastimport"
license=('GPL-2.0-or-later')
depends=('python')
makedepends=(
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-wheel'
)
source=(https://github.com/jelmer/python-fastimport/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(0eb6115cf75de5547caf974bc07b7e424527c72c01ea7c03d2011bff7256996b)

build() {
    cd ${pkgname}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
