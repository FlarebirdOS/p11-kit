pkgname=(
    p11-kit
    libp11-kit
)
pkgbase=p11-kit
pkgver=0.25.10
pkgrel=2
pkgdesc="Loads and enumerates PKCS#11 modules"
arch=('x86_64')
url="https://p11-glue.freedesktop.org"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'coreutils'
    'libtasn1'
    'systemd-libs'
)
makedepends=(
    'bash-completion'
    'libffi'
    'meson'
    'systemd'
)
source=(https://github.com/p11-glue/p11-kit/releases/download/${pkgver}/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(a62a137a966fb3a9bbfa670b4422161e369ddea216be51425e3be0ab2096e408)

prepare() {
    cd ${pkgbase}-${pkgver}

    sed '20,$ d' -i trust/trust-extract-compat

    cat >> trust/trust-extract-compat << "EOF"
# Copy existing anchor modifications to /etc/ssl/local
/usr/libexec/make-ca/copy-trust-modifications

# Update trust stores
/usr/sbin/make-ca -r
EOF
}

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -Dtrust_paths=/etc/pki/anchors
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}

}

package_p11-kit() {
    depends+=("libp11-kit=${pkgver}-${pkgrel}")
    install=${pkgname}.install

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    ln -sfv /usr/libexec/p11-kit/trust-extract-compat ${pkgdir}/usr/bin/update-ca-certificates

    _pick libp11-kit ${pkgdir}/usr/include
    _pick libp11-kit ${pkgdir}/usr/lib64/{p11-kit-proxy.so,libp11-kit.*}
    _pick libp11-kit ${pkgdir}/usr/lib64/{pkcs11,pkgconfig}
    _pick libp11-kit ${pkgdir}/usr/share/p11-kit
}

package_libp11-kit() {
    pkgdesc+=" (library)"
    depends=(
        'glibc'
        'libffi'
        'libtasn1'
    )

    mv ${pkgname}/* ${pkgdir}
}
