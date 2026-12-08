# Maintainer: Shadichy <shadichy@example.invalid>
#
# Arch Linux packaging for ChromiumOS libchrome (chromeos-base/libchrome).
#
# Build via platform2-arch-build with USE="crypto dbus mojo" (the flags the
# ebuild enables by default).  package() replicates libchrome-9999.ebuild:107-148.

pkgname=cros-libchrome
pkgver=1746509
pkgrel=3
pkgdesc='Chrome base/ and dbus/ libraries extracted for use on Chrome OS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform/libchrome'
license=('BSD-3-Clause')
depends=('abseil-cpp' 'glib2' 'grpc' 'libevent' 'openssl' 'protobuf' 're2' 'double-conversion'
         'cros-perfetto' 'cros-perfetto-sdk')
install=cros-libchrome.install
makedepends=('cros-common-mk' 'cros-modp_b64' 'cros-perfetto' 'cros-perfetto-sdk' 'gn' 'ninja' 'clang' 'lld' 'gtest' 'python')
source=(
    'libchrome::git+https://chromium.googlesource.com/chromiumos/platform/libchrome#commit=2979858a896615f73fd37795b9fd5041db31da20'
)
sha256sums=('SKIP')

_local_src_dir=""

_resolve_local_src() {
    local _c
    _local_src_dir=""
    for _c in \
        "${CROS_LOCAL_SRC:-}/tree/src/platform/libchrome" \
        "${CROS_LOCAL_SRC:-}/src/platform/libchrome" \
        "${CROS_LOCAL_SRC:-}/platform/libchrome" \
        "${CROS_LOCAL_SRC:-}/tree/src/platform2/libchrome"; do
        test -d "${_c}" && _local_src_dir="${_c}"
    done
    return 0
}

_resolve_local_src
_patch_sources=(
    '0001-mojo-mojom-bindings-public-deps.patch'
    '0002-mojo-type-mappings-empty-sources.patch'
    '0003-drop-xclang-only-flag.patch'
    '0004-trace-log-unused-testing-var.patch'
    '0005-crypto-secure-hash-openssl3-deprecated.patch'
    '0006-mojom-stubdispatch-declaration.patch'
    '0007-ipcz-absl-mutexlock-ref.patch'
    '0008-ipcz-absl-lock-unlock.patch'
    '0009-mojom-interface-stub-struct-dispatch.patch'
    '0010-file-tracing-const-this.patch'
    '0011-drop-perfetto-state-tracks.patch'
    '0012-drop-flow-named-scope.patch'
)
_patch_sha256sums=(
    'f4bb498602cacc5f68fd5b1767824d0bbb0ea228f85985c3dd6b5902566ecce7'
    '8873653071b8f19f01bf177922ff7a166d354c51289692fa1357007e74f31827'
    '7b4a73a3e3c49713b0974a399c39415d27097bf17a3ab9ed99fc6e928fbc7989'
    'c115ea07262e6cec3060c06a52fe082c8957e94eabc46e68510a26be7d6fbe16'
    'd07b20bdae9193afae22dc7bc28a2a092c8c1919706cd20227fc76d7eb246812'
    'e2c292dba1d3261994e481517b6eef1ee9f8067bc5b098dbc9924925bb4e1d1a'
    '66b12d906d1114bb9bd9e0befc00f1d4f2168c2a15f4e3d8f65774c4dac3fd80'
    'c5eca67b480d9f6fef4ce81c00f1cb0d0220850bc2dc85128a9cbcc2b933e2dc'
    '54df6a723deec8a35da7266ca27d5c70f0dfb924235871d8ed4341a0abafdf17'
    'b79f393dd5757c04b76d894c82c9998e44de343bbdb033a08d1074c2f4f08d49'
    'b246de745bd9db5724589fe3ef0088718267454900d7c97d0656ac9379d7c4c4'
    'f6c21f1ddda91e9e6aa61862ca2626ec04ef03a95fb4a44d311c3040118d19c8'
)
source=(
    'libchrome::git+https://chromium.googlesource.com/chromiumos/platform/libchrome#commit=2979858a896615f73fd37795b9fd5041db31da20'
    "${_patch_sources[@]}"
)
sha256sums=(
    'SKIP'
    "${_patch_sha256sums[@]}"
)
case "${_local_src_dir}" in
    ?*)
        source=("${_patch_sources[@]}")
        sha256sums=("${_patch_sha256sums[@]}")
        ;;
esac

_src_root() {
    local src_dir
    _resolve_local_src
    src_dir="${_local_src_dir:-${srcdir}/libchrome}"
    printf '%s\n' "${src_dir}"
}

prepare() {
    local src_dir
    src_dir="$(_src_root)"

    rm -rf "${srcdir}/work"
    cp -a -- "${src_dir}" "${srcdir}/work"
    cd "${srcdir}/work"

    # Replicates libchrome-9999.ebuild:68-86 (src_prepare).
    python3 libchrome_tools/apply_patches.py --ebuild
    python3 libchrome_tools/disable_warnings.py
    patch -p1 -l < "${srcdir}/0001-mojo-mojom-bindings-public-deps.patch"
    patch -p1 -l < "${srcdir}/0002-mojo-type-mappings-empty-sources.patch"
    patch -p1 -l < "${srcdir}/0003-drop-xclang-only-flag.patch"
    patch -p1 -l < "${srcdir}/0004-trace-log-unused-testing-var.patch"
    patch -p1 -l < "${srcdir}/0005-crypto-secure-hash-openssl3-deprecated.patch"
    # The generated header defines <Interface>StubDispatch; only add the
    # definition to the .cc when the header template does not.
    if ! grep -q "StubDispatch {" mojo/public/tools/bindings/generators/cpp_templates/interface_stub_declaration.tmpl 2>/dev/null; then
        patch -p1 -l < "${srcdir}/0006-mojom-stubdispatch-declaration.patch"
    fi
    patch -p1 -l < "${srcdir}/0007-ipcz-absl-mutexlock-ref.patch"
    patch -p1 -l < "${srcdir}/0008-ipcz-absl-lock-unlock.patch"
    if grep -q "^class {{export_attribute}} {{interface.name}}StubDispatch" mojo/public/tools/bindings/generators/cpp_templates/interface_stub_declaration.tmpl 2>/dev/null; then
        patch -p1 -l < "${srcdir}/0009-mojom-interface-stub-struct-dispatch.patch"
    fi
    patch -p1 -l < "${srcdir}/0010-file-tracing-const-this.patch"
    patch -p1 -l < "${srcdir}/0011-drop-perfetto-state-tracks.patch"
    patch -p1 -l < "${srcdir}/0012-drop-flow-named-scope.patch"

    # The upstream checkout vendors an incomplete perfetto; use the SDK we
    # build in cros-perfetto-sdk instead.
    if [[ -z "${_local_src_dir}" && -d "${srcdir}/work/third_party/perfetto/include" ]]; then
        rm -rf "${srcdir}/work/third_party/perfetto/include"
        mkdir -p "${srcdir}/work/third_party/perfetto"
        ln -s /usr/include/perfetto "${srcdir}/work/third_party/perfetto/include"
        echo "=== vendored perfetto headers -> cros-perfetto-sdk"
    fi
}

build() {
  # Build images can ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious for our builds.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
    cd "${srcdir}/work"
    # absl deprecates Mutex::Lock/Unlock; third_party code still uses them and
    # the build turns warnings into errors.
    export CXXFLAGS="${CXXFLAGS:-} -Wno-error=deprecated-declarations -Wno-deprecated-declarations"
    export CFLAGS="${CFLAGS:-} -Wno-error=deprecated-declarations -Wno-deprecated-declarations"
    # platform2.py --action=deviterate; products at ${srcdir}/out/Default.
    platform2-arch-build --pkg libchrome --out "${srcdir}" \
        --use-flags "crypto dbus mojo" --jobs "$(nproc)"
}

package() {
    local _f _p2_products="${srcdir}/out/Default"

    # === Replicates libchrome-9999.ebuild:107-108 (platform_src_install) ===
    # The ebuild installs headers into /usr/include/libchrome; the Arch package
    # roots them at /usr/include/base-1746509 with compat symlinks below.
    platform2-arch-build --pkg libchrome --src "${srcdir}/work" --out "${srcdir}" --action=install --use-flags "crypto dbus mojo" \
        | cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge

    # Root headers at the Arch-style versioned dir (ebuild: /usr/include/libchrome).
    rm -rf "${pkgdir}/usr/include/base-1746509"
    mv "${pkgdir}/usr/include/libchrome" "${pkgdir}/usr/include/base-1746509"
    ln -sfn base-1746509 "${pkgdir}/usr/include/libchrome"

    # === Replicates manual ebuild installs (libchrome-9999.ebuild:110-148) ===
    # dolib.so "${OUT}"/lib/libbase*.so
    for _f in "${_p2_products}/lib/libbase"*.so; do
        install -Dm755 "${_f}" "${pkgdir}/usr/lib/$(basename "${_f}")"
    done
    ln -sfn libbase-core.so "${pkgdir}/usr/lib/libbase.so"
    # dolib.a "${OUT}"/libbase*.a
    for _f in "${_p2_products}/libbase"*.a; do
        install -Dm644 "${_f}" "${pkgdir}/usr/lib/$(basename "${_f}")"
    done
    # doins "${OUT}"/obj/libchrome/libchrome*.pc
    for _f in "${_p2_products}/obj/libchrome/libchrome"*.pc; do
        install -Dm644 "${_f}" "${pkgdir}/usr/lib/pkgconfig/$(basename "${_f}")"
    done
    # Ensure libchrome.pc exports all base sub-libraries so downstream consumers don't encounter undefined symbols
    sed -i 's/^Libs: -lbase -lpthread/Libs: -lbase -lbase-dbus -lbase-crypto -lbase-policy -lpthread/' \
        "${pkgdir}/usr/lib/pkgconfig/libchrome"*.pc
    # use mojo: dolib.so "${OUT}"/lib/libmojo.so + doins "${OUT}"/obj/libchrome/libmojo.pc
    install -Dm755 "${_p2_products}/lib/libmojo.so" "${pkgdir}/usr/lib/libmojo.so"
    install -Dm644 "${_p2_products}/obj/libchrome/libmojo.pc" "${pkgdir}/usr/lib/pkgconfig/libmojo.pc"
    # use mojo: mojom generator scripts (libchrome-9999.ebuild:127-147)
    install -d -m0755 "${pkgdir}/usr/src/libmojo/mojo"
    cp -a -- "${srcdir}/work/mojo/public/tools/bindings/." "${pkgdir}/usr/src/libmojo/mojo/"
    cp -a -- "${srcdir}/work/mojo/public/tools/mojom/." "${pkgdir}/usr/src/libmojo/mojo/"
    cp -a -- "${srcdir}/work/build/action_helpers.py" \
        "${srcdir}/work/build/gn_helpers.py" \
        "${srcdir}/work/build/zip_helpers.py" \
        "${pkgdir}/usr/src/libmojo/mojo/"
    cp -a -- "${srcdir}/work/build/android/gyp/util" "${pkgdir}/usr/src/libmojo/mojo/"
    cp -a -- "${srcdir}/work/build/android/pylib" "${pkgdir}/usr/src/libmojo/mojo/"
    install -Dm755 "${srcdir}/work/libchrome_tools/mojom_generate_type_mappings.py" \
        "${pkgdir}/usr/src/libmojo/mojo/mojom_generate_type_mappings.py"
    install -d -m0755 "${pkgdir}/usr/src/libmojo/third_party"
    cp -a -- "${srcdir}/work/third_party/jinja2" \
        "${srcdir}/work/third_party/markupsafe" \
        "${srcdir}/work/third_party/ply" \
        "${pkgdir}/usr/src/libmojo/third_party/"
    # fperms +x (libchrome-9999.ebuild:144-147)
    chmod +x \
        "${pkgdir}/usr/src/libmojo/mojo/generate_type_mappings.py" \
        "${pkgdir}/usr/src/libmojo/mojo/mojom_bindings_generator.py" \
        "${pkgdir}/usr/src/libmojo/mojo/mojom_parser.py"
    # install_basever (libchrome-9999.ebuild:1423-1426): BASE_VER -> /usr/share/libchrome
    install -Dm644 "${srcdir}/work/BASE_VER" "${pkgdir}/usr/share/libchrome/BASE_VER"
    install -Dm644 "${startdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

    # The Forgejo Arch repo truncates a package's file list at 64 KiB, which
    # corrupts the whole index. Ship the two big source/header trees as a
    # payload that the install hook unpacks.
    install -dm755 "${pkgdir}/usr/share/cros-libchrome"
    ( cd "${pkgdir}" && tar --sort=name --owner=0 --group=0 -cf - \
        usr/include/base-1746509 usr/src/libmojo ) \
        | zstd -19 -q -o "${pkgdir}/usr/share/cros-libchrome/headers.tar.zst"
    rm -rf "${pkgdir}/usr/include/base-1746509" "${pkgdir}/usr/include/libchrome" \
           "${pkgdir}/usr/src/libmojo"
}
