# Maintainer: chulingera2025 <chulingera2025@gmail.com>
# Contributor: yjun <jerrysteve1101 at gmail dot com>
# Contributor: witt <1989161762 at qq dot com>
# Upstream AUR package: https://aur.archlinux.org/packages/todesk-bin

pkgname=todesk-unofficial
_pkgname=todesk
_binaryname=ToDesk
pkgver=4.9.6.0
pkgrel=1
pkgdesc="Remote control and team work (x86_64 only, packaged from latest upstream deb)"
arch=('x86_64')
url="https://github.com/chulingera2025/todesk-unofficial"
license=('custom')
depends=('gtk3'
         'libappindicator-gtk3'
         'libpulse'
         'libxtst'
         'nss'
         'xcb-util'
         'xcb-util-wm'
         'xcb-util-keysyms'
         'noto-fonts-cjk')
makedepends=('wget' 'tar')
provides=('todesk')
conflicts=('todesk' 'todesk-bin' 'todesk-appimage')
# !strip: strip could generate error.
# --->
# strip: error: the input file './opt/todesk/bin/todesk' has no sections
# strip: error: the input file './opt/todesk/bin/todeskd' has no sections
#
# emptydirs: leave /opt/todesk/config empty dir
options=('!strip' 'emptydirs')
DLAGENTS=("https::/usr/bin/wget -U 'Mozilla' -O %o %u")
install="${_pkgname}.install"
source=('license.html')
source_x86_64=("https://dl.todesk.com/linux/${_pkgname}-v${pkgver}-amd64.deb")
sha256sums=('402b2db2586c723af990beb0f96249b9680880f4f30e58a7cbe7cbd20b979a0b')
sha256sums_x86_64=('b7e2a0894996ee4e34fcb3ddfb39692c72943c05b133a73af49f48043d7dac16')

_install() {
  find ${@: 2} -type f -exec install -Dm$1 {} ${pkgdir}/{} \;
}

build() {
  mkdir -p ${srcdir}/build

  [ -f "${srcdir}/data.tar.xz"  ] && tar -xf ${srcdir}/data.tar.xz -C ${srcdir}/build
  [ -f "${srcdir}/data.tar.zst"  ] && tar -xf ${srcdir}/data.tar.zst -C ${srcdir}/build
}

package() {
  cd ${srcdir}/build/

  # binary wrapper
  install -Dm755 usr/local/bin/${_pkgname} -t ${pkgdir}/usr/bin/

  # binary & scripts
  install -Dm755 opt/${_pkgname}/bin/${_binaryname}{,_Service,_Session} -t ${pkgdir}/opt/${_pkgname}/bin
  install -Dm755 opt/${_pkgname}/bin/CrashReport -t ${pkgdir}/opt/${_pkgname}/bin

  # lib
  # bundled libaray for hardware video encode
  cp -a --no-preserve=ownership opt/${_pkgname}/bin/*.so* ${pkgdir}/opt/${_pkgname}/bin/
  # _install 644 opt/${_pkgname}/bin -name libzrtc.so

  # icon
  # find opt/${_pkgname}/res -maxdepth 1 -type f -exec install -Dm644 {} ${pkgdir}/{} \;
  _install 644 opt/${_pkgname}/res -maxdepth 1

  # config
  # empty dir
  install -dm755 ${pkgdir}/opt/${_pkgname}/config

  # desktop entry
  sed -i -e '/^Encoding=/d' -e 's/^Version=.*/Version=1.5/' usr/share/applications/${_pkgname}.desktop
  install -Dm644 usr/share/applications/${_pkgname}.desktop -t ${pkgdir}/usr/share/applications

  # systemd service
  install -Dm644 etc/systemd/system/${_pkgname}d.service -t ${pkgdir}/usr/lib/systemd/system 

  # icon
  # find usr/share/icons -type f -exec install -Dm644 {} ${pkgdir}/{} \;
  _install 644 usr/share/icons

  # license
  install -Dm644 ${srcdir}/license.html -t ${pkgdir}/usr/share/licenses/${pkgname}/
}
# vim: set sw=2 ts=2 et:
