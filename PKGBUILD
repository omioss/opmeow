pkgname=opmeow
pkgver=1.0.0
pkgrel=1
pkgdesc='Fill the terminal with a repeated phrase'
arch=('any')
url='https://github.com/omioss/opmeow'
license=('MIT')
depends=('python')
source=(
  "$pkgname::https://raw.githubusercontent.com/omioss/$pkgname/v$pkgver/opmeow"
  "LICENSE::https://raw.githubusercontent.com/omioss/$pkgname/v$pkgver/LICENSE"
)
sha256sums=('24201eb3bd568866d94bb8b93527b7f47487e0d521bff730612aee5e898c73fd' '3771b8ad3d67eca695198289db47b298aeca7cfef0ecf78292e3422f5d5bbbea')

package() {
  install -Dm755 "$srcdir/opmeow" "$pkgdir/usr/bin/opmeow"
  install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}