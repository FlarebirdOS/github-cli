pkgname=github-cli
pkgver=2.78.0
pkgrel=1
pkgdesc="The GitHub CLI"
arch=('x86_64')
url="https://github.com/cli/cli"
license=("MIT")
depends=(
    'glibc'
    'mailcap'
)
makedepends=('go')
source=(https://github.com/cli/cli/archive/v${pkgver}/cli-${pkgver}.tar.gz)
sha256sums=(9eeb969222a92bdad47dded2527649cd467a6e2321643cc30e1f12d00490befe)

prepare() {
    cd cli-${pkgver}

    # TODO: These tests invoke the TTY and our container *really* does not like that
    rm pkg/cmd/auth/login/login_test.go
    # Drop tests that invoking 3rd party server processes
    rm pkg/cmd/search/shared/shared_test.go \
       internal/codespaces/rpc/invoker_test.go
}

build() {
    cd cli-${pkgver}

    export GO111MODULE=on
    export GOPROXY=https://goproxy.cn

    export CGO_CPPFLAGS="${CPPFLAGS}"
    export CGO_CFLAGS="${CFLAGS}"
    export CGO_CXXFLAGS="${CXXFLAGS}"
    export CGO_LDFLAGS="${LDFLAGS}"
    export GOFLAGS='-buildmode=pie -trimpath -mod=readonly -modcacherw'

    make GH_VERSION="v${pkgver}" bin/gh manpages
    bin/gh completion -s bash | install -Dm0644 /dev/stdin share/bash-completion/completions/gh
    bin/gh completion -s zsh  | install -Dm0644 /dev/stdin share/zsh/site-functions/_gh
    bin/gh completion -s fish | install -Dm0644 /dev/stdin share/fish/vendor_completions.d/gh.fish

}

package() {
    cd cli-${pkgver}

    make DESTDIR=${pkgdir} prefix=/usr install

    cp -r share/ ${pkgdir}/usr
}
