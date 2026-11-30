# Maintainer: chulingera2025 <chulingera2025@gmail.com>
# Contributor: yjun <jerrysteve1101 at gmail dot com>
# Contributor: witt <1989161762 at qq dot com>
# Upstream AUR package: https://aur.archlinux.org/packages/todesk-bin

pkgname=todesk-unofficial
_pkgname=todesk
_binaryname=ToDesk
pkgver=5.2.4.0
pkgrel=1
pkgdesc="Remote control and team work (packaged from latest upstream deb)"
arch=('x86_64' 'aarch64')
url="https://github.com/chulingera2025/todesk-unofficial"
license=('custom')
depends=('gtk3'
         'libappindicator-gtk3'
         'libpulse'
         'libxtst'
         'nss'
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
source_aarch64=("https://dl.todesk.com/linux/${_pkgname}-v${pkgver}-arm64.deb")
sha256sums=('402b2db2586c723af990beb0f96249b9680880f4f30e58a7cbe7cbd20b979a0b')
sha256sums_x86_64=('c25419999601837b788dc9d8ce113e09633913abc9a7d707b5ce4fbb347bb2ff')
sha256sums_aarch64=('e74139e4cf5034461357d6de6de201448e24b66fe4e3a733f297e2038ce79862')

_install() {
  find ${@: 2} -type f -exec install -Dm$1 {} ${pkgdir}/{} \;
}

build() {
  mkdir -p "${srcdir}/build"

  # Upstream switched data.tar.zst to data.tar.xz in 5.2.x, so unpack
  # whichever compression the current release ships instead of hardcoding it.
  local _data
  for _data in "${srcdir}"/data.tar.*; do
    tar -xf "${_data}" -C "${srcdir}/build"
  done
}

package() {
  cd "${srcdir}/build/"

  # binary wrapper
  install -Dm755 usr/local/bin/${_pkgname} -t "${pkgdir}/usr/bin/"

  # binary & scripts
  install -Dm755 opt/${_pkgname}/bin/${_binaryname}{,_Service,_Session} -t "${pkgdir}/opt/${_pkgname}/bin"
  install -Dm755 opt/${_pkgname}/bin/CrashReport -t "${pkgdir}/opt/${_pkgname}/bin"

  # lib
  # bundled libraries for hardware video encode
  cp -a opt/${_pkgname}/bin/*.so* "${pkgdir}/opt/${_pkgname}/bin/"
  # Fallback copies of xcb / pipewire libraries. The client links against them
  # through RPATH=$ORIGIN, so todesk.install symlinks them into bin/ only when
  # the system does not already provide a matching library.
  cp -a opt/${_pkgname}/lib "${pkgdir}/opt/${_pkgname}/"

  # icon
  # find opt/${_pkgname}/res -maxdepth 1 -type f -exec install -Dm644 {} ${pkgdir}/{} \;
  _install 644 opt/${_pkgname}/res -maxdepth 1

  # config
  # empty dir
  install -dm755 "${pkgdir}/opt/${_pkgname}/config"

  # desktop entry: drop the deprecated Encoding key and normalize the
  # desktop entry specification version (upstream writes the app version there)
  sed -i -e '/^Encoding=/d' -e 's/^Version=.*/Version=1.5/' usr/share/applications/${_pkgname}.desktop
  install -Dm644 usr/share/applications/${_pkgname}.desktop -t "${pkgdir}/usr/share/applications"

  # systemd service
  install -Dm644 etc/systemd/system/${_pkgname}d.service -t "${pkgdir}/usr/lib/systemd/system"

  # icon
  # find usr/share/icons -type f -exec install -Dm644 {} ${pkgdir}/{} \;
  _install 644 usr/share/icons

  # license
  install -Dm644 "${srcdir}/license.html" -t "${pkgdir}/usr/share/licenses/${pkgname}/"
}
# vim: set sw=2 ts=2 et:
