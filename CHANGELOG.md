# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2026.12] - 2026-12-31

### Changed

- Start the 2026.12 release, codenamed `Shetland`, and bump IMG_VERSION to
  26.12.0 (meta-yoe, kas)
- Update the README release notes for 7.2.2 and the documented
  LAYERSERIES_COMPAT (meta-tegra)
- Add argcomplete support for most bitbake programs, bump the version to 2.21.0,
  prefer bsdunzip from libarchive when unpacking zip files and fix netrc
  authentication in the wget fetcher under pseudo (bitbake)
- Find layers with the new layer format in scripts/machine-summary (meta-arm)
- Split out the imx-secure-enclave test programs, set FIT entry points for
  i.MX91 and i.MX95, add missing NXP Wi-Fi package mappings and drop pulseaudio
  support (meta-freescale)
- Add the Purwa IoT EVK machine, Monaco and Lemans Draco EVK device trees and
  CAMX overlays, a nord RRD variant, an Eliza EVK initramfs image and the
  camxmetadata and qdte-lite recipes, migrate the QTEE TAs to qtee-tas, run
  OP-TEE as an FF-A partition on shikra, move the capsule recipes to dynamic
  layers and upgrade qairt-sdk to 2.53.0, the camxlib libraries, camx-dlkm,
  OP-TEE, TF-A and boot firmware (meta-qcom)
- Add a riscv-tune-selftests workflow and fix the quick start docs (meta-riscv)
- Migrate to the new layer format (meta-rockchip, meta-security)
- Create S before copying sw-description in swupdate-image (meta-swupdate)
- Update tensorrt to 11.4 and add a missing libnvidia-container dependency
  (meta-tegra)
- Upgrade go to 1.27.5, mesa to 26.3.1, sqlite3 to 3.55.0, python3-cryptography
  to 51.0.1, pipewire to 1.6.12 (with rewritten dynamic packaging),
  wpa_supplicant to 2.12.2, xz to 5.8.5, libpam to 1.7.4, libcap-ng to 1.0, kmod
  to 34.4 and vim to 9.2.1470, pull glibc 2.44 stable branch updates, remove zip
  and 7zip support in favour of bsdtar for .zip archives, sign U-Boot with
  rsa3072 keys added through fdt_add_pubkey, add an rm-work config fragment,
  libxcrypt ptests, systemd-boot Type #1 entries for unified kernel images and a
  native gtk-update-icon-cache, and drop many obsolete patches (oe-core)
- Security fixes for sudo (CVE-2026-82474 regression), libsndfile1
  (CVE-2026-37555, CVE-2022-33065), tar (CVE-2026-5704 regression) and cpio
  (CVE-2026-66484 regression) (oe-core)
- Upgrade samba to 4.25.3, apache2 to 2.4.72, nginx to 1.30.9, nodejs to
  26.15.0, mongodb to 7.0.50, valkey to 9.2.2, unbound to 1.26.3, rsyslog to
  8.2612.1, redis to 8.12.2, libabigail to 3.1, capnproto to 1.6.1, miniupnpd to
  2.3.12, vulkan-cts to 1.4.7.2, tclap to 1.6.0 and about 40 python3 recipes,
  add ggml, whisper-cpp, whisper-models, sysledctl, zip (moved from oe-core) and
  eight PostgreSQL extension recipes, fetch many recipes over https, fix the bcc
  ptests and riscv64 support and fix a racy libgpiod edge-event ptest (meta-oe,
  meta-python, meta-networking, meta-webserver, meta-multimedia)
- Security fixes for samba (CVE-2026-110538, CVE-2026-120972, CVE-2026-126983,
  CVE-2026-120378), apache2 (CVE-2026-58577, CVE-2026-141404, CVE-2026-140065,
  CVE-2026-138785, CVE-2026-138782), nginx (CVE-2026-137663, CVE-2026-141128,
  CVE-2026-141132, CVE-2026-141133, CVE-2026-141135, CVE-2026-141138) and
  psqlodbc (CVE-2026-149018, CVE-2026-149019, CVE-2026-149020) (meta-networking,
  meta-webserver, meta-oe)
- Set BB_GENERATE_MIRROR_TARBALLS, INITRAMFS_IMAGE_BUNDLE, task flags and
  similar switches to `True` or `False` in the distro and project configs;
  BitBake now rejects values such as `"1"` for them, so local configs may need
  the same change (meta-yoe)
- Add native support for boolean variables and flags with getBool() and
  getBoolFlag(), speed up runqueue worker polling and task dependency data
  handling, fix a deferred task performance regression and retry on transient
  GCS fetch errors (bitbake)
- Convert variables and flags to booleans and add a convert-boolean-variables
  script to help other layers, move unzip to meta-oe, drop pycryptodomex in
  favour of pycryptodome, merge several python3 module packages into
  python3-core, add perl-generators-native with a perl-rdeps QA check, the
  dlopen-rdepends and ptest-skip-executable classes, a vulkan-wsi-layer recipe
  and `bitbake-layers show-distros`, support multiple kernels and custom
  configurations in FIT images, run the kea daemons unprivileged, build ppp
  without OpenSSL by default and drop many obsolete patches (oe-core)
- Upgrade clang/llvm to 23.1.8, python3 to 3.15.3, linux-yocto 6.18 to 6.18.67,
  boost to 1.93.0, curl to 8.24.0, bind to 9.20.32, cups to 2.4.21, dbus to
  1.16.6, flex to 2.7.18, gnupg to 2.5.25, rpm to 6.1.1, less to 710, procps to
  4.0.8, python3-pycryptodome to 4.7.0, python3-lxml to 6.2.1 and vim to
  9.2.1563, default the target clang and gcc to the tune's -march and -mabi on
  RISC-V and backport a gcc ext-dce fix (oe-core)
- Security fixes for curl (CVE-2026-111480, CVE-2026-111481, CVE-2026-111482,
  CVE-2026-111483, CVE-2026-111484, CVE-2026-111878, CVE-2026-111950,
  CVE-2026-111951, CVE-2026-111952, CVE-2026-111953, CVE-2026-111954,
  CVE-2026-115528, CVE-2026-115529, CVE-2026-124332, CVE-2026-124333,
  CVE-2026-124334, CVE-2026-124335, CVE-2026-125700, CVE-2026-125701), busybox
  (CVE-2026-88830, CVE-2026-88831, CVE-2026-88832, CVE-2026-88834,
  CVE-2026-88839, CVE-2026-88840, CVE-2026-108119, CVE-2026-124742), dbus
  (CVE-2026-94422, CVE-2026-128885, CVE-2026-128886, CVE-2026-128987,
  CVE-2026-129257, CVE-2026-143951, CVE-2026-143952), python3 (CVE-2026-16052,
  CVE-2026-103995, CVE-2026-107784, CVE-2026-115559, CVE-2026-115791,
  CVE-2026-116566), rpm (CVE-2026-84837, CVE-2026-84838, CVE-2026-95519,
  CVE-2026-95520, CVE-2026-95521, CVE-2026-103242), vim (CVE-2026-154491,
  CVE-2026-155333, CVE-2026-155334, CVE-2026-155335, CVE-2026-155336,
  CVE-2026-155337), cups (CVE-2026-107655, CVE-2026-107885, CVE-2026-118978),
  grub (CVE-2026-103945), perl (CVE-2026-148636), shadow (CVE-2026-150246),
  speexdsp (CVE-2026-150761) and sudo (CVE-2026-150135) (oe-core)
- Upgrade grpc to 1.86.0, php to 8.6.1, nodejs to 26.15.1, samba to 4.25.4, krb5
  to 1.22.5, wolfssl to 5.9.6, wireshark to 4.6.11, tbb to 2023.3.0, webkitgtk3
  to 2.54.6, freerdp3 to 3.35.0, asio to 1.40.0, castxml to 0.9.0, cockpit to
  375, hdf5 to 2.3.1, ostree to 2026.8, simpleiot to 0.37.0, zabbix to 8.0.1,
  python3-glances to 5.0.1, python3-scikit-build to 1.0.1, python3-zeep to
  5.0.0, python3-protobuf to 7.37.1 and over 100 more recipes, add agec,
  fatrace, llama-cpp, whisper-vad-models, a BSD-licensed stdbuf, unzip (moved
  from oe-core), python3-aiortsp, python3-asyncpg, python3-dpkt,
  python3-meteorjson, python3-meteorjson-orjson, python3-python-sbom-backend and
  python3-pyzipper, add ptests for rsinit, uutils-coreutils and whisper-cpp, fix
  flaky libgpiod, sdbus-c++ and kernel-selftest ptests and convert variables and
  flags to booleans (meta-oe, meta-python, meta-networking, meta-webserver,
  meta-multimedia, meta-filesystems, meta-gnome, meta-initramfs, meta-perl,
  meta-xfce)
- Security fixes for samba and libtalloc (CVE-2026-151236), samba
  (CVE-2026-120375, CVE-2026-125632, CVE-2026-125636, CVE-2026-135112,
  CVE-2026-135113, CVE-2026-135115, CVE-2026-142144, CVE-2026-142145,
  CVE-2026-142146, CVE-2026-142147, CVE-2026-142149, CVE-2026-154252,
  CVE-2026-154253, CVE-2026-154254), hostapd (CVE-2026-151535, CVE-2026-156770,
  CVE-2026-156771, CVE-2026-156773, CVE-2026-156774, CVE-2026-156776), krb5
  (CVE-2026-131917, CVE-2026-131918, CVE-2026-137717, CVE-2026-138338,
  CVE-2026-144713, CVE-2026-144714, CVE-2026-144716, CVE-2026-155441), proftpd
  (CVE-2026-145552, CVE-2026-145553, CVE-2026-145554, CVE-2026-145555,
  CVE-2026-149063), wireshark (CVE-2026-152830 to CVE-2026-152845,
  CVE-2026-153957), dnsmasq (CVE-2026-149676) and netdata (CVE-2026-146587)
  (meta-networking, meta-oe, meta-webserver)
- Security fixes for wolfssl (19 CVEs, including CVE-2026-150191,
  CVE-2026-150192 and CVE-2026-155377), php (CVE-2024-8928, CVE-2026-128988,
  CVE-2026-150185, CVE-2026-150387, CVE-2026-150630, CVE-2026-150690,
  CVE-2026-150691, CVE-2026-150728, CVE-2026-150739, CVE-2026-151055,
  CVE-2026-151056, CVE-2026-151070, CVE-2026-151083, CVE-2026-151112,
  CVE-2026-151113), hdf5 (CVE-2026-120759, CVE-2026-120760, CVE-2026-159030,
  CVE-2026-159040, CVE-2026-159041, CVE-2026-159042, CVE-2026-159043,
  CVE-2026-159044, CVE-2026-159045, CVE-2026-159087), psqlodbc (CVE-2026-159032
  to CVE-2026-159039), pgbouncer (CVE-2026-145678, CVE-2026-145679,
  CVE-2026-145680), opencv (CVE-2026-135290, CVE-2026-137083), nodejs
  (CVE-2026-143945), iperf3 (CVE-2026-148288), libcdio (CVE-2026-146825), libraw
  (CVE-2026-150718), libvncserver (CVE-2026-157866), liberror-perl
  (CVE-2026-119252), libunicode-linebreak-perl (CVE-2026-8594), python3-glances
  (CVE-2026-33641), python3-reportlab (CVE-2026-149215, CVE-2026-149218) and
  python3-svglib (CVE-2026-155794) (meta-oe, meta-networking, meta-perl,
  meta-python)
- Update arm-toolchain to 16.2.rel1, use the latest TF-A, SCP and EDK2 sources
  on rdn2 and u-boot 2026.10 on corstone1000 (meta-arm)
- Upgrade linux-imx, linux-qoriq, u-boot-imx, imx-atf and imx-mkimage to
  LF6.18.54-2.2.0, linux-fslc to 7.3.9, linux-fslc-lts to 6.18.68, qoriq-atf to
  2.14, firmware-imx to 8.34 and firmware-ele-imx to 3.1.0, move the i.MX card
  configuration from alsa-lib to imx-alsa-conf, stop shipping a generic
  /etc/asound.conf and migrate to the new layer format (meta-freescale)
- Remove the lx2160acex7 machine, add the cubox-i SoM v1.5 device trees and
  migrate to the new layer format (meta-freescale-3rdparty)
- Upgrade linux-intel and linux-intel-rt to 6.18.66, intel-microcode to
  20261110, intel-compute-runtime to 26.44.40734.8, intel-graphics-compiler to
  2.43.9, level-zero to 1.36.0, onednn to 3.14.2 and opencl-clang to 23.1.0, add
  the prebuilt intel-npu-compiler, enable the NPU in openvino-inference-engine
  and migrate to the new layer format (meta-intel)
- Update linux-qcom-next to 7.4-rc4, linux-qcom-6.18 to 6.18.63 and u-boot-qcom
  to v2027.01-rc3, upgrade qcom-adreno to 1.907.2, camera-service to 1.0.9,
  TF-A, OP-TEE and boot firmware, add Adreno X2-45 support to mesa and migrate
  to the new layer format (meta-qcom)
- Load the kernel from the bootflow device in rpi-u-boot-scr and boot only after
  a successful load, enable the rtc machine feature on raspberrypi5, drop the
  synaptics-killswitch license flag and allow disabling RPi 3 x64 audio
  (meta-raspberrypi)
- Add the milkv-pioneer machine and a RustSBI recipe, upgrade linux-mainline to
  7.4 and update the K1 and K3 boot components (meta-riscv)
- Update swupdate to 2026.12.1 and swugenerator to 0.10 (meta-swupdate)
- Enable the fTPM by default on tegra234 and the TPM dispatcher on tegra264,
  package the BL31 and FSI firmware on tegra264, add the python3-tensorrt-lean
  and python3-tensorrt-dispatch recipes and fix FDTOVERLAYS parsing in
  l4t-extlinux-config (meta-tegra)
- Upgrade python3-jetson-stats to 7.3.0 (meta-tegra-community)
- Add initial Linux 7.3 and U-Boot 2027.01 support, package the TAS67CD-AEC
  overlay on am62dxx-evm and migrate to the new layer format (meta-ti)
- Convert variables and flags to booleans (meta-arm, meta-freescale,
  meta-freescale-3rdparty, meta-intel, meta-raspberrypi, meta-riscv,
  meta-rockchip, meta-swupdate, meta-tegra, meta-tegra-community, meta-ti)
- Upgrade simpleiot to 0.38.0 and python3-py7zr to 1.1.5, add 32 python3 recipes
  to the ptest package lists and fix their ptests, fix loading ImageMagick in
  python3-wand and exempi in python3-python-xmp-toolkit on musl, add missing
  runtime dependencies to python3-bumble, python3-devtools, python3-matplotlib
  and python3-screeninfo and fix libgpiod edge-event ptests failing under load
  (meta-oe, meta-python)
- simpleiot now keeps history for one year by default and deletes older history
  after the upgrade; set `SIOT_STORE_MAX_AGE` before the first start to keep it
  (meta-oe)
- Security fixes for python3-py7zr (GHSA-v7rv-29hq-cmgw, GHSA-mhmq-gpmw-5w7g,
  GHSA-xjxc-8p8p-5f4q) (meta-python)
- Move rpidistro-ffmpeg to dynamic-recipes as it needs meta-oe and disable its
  ffplay by default, allow machines to override the U-Boot entry point and load
  address, add a native build of rpi-eeprom, accept any whitespace in
  KERNEL_DEVICETREE and do not create /etc/sysctl.conf on systemd images
  (meta-raspberrypi)
- Fix parsing of recipes which inherit swupdate by using booleans in the class
  (meta-swupdate)
- Upgrade git to 2.98.0, shadow to 4.21.1, debianutils to 5.25, man-pages to
  6.21, python3-maturin to 1.17.1, python3-pygments to 2.21.1 and
  libconvert-asn1-perl to 0.39, pull glibc 2.44 stable branch updates, stop
  sstate-cache-management from treating glibc and musl objects as duplicates,
  order systemd-networkd and TPM2 storage setup after a volatile /var/lib, fix a
  crash and a leak in opkg and fix the script launchers generated by python3-pip
  (oe-core)
- Security fixes for glibc (CVE-2026-136270, CVE-2026-145112, CVE-2026-146837,
  CVE-2026-146838, CVE-2026-148716), python3-urllib3 (CVE-2026-141412,
  CVE-2026-141413, CVE-2026-141414, CVE-2026-141415), libtimedate-perl
  (CVE-2026-123098) and shadow (user names made of digits in newuidmap and
  newgidmap) (oe-core)
- Upgrade python3-sqlalchemy to 2.1.10, pgpool2 to 4.8.0, dav1d to 1.6.0, ngtcp2
  to 1.27.1, libnvme to 1.17.1, orafce to 4.17.4, xfce4-session to 4.21.3,
  python3-fastapi to 0.169.0, python3-typer to 0.30.1 and about 20 more recipes,
  add iio-sensor-proxy, python3-contourpy, python3-pyrate-limiter and
  python3-striprtf, enable WebP support in python3-pillow, link duktape with
  libm so that polkitd starts on glibc, and install the polkit service and D-Bus
  configuration by default again (meta-oe, meta-python, meta-networking,
  meta-multimedia, meta-xfce)
- Add ptests for canopenterm, canvenient and function2, run eight more existing
  ptests in CI, enable the protobuf and xmlsec1 ptests again and fix flaky
  canopenterm and python3-scrypt ptests (meta-oe, meta-python)
- python3-sqlalchemy now uses psycopg 3 instead of psycopg2 for plain
  `postgresql://` URLs, pgpool2 drops version 2 of the frontend/backend
  protocol, xfce4-session drops Wayland support for compositors other than xfwl4
  and the conserver-convert package is gone (meta-python, meta-networking,
  meta-xfce, meta-oe)
- libupnp only answers searches from the local network, and applications must no
  longer escape the values they pass to `UpnpNotify()` and
  `UpnpAcceptSubscription()` (meta-multimedia)
- Security fixes for python3-python-dotenv (CVE-2026-142609), libupnp
  (GHSA-7qwx-x94j-m432, GHSA-wv22-4rqj-m9xr, GHSA-4rq8-p546-hqx2,
  GHSA-r59f-p25m-x9jx), imagemagick (GHSA-56mx-r2hr-m3rm, GHSA-m456-xfwq-59h8,
  GHSA-6pmr-m365-xqfx), conserver, openipmi, webmin and python3-canmatrix
  (meta-oe, meta-python, meta-networking, meta-webserver, meta-multimedia)
- Update linux-qcom-6.18 and linux-qcom-es-7.3 to the 20261224 release tags, let
  Wayland applications select the GPU with EGL_DEVICE_EXT in mesa, map the
  QCS6490 IDP board to its device tree in FIT images and fix a hang on SIGTERM
  in userspace-resource-manager (meta-qcom)
- Upgrade rpi-eeprom to v2026.12.02.1-2712 and fix corrupted rendering in mesa
  on v3d and vc4 (meta-raspberrypi)
- Upgrade can-utils to 2026.12, jasper to 4.3.0, freerdp3 to 3.35.1, xmlsec1 to
  1.3.14, castxml to 0.9.1, simpleiot to 0.38.2, libimobiledevice-glue to 1.4.0,
  python3-fastapi to 0.170.1, python3-huey to 3.6.0, python3-pikepdf to 10.20.0
  and 11 more recipes, fix a use after free in gupnp and fix another flaky
  libgpiod C++ ptest (meta-oe, meta-python, meta-perl, meta-xfce)
- xmlsec1 now rejects empty input to digest and signature transforms and limits
  the number of references and transforms it processes by default, and the
  jasper soname changes to `libjasper.so.8`, so its users need a rebuild
  (meta-oe)
- Security fixes for libio-socket-ssl-perl (CVE-2026-129891, CVE-2026-129892),
  jasper (GHSA-8r8j-p3f8-hq88) and freerdp3 (GHSA-j42h-58pj-5pfj) (meta-perl,
  meta-oe)
- Upgrade linux-fslc-imx to 6.18.71 (meta-freescale)
- Add the Draco EVK hexagon-dsp-binaries to the IQ-8275 and IQ-9075 EVK
  packagegroups, write contents.xml into each flash variant and fix wrong colors
  of YUV video buffers in mesa on freedreno (meta-qcom)
- Update the Qt 6.12 submodule revisions, add gRPC to the SDK for the qtgrpc
  example servers and fix the mingw32 builds of grpc, c-ares and openssl
  (meta-qt6)
- Add the raspberrypi-cm4-io-board machine, enforce the UART only on hardware
  which needs it and fix parsing of the kernel recipes by using
  INITRAMFS_IMAGE_BUNDLE as a boolean (meta-raspberrypi)

## [2026.11] - 2026-11-30

### Changed

- Start the 2026.11 release, codenamed `Rambouillet`, and bump IMG_VERSION to
  26.11.0 (meta-yoe, kas)
- Include the clang, go and rust toolchains in the SDK, and prefer the LLVM
  libunwind (from libcxx) when TC_CXX_RUNTIME selects the llvm runtime
  (meta-yoe)
- Add a bb.build API reference and a terms glossary to the documentation, and
  fix the -S lockedsigs help text (bitbake)
- Upgrade openssl to 4.1.0 with OpenSSL 4.1 fixes for sudo, python3-pyopenssl
  and python3-cryptography, upgrade openssh to 10.6p2, qemu to 11.1.3, cmake to
  4.5.0, weston to 16.0.2 (RDP backend now built against FreeRDP 3),
  wayland-protocols to 1.50, gtk4 to 4.24.1, expat to 2.10.0, kmod to 34.3,
  python3-pytest to 9.2.0, python3-pip to 26.3 and tzdata to 2026f, package
  dbus-daemon separately from the system bus units, fix python3 zipimport and
  sysconfig packaging, include SDK target packages in the SDK SBOM, keep
  dropbear host keys across package updates and fix lrzsz with clang 23
  (oe-core)
- Security fixes for alsa-lib (CVE-2026-96674, CVE-2026-96675) (oe-core)
- Add PySide6 and shiboken6 recipes for Qt 6.12.1 (meta-qt6)
- Upgrade openldap to 2.7.2, nss to 3.134, rocksdb to 11.13.2, graphviz to
  16.1.2, botan to 3.14.1, libsdl3 to 3.4.20, libwebsockets to 5.1.0, apache2 to
  2.4.70, python3-pillow to 13.0.0, python3-twisted to 26.10.0, libgpiod to
  2.3.2 and many other python and meta-oe packages, revive the mongodb build,
  add python3-proto-plus, python3-httpcore2, python3-truststore and a leancrypto
  kernel module recipe, drop python3-tomlkit and libfaketime now in oe-core and
  fix several python ptests (meta-oe, meta-python, meta-networking,
  meta-multimedia)
- Security fixes for hdf5 (CVE-2026-19023, CVE-2026-19024, CVE-2026-19026,
  CVE-2026-19027, CVE-2026-19028, CVE-2026-120689, CVE-2026-120754,
  CVE-2026-120755, CVE-2026-120756, CVE-2026-120757, CVE-2026-120758),
  libgphoto2 (CVE-2026-120451, CVE-2026-120452), ndpi (CVE-2026-116744), flatcc
  (CVE-2026-116733, CVE-2026-116734), assimp (CVE-2026-117608) and
  python3-pillow (CVE-2026-112393) (meta-oe, meta-python, meta-networking)
- Update OP-TEE and optee-ftpm to 4.11.0 and fix ICMP error handling in
  edk2-firmware (meta-arm)
- Add i.MX 937 FRDM support, add M7/M33 core images to the i.MX 943, 952 and
  8ULP boot containers, install ELE runtime firmware on i.MX 8ULP/943/95, enable
  EFI capsule authentication in u-boot-imx and bump linux-fslc-imx to
  LF6.18.37_2.1.0 (meta-freescale)
- Update linux-qcom-6.18 to v6.18.56 and linux-qcom-next to 7.3, add Gunyah
  build variants, RTSS mailbox, location-apis and qcom-metadata-editor recipes,
  upgrade camxlib, OP-TEE, TF-A and boot firmware, and enable efi, vfat and pci
  machine features by default on arm64 (meta-qcom)
- Package linux-firmware-rpidistro per machine, remove the deprecated omxplayer
  and picamera components and harden CI (meta-raspberrypi)
- Upgrade linux-mainline to 7.3.1, refresh the SpacemiT K3 kernel, U-Boot and
  firmware and add Zhihe A210 CI (meta-riscv)
- Update tpm2-tss to 4.2.0, python3-tpm2-pytss to 3.0.0 and ding-libs to 0.7.0
  (meta-security)
- Generate SWU files with the new swugenerator recipe and start swupdategui-rs
  on SysV init systems (meta-swupdate)
- Bump linux-yocto tegra metadata for 6.18.63 and fix tegrarcm and blkid
  handling in the flashing and init scripts (meta-tegra)
- Security fixes for edk2 (CVE-2026-97631) and linux-noble-nvidia-tegra
  (CVE-2026-98432) (meta-tegra)
- Cache compiled inline Python expressions in the datastore and fix an
  uninitialised variable in the fetcher (bitbake)
- Upgrade clang/llvm to 23.1.5, zlib to 1.4, lz4 to 1.11.1, git to 2.56.1,
  automake to 1.20, eudev to 3.3.0, bluez5 to 5.88, gstreamer to 1.28.9, ruby to
  4.0.9, xserver-xorg to 21.1.26, xwayland to 24.1.15 and python3-setuptools to
  84.2.1, generate SPDX from deploy tasks (replacing do_create_image_spdx), keep
  rootfs mtimes in ext2/3/4 images, write font caches that are valid in the
  final image, split out the rtl8125 firmware, add --run-tests to
  yocto-check-layer and fix the libsoup, elfutils, dbus and popt ptests
  (oe-core)
- Security fixes for sudo (CVE-2026-82474) and popt (CVE-2026-18839) (oe-core)
- Upgrade samba to 4.25.1, frr to 10.7.1, networkmanager to 1.58.1, nodejs to
  24.22.3, bpftool-native to 7.3.5, apache2 to 2.4.71, netdata to 2.13.0,
  corosync to 3.2.0, chrony to 4.9, autofs to 5.2.0, vsomeip to 3.8.0, rdma-core
  to 66.0, ndpi/ntopng to 6.0/7.0, gedit to 51.0, gimp to 3.2.8 and many other
  gnome and python packages, move cpprest and websocketpp to maintained forks,
  split cpufreq-bench out of cpupower into cpupower-bench, add pg-cron and a
  pgxs class for PostgreSQL extensions, and fix lld builds of fastfetch and
  libhugetlbfs (meta-oe, meta-python, meta-networking, meta-gnome,
  meta-webserver)
- Security fixes for tinyproxy (CVE-2026-125371) and apitrace (CVE-2026-126050)
  (meta-networking, meta-oe)
- Add i.MX 8M Plus, 8M Plus UltraLite, 8ULP, 91, 93, 93W, 943 and 95 board
  machine configurations from meta-imx, add a Mali/Mesa dual-driver mode with
  NXP's mesa 26.2.0.imx fork, update imx-gpu-sdk to 6.5.2 and ship the i.MX 95
  B1 ELE boot container (meta-freescale)
- Update linux-qcom-6.18 to v6.18.56 and camxlib to v1.0.61, upgrade the
  kaanapali, nord and shikra boot firmware, backport mesa support for Adreno
  X2-85, 850 and 845, and fix u-boot-qcom SPL clocks and booting under Gunyah
  without KVM (meta-qcom)
- Update the Corstone-1000 documentation for the 2026.11 release and add
  release, patch-age and unused-recipe scripts (meta-arm)
- Upgrade linux-mainline to 7.3.4 and recommend the RTL8125 firmware on Orange
  Pi R2S (meta-riscv)
- Fix buildpaths and rpaths QA issues in python3-shiboken6-generator (meta-qt6),
  truncate the SD card boot volume label to 11 characters (meta-raspberrypi) and
  improve the machine suffix documentation (meta-swupdate)
- Return the package identity of crate, gomod and npm URLs from the fetchers,
  verify checksums for file:// URLs, fetch S3 URLs via boto3 by default, fix a
  multiconfig runqueue deadlock, improve deferred task sorting and group Toaster
  command line builds by TOASTER_PROJECT (bitbake)
- Upgrade python3 to 3.15.2, rust to 1.100.0, go to 1.27.4, webkitgtk to 2.54.3,
  ffmpeg to 9.1, grub to 2.16, rpm to 6.1.0, dnf to 5.4.7.0 (DNF5, dropping
  libdnf and libcomps), systemd to 262.2, dbus to 1.16.4, harfbuzz to 15.2.0,
  groff to 1.25.0, makedumpfile to 1.8.0, utfcpp to 5.0.0 and ConsoleKit to
  ConsoleKit2 2.0.0, update linux-yocto to v7.2.15 and v6.18.63 and
  linux-yocto-dev to v7.4, pull musl master and glibc 2.44 stable updates, add
  rva20u64, rva22u64 and rva23u64 RISC-V profile tunes, support musl multilib,
  compile python3 .pyc files at packaging time, list npm shrinkwrap dependencies
  in SRC_URI, stop forwarding the journal to syslog by default, don't use
  Transparent Huge Pages in glibc malloc by default, add rust-analyzer to the
  SDK behind a PACKAGECONFIG, enable linker version scripts for nettle, libidn2
  and libtasn1 under lld and clean up oeqa (oe-core)
- Security fixes for binutils (CVE-2026-90828, CVE-2026-91781, CVE-2026-91782),
  gcc (CVE-2026-125709), glibc (CVE-2026-84243, CVE-2026-100290,
  CVE-2026-115819), gnutls (CVE-2026-127039, CVE-2026-127040, CVE-2026-127231),
  grub (CVE-2026-97876), go (CVE-2026-97033, CVE-2026-97034, CVE-2026-97035,
  CVE-2026-97036, CVE-2026-97037, CVE-2026-97038, CVE-2026-97039,
  CVE-2026-97040, CVE-2026-97041, CVE-2026-97042, CVE-2026-97043,
  CVE-2026-97054), xserver-xorg and xwayland (CVE-2026-109091, CVE-2026-109092,
  CVE-2026-109093, CVE-2026-109094, CVE-2026-109095, CVE-2026-109096,
  CVE-2026-109903, CVE-2026-109904), dbus (CVE-2026-120749), libfontenc
  (CVE-2026-109908), ovmf (CVE-2026-111497), speex (CVE-2026-116741),
  libsndfile1 (CVE-2024-50613, CVE-2025-52194, CVE-2026-109828),
  libconvert-asn1-perl (CVE-2026-126540, CVE-2026-126568, CVE-2026-126576,
  CVE-2026-126682, CVE-2026-126819, CVE-2026-126956, CVE-2026-131868,
  CVE-2026-131877) and libxml-parser-perl (CVE-2006-10002, CVE-2006-10003)
  (oe-core)
- Upgrade php to 8.6.0 (relicensed to BSD-3-Clause), libupnp to 22.2.4 (new
  soname, built with CMake), libssh to 0.12.2, libabigail to 3.0, libcamera to
  0.8.0, mpv to 0.42.0, bluealsa to 5.0.0, fdk-aac to 3.0.0, faac to 2.2,
  libtorrent-rasterbar to 2.1.2, multipath-tools to 0.15.1, fwts to 26.09.00,
  fluentbit to 5.2.0, valkey to 9.2.0, grpc to 1.85.2, abseil-cpp to 20260817.0,
  perfetto to 59.1, poppler to 26.11.0, freerdp3 to 3.33.1, udisks2 to 2.12.0,
  hdf5 to 2.2.0, cockpit to 372, nginx to 1.30.7, dracut to 113, xfsprogs to
  7.3.0, tmux to 3.8, jemalloc to 5.4.0 and webkitgtk3 to 2.54.3 in step with
  oe-core's webkitgtk (meta-oe, meta-multimedia, meta-webserver, meta-initramfs,
  meta-filesystems)
- Upgrade python3-dateutil to 4.0.0, python3-sentry-sdk to 3.0.0, python3-web3
  to 8.0.0, python3-deprecated to 3.0.1, python3-isort to 9.0.2,
  python3-watchdog to 7.1.1, python3-portalocker to 4.4.2, python3-croniter to
  7.0.0, python3-gunicorn to 27.0.1, python3-matplotlib to 3.11.2,
  python3-pandas to 3.1.1, python3-grpcio to 1.85.3, python3-fastapi to 0.165.0
  and ~140 other python recipes, plus libcgi-perl to 5.02 and ~20 other perl
  modules, and fix python3-pytokens, python3-geojson and libsigrokdecode for
  Python 3.15 (meta-python, meta-perl, meta-oe)
- Add neovim 0.12.6 with lpeg, luv, libtreesitter 0.27.2 and tree-sitter
  grammars for 18 languages (plus a tree-sitter PACKAGECONFIG for emacs), rsinit
  (an initramfs /init written in Rust), vock (shows the kernel code a userspace
  command executes), pdfio 1.6.6 and a systemd-confext image class, add libupnp
  and overlayfs-tools ptests, make kernel-selftest report per-test results and
  skip tests the kernel can't support, adapt polkit and networkmanager to
  ConsoleKit2 2.0, and remove logfsprogs and the stale python3-pycups 2.0.1
  recipe (meta-oe, meta-initramfs, meta-multimedia, meta-networking,
  meta-filesystems, meta-python)
- Fix builds with lld (linker version scripts for neon, lldpd, libcdio-paranoia
  and libidn; libkcapi, wtmpdb, tremor, dante, frame, libnetfilter-cttimeout and
  libxklavier), clang (libdc1394, tinymembench, fluentbit on riscv64; caps and
  wvstreams now build with gcc), musl (libabigail, ot-br-posix, python3-m2crypto
  multilib), GCC 16 (android-tools), cargo's new build-dir layout
  (uutils-coreutils, librust-cxx) and libcamera 0.8 (pipewire), and correct the
  LICENSE of ~25 recipes to proper SPDX identifiers (meta-oe, meta-networking,
  meta-multimedia, meta-python, meta-filesystems)
- Security fixes for php (CVE-2026-15353, CVE-2026-48841, CVE-2026-115560,
  CVE-2026-126714, CVE-2026-127960, CVE-2026-128064, CVE-2026-129182,
  CVE-2026-129289, CVE-2026-129291, CVE-2026-129292, CVE-2026-129438,
  CVE-2026-129474, CVE-2026-129481, CVE-2026-129496, CVE-2026-129501,
  CVE-2026-129506, CVE-2026-129538), nginx (CVE-2026-113425, CVE-2026-118899,
  CVE-2026-120967, CVE-2026-120993, CVE-2026-121810, CVE-2026-123007,
  CVE-2026-123633, CVE-2026-123634, CVE-2026-123640, CVE-2026-125283), krb5
  (CVE-2026-71199, CVE-2026-107884, CVE-2026-111423), wireshark
  (CVE-2026-130434, CVE-2026-130469), ettercap (CVE-2026-129431,
  CVE-2026-129432, CVE-2026-131853, CVE-2026-131855), iperf3 (CVE-2026-101276,
  CVE-2026-101283), valkey (CVE-2026-130822), hdf5 (CVE-2026-17572,
  CVE-2026-17573, CVE-2026-17574, CVE-2026-26197, CVE-2026-26199), udisks2
  (CVE-2026-7867), libcupsfilters (CVE-2025-64503) and evince (CVE-2026-63729)
  (meta-oe, meta-networking, meta-webserver, meta-gnome)
- Security fixes for python3-django (CVE-2026-108147, CVE-2026-111211,
  CVE-2026-111362, CVE-2026-113593, CVE-2026-113733, CVE-2026-114582),
  python3-m2crypto (CVE-2026-109087), python3-py7zr (CVE-2026-23879),
  python3-sqlparse (CVE-2026-112307), python3-send2trash (CVE-2026-55788),
  libcgi-perl (CVE-2026-120631, CVE-2026-120632, CVE-2026-120633,
  CVE-2026-120634, CVE-2026-120635, CVE-2026-120636, CVE-2026-120637,
  CVE-2026-120638, CVE-2026-120639, CVE-2026-120640, CVE-2026-120641,
  CVE-2026-120642, CVE-2026-120643, CVE-2026-120644, CVE-2026-120645,
  CVE-2026-120646, CVE-2026-120647, CVE-2026-120648, CVE-2026-120650,
  CVE-2026-120651), liburi-perl (CVE-2026-19953), libauthen-sasl-perl
  (CVE-2026-86219), libnet-dns-perl (CVE-2026-101340) and libconfig-general-perl
  (CVE-2026-129820, CVE-2026-129821) (meta-python, meta-perl)
- Make KVM the default hypervisor on shikra-evk, add the qcom-rtss-can RTSS CAN
  daemon (recommended on qcs8300, qcs9100 and qcom-armv8a), deploy Sahara and
  RTSS images for SAIL NOR flashing, upgrade fastrpc to v1.0.9, adreno to
  1.887.7, kgsl-dlkm to v2.0.1, camx-dlkm to v1.0.11, msm-gbm-backend to
  v1.2.11, gst-plugins-imsdk to 2.0.4, minkipc to v1.2.11 and the nord, shikra
  and iq-x7181 boot firmware, update u-boot-qcom to qcom-next-v2026.10-20261115,
  enable SELinux in linux-qcom-rt and boot-test iq-x5121-evk in CI (meta-qcom)
- Add a devicetree-uno-q recipe, store the U-Boot environment on eMMC, enable
  ASIX88179 USB Ethernet and a USB host U-Boot config on uno-q and refresh the
  ventuno-q hci_qca patches (meta-qcom-arduino)
- Update swupdate to 2026.05.2 and swupdategui-rs, and drop the Lua rescuegui
  and tekui recipes now replaced by swupdategui-rs (meta-swupdate)
- Bump ti-sgx-ddk for wrynose and re-enable multisampling, and fix SPDX deploy
  SBOM name clashes for k3r5 and yocto-check-layer (meta-ti)
- Fix the OP-TEE build without Tegra264 support in linux-noble-nvidia-tegra and
  apply alt-roots in nvidia-container-toolkit's csv mode (meta-tegra)
- Restore the kernel options and CPU errata dropped by the 32-bit architecture
  removal and add an lttng-modules config fragment (meta-rockchip)
- Define CMDLINE_CMA, limit FDT relocation on 64-bit machines in the U-Boot
  script and make libpisp boost logging a PACKAGECONFIG (meta-raspberrypi)
- Fix tpm2-openssl with OpenSSL 4.1.0 and dm-verity-image-initramfs's
  IMAGE_PREPROCESS_COMMAND (meta-security)
- Fix the libuv mingw SDK and qtwebengine 32-bit ARM builds with GCC 16
  (meta-qt6), add jailhouse device trees for imx93-11x11-lpddr4x-frdm and allow
  pipewire-pulse user services for root (meta-freescale)
- Upgrade zstd to 1.6.0, cmake to 4.5.1, expat to 2.11.0, linux-firmware to
  20261124, ca-certificates to 20261123, ruby to 4.0.10, nfs-utils to 3.2.1,
  btrfs-tools to 7.3, blueprint-compiler to 0.22.2, gstreamer1.0-plugins-rs to
  0.15.4, at-spi2-core to 2.62.2, screen, repo, rxvt-unicode, man-db, libconfig
  and fastfloat, add fdisk, hwdb, sysinstall and ukify PACKAGECONFIGs to
  systemd, error out on very long package architectures, fix the packaging of
  the python3 config directory, initramfs-framework dependencies and devtool's
  error for an SRCREV on no branch, and fix the tcl, gawk, glib-networking,
  librsvg, rpm-sequoia and perl ptests (oe-core)
- Security fixes for perl (CVE-2026-82560, CVE-2026-15534) and gcc
  (CVE-2026-115456) (oe-core)
- Upgrade postgresql to 19.0, mariadb to 12.3.4, nodejs to 26.13.1, protobuf to
  7.36.2, libeigen to 5.0.1, libiio to 1.0.0, libyang to 6.4.13, libnfs to
  8.1.0, nvme-cli to 3.2, fltk to 1.4.5 (with a new fltk1.3 recipe for
  tigervnc), emacs to 31.1, pcp to 7.2.2, rasdaemon to 1.0.0, zabbix to 8.0.0,
  glaze to 9.1.0, glm to 1.0.3, cjose to 0.8.1, simpleiot to 0.36.1, nginx to
  1.30.8, sdbus-c++-libsystemd to 262.2, python3-mypy to 2.4.1 and many other
  python and meta-oe packages, move binwalk, geoipupdate, inotify-tools and
  psutils to their rewritten upstream releases, add python3-argparse-manpage,
  python3-pypdf, python3-puremagic, python3-ast-serialize, python3-librt,
  python3-tibs and lua-std-normalize, backport libyang 5/6 API support to frr
  and the nettle 4 port to neatvnc, fix the libgpiod, sdbus-c++, python3-yappi,
  postgresql and python3-google-auth-oauthlib ptests and fix many upstream
  version checks (meta-oe, meta-python, meta-networking, meta-webserver)
- Security fix for jq (CVE-2026-40164) and CVE status updates for nginx, tnftp
  (CVE-2004-1294) and open-vm-tools (CVE-2026-123894) (meta-oe, meta-networking,
  meta-webserver)
- Bump linux-fslc-imx to LF6.18.37_2.1.0 with stable updates up to v6.18.65,
  linux-fslc-lts to 6.18.65 and linux-fslc to 7.2.15, install the boot firmware
  files into /firmware and use them from the sysroot for imx-boot, build the NXP
  mesa native tools as mesa-imx-tools-native, use u-boot-imx by default on
  imx8mm-evk with the NXP BSP and run yocto-check-layer on the machines a pull
  request affects (meta-freescale)
- Update linux-qcom-next to 7.4-rc3, upgrade the glymur and nord boot firmware,
  iris-video-dlkm to v1.0.29, kgsl-dlkm to v2.0.2 and qcom-dtb-metadata to 1.6,
  add board variant directories with per-variant VIP tables to qcomflash, make
  the systemd-boot menu timeout configurable, add phone to the nord-rrd
  MACHINE_FEATURES and stop building qcs615-ride in CI (meta-qcom)
- Update trusted-firmware-rmm to v0.9.0 and consolidate the QEMU U-Boot and EFI
  disk WKS files (meta-arm)
- Add the orangepi-rv machine and keep U-Boot from clobbering the fdt and
  ramdisk addresses on K3 (meta-riscv)
- Remove a redundant subprocess_setup() and disable tinfoil data tracking also
  when an operation fails (bitbake)
- Fix the qtwebengine 32-bit ARM musttail workaround and an SDK delimiter
  warning (meta-qt6), support the BCM43439 on the CM0 (meta-raspberrypi), add
  ECDSA key signing and fix the U-Boot config for am62l (meta-ti), and fix a CPU
  PM domain use-after-free on uno-q and refresh the ventuno-q hci_qca patches
  (meta-qcom-arduino)
- Upgrade opencv to 5.1.0 (with a new opencv4 recipe for the 4.x API), mongodb
  to 7.0.48, suitesparse to 7.14.1, minifi-cpp to 1.1.0, sysdig to 0.41.4, redis
  to 8.12.0, proj to 9.9.0, kpatch to 0.9.11, safec to 3.16, minini to 1.5,
  tomlplusplus to 3.5.1, gpsd to 3.28, mosquitto to 2.1.4, snort3 to 3.13.2.0,
  sngrep to 1.10.0, xl2tpd to 1.3.20, libgweather4 to 4.6.0, the GNOME 51 point
  releases, xfce4-dev-tools to 4.21.3 and many python packages, add influxdb3,
  libperfetto-c, libunibreak, gweather-locations, python3-python-sbom and
  python3-zipremove, fetch dlm, libnewt, libuser, mailcap, volume-key,
  phoronix-test-suite, trace-cmd, fswebcam, libchamplain and mod-dnssd from
  their current upstream locations, fix the nodejs build with gcc 12, the
  pjproject build on musl, a uftrace parallel build race and the cjson CMake
  package paths, fix the sdbus-c++, tomlplusplus and platformdirs ptests, skip
  the kernel-selftest cgroup tests that hit the OOM killer and fix about 150
  upstream version checks (meta-oe, meta-python, meta-networking,
  meta-multimedia, meta-gnome, meta-filesystems, meta-perl, meta-initramfs,
  meta-webserver, meta-xfce)
- Security fixes for mbedtls (CVE-2026-50582, CVE-2026-90469, CVE-2026-90470,
  CVE-2026-90475, CVE-2026-93776, CVE-2026-93777, CVE-2026-93831,
  CVE-2026-93833, CVE-2026-93835, CVE-2026-93842 to CVE-2026-93845,
  CVE-2026-115488 to CVE-2026-115491, CVE-2026-115493, CVE-2026-116375,
  CVE-2026-116462), pjproject (CVE-2026-57160 to CVE-2026-57166, CVE-2026-77396,
  CVE-2026-84975), hdf5 (CVE-2026-19023 to CVE-2026-19028, CVE-2026-120689,
  CVE-2026-120754 to CVE-2026-120758), flatpak (CVE-2026-133842,
  CVE-2026-133845), gdm (CVE-2026-132858, CVE-2026-133445), psqlodbc
  (CVE-2026-136499, CVE-2026-136515), gpsd (CVE-2026-58459, CVE-2026-60122),
  cannelloni (CVE-2026-37539), fetchmail (CVE-2026-94184) and cryptsetup
  (CVE-2021-4122) (meta-oe, meta-networking, meta-multimedia, meta-gnome)
- Upgrade linux-fslc to 7.3.6, fix kernel-module-nxp-wlan with Linux 7.3,
  install the i.MX boot container firmware into /firmware, pack the M4 images
  for i.MX 8QM, 8QXP, 8DX and 8DXL into imx-boot and make the isp-imx run.sh
  work with BusyBox (meta-freescale)
- Add the nord-rrd-open-fw machine with TF-A, OP-TEE and U-Boot SPL FIT support
  for nord, add the linux-qcom 7.3 early sample kernel, update linux-qcom-6.18
  to v6.18.63, add the IQ-8275-EVK CDTs and build lk with the Arm GNU bare-metal
  toolchain (meta-qcom)
- Add the spacemit-x60 and spacemit-x100 tunes and use them for K1 and K3, and
  upgrade linux-mainline to 7.3.6 (meta-riscv), add the upstream RKNPU, RKNN and
  Rocket AI accelerator support (meta-rockchip), and fix usbhost on uno-q with
  kernel 7.4 (meta-qcom-arduino)
- Add a RecipeCheckEvent and BB_CACHE_EXTRAVARS for per-recipe host tool checks,
  let the crate fetcher use a configurable registry and index URL, select the
  highest matching version for PREFERRED_VERSION, and fix fetcher URL data reuse
  after a datastore is freed, per-URL wget command lines and a uihelper
  exception when a TaskStarted handler fails (bitbake)
- Add RECIPE_HOSTTOOLS so recipes declare the extra host tools they need, trim
  the global HOSTTOOLS list and warn about such recipes at the start of a build,
  upgrade glib-2.0 to 2.90.2, gtk4 to 4.24.2, gpgme to 2.3.1, libffi to 3.8.2,
  ovmf to edk2-stable202611, picolibc to 1.8.12, shadow to 4.20.4, cargo-c to
  0.10.28, libpcap to 1.11.1, librepo to 1.22.1, libxfont2 to 2.0.10,
  python3-babel to 2.19.0 and python3-packaging to 26.4, enable lzma in
  erofs-utils, fix musl local time before a zone's first transition, ffmpeg's
  RISC-V assembly with clang, the glib-2.0 gdbus-server-auth ptest as non-root
  and efibootmgr's get_entry(), and enable unlock-notify in native sqlite3
  (oe-core)
- Security fixes for gcc (CVE-2026-114691, CVE-2026-115455), zip
  (CVE-2018-13410, CVE-2026-130335), m4 (CVE-2026-107189), inetutils
  (CVE-2026-95510), busybox (CVE-2026-136411), gpgme (CVE-2026-129975) and
  libxfont2 (CVE-2026-109909, CVE-2026-109920) (oe-core)
- Upgrade influxdb to 1.13.2 (with a new libflux recipe), vulkan-cts to 1.4.7.1,
  mpd to 0.25, tftp-hpa to 7.2, trace-cmd to 3.4, ripgrep to 16.0.0, tailscale
  to 1.106.1, breakpad to 2026.07.24, gnulib to 202607, sdbus-c++ to 2.4.0,
  ot-br-posix and ot-daemon to 2026.11.0, librelp to 1.15.0 (relicensed to
  Apache-2.0), pcp to 7.2.3, magic-enum to 0.10.0, include-what-you-use to 0.27,
  cockpit to 373, pipewire to 1.6.12, python3-scapy to 2.8.0, python3-snappy to
  0.7.3, hotdoc to 0.18.3 and many other packages, build minio as the server
  from the PGSTY Silo fork with a new minio-client recipe, add python3-cramjam,
  python3-feedgen and python3-py-ecc, let about 25 python recipes build with
  flit_core 4, remove python3-intervals (use python3-portion), edid-decode (use
  v4l-utils), ctapi-common, ttf-droid and the git versions of dracut, libplist
  and libusbmuxd, fix python3-kivy with Cython 3.3, coremark-pro parallel build
  races and syzkaller's check-syzos with llvm-objdump, and update many git
  recipes to their latest upstream tips (meta-oe, meta-python, meta-networking,
  meta-multimedia, meta-gnome, meta-filesystems, meta-initramfs, meta-webserver,
  meta-perl)
- Security fixes for psqlodbc (CVE-2026-138404, CVE-2026-138405,
  CVE-2026-138406) and librelp (CVE-2026-132888) (meta-oe)
- Update Qt to 6.12.2 (meta-qt6), move linux-qcom-6.18 (v6.18.63) to the
  qcom-6.18.y-20261128 tag and the linux-qcom 7.3 early sample kernel to
  qcom-7.3-es-20261129, upgrade fastrpc to 1.0.10, kgsl-dlkm to 2.0.3 and
  trusted-firmware-a-qcom, and boot-test both Nord machines on both kernels in
  CI (meta-qcom)
- Revert the kernel-module-nxp-wlan mwifiex device wakeup change
  (meta-freescale)
- Backport the glib fix for the -Wsign-conversion warning in the GString tests,
  which breaks glib-2.0 2.90.2 builds with clang (meta-yoe)
- Switch kernel-module-nxp-wlan to the Freescale/mwifiex-fslc fork and bump
  linux-fslc-imx for the tee_skcipher init fix (meta-freescale)
- Move the linux-qcom 7.3 early sample kernel to qcom-7.3-es-20261130, rebase
  u-boot-qcom qcom-next to v2027.01-rc3, upgrade adreno to 1.887.8, the camxlib
  libraries to 1.0.66, and trusted-firmware-a-qcom, ship psi.bin, dcb.bin and
  dcp.bin in qcomflash images, add the Shikra IQS M.2 Wi-Fi and Bluetooth
  overlay, and use one SELinux bbappend for all linux-qcom kernels (meta-qcom)
- Drop the qtapplicationmanager musl patches that are now fixed upstream
  (meta-qt6)
- Build the Rocket NPU driver as a module (meta-rockchip)

- Migrate meta-yoe and the project layer lists to the new layer format:
  layer.conf now sets only LAYERNAME and LAYERDEPENDS, dynamic-layers become
  dynamic-recipes/<layername>, bblayers.conf moves to LCONF_VERSION 8, odroid-c4
  and var-som-mx8 use meta-odroid and meta-security from their new
  subdirectories, beaglebone adds meta-beagle, and the Variscite projects add
  meta-variscite-bsp-common (meta-yoe, conf/projects, kas)
- Use DISTRO_FEATURES_OPTED_OUT, the new name of
  DISTRO_FEATURES_BACKFILL_CONSIDERED, in the busyboxinit profile, and drop the
  glib-2.0 clang hot-fix now that oe-core carries the fix (meta-yoe)
- Switch to the new layer format: layers are identified by LAYERNAME instead of
  collections, layer priorities no longer affect provider selection, add
  bb.utils.have_layer(), allow addfragments to be called more than once and stop
  warning about BB_LAYER_FILTER_FUNC (bitbake)
- Migrate to the new layer format and update bitbake-layers, devtool,
  recipetool, checklayer, configfragments and oeqa for it, update pseudo to
  1.99.3, upgrade diffoscope to 340, dbus-glib to 0.116, which to 2.26, fribidi
  to 1.0.18 and libxml-parser-perl to 2.61, add UBOOT_FIT_CONFIGURATIONS,
  UBOOT_FIT_LOADABLES and UBOOT_FIT_MKIMAGE_EXTRA_OPTS to uboot-sign, a
  python3-babel ptest and a pipewire PACKAGECONFIG for qemu, use the shared
  libunistring for gettext on musl, stop uki.bbclass from taking hwids from the
  build host, and fix the glib-2.0 string test with clang on unsigned char
  targets and the picolibc-helloworld hang on qemuarm (oe-core)
- Migrate all layers to the new layer format and use bb.utils.have_layer(),
  upgrade nodejs to 26.14.0, live555 to 2026.06.24 and libjson-perl to 4.11,
  build tclap from the 1.4.0 release tarball, add a pg-cron ptest and package
  pg_regress as postgresql-regress, fix the bundled xxHash in php with -Og, a
  parallel build race in pcp's vendored libvalkey, open-vm-tools DEPENDS and the
  python3-scrypt and python3-scapy (musl) ptests, and fix the upstream version
  checks of about 15 recipes (meta-oe, meta-python, meta-networking,
  meta-multimedia, meta-perl, meta-initramfs)
- Move linux-qcom-6.18 (v6.18.63) to the qcom-6.18.y-20261201 tag, upgrade
  firmware-qcom-boot-nord to 00016, package the camx networks, enable the OP-TEE
  TA package for Nord and fix the user and group of the /var/lib/tee partition
  (meta-qcom)
- Upgrade sssd to 2.13.2, aide to 0.19.5, crowdsec to 1.8.2, suricata to 8.0.8,
  python3-suricata-update to 1.3.8 and swtpm to 0.10.2 (with sysusers and
  tmpfiles support), fix parsec-tool with Rust 1.100 and stop enabling efi in
  systemd for tpm2 (meta-security)
- Migrate meta-elm-binary, meta-odroid, meta-qt6, meta-variscite-bsp and
  meta-variscite-bsp-common to the new layer format (meta-elm-binary,
  meta-odroid, meta-qt6, meta-variscite-bsp, meta-variscite-bsp-common)
- Support larger secure boot variables on corstone1000 and keep its OP-TEE
  components on 4.10 (meta-arm)
- Bump linux-fslc-imx so SDMA starts without firmware and move
  kernel-module-nxp-wlan to the lf-6.18.37_2.1.0-imx fork branch
  (meta-freescale)
- Install the generated conftest headers from nvidia-kernel-oot and fix the
  libGLX_nvidia path in drivers.csv (meta-tegra)

- Document the parsing order, dynamic recipes and LAYER\* variables for the new
  layer format, and fix a NameError in profile_function() and the better_compile
  error handler (bitbake)
- Make pipewire the default audio DISTRO_FEATURE in place of pulseaudio and move
  pipewire, wireplumber and doxygen from meta-oe, upgrade rust to 1.100.1,
  clang/llvm to 23.1.7, openssl to 4.1.1, qemu to 11.1.4, webkitgtk to 2.54.4,
  wpa-supplicant to 2.12.1, dhcpcd to 10.5.3, gtk-doc to 1.37.1 and
  python3-flit-core to 4.2.0 (with its users allowed to build with flit_core 4),
  split python3-misc into python3-core and other packages, add the PURLs of
  source downloads to the SPDX 3.0 output, deploy U-Boot ELF and SREC images,
  let uki.bbclass select between several devicetrees, install python wheels
  without unzip-native, and fix the elfutils backtrace ptests on musl and a
  bsdcpio ptest flake in libarchive (oe-core)
- Security fixes for u-boot (CVE-2026-29007, CVE-2026-29008) and libsolv
  (CVE-2026-48864) (oe-core)
- Build PulseAudio clients (GNOME, Xfce, libao) against libpulse instead of the
  pulseaudio server, upgrade hostapd to 2.12.1, gnome-shell and mutter to 51.2,
  samba to 4.25.2, zfs to 2.4.5, freerdp3 to 3.34.1, poppler to 26.12.0,
  webkitgtk3 to 2.54.4, libsdl3 to 3.4.22, nss to 3.135, rocksdb to 11.14.0,
  openvpn to 2.7.10, tailscale to 1.106.3, cockpit to 374 and many python
  packages, extend the ptest-pgxs class, give each tbb ptest a timeout and fix
  the python3-yappi, python3-betamax, python3-wrapt and librelp ptests (meta-oe,
  meta-python, meta-networking, meta-multimedia, meta-gnome, meta-xfce)
- Security fixes for rsyslog (CVE-2026-129837) (meta-oe)
- Drop the upstreamed UEFI secure boot patch from u-boot (meta-arm)
- Set KERNEL_LOCALVERSION in linux-imx and the Boundary, Kontron and Variscite
  kernels, and pack the M-core images for i.MX 8/9 into imx-boot
  (meta-freescale, meta-freescale-3rdparty)
- Move linux-qcom-6.18 (v6.18.63) to the qcom-6.18.y-20261202 tag, update
  linux-qcom-next to 7.4-rc4 and u-boot-qcom to v2027.01-rc3, upgrade qairt-sdk
  to 2.52.1, onnxruntime-qnn to 2.8.0, the Hexagon DSP binaries and the boot
  firmware, fetch Qualcomm prebuilts from softwarecenter.qualcomm.com, run
  OP-TEE as an FF-A partition on Nord and switch iq-x5121-evk and iq-x7181-evk
  to KVM (meta-qcom)
- Limit meta-qt6 LAYERSERIES_COMPAT to garburn and use the meta-qcom
  known-failures list in the meta-qcom-arduino CI (meta-qt6, meta-qcom-arduino)
- Upgrade linux-mainline to 7.3.7, add fan control and fix the UFS power mode
  change on the SpacemiT K3 CoM260, and migrate to the new layer format
  (meta-riscv)
- Upgrade SWUpdate to 2026.12, drop SWUpdate 2025.12 and migrate to the new
  layer format (meta-swupdate)
- Update to JetPack 7.2.2 (L4T R39.2.2: kernel, nvidia-kernel-oot, UEFI,
  TensorRT 11.4.1, VPI 4.1.6, Nsight Systems 2026.5), split vulkan-sc into
  closed-source L4T and open-source community packages, enable AF_XDP, migrate
  to the new layer format and extend the TensorRT, VPI and MMAPI tests
  (meta-tegra, meta-tegra-community)

- Update the monitor-disk-space fragment location in the default registry
  (bitbake)
- Upgrade strongswan to 6.2.0 (3DES and SHA-1 dropped from the default
  proposals), gensio to 3.0.5, ser2net to 4.6.10, hostapd to 2.12.2, freerdp3 to
  3.34.2, imagemagick to 7.1.2-37, tailscale to 1.106.4, redis to 8.12.1, qpdf
  to 12.4.3, minio and minio-client to 2026-12-06, openipmi to 2.0.39, pcsc-lite
  to 2.5.5, libgtop to 2.41.5, xfstests to 2026.12.07, exiftool, lemon, ctags,
  bpftool-native, libjson-perl and many python packages, use PipeWire for
  Bluetooth audio in gnome-bluetooth and packagegroup-tools-bluetooth, fix a
  gupnp race that dropped events arriving before the SUBSCRIBE response
  (gupnp-igd ptest hang), fix the libopus build on ARMv8 AArch32 with GCC, keep
  the output of failing tbb ptests and make the ptest-pgxs class stricter
  (meta-oe, meta-python, meta-networking, meta-multimedia, meta-gnome,
  meta-filesystems)
- Security fixes for strongswan (CVE-2026-132811, CVE-2026-132812,
  CVE-2026-132813, CVE-2026-132815, CVE-2026-132816, CVE-2026-132817,
  CVE-2026-132818, CVE-2026-132819, CVE-2026-132820, CVE-2026-132821)
  (meta-networking)
- Remove the FVP boot menu delays and extend the RDN2 and RDV2 FVP device tests
  (meta-arm)
- Simplify the i.MX 9 imx-boot build function (meta-freescale)
- Move linux-qcom-6.18 to the qcom-6.18.y-20261206 tag, update linux-qcom-es-7.3
  to the qcom-7.3-es-20261205 tag, upgrade gst-plugins-imsdk to 2.1.0 and the
  IQ-X7181 boot firmware, add the SOCCP firmware to the Nord, Mahua and Glymur
  packagegroups, vendor the legacy protobuf recipe from meta-oe, and backport a
  weston writeback connector cleanup fix (meta-qcom)
- Migrate to the new layer format (meta-raspberrypi)
- Gate rknpu NPU support on a machine feature (meta-rockchip)
- Update the branches page for L4T R39.2.2 / JetPack 7.2.2 and fix the vpi-tests
  optflow_lk output argument (meta-tegra, meta-tegra-community)

### Added

- Add the meta-qcom-arduino BSP layer and the uno-q (Arduino UNO Q, QRB2210) and
  ventuno-q (Arduino VENTUNO Q, QCS8275) projects, which boot through UEFI
  (systemd-boot + UKI) with the efi distro feature enabled (meta-qcom-arduino,
  conf/projects)
- Add the Hawi-MTP machine with its boot firmware and packagegroups (meta-qcom)
- Add the pgtap, orafce, pgaudit and pgvector PostgreSQL extensions and a
  ptest-pgxs class for PGXS extension tests (meta-oe)
- Add the shikra-evk-open-fw machine, booting through U-Boot SPL with TF-A and
  OP-TEE, and boot-test it in CI (meta-qcom)

- Add the Eliza-EVK eMMC and IPQ9574 RDP433 machines (meta-qcom)
- Add the libpulse and pgbouncer recipes (meta-oe)
- Add the baresip SIP client and libre recipes (meta-multimedia)
- Add IQ10 RRD platform support to the Hexagon DSP binaries and the Nord RRD
  packagegroup (meta-qcom)
- Add the venus-protocol recipe (oe-core)
- Add the nvidia-video-codec-sdk 13.0.37 recipe (meta-tegra)

### Removed

- Remove the meta-clang layer; the clang toolchain recipes now live in oe-core
  (conf/projects, kas)
- Remove the nss-myhostname recipe; systemd builds the same NSS module (oe-core)
- Remove the pulseaudio recipe (oe-core) and the paprefs, pavucontrol and
  python3-pulsectl recipes (meta-oe)

## [2026.10] - 2026-10-31

### Changed

- Start the 2026.10 release, codenamed `Qezel`, and bump IMG_VERSION to 26.10.0
  (meta-yoe, kas)
- Error on duplicate BBPATH entries and only search each BBPATH directory once
  in include_all (bitbake)
- Update linux-yocto to v7.2.13 and v6.18.59 with refreshed aufs and backported
  yaffs2 fixes, upgrade icu to 79.1, python3 to 3.14.10, valgrind to 3.28.0,
  libsoup to 3.8.1, librsvg to 2.63.4, libslirp to 4.9.6, libsolv to 0.7.41 and
  patch to 2.8.1, switch several tarballs to .tar.xz, keep clang from raising
  spurious FP exceptions in musl, fix lrzsz with clang 23 and SBOM license and
  CreationInfo handling (oe-core)
- Security fixes for boost (CVE-2023-34399) (oe-core)
- Update linux-fslc to 7.2.13 and linux-fslc-lts to 6.18.59, enable the Ethos-U
  NPU driver and the mesa Ethos-U/Teflon delegate on i.MX 93, allow the mainline
  BSP on imx93-evk and imx93-11x11-lpddr4x-frdm, upgrade jailhouse-imx to
  lf-6.18.37_2.1.0 and fix kernel-module-nxp-wlan with Linux 7.2
  (meta-freescale)
- Upgrade nodejs to 24.22.2 and fix its build with ICU 79, pipewire to 1.6.11,
  polkit to 128, nng to 2.1.0 (dropping nngpp), python3-fastapi to 0.162.0,
  python3-starlette to 1.10.0, python3-multidict to 7.2.1, python3-hexbytes to
  2.0.0, python3-eth-abi to 6.0.0, crash, exiv2, tesseract, utf8proc, catch2,
  lldpd, proftpd, tcpreplay and ~30 other recipes, add luaunit and the
  python3-opentelemetry api, sdk and semantic-conventions recipes, stop using
  gitpkgv in tvheadend, freerdp, libusbmuxd and usbmuxd and fix
  python3-platformdirs ptests on musl (meta-oe, meta-python, meta-networking)
- Follow the 6.140 branch for qtwebengine and qtpdf, update qtwayland's LICENSE
  and refresh the 6.12 submodule refs (meta-qt6)
- Add the Nord RRD board and testimage CI, update linux-qcom-6.18 to the
  20261028 tag, update camx-dlkm to v1.0.9 and fix kgsl-dlkm modpost on debug
  kernels (meta-qcom)
- Add the Zhihe A210 machine and kernel, add vulkan-wsi-layer, enable seccomp
  and dma-buf heaps on visionfive2 and fix a k3-image task dependency
  (meta-riscv)
- Drop claraviz (meta-tegra-community)
- Add i.MX 952 support with the imx952-19x19-lpddr5-evk and
  imx952-15x15-lpddr5-frdm machines, update u-boot-fslc to 2026.10, port
  imx-lib, imx-test, ethos-u, opencv, alsa-lib, wireplumber and imx-alsa-plugins
  to the lf-6.18.37_2.1.0 release, prefer libcamera 0.7.2.imx, build imx-atf out
  of tree and default the System Manager firmware name on i.MX 943/95 only
  (meta-freescale)
- Upgrade python3-protobuf to 7.36.2, python3-pyflakes to 4.0.3,
  python3-soupsieve to 3.0.4, python3-ujson to 6.0.0, python3-pyee to 16.0.0,
  python3-snagboot to 3.0.1, python3-tornado to 6.6, python3-virtualenv to
  21.14.13, python3-sentry-sdk to 2.73.0, python3-tox to 4.67.1 and ~50 other
  python recipes, plus nbdkit to 1.49.4, nanomsg to 1.3.0, ipcalc to 1.2.0,
  valkey to 9.1.3, redis to 8.10.3, openh264 to 2.7.0, fluentbit to 5.1.5,
  swagger-ui to 5.34.0, hunspell, weechat, nano, btop, iotop, mpd and libheif
  (meta-oe, meta-python)
- Add python3-simple-websocket, enable kernel-selftest in world builds, add a
  nettle PACKAGECONFIG to neatvnc, drop the pre-generated bison output from
  mariadb, use /run in the squid tmpfiles.d and fix the python3-engineio runtime
  dependencies (meta-oe, meta-python)
- Security fixes for python3-pyrad via the upgrade to 2.6.0 with BlastRADIUS
  countermeasures (CVE-2024-3596) (meta-python)
- Update linux-qcom-6.18 to v6.18.52, upgrade the QCS615, QCS8300, QCS9100 and
  QCS6490 boot firmware to 00150, add SELinux policies for tqftpserv and revert
  the containerd source path permissions fix (meta-qcom)
- Add the k3-pico-itx-mainline and k3-com260-mainline machines with mainline
  kernel support, rename the k3-vendor-image class to k3-image and set
  UBOOT_ENTRYPOINT for beaglev-fire (meta-riscv)
- Update holoscan-sdk to 5.0.0 and add holoscan-camera, hsb-config, cvcuda,
  shader-slang, reflect-cpp, vulkan-memory-allocator and related dependencies,
  drop nvtx, gxf-core and holohub-apps, and update matx to 1.1.0, dlpack to 1.3
  and imgui to 1.89.3 (meta-tegra-community)
- Update optee to 4.11.0, add a dm-verity dynamic layer for meta-security, set
  pipewire default audio targets and drop TI_COMMON_DEPLOY from task signatures
  (meta-ti)
- Upgrade apache2 to 2.4.69, libwebsockets to 5.0.0, lvgl and lvgl-demo-fb to
  9.6.0, gtkmm4 to 4.24.0, kmscon to 10.0.4, libtsm to 4.8.0, fluentbit to
  5.1.3, pgpool2 to 4.7.3, freeipmi to 1.6.20, upower to 1.91.5, dconf to 51.0,
  gtksourceview5 to 5.22.0, gnome-keyring to 51.1, swagger-ui to 5.33.3,
  python3-django to 6.0.9 and 5.2.18, python3-aiohttp to 3.14.5,
  python3-zeroconf to 0.151.5 and python3-werkzeug to 3.1.9 (meta-oe,
  meta-python)
- Make the android-tools adbd fs_config opt-in via PACKAGECONFIG, enable the
  polkit agent helper socket, create the pcscd user and group via useradd, run
  the luajit host helpers under qemu-user on non-x86 build hosts and fix a file
  descriptor leak and the drmprime overlay framebuffer size in mpv (meta-oe)
- fitimage.bbclass: fail early on engine parameters in
  FITIMAGE_MKIMAGE_EXTRA_ARGS and document provider-based PKCS#11 signing
  (meta-oe)
- Refresh the vulkan-loader LF-11869 patch for 1.4.363.0 (meta-freescale)
- Update the camx driver to v1.0.7 (meta-qcom)
- Update the qt6 submodule refs on the 6.11 branch (meta-qt6)
- Update linux-variscite and replace the obsolete flock runtime dependency of
  iw612-utils (meta-variscite-bsp)
- Drop the redundant PYPI_PACKAGE settings from the python recipes
  (meta-tegra-community)
- Upgrade go to 1.27.2, subversion to 1.15.0, libevdev to 1.14.0, libzip to
  1.12, powertop to 2.16.1 and mesa to 26.2.4 with a gallivm build fix for LLVM
  23, and pull glibc 2.44 stable branch updates (oe-core)
- Enable ML-DSA-44/Ed25519 host keys by default in openssh and add a
  pregenerated ML-DSA-44/Ed25519 host key, fix a host include path leaking into
  sqlite3 with readline/editline, track SPDX_INCLUDE_SOURCES in the
  do_create_spdx signature, fix buildhistory-diff with a missing previous build
  revision and make runqemu allocate slirp MAC addresses via lock files
  (oe-core)
- Security fixes for gcc (CVE-2026-102010) (oe-core)
- Upgrade strongwan to 6.1.0, openvpn to 2.7.8, mariadb to 11.4.13, thrift and
  python3-thrift to 0.25.0, open62541 to 1.5.9, 7zip to 26.04, python3-yarl to
  1.25.1, python3-wrapt to 2.5.1, python3-texttable to 1.7.1 and
  python3-asyncvarlink to 0.3.3 (meta-oe, meta-python)
- Security fixes for tesseract, libde265, tinyproxy, hdf5, gpsd, ntopng, dool,
  sngrep, cjson, libyang and miniupnpd, plus CVE status updates for wolfssl,
  dovecot, smarty, iniparser, python3-gunicorn, python3-eventlet, libiec61850,
  gerbera, gpm, haveged, eject, civetweb, capnproto and bcc (meta-oe,
  meta-python)
- Keep the polkit agent helper units in the main package, restore PKCS#11
  signing on OpenSSL 4 in imx-cst via the provider and revert the pipewire
  pw-voiceui client and the PYPI_PACKAGE_SDIST change for
  python3-google-api-core (meta-oe, meta-python)
- Update edk2 to edk2-stable202608 and trusted-firmware-m to 2.3.1 (meta-arm)
- Backport A753 and A735 GPU support to mesa (meta-qcom)
- Update linux-mainline to v7.2.9, enable working graphics and wireless on the
  th1520/licheepi-4a, fix a linux-starfive-dev crash when unloading the PowerVR
  module, enable the milkv-duo RTC and stop reserving coprocessor and OpenSBI
  memory on duo, and revert two th1520 u-boot regressions (meta-riscv)
- Make bitbake-setup depend on websockets in the PyPI packaging (bitbake)
- Enable the polkit distro feature, needed by GNOME and KDE packages (meta-yoe)
- clang/llvm: upgrade to the 23.1.3 release and fix the opensbi build with clang
  23 (oe-core)
- Upgrade gstreamer to 1.28.8, curl to 8.23.0, sqlite3 to 3.54.1, freetype to
  2.15.0, ghostscript to 10.08.0, libadwaita to 1.10.0, librsvg to 2.63.3, eudev
  to 3.2.15, sysklogd to 2.8.0, pkgconf to 3.0.8, cargo-c to 0.10.26 and
  python3-numpy to 2.5.4 (oe-core)
- Add a riscv64gcv tune, record component release dates in SPDX 3.0 output, add
  TESTIMAGE_AUTO_SKIP_IMAGES and rootfs-dbg NFS boot support to
  testimage/runqemu, add avahi ptests, re-enable the python3 and strace ptests
  on riscv64, make erofs-utils reproducible across build architectures, merge
  /etc/group and nss-systemd group members in systemd and pull in pseudo fixes
  (oe-core)
- Security fixes for bison (CVE-2026-56390) (oe-core)
- Upgrade nodejs to 24.22.0, nginx to 1.30.6, x265 to 4.3, flatpak to 1.18.4,
  tailscale to 1.104.1, libbpf to 1.8.0, rrdtool to 1.11.0, freerdp3 to 3.32.2,
  imagemagick to 7.1.2-34, mpd to 0.24.16, nmap to 7.991, zbar to 0.23.95,
  python3-black to 26.10.1 and python3-cantools to 45.0.0 (meta-oe, meta-python)
- Enable luajit on riscv64 via the plctlab LuaJIT fork, build samba and libbpf
  on riscv32, split dumpcap into its own wireshark package, build libcamera with
  64-bit time_t and fix several musl, clang/lld and riscv32 build issues
  (meta-oe)
- Security fixes for libvncserver, pjproject, opensc, mtr, tinyproxy, tmate and
  udisks2, plus CVE status updates for nginx, ncp, netdata and zeroconf
  (meta-oe)
- Update linux-qcom-next to qcom-next-7.3-rc4-20261014, linux-qcom-6.18 to
  v6.18.44, adreno to 1.887.4, kgsl-dlkm to v1.0.17 and fastrpc to 1.0.8, add
  build-time secure-boot signing of Qualcomm firmware and initial Mahua-CRD
  board support (meta-qcom)
- Update linux-mainline to v7.2.11, move the Milk-V Duo S to mainline Linux and
  U-Boot, prefer mainline Linux and U-Boot on riscv machines and drop obsolete
  packagegroup bbappends (meta-riscv)
- Make the DWC2 USB modes mutually exclusive, add runqemu QB\_ variables and let
  bluetoothd power on the adapter (meta-raspberrypi)
- Update hafnium to 2.15.0 and arm-toolchain to 15.3.rel2 (meta-arm)
- Add mainline i.MX95 GPU support (meta-freescale)
- Enable super mode for the AGX Orin 32GB and make initrd-flash fail on all
  flashing errors (meta-tegra)
- Update swupdate to the latest git commit (meta-swupdate)
- Work around wget2 bugs in Range handling and --continue (bitbake)
- Upgrade the GNOME stack to 51.1 (gnome-shell, mutter, gdm, nautilus,
  gnome-control-center, gnome-settings-daemon), gnome-terminal to 3.60.0,
  gnome-flashback to 3.58.0, gnome-commander to 2.0.3, gthumb to 4.0, yelp to
  49.2, ghex to 50.4, c-ares to 1.34.9, pkcs11-provider to 1.3.0,
  vboxguestdrivers to 7.2.22, fluentbit to 5.1.4, cifs-utils to 7.9,
  python3-oauthlib to 4.0.0, python3-networkx to 3.7, python3-paramiko to 5.1.0,
  python3-grpcio-reflection and python3-grpcio-channelz to 1.84.0 and
  python3-cantools to 45.1.0 (meta-oe, meta-gnome, meta-python)
- Security fixes for python3-django (CVE-2026-77050, CVE-2026-84429,
  CVE-2026-87890, CVE-2026-87975) by moving the 5.2 series to 6.1.2
  (meta-python)
- Enable the wireplumber systemd service, let the wireshark libnl PACKAGECONFIG
  turn off netlink and drop a duplicate avahi from the pipewire PACKAGECONFIG
  (meta-oe)
- Update the i.MX BSP to lf-6.18.37_2.1.0: linux-imx 6.18.37, u-boot-imx
  2026.04, imx-gpu-viv 6.4.11.p4.8, weston, libdrm, optee-imx and the NXP kernel
  modules, and don't start weston without a display on i.MX 6 and 7
  (meta-freescale)
- Update linux-qcom-6.18 to v6.18.52, the camx driver to v1.0.8, optee-os-qcom
  and trusted-firmware-a-qcom to the 20260930 snapshots and qcom-dtb-metadata to
  v1.4, add Shikra EL2/KVM and Talos Lyra EVK CAMX device trees and append the
  source revision to the linux-qcom kernel release (meta-qcom)
- Update linux-mainline to v7.3 and the SpacemiT K3 linux, u-boot and opensbi
  revisions, and match the K3 wic layout to the UFS block size (meta-riscv)
- Add dm-verity support to ti-core-initramfs and linux-ti-staging and update
  u-boot-ti-mainline to v2026.10 (meta-ti)
- Enable /dev/mem in linux-yocto for the Trusted Services tests (meta-arm)
- Build swupdate-gui with LVGL 9.4 and update swupdate to git ade2b95e1
  (meta-swupdate)
- Skip recovery devices missing from /dev in tegra-helper-scripts (meta-tegra)
- Upgrade Qt to the 6.12 LTS release (6.12.1) by moving meta-qt6 to the yoe/6.12
  branch, with CycloneDX and SPDX SBOM generation, pipewire and gstreamer_qt_api
  options for qtmultimedia, KMS support enabled by default in qtbase and build
  fixes for riscv32, musl/clang and OpenSSL 4 (meta-qt6)
- Drop the qtapplicationmanager zlib link patch, no longer needed with meta-qt6
  6.12 (meta-yoe)
- Upgrade go to 1.27.3, iproute2 to 7.3.0, elfutils to 0.197, linux-firmware to
  20261019, libunistring to 1.5, libarchive to 3.8.10, ethtool to 7.2, pkgconf
  to 3.0.10, libical to 4.0.7, python3-sphinx to 9.2.0 and python3-pip to
  26.2.2, add libsoup, mpfr and patch ptests, re-enable the tcl8 ptest on
  riscv64, warn on ';' delimiters in image and SDK \*\_COMMAND lists, build
  clang as Release, fix a clang crash with -fzero-call-used-regs on large RISC-V
  frames, fix systemd audit type generation when cross-compiling, keep the SPL
  BSS padding in uboot-sign and make python3 reproducible across build
  architectures (oe-core)
- Security fixes for libXi (CVE-2026-93541, CVE-2026-93542, CVE-2026-93543,
  CVE-2026-93544, CVE-2026-93545, CVE-2026-94281, CVE-2026-94282,
  CVE-2026-109089, CVE-2026-109090) and go (CVE-2026-111943), and disable the
  compromised eMudhra intermediate CA in ca-certificates (oe-core)
- Upgrade grpc and python3-grpcio to 1.84.1, nss to 3.132, rdma-core to 65.0,
  ntpsec to 1.2.6, unbound to 1.26.2, zabbix to 7.4.16, transmission to 4.1.4,
  rtorrent and libtorrent to 0.16.26, 7zip to 26.05, castxml to 0.8.0, nushell
  to 0.116.1, python3-ruff to 0.17.1, python3-dbus-fast to 5.2.0 and
  python3-pikepdf to 10.17.0, link packages needing 64-bit atomics with
  libatomic on riscv32, fix pahole kernel BTF generation when OBJCOPY carries
  options and fix several python ptest dependencies (meta-oe, meta-python)
- Security fixes for nodejs (CVE-2026-105481, CVE-2026-105482, CVE-2026-105483,
  CVE-2026-106069, CVE-2026-106070, CVE-2026-106071, CVE-2026-106072,
  CVE-2026-106073, CVE-2026-106074, CVE-2026-111497), brotli and python3-brotli
  (CVE-2026-111497), php (CVE-2026-109618, CVE-2026-109619) and libmspack
  (CVE-2026-110602) (meta-oe, meta-python)
- Update mali-imx to r56p0.0 with a matching vulkan-wsi-layer and the imx-g2d
  libraries and samples to 2.6 (meta-freescale)
- Upgrade the camxlib modules to v1.0.51 (kodiak to v1.0.47), add CamX for Nord,
  update hexagon-dsp-binaries to 20261019 and drop the sa8775p-ride device trees
  (meta-qcom)
- Update swupdategui-rs to git de64c91 (meta-swupdate)
- Drop ';' delimiters from the tegra-espimage IMAGE_PREPROCESS_COMMAND
  (meta-tegra)
- Fix the lock owner prefix check during server shutdown (bitbake)
- Fill resolv.conf from kernel IP autoconfiguration (ip=) on sysvinit so DNS
  works on qemu and nfsroot, and raise the ptest-runner timeout to 1200s for
  QEMU machines emulated with TCG (meta-yoe)
- Upgrade redis to 8.10.3, nano to 9.3, libraw to 0.22.3, c-periphery to 2.5.1,
  btop to 1.4.8, iotop to 1.33, haveged to 1.9.27, fluentbit to 5.1.5, openh264
  to 2.7.0, mpd to 0.24.17, libheif to 1.23.7, swagger-ui to 5.34.0, webmin to
  2.660, ostree to 2026.5, python3-tzlocal to 5.4.5 and python3-ipy to 1.2
  (meta-oe, meta-python)
- Adapt the polkit ConsoleKit backend to ConsoleKit2 2.0, enable consolekit
  session tracking in networkmanager without x11, add a C++ PACKAGECONFIG to
  hdf5, fix squid systemd/tmpfiles installation, fix an fftw planner hang on
  musl and fix or skip flaky re2, tbb, fuse3, libgpiod, python3-scapy,
  python3-pyzmq and python3-fsspec ptests (meta-oe, meta-python)
- Update linux-qcom-next to qcom-next-7.3-rc6-20261023 (meta-qcom)
- Upgrade consolekit to ConsoleKit2 2.0.0, rust to 1.99.1, python3 to 3.14.9,
  harfbuzz to 15.0.0, strace to 7.3, bind to 9.20.30, ccache to 4.14.2,
  man-pages to 6.20, usbutils to 020, lrzsz to 0.13.1, libtraceevent to 1.9.1,
  libtracefs to 1.8.4, python3-hypothesis to 6.170.8, python3-uv-build to
  0.13.5, python3-zipp to 4.1.2 and python3-pycparser to 3.12 (oe-core)
- Package dbus-daemon separately from the system bus units, add liburcu ptests,
  support SPL FIT configuration signing in uboot-sign, add SDK support to
  vex.bbclass, enable the Vector extension in the qemuriscv64 kernel, let
  compiler-rt provide libatomic, write locked-sigs.inc atomically and fix mesa
  TLSDESC detection on RISC-V, piglit with glibc 2.43+/clang and Python 3.14.9,
  and several musl and clang ptest failures in glib-2.0, glib-networking,
  gettext, elfutils, tcl, gawk and python3 (oe-core)

### Added

- Add the python3-pytz recipe, moved from oe-core (meta-python)
- Add a wayland PACKAGECONFIG to lvgl (meta-oe)
- Add the python3-stdnum, python3-zeep, python3-isodate and python3-vermin
  recipes (meta-python)
- Add the camxfirmware-nord camera firmware recipe (meta-qcom)
- Add the swupdategui-rs recipe, a recovery GUI written in Rust (meta-swupdate)
- Add the python3-fonttools recipe, with native and nativesdk variants
  (meta-python)
- Add the python3-simple-websocket recipe (meta-python)
- Add CLAUDE.md with guidance for working on Yoe with Claude Code

### Removed

- Removed the libzip recipe, now provided by oe-core (meta-oe)
- Removed the libtoml11 recipe (meta-oe)
- Removed the downstream u-boot-milkv-duo recipe (meta-riscv)
- Removed the nxp8997-sdio package from firmware-nxp-wifi (meta-freescale)

## [2026.09] - 2026-09-30

### Changed

- clang/llvm: upgrade to the 23.1.2 release and spirv-llvm-translator to 23.1.2,
  replace the OE-specific clang test guard with an upstream backport and ignore
  how TARGET_ARCH is computed in clang-cross (oe-core)
- Upgrade systemd to 262, rust to 1.99.0, gdb to 18.1, u-boot to 2026.10,
  openssl to 4.0.3, openssh to 10.6p1, gtk4 to 4.24.0, libsoup to 3.8.0,
  glib-networking to 2.90.0, coreutils to 9.12, tcl to 9.1.0, git to 2.56.0,
  qemu to 11.1.2, expat to 2.9.0, cmake to 4.4.4, harfbuzz to 14.6.0, systemtap
  to 5.6, gnupg to 2.5.24, libpcre2 to 10.49, cups to 2.4.20, parted to 3.8,
  bindgen-cli to 0.73.2, the Vulkan/SPIR-V stack to 1.4.363.0 and tzdata to
  2026e, and move musl to the latest tip of trunk (oe-core)
- linux-yocto: update 7.2 to v7.2.8 and 6.18 to v6.18.54, and bump
  linux-yocto-dev to v7.3 (oe-core)
- classes/pypi: normalise PYPI_PACKAGE and teach recipetool to set
  PYPI_PACKAGE_SDIST when needed, with the recipes updated to match (oe-core,
  meta-oe)
- Replace dwarfsrcfiles with eu-srcfiles in the package class, fix elfutils'
  handling of DWARF5 compilation units and deploy the image-buildinfo file
  (oe-core)
- devtool: ide-sdk can combine the shared and modified modes, export NFS in
  shared mode, run shared recipe IDE hooks and let IDE plugins add packages to
  rootfs-dbg; the rust SDK now installs target-specific environment scripts so
  cargo builds for the target (oe-core)
- Security fixes for wget (CVE-2026-15146), nasm (CVE-2026-6067), popt
  (CVE-2026-18739, CVE-2026-18743) and alsa-lib (CVE-2026-90781), plus CVE
  status updates for openssh, ffmpeg, glibc, binutils, libsoup, bluez5, graphene
  and libxfont (oe-core)
- Strip the build machine triplet from ruby's rbconfig.rb and curl-config, take
  the opkg default architecture from the target CPU, stage the X11 locale data
  in the native and target sysroots and make sstate-cache-management find
  work-shared stamps and skip unreadable directories (oe-core)
- Bump bitbake to 2.20.0, rename the partial wget download on a checksum
  mismatch and cache missing files in the mtime cache (bitbake)
- Update TF-A LTS to 2.14.9 and fix the cot-dt2c parser, and backport the
  Corstone-1000 security fixes to TF-M and update its TF-A to 2.15.0 (meta-arm)
- Upgrade pipewire to 1.6.9, wireplumber to 0.5.18, wolfssl to 5.9.4, grpc to
  1.84.0, wireshark to 4.6.9, nftables to 1.1.7, xfsprogs to 7.2.0, cryptsetup
  to 2.8.8, fuse3 to 3.18.3, gimp to 3.2.6, imagemagick to 7.1.2-32, freerdp3 to
  3.32.1, fastfetch to 2.69.0, nushell to 0.116.0, pahole to 1.32, unicode-ucd
  to 18.0.0 and python3-filelock to 4.0.4, and fix the musl builds of a long
  list of recipes including android-tools, sockperf, xfstests, tcpreplay and
  xdp-tools (meta-oe, meta-python)
- Re-enable gobject-introspection for libmodulemd and webkitgtk on clang x86-64
  (meta-clang)
- Update linux-qcom-next to qcom-next-7.3-rc2-20260928 and linux-qcom-6.18 to
  v6.18.44, upgrade adreno to 1.887.3, add flashing support for open-firmware
  boot on the IQ-9075 EVK and RB3Gen2 and fix FastRPC on the IQ-8275-EVK and
  Monza (meta-qcom)
- Generalise the TH1520 support (BeagleV-Ahead, LicheePi 4A) with AON firmware,
  UBOOT_EXTLINUX and BOOTSTD_FULL, move the milkv-duo boards to upstream U-Boot
  booting with extlinux and bump linux-mainline to v7.2.8 (meta-riscv)
- Split tensorrt into full, dispatch and lean recipes, bump the linux-yocto
  SRCREV_tegrameta for 6.18.54 and fix the tegra flashing helpers (meta-tegra)
- Switch the rkbin firmware to SPDX LicenseRef licenses (meta-rockchip), set the
  EdgeAI DSP firmware as default for am62dxx (meta-ti), fix the linux-intel
  menuconfig link (meta-intel) and continue the check-layer and oelint cleanup
  (meta-freescale, meta-freescale-3rdparty)
- Mark the blacksail release series as compatible (meta-intel, meta-security,
  meta-swupdate)
- clang/llvm: upgrade to the 23.1.0 release, build openmp through the LLVM
  runtimes entry point, disable clangd's decision-forest completion model on
  powerpc and ignore the tests that fail with the new version, plus the matching
  build fixes for ovmf, pango, vulkan-samples, gettext and rust, which no longer
  passes the removed x86 amx-tf32 feature to LLVM (oe-core)
- rpm: upgrade 4.20.1 -> 6.0.2, add an RPM format reader to libarchive and
  disable its filter auto-bidding, drop the external dependency generator,
  suppress the fileattr dependency generators, define \_lib and \_libdir for
  rpmbuild, enable the DNF filelists to resolve file dependencies, handle the
  RPM 6 non-zero exit on %post failure and bump abi_version (oe-core)
- linux-yocto: introduce the 7.2 reference kernel recipes, update 7.2 to v7.2.2
  and 6.18 to v6.18.48, remap the rust debug info paths and fix the BSP
  configuration warnings (oe-core)
- kernel: centralise the module installation path in
  KERNEL_MODULE_INSTALL_PREFIX and re-sign the kernel modules after the package
  stripping process, via the new get_ext_mod helper in lib/oe/kernel_module.py
  (oe-core)
- Rename bitbake's lib/fetch2 to lib/fetch and invert the compat shim so
  bb.fetch2 is now an alias of bb.fetch, switch the bitbake and oe-core code
  over to it, and require bitbake 2.19.1 in sanity.conf (bitbake, oe-core)
- devtool: ide-sdk gains runqemu slirp support, automatic image debug settings
  written to a bbappend, VSCode IntelliSense for the rootfs-dbg sources and
  automatically disabled ssh host key checking for loopback targets, and both
  ide-sdk and deploy-target gain --package/--file-glob deploy filters (oe-core)
- hashserv: use the new queued streaming API for the upstream unihash and exist
  queries, fix the upstream get-unihash miss truncating the stream, and cancel
  all clients on server stop via the new asyncrpc task group (bitbake)
- runqueue: wait for the covered tasks before setscene, report the memory
  pressure limit correctly, fix the check in process_possible_migrations and
  drop a batch of unused attributes and dynamically created state (bitbake)
- xorg: depend on util-macros-native explicitly in libxcb, xcb-util,
  xorg-lib-common and xorg-driver-common, and drop the now redundant
  dependencies from xorg-lib, rgb and font-util (oe-core)
- glibc: pull in the stable 2.44 branch updates, and upgrade openssl to 4.0.2,
  go to 1.27.1, mesa to 26.2.2, iproute2 to 7.2.0, nasm to 3.02, sysstat to
  12.8.0, pango to 1.58.2, rpm to 6.0.2, appstream to 1.2.0, gnupg to 2.5.22,
  libpcre2 to 10.48, expat to 2.8.4, libgcrypt to 1.12.3, libksba to 1.8.1,
  libical to 4.0.5, librepo to 1.21.0, orc to 0.4.43, re2c to 4.6, debianutils
  to 5.24, python3-pygobject to 3.58.0, python3-build to 1.6.0, python3-pdm to
  2.29.0, python3-git to 3.1.61 and spirv-llvm-translator to 23.1.1 (oe-core)
- Security fix for libssh2 (CVE-2026-58051), backport the RISC-V TLB page
  flushing patches to qemu, avoid the CC-BY-SA-4.0 license for the lttng-tools
  code packages and fix the run-postinsts removal on multilib images (oe-core)
- Upgrade xterm to 411, uftrace to 0.20, libvpx to 1.17.0, catch2 to 3.16.0,
  pstack to 2.18.4, uutils-coreutils to 0.11.0, glaze to 8.3.0, qpdf to 12.4.1,
  imlib2 to 1.12.7, feh to 3.12.4, libtorrent to 0.16.21, libcloudproviders to
  0.4.1, nanopb to 0.4.92 and xclock to 1.2.1 (meta-oe)
- Upgrade python3-zeroconf to 0.151.3, python3-ipython to 9.17.0, python3-pylint
  to 4.0.8, python3-coverage to 7.16.0, python3-regex to 2026.8.31,
  python3-wrapt to 2.4.0, python3-orjson to 3.12.0, python3-msgpack to 1.2.2,
  python3-mmh3 to 5.3.0, python3-tox to 4.61.2, python3-typer to 0.27.2,
  python3-google-auth to 2.57.0, python3-engineio to 4.14.0, python3-ninja to
  1.13.2, python3-kiwisolver to 1.5.1, python3-virtualenv to 21.7.8,
  python3-charset-normalizer to 3.5.1 and python3-cmake to 4.4.3 (meta-python)
- capnproto: build position independent code, disable GOST support in ldns,
  install the bootimg utilities from android-tools, convert the python3-qrcode
  optional dependencies into PACKAGECONFIG and fix the glaze install paths
  (meta-oe, meta-python)
- Consolidate the RISC-V mainline kernel metadata into a single linux-mainline
  recipe defaulting to 7.2 (updated to v7.2.2) and switch milkv-duo, eswin-ebc77
  and the k1 machines over to it, switch orangepi-rv2 to mainline Linux, U-Boot
  and OpenSBI, and deprecate orangepi-rv2 and eswin-ebc77 for Yocto 6.2
  (meta-riscv)
- u-boot-spl-spacemit: set EXTRA_OEMAKE for openssl 4.x, refresh the eswin-ebc77
  patches and fix its ethernet, add an INSANE_SKIP to opensbi-dbg for
  dc-roma-fml13v01 and update the linux-k3 SRCREV (meta-riscv)
- rb1: switch to the new edk2-based downstream boot firmware release, upgrade
  firmware-qcom-boot-glymur to v00084 and firmware-qcom-boot-iq-x7181 to v00019,
  and add the SoC staging dtbo for iq-x5121-evk (meta-qcom)
- gst-plugins-imsdk: upgrade 1.0.2 -> 2.0.0, update kgsl-dlkm to v1.0.13,
  backport the A722 GPU support patch, prioritise blacklisting iris_vpu so
  qcom-iris loads on kaanapali and sm8750, and allow net_admin for the Qualcomm
  module loaders in refpolicy (meta-qcom)
- optee: use Type=notify for tee-supplicant.service, and improve the
  tegra-helper-scripts for non-bmaptool flashing (meta-tegra)
- python3-jetson-stats: upgrade 4.3.1 -> 7.2.1 (meta-tegra-community)
- linux-ti-staging-rt_6.18: add the ARM32 RT branch (meta-ti)
- An oelint-driven cleanup across the layer, covering the mandatory and
  out-of-context variables, the license remote files, the ordered DEPENDS and
  the no-copy tasks (meta-freescale)
- Update the submodule refs on the 6.11 branch (meta-qt6)
- clang/llvm: upgrade to the 23.1.1 release, fix the builds of libcamera, pegtl,
  pcapplusplus, dlt-daemon, thermald, bcc, castxml, bit7z and libfaketime with
  clang/LLVM 23, work around a clang 23 hang in dovecot, and roll libclc back to
  22.1.8 for mesa-pvr (oe-core, meta-oe, meta-ti)
- OpenSSL 4: fix the builds of mariadb (AES CBC/CTR/GCM), synergy, imx-cst,
  extract-cert, wvstreams, unbound, ntp, softhsm, ipmiutil, mercurial, trousers,
  tpm2-openssl and ncrack, enable the OpenSSL engine stub API for
  trusted-firmware-a and the Arm u-boot, and backport the OpenSSL 4 fixes to the
  linux-ti-staging, linux-bb.org, linux-variscite, linux-orangepi, u-boot-ti,
  u-boot-bb.org, u-boot-variscite, u-boot-k3, u-boot-orangepi and
  u-boot-spl-spacemit recipes (meta-oe, meta-security, meta-arm, meta-ti,
  meta-variscite-bsp, meta-riscv)
- linux-yocto: update 7.2 to v7.2.6 and 7.2-rt to v7.2-rt5, 6.18 to v6.18.52 and
  6.18-rt to v6.18.37-rt6, fix menuconfig outside the Yocto environment and
  avoid a spurious drm vblank-timeout warning (oe-core)
- devtool: ide-sdk gains clangd support for VSCode IntelliSense (also for
  non-clang toolchain recipes) with clang-format, LLDB attach mode, NFS rootfs
  and a real hardware NFS export helper, runs do_install through BitBake and
  accepts multiple --ide plugins; deploy-target can deploy straight into a local
  rootfs directory, and devtool upgrade writes the changelog metadata as a JSON
  sidecar (oe-core)
- initramfs-framework: support LABEL with a root-only udev trigger, allow opting
  out of the efivarfs mount and avoid external commands in the module loop,
  cmdline parsing and rootfs resolution, with findfs enabled in busybox for
  LABEL support (oe-core)
- rust: upgrade to 1.98.1, land a series of reproducibility fixes (sorted
  hygiene data, deterministic DocLinkResMap, build host triple kept out of cargo
  metadata, cc object names hashed relative to their source roots), add
  secure-plt to the generated powerpc targets and map the cargo vendoring
  directory for the C compiler (oe-core)
- Move python3-six from oe-core to meta-oe and drop the six dependency from
  python3-dateutil, python3-ecdsa, python3-astroid, python3-html5lib,
  python3-pywbem, python3-behave and some twenty other recipes, remove the
  redundant PYPI_PACKAGE assignments across the layers, and parse pyproject.toml
  and Cargo.toml with tomllib in the setuptools and cargo-update-recipe-crates
  classes (oe-core, meta-oe, meta-python)
- bitbake: restrict network access with landlock for tasks without network, show
  the elapsed time on the knotty task progress bar, vendor tomli, support
  submodules in BBIMPORTS and fix relative gitsm paths (bitbake)
- Upgrade glib-2.0 to 2.90.0, ffmpeg to 9.0.1, gstreamer1.0 to 1.28.7, systemd
  to 261.3, curl to 8.22.0, automake to 1.19, lame to 4.0, libpcap to 1.11.0,
  util-linux to 2.42.3, xz to 5.8.4, libxml2 to 2.15.4, gtk4 to 4.22.5, librsvg
  to 2.63.0, dpkg to 1.23.11, xdg-utils to 1.2.1, rpcbind to 1.3.1, libportal to
  0.11.0, libgcrypt to 1.12.4, libucontext to 1.5.2, linux-firmware to 20260910,
  tzdata to 2026d, bind to 9.20.29, ppp to 2.5.4, orc to 0.4.44, librepo to
  1.21.1, python3-numpy to 2.5.3 and python3-lxml to 6.1.3 (oe-core)
- Security fix for wget (CVE-2026-16599), add ptest support for wget, zstd and
  python3-six, fix the m4, gettext, coreutils, util-linux, tar, gawk and python3
  ptests, and fix the openssl and libmodule-build-perl build arch contamination
  (oe-core)
- GNOME: move gnome-shell, mutter, gdm, gnome-session, gnome-settings-daemon,
  gnome-keyring, gnome-desktop, gnome-software, gnome-console and most of the
  core apps to 51.0, along with gjs 1.90.0, mozjs 140, evolution-data-server
  3.62.0, gvfs 1.62.0, libpeas 2.2.1, gexiv2 0.16.2 and localsearch/tinysparql
  3.12.0 (meta-oe)
- Upgrade postgresql to 18.6, nodejs to 24.21.0, zabbix to 7.4.14, fluentbit to
  5.1.2, tailscale to 1.102.3, zfs to 2.4.4, bpftrace to 0.26.1,
  vboxguestdrivers to 7.2.18, msgpack-c to 7.0.2, msgpack-cpp to 9.0.0,
  microsoft-gsl to 5.0.0, accountsservice to 26.27.3, uutils-coreutils to
  0.12.0, wireplumber to 0.5.17, webkitgtk3 to 2.52.6, spice-gtk to 0.43, rygel
  to 46.0, ostree to 2026.4, valkey to 9.1.2, 7zip to 26.03 and thermald to
  2.5.13 (meta-oe)
- Upgrade python3-ruff to 0.16.8, python3-pybind11 to 3.1.0, python3-nanobind to
  3.1.0, python3-pikepdf to 10.13.0.post1, python3-glances to 4.5.6,
  python3-configshell-fb to 2.0.3 and python3-pywbemtools to 1.4.1 (meta-python)
- polkit: patch CVE-2026-4897 and CVE-2026-85498 and split the systemd
  service/dbus config into its own package, and switch lcms to meson (meta-oe)
- Upgrade clamav to 1.5.4, suricata to 8.0.6, crowdsec to 1.8.1, sssd to 2.13.1,
  ossec-hids to 4.3.0, krill to 0.16.0, tpm2-tools to 5.8, tpm2-pkcs11 to 1.10.1
  and openscap to 1.4.4 (meta-security)
- Revert the RB1 switch to the edk2 boot firmware, switch rb3gen2-core-kit and
  qcm6490-idp to the KVM hypervisor, update linux-qcom-6.18 to v6.18.44 and
  upgrade qairt-sdk to 2.50.0, minkipc to v1.2.10 and gst-plugins-imsdk to 2.0.2
  (meta-qcom)
- Add CVE_PRODUCT and CVE_VERSION metadata across the Jetson Linux, CUDA,
  TensorRT, OP-TEE and EDK2 recipes, update TensorRT to 10.16 and adapt
  tegra-sources to the bb.fetch rename (meta-tegra)
- Switch orangepi-r2s to mainline Linux, U-Boot and OpenSBI, consolidate the k1
  and k3 SPL into u-boot-spl-spacemit and allow the zicsr and zifencei
  extensions in TUNE_RISCV_PKGARCH (meta-riscv, oe-core)
- Upgrade the corstone1000 u-boot to v2026.07 and OP-TEE to 4.10.0, and add
  EARLY_TA_PATHS for adding early TAs from bbappends (meta-arm)
- Add the missing HiFiBerry overlays and create the groups used by the udev
  rules (meta-raspberrypi)
- Sync g2d with meta-imx lf-6.18.20_2.0.0, upgrade firmware-imx to 8.32 and
  continue the oelint cleanup (meta-freescale)
- Update the submodule refs on the 6.11 branch again (meta-qt6)
- Switch the layer compatibility to the blacksail release series and drop
  wrynose from CORENAMES ahead of its release (meta-yoe, oe-core, meta-oe,
  meta-arm)
- GNOME: move adwaita-icon-theme, epiphany and gsettings-desktop-schemas to 51.0
  and at-spi2-core to 2.62.0.1, and improve the gnome_verdir() logic in the
  gnomebase class (oe-core)
- Upgrade nfs-utils to 3.1.1, libinput to 1.32.0, mesa to 26.2.3, ffmpeg to
  9.0.2, harfbuzz to 14.5.0, cairo to 1.18.6, librsvg to 2.63.2, libsecret to
  0.21.8.2, gpgme to 2.2.0, gnupg to 2.5.23, util-linux to 2.42.4, rsync to
  3.5.1, ruby to 4.0.7, meson to 1.12.1, libdnf to 0.76.0, libsolv to 0.7.40,
  libslirp to 4.9.5, barebox to 2026.09.0, linux-firmware to 20260916, gzip to
  1.15, expat to 2.8.5, xxhash to 0.8.4, fastfloat to 8.3.0, stress-ng to
  0.22.01, diffoscope to 330, repo to 2.68, python3-poetry-core to 2.5.0,
  python3-urllib3 to 2.8.0 and python3-hatchling to 1.32.4 (oe-core)
- Fix the kernel reproducibility issues in linux-yocto 7.2 and 6.18, fix the gcc
  check for a working assembler --gdwarf-4 option, make the libtirpc TIRPC_1.3.7
  symbol version conditional, add the missing commas in the udev-extraconf
  rules, default qemuriscv to fw_dynamic.elf as the QEMU BIOS and skip the clang
  selftest suites on qemuppc (oe-core)
- Update linux-qcom-6.18 to v6.18.44, update the iq-x7181 boot firmware to
  v00028 and skip blkid probing for the raw partitions (meta-qcom)
- Add SD card boot support for beaglev-ahead and disable the RTOS core in the
  milkv-duo FSBL (meta-riscv)
- Add the oelint CI workflow and infrastructure (meta-freescale,
  meta-freescale-3rdparty)
- Mark the blacksail release series as compatible in the layer configs and add
  the blacksail configs to the bitbake default registry and toaster fixtures
  (bitbake, meta-raspberrypi, meta-rockchip, meta-ti, meta-odroid,
  meta-variscite-bsp, meta-variscite-bsp-common)
- Fix the gcc configargs.h build arch contamination and add context to the lame
  patches (oe-core)
- Upgrade glibmm-2.68 to 2.90.0, glibmm to 2.66.10, php to 8.5.11, x265 to 4.2,
  ibus to 1.5.34 and canopenterm to 2.04, add repo.or.cz as a premirror for
  ulogd2, libnftnl, libnetfilter-queue and libnetfilter-log, and fix sushi on
  Wayland-only GTK4 (meta-oe)
- beaglev-ahead: switch to mainline U-Boot, OpenSBI and linux-mainline, enlarge
  the U-Boot area to 4 MiB and boot from the SD card if one is inserted
  (meta-riscv)
- Bump the corstone1000 TF-M to 2.3.0 and avoid its provisioning reset
  (meta-arm)
- Switch qcom-sm8750 to the armv8-6a-crypto tune, switch the IQ-9075 EVK + IFP
  mezzanine to KVM by default and add the at24 and qca808x modules to
  packagegroup-machine-essential (meta-qcom)
- Bump max_leb_cnt for am335x-evm and am437-evm, add multimedia-layer support
  with a platform specific pipewire configuration, and turn the u-boot OpenSSL 4
  fixes into a build option (meta-ti)
- Fix the stale PREFERRED_VERSION for libcamera-imx after the 0.7.1 bump
  (meta-freescale), and continue the oelint cleanup (meta-freescale-3rdparty)

### Added

- Add ptest support for libpcap, psmisc and npth, the libtoml11 recipe, a yaml
  PACKAGECONFIG for libubootenv, ldd in buildtools-extended-tarball and the
  sqlite3 unlock notify API (oe-core)
- Add the ptyxis, v4l2rtspserver, python3-ping3, python3-varlink,
  python3-asyncvarlink and python3-construct recipes (meta-oe, meta-python)
- Add the licheepi-4a MACHINE (meta-riscv)
- Add HDMI, DLC panel and LVDS overlay support for shikra-evk (meta-qcom)
- Add the linux-yocto 7.2 reference kernel recipes and a kernel-src SDK feature
  to populate_sdk_base, and ship tools/include from kernel-devsrc for the
  archscripts host tools (oe-core)
- Add the python3-rtslib-fb recipe (meta-oe)
- Add the python3-nvidia-ml-py 13.610.43 recipe (meta-tegra-community)
- Add kas configurations for muse-pi-pro, milkv-megrez, mangopi-mq-pro,
  freedom-u540 and dc-roma-fml13v01, plus a validate-bsp-coverage script and the
  workflow that runs it (meta-riscv)
- Add the DTSO and fit compatible for the rb3gen2 industrial mezzanine M.2
  QCC2072 variant (meta-qcom)
- Add smolkit, a low-footprint drop-in polkit replacement, plus the boardid,
  loupe, glycin, gexiv2-0.14, gnome-online-accounts-gtk, tomcli, floret,
  boot-time-analysis-tools, libcrypt-urandom-perl, libcrypt-openssl-bignum-perl,
  python3-cucumber-expressions and python3-targetcli-fb recipes (meta-oe,
  meta-python)
- Add python3-tomlkit and libfaketime, both moved from meta-oe (oe-core)
- Add an open-firmware iq-9075-evk variant booting through U-Boot SPL, CamX for
  Purwa and support for building external device trees into the boot images
  (meta-qcom)
- Add the libpwquality recipe, moved from meta-oe (oe-core)
- Add support for the Talos Lyra EVK board (meta-qcom)
- Add the beaglev-fire MACHINE along with the hss-payload-generator-native and
  gptfdisk 1.0.10 recipes (meta-riscv)
- Add the firmware-ddr-training-th1520 recipe (meta-riscv)
- Add TF-M 2.3 signing support (meta-arm)
- Add the nxpaw693 SDIO module to firmware-nxp-wifi (meta-freescale)
- Add a Boost PACKAGECONFIG to crow (meta-oe)

### Removed

- Removed the dwarfsrcfiles, python3-pytz and python3-dtschema-wrapper recipes
  (oe-core)
- Removed the milkv-megrez, nezha, mangopi-mq-pro, star64, visionfive, beaglev,
  ae350-ax45mp and eswin-ebc77 BSPs (meta-riscv)
- Removed the Vybrid recipes (meta-freescale-3rdparty)
- Removed the makedepend recipe and the obsolete mesa build dependencies
  (oe-core)
- Removed the hackbench and cyclictest benchmark recipes again, and the
  redundant python3-wheel-native dependency from python3-mako (meta-oe, oe-core)
- Removed the linux-milkv-duo, linux-eswin-ebc77-mainline and linux-mainline-k1
  kernel recipes, the linux-milkv-duo-dev BSP recipe and milkv-duo-bootfiles,
  all superseded by linux-mainline (meta-riscv)
- Removed python3-six (moved to meta-oe) and dropped ext3 from the qemu
  MACHINE_FEATURES (oe-core)
- Removed the python3-attrdict3, python3-pathlib2, python3-networkmanager,
  mycroft and loudmouth recipes (meta-oe, meta-python)
- Removed the openssl-tpm-engine and tpm2-tss-engine recipes (meta-security)
- Removed u-boot 2025.10 (meta-arm) and the u-boot-spl-k1, u-boot-spl-k3 and
  orangepi vendor recipes (meta-riscv)
- Removed libpwquality (moved to oe-core) from meta-oe and the unused
  orangepi-r2s-usb.wks (meta-oe, meta-riscv)

## [2026.08] - 2026-08-31

### Changed

- kernel-arch: fold the remainder of linux-kernel-base into kernel-arch, move
  the kernel and u-boot arch mapping helpers into lib/oe/kernel.py, separate
  barebox and u-boot out of kernel-arch.bbclass and stop exporting UBOOT_ARCH
  (oe-core)
- Move sanity and utils helper code out of the bbclasses into lib/oe, merge the
  distro_identifier functions and drop the unused explode_deps helper (oe-core)
- cargo: centralise the anti-vendoring environment variables in cargo_common so
  crate recipes link against system libraries instead of bundling C code, and
  add the missing build dependencies to cargo, cargo-c, python3-maturin and
  python3-uv-build (oe-core)
- wic: add runtime dependencies on the tools wic invokes, gate syslinux-native
  on the target rather than the build host and drop the obsolete cross-binutils
  and target bootloader firmware dependencies (oe-core)
- opkg: enable sha256 checksum verification by default and skip checksums for
  unsigned local feeds (oe-core)
- ncurses: stop moving the terminfo files from /usr/share to /etc (oe-core)
- Have perl, git, xz, dbus, glib-2.0 and systemd inherit
  upstream-stable-release-point (oe-core)
- rust-target-config: set the MIPS ABI in the generated target JSON, and stop
  rust-common exporting rustlibdir (oe-core)
- kernel-devsrc: install the sources required by the BPF host tools (oe-core)
- qemu: allow building for mingw targets (oe-core)
- yocto-uninative: update to 5.2 for glibc 2.44 (oe-core)
- Upgrade cmake to 4.4.2, mesa to 26.1.6, glib-2.0 to 2.88.3, harfbuzz to
  14.3.0, gstreamer1.0 to 1.28.5, nghttp2 to 1.70.0, shadow to 4.20.0, libpsl to
  0.23.1, pkgconf to 3.0.5, at-spi2-core to 2.60.6, libmicrohttpd to 1.0.9,
  mpg123 to 1.33.7, hwdata to 0.410, msmtp to 1.8.34, ttyrun to 2.44.0,
  spirv-llvm-translator to 22.1.5, diffoscope to 326, python3-pyopenssl to
  26.4.0, python3-markdown to 3.10.3 and barebox-tools to 2026.07.0 (oe-core)
- Security fixes for libssh2 (CVE-2026-66033, CVE-2026-66034, CVE-2026-66035),
  coreutils (CVE-2026-56391, CVE-2026-56392), diffutils (CVE-2026-53910), bison
  (CVE-2026-56389) and busybox (CVE-2026-38754), plus CVE status updates for
  glibc, gstreamer1.0 and util-linux (oe-core)
- image_types_sparse: switch the ext\* conversion to ext2simg_android, and
  export the android-tools libsparse, libbase and liblog headers and libraries
  to the sysroot (meta-oe)
- Add the missing build dependencies to nushell, lsd, librav1e and rsyslog, and
  the missing runtime dependencies to python3-typer and python3-rich (meta-oe,
  meta-python)
- Pin tags or branches in the SRC_URI of libmodule, openal-soft, liblc3,
  libmatroska, apache-websocket, sdbus-c++-libsystemd and boinc-client (meta-oe)
- Adopt the new oe.kernel and oe.utils helpers in turbostat, zabbix and
  crash-cross-canadian, and drop the obsolete linux-kernel-base dependency from
  kernel-selftest (meta-oe)
- Drop the obsolete INC_PR declarations and the leftover TMPDIR scrubbing in
  libhtml-tree-perl and libmodule-build-tiny-perl (meta-oe)
- Fix libsdl3 with cmake 4.4 and oprofile with binutils 2.47, and only enable
  hsi in fwupd on x86 (meta-oe)
- Propagate ffmpeg's commercial LICENSE_FLAGS to mpv and python3-mpv (meta-oe)
- Upgrade netdata to 2.10.4, cockpit to 364, webmin to 2.653, gnome-panel to
  3.58.1, gnome-console to 50.0, imagemagick to 7.1.29, php to 8.5.9, liburing
  to 2.15, libcec to 8.1.3, libplacebo to 7.360.1, jsoncpp to 1.9.8, parallel to
  20260722, gtkwave to 3.3.128, drm-info to 2.10.0, libwmf to 0.2.15, mbpoll to
  1.5.4, crow to 1.3.3, cjose to 0.6.2.7, boinc-client to 8.2.15, zenity to
  4.2.2, eog to 50.2, gnome-bluetooth to 47.2, appstream-glib to 0.8.4 and
  xdg-desktop-portal-wlr to 0.8.4 (meta-oe)
- Upgrade aom to 3.14.1, svt-av1 to 4.2.0, libavif to 1.4.2, libde265 to 1.0.19,
  libsrtp to 2.8.0, liblc3 to 1.1.3, libupnp to 1.14.31, openal-soft to 1.25.2,
  fluidsynth to 2.5.7, mpd to 0.24.13, ncmpc to 0.53, libmpdclient to 2.26,
  gupnp to 1.6.10, gssdp to 1.6.6, gupnp-tools to 0.12.4, rygel to 45.2, gerbera
  to 3.2.1, srt to 1.5.6, gst-shark to 0.9.1, tinycompress to 1.2.16,
  nv-codec-headers to 13.1.15.0, libdvdread to 7.1.1, libmatroska to 1.7.2 and
  libebml to 1.4.7 (meta-multimedia)
- Upgrade unbound to 1.25.2, tcpreplay to 4.5.5, cifs-utils to 7.7, nghttp3 to
  1.18.0, ulogd2 to 2.0.9, usbredir to 0.15.0 and sngrep to 1.8.4
  (meta-networking)
- Upgrade python3-fastapi to 0.141.1, python3-unidiff to 1.0.0, python3-wrapt to
  2.3.0, python3-pillow-heif to 1.5.0, python3-pika to 1.4.2 and
  python3-annotated-doc to 0.0.5 (meta-python)
- i.MX: add an IMX_BOOTLOADER_PTABLE variable and set it to gpt for i.MX 8 and 9
  only (meta-freescale)
- Qt6: update the 6.11 submodule refs and revert the qtdeclarative build fix
  patch (meta-qt6)
- packagegroup-cross-canadian: use oe.utils (meta-clang)
- Move extend_recipe_sysroot out of BB_HASHEXCLUDE_COMMON and into the
  vardepsexclude of the staging, cross, native, wic-tool and gcc-runtime classes
  (oe-core)
- Drop the python3-wheel dependency from the setuptools3, python_mesonpy and
  python_setuptools_build_meta classes and from python3-setuptools-rust, and add
  python3-wheel-native to the recipes that actually need it (oe-core, meta-oe,
  meta-python, meta-filesystems)
- Continue the cargo class consolidation: fold oe_cargo_build into
  cargo_do_compile, have cargo_c inherit cargo_common, move the shared
  assignments and the PKG_CONFIG_ALLOW_CROSS export into cargo_common and pass
  the cargo-c flags via CARGO_BUILD_FLAGS (oe-core)
- swig: upgrade to 4.5.0 and fix babeltrace2, u-boot pylibfdt and python3-dtc
  with it, plus Python 2/3 C-API compatibility patches for python3-fann2,
  python3-m2crypto, upm and openipmi (oe-core, meta-oe, meta-python)
- Strip build machine paths from installed artefacts: the build triplet from the
  libtool script and the ptest Makefiles, HOSTTOOLS_DIR from python3-numpy's
  `__config__.py` and the host paths from ruby's nativesdk rbconfig.rb, and make
  oe_mkext234fs reproducible (oe-core)
- devtool: ide-sdk gains a debugger back-end abstraction with LLDB and clang
  support, including for ide=none, waits for the gdbserver and lldb-server
  ports, and reports why a debug server did not start (oe-core)
- sdk: add an SDK_FEATURES lever and fold SDK_TOOLCHAIN_LANGS into it (oe-core)
- u-boot: always build with GCC, and add support for the Clang toolchain
  (oe-core)
- Have libxml2, python3, openssl, binutils, libgcrypt, sqlite3, util-linux,
  lttng-tools, lttng-ust, lttng-modules and babeltrace2 inherit
  upstream-stable-release-point (oe-core)
- opkg: fix sha256 support, and promote systemd's dlopen "suggested"
  dependencies to RRECOMMENDS (oe-core)
- npm: fix the npm_pack tar exclude path and allow per-recipe tarball exclusions
  (oe-core)
- clang: enable the LLVM, Clang and LLD test suites and add oe-selftests for
  them (oe-core)
- Upgrade systemd to 261.2, python3 to 3.14.7, mesa to 26.2.0, weston to 16.0.0,
  meson to 1.12.0, libtool to 2.6.2, openssh to 10.5p1, go to 1.26.6, rsync to
  3.5.0, wpa-supplicant to 2.12, linux-firmware to 20260810, libffi to 3.8.0,
  python3-setuptools to 84.0.0, python3-cryptography to 50.0.0, shadow to
  4.20.2, findutils to 4.11.0, harfbuzz to 14.3.1, fontconfig to 2.18.3,
  gdk-pixbuf to 2.44.8, expat to 2.8.3, libva to 2.24.1, ruby to 4.0.6, pseudo
  to 1.9.11 and linux-yocto to v6.18.43 (oe-core)
- Security fixes for libssh2 (CVE-2026-66032, CVE-2026-58050), cpio
  (CVE-2026-66484, CVE-2026-66485, CVE-2026-66486), libsndfile1 (CVE-2026-37555)
  and hdf5 (CVE-2026-26197, CVE-2026-26199), plus CVE_PRODUCT corrections for
  python3-git, python3-click, python3-dbusmock, python3-wheel, python3-babel and
  python3-attrs (oe-core, meta-oe, meta-python)
- Vendorize the bundled third-party Python libraries under `bb._vendor` and
  publish bitbake-setup to PyPI (bitbake)
- fetch2: fix the command construction in the az, git, gitannex, repo, sftp and
  svn fetchers, accept sha256 revisions, support user-defined crate protocols,
  export AWS_SHARED_CREDENTIALS_FILE for S3 and re-enable the npm and npmsw
  fetchers now that checksums come from SRC_URI (bitbake)
- fetch2/wget: handle long filenames, reuse cached HTTPS connections and stop
  retrying on a 404 (bitbake)
- Correct the build backend and the build/runtime dependencies of a large set of
  python3 recipes (meta-python)
- Fix the buildpaths QA warnings in glade, libstemmer, snapper, tcpreplay and
  python3-pandas, and the do_fetch failures in perfetto, open62541, ipc-run and
  llhttp (meta-oe, meta-networking, meta-python)
- restinio: upgrade to 0.7.9.1, which drops the bundled http_parser in favour of
  the new llhttp and expected-lite recipes (meta-networking)
- mctp: split the tools and mctpd into separate recipes, and upgrade 2.5 -> 2.6
  (meta-networking)
- cpufrequtils: fetch from git.kernel.org, fix do_install, drop the toolchain
  patch and add an nls PACKAGECONFIG (meta-oe)
- Upgrade postgresql to 18.4 and psqlodbc to 18.00.0002, wxwidgets to 3.2.11,
  nodejs to 24.19.0, redis to 8.10.0, opencv to 4.14.0, grpc to 1.83.0, perfetto
  to 57.2, rocksdb to 11.1.2, glade to 3.40.0, unicode-ucd to 16.0.0, minizip-ng
  to 4.2.2, libdeflate to 1.25, gtkmm4 to 4.22.0, gtkmm3 to 3.24.11 and
  opentelemetry-cpp to 1.28.0 (meta-oe)
- Upgrade samba to 4.23.11, networkmanager to 1.58.0, snort3 to 3.12.2.0,
  openconnect to 9.21, keepalived to 2.4.3, rdma-core to 64.0, hostapd to 2.12,
  tcpreplay to 4.6.0, unbound to 1.26.0, ngtcp2 to 1.25.0, mbedtls to 3.6.7 and
  open62541 to 1.5.6 (meta-networking)
- Shikra EVK support: U-Boot board configuration, machine configuration and an
  initramfs firmware image (meta-qcom)
- Enable CAMX EL2/KVM device tree overlays for the Hamoa and Purwa platforms,
  and update the camx driver, libraries and camera-service (meta-qcom)
- Make the kernel deploy-time tasks safe in partially cached builds by consuming
  the DTBs and boot images published by do_deploy in linux-qcom-dtbbin,
  linux-qcom-bootimg, dtb-fit-image and qcom-capsule (meta-qcom)
- Convert the closed-source recipes to SPDX license strings, replace the
  qcm6490-idp and rb3gen2 firmware recipes with placeholders and update
  linux-qcom-next, trusted-firmware-a-qcom and optee-os-qcom to their latest
  qcom-next tags (meta-qcom)
- A large oelint-driven cleanup across the layer: document the custom tasks and
  helpers, order recipe variables consistently, use FILES += for the split
  packages and install files instead of copying them (meta-freescale)
- Scope the i.MX weston-init PACKAGECONFIG and do_install to i.MX so the IVI
  weston.ini no longer replaces oe-core's everywhere, and move the i.MX SDK host
  tools to TOOLCHAIN_HOST_TASK (meta-freescale)
- Milk-V Duo 256M and Duo-S board support, covering U-Boot, the FSBL, the
  mainline kernel, the kas configuration and the bitbake-registry entries
  (meta-riscv)
- VisionFive fixes: set KERNEL_IMAGETYPE to Image, fix the SD card autoboot, fix
  the boot.scr.uimg deploy, pin the linux-starfive-dev SRCREV and switch
  visionfive2-firmware to the starfive-tech GitHub (meta-riscv)
- tegra-flash-init: replace sgdisk with sfdisk, fix unmounting of automounted
  partitions in initrd-flash and make-sdcard, and correct the Orin Nano NVMe
  devkit storage configuration (meta-tegra)
- ti-core-initramfs: add the initramfs to the fitImage, and adapt
  kernel_legacyhs and ti-devicetree-prefix to the recent oe-core kernel arch
  changes (meta-ti)
- u-boot: disable the interrupt timeout for the Raspberry Pi 5, and upgrade the
  Adafruit python modules (meta-raspberrypi)
- fvp: update FVP Base to 11.32.19 and change the COMPATIBLE_HOST default
  (meta-arm)
- Qt6: update the 6.11 submodule refs and bump the version to 6.11.3 (meta-qt6)
- iw612-bt: prevent duplicate forked processes after suspend
  (meta-variscite-bsp)
- site: bump IMG_VERSION to 2026.08
- gcc: upgrade to the GCC 16.2 release, and rust to 1.97.1 (oe-core)
- mesa: fork libclc into a new mesa-libclc recipe for Rusticl, switch mesa and
  mesa-tools-native over to it and align the x86 mesa config with LLVM graphics
  (oe-core)
- fetch2: switch to shared locking for read accesses, add
  utils.lockfile_to_exclusive, allow lockfile/unlockfile to take empty names and
  drop the unneeded checksum check and the ESTALE error handling (bitbake)
- classes/insane: improve the HOME check exceptions, and ignore the hardcoded
  home paths in sudo (oe-core)
- python3: add the missing pyc files to the core package and fix the stringold
  cache files (oe-core)
- kernel-devsrc: copy gen-kernel-hwcaps.sh on arm64 and kernel/sched/ext/ext.h,
  and have testexport capture meta/lib/oe (oe-core)
- linux-firmware: split out the iwlwifi 5000-5 firmware (oe-core)
- uboot-sign: list the TEE loadable behind U-Boot, and clang: fix the
  IsOpenEmbedded() detection for CLANG_EXTRA_OE_DISTRO entries (oe-core)
- devtool: fix the file copy in standard finish --force, and use a
  LicenseRef-RecipetoolTransient LICENSE while fetching (oe-core)
- wpa-supplicant: use the wpa_supplicant.conf from ${S} (oe-core)
- Upgrade boost to 1.92.0, ca-certificates to 20260816, lttng-modules to 2.15.3,
  epiphany to 50.6, dhcpcd to 10.5.2, procps to 4.0.7, libpsl to 0.23.3,
  python3-wheel to 0.48.0, python3-scons to 4.11.0, python3-pbr to 7.1.0 and
  diffoscope to 328 (oe-core)
- CVE_PRODUCT corrections for python3-numpy, python3-pycryptodome,
  python3-pycryptodomex and python3-cbor2, and mark apt CVE-2011-3374 as
  fixed-version (oe-core, meta-python)
- Add the UPSTREAM_CHECK variables to a large set of meta-networking recipes,
  the new benchmark recipes and several meta-oe recipes so the upstream version
  checks work, and set PV in the unixbench and wrk recipe names (meta-oe,
  meta-networking)
- Fix the ptest dependencies, arguments and diagnostics of python3-cbor2,
  python3-faker, python3-ecdsa, python3-fastapi, python3-glances,
  python3-google-auth-oauthlib, python3-rich-toolkit, python3-portion,
  python3-pytest-env, python3-gunicorn, python3-msgpack, python3-wsproto,
  python3-scapy and openl2tp (meta-python, meta-networking)
- giflib: fix CVE-2026-26740, and create the usbmux user that the usbmuxd udev
  rule requires (meta-oe)
- libspdm: skip the unsupported architectures instead of erroring, and fix the
  build of redis' bundled xxHash with -Og (meta-oe)
- Upgrade firewalld to 2.5.1, wireshark to 4.6.8, botan to 3.13.0, ostree to
  2026.3, redis to 8.10.1, qpdf to 12.4.0, tcpreplay to 4.6.1, graphviz to
  15.1.1, gnome-software to 50.3, gnome-control-center to 49.9, libcdio to
  2.4.0, libtsm to 4.7.1, expected-lite to 0.10.0 and b4 to 0.16.0 (meta-oe,
  meta-networking, meta-gnome)
- iq-8275 board support: U-Boot board configuration, machine configuration and
  build support, plus a CDT for the Shikra IQS ITP board (meta-qcom)
- Update the qcs615, qcs6490, qcs8300 and qcs9100 boot firmware to 00137, and
  u-boot-qcom from 2026.07 to 2026.10-rc1 (meta-qcom)
- Declare the phone MACHINE_FEATURES on iq-x7181-evk, iq-x5121-evk and
  qcs615-ride, and TPM2 on iq-615-evk (meta-qcom)
- Continue the oelint cleanup: drop the metadata duplicated from the shared
  includes, make REQUIRED_DISTRO_FEATURES, UUU_BOOTLOADER and PACKAGE_ARCH weak
  defaults, make the linux-imx SRC_URI and the imx-gpu-viv LIC_FILES_CHKSUM
  overridable, and document the i.MX-fork overrides (meta-freescale)
- u-boot: fix the k1 SRC_URI, and move linux-mainline-k1 to the 7.2 kernel
  (meta-riscv)
- opencv: adjust the bbappend for the 4.14 upgrade from meta-oe, and add the
  video codec container CSV entries to tegra-configs (meta-tegra)
- boost: add support for the Boost.Python NumPy extension, backed by a new
  python-numpy-include feature in boost-build-native, and use the python3-native
  executable (oe-core)
- utils: fix lockfile_to_exclusive to avoid a deadlock, cache the SSL context in
  the wget fetcher instead of recreating it every time, and repair the
  pyproject.toml build-system section and minimum Python version (bitbake)
- mesa: fix the clang and lld link failure in the addrlib AVX2 detection
  (oe-core)
- initramfs-framework: add an opt-in root-only udev trigger, and have
  kernel-fit-image reference the boot script as "script" (oe-core)
- Skip the flaky ptests: the signal-based kill tests and the pgrep full process
  name match in procps, and test_attach_to_process_with_colors in python3
  (oe-core)
- suitesparse: fix the CMake 4 configure failure and avoid the install rpath
  buildpaths QA warning, and add the samba and libldb package conflicts
  (meta-oe)
- Upgrade elfutils to 0.196, powertop to 2.16, python3-pygments to 2.21.0, poke
  to 5.0 and fastrpc to 1.0.7 (oe-core, meta-oe, meta-qcom)
- CVE_PRODUCT mappings for python3-web3 and python3-httplib2 (meta-python)
- CI hardening: scope the workflow token permissions to jobs, expand the CI
  expressions via the environment instead of the run scripts and annotate the
  by-design triggers for the zizmor gate (meta-qcom)
- gstreamer1.0-plugins-bad: enable v4l2codecs on the mainline BSPs
  (meta-freescale)
- python3-adafruit-blinka: upgrade 6.2.2 -> 9.2.0 (meta-raspberrypi)
- linux-yocto-tegra: bump SRCREV_tegrameta (meta-tegra)
- Qt6: update the 6.11 submodule refs (meta-qt6)
- Fix the ptest packaging and runners of hunspell (keep the failure diagnostics
  and add the missing gconv RDEPENDS), freerdp3, pegtl and libdbi-perl (install
  the missing test data and RDEPENDS) and postgresql (drop the bashisms), have
  fwupd and xdg-dbus-proxy use VIRTUAL-RUNTIME_dbus and skip the xdg-dbus-proxy
  tests when dbus-daemon is unavailable (meta-oe)
- Fix the UPSTREAM_CHECK regexes and add the missing UPSTREAM_CHECK variables to
  cockpit, cmocka, uim, onig, msktutil, librdkafka, libpaper, freeipmi, exempi
  and cabextract (meta-oe, meta-webserver)
- pcsc-lite: install the systemd system units, fix the vboxguestdrivers
  vboxvideo build on kernels lacking drm_fb_helper_alloc_info and fix the
  permissions of the freeradius certificates generated with make (meta-oe,
  meta-networking)
- Upgrade librdkafka to 2.15.0, libp11 to 0.4.20, libconfuse to 3.4, glaze to
  8.1.0 and cjose to 0.6.2.8 (meta-oe)
- CVE_PRODUCT mappings for python3-pymongo, python3-m2crypto, python3-py,
  python3-simpleeval, python3-filelock, python3-mako and python3-pycryptodomex
  (meta-python, oe-core)
- trusted-firmware-a-qcom and optee-os-qcom: split into per-platform recipes,
  and drop the unsatisfiable app token scopes from the publish-results CI job
  (meta-qcom)
- libtracefs: build with meson, and drop the rename overwrite detection from
  recipe_sanity (oe-core)
- kernel-devsrc: copy the arch/x86 vdso2c sources for the on-target prepare, and
  strip the riscv vdso-cfi-offsets .cmd file (oe-core)
- elfutils: fix the aarch64-native build failure, and wget: fix CVE-2026-58471
  (oe-core)
- python3-pyopenssl: enable ptest, skip the flaky python3 test_interrupt on musl
  and raise the strace ptest timeout from 600 to 900 (oe-core)
- Upgrade qemu to 11.1.0, mesa to 26.2.1, webkitgtk to 2.52.6, stress-ng to
  0.22.00, bind to 9.20.27, strace to 7.2, lua to 5.5.1, erofs-utils to 1.9.4,
  libcap-ng to 0.9.5, libevdev to 1.13.7, python3-lxml to 6.1.2,
  python3-vcs-versioning to 2.3.1, python3-sphinx-argparse to 0.6.1, puzzles to
  the latest revision, linux-libc-headers to 7.2 and linux-yocto/6.18 to
  v6.18.44 (oe-core)
- docs: add more detail to Creating-a-custom-MACHINE.md (meta-tegra)
- Fix the build with OpenSSL 4.0 in krb5, grpc, python3-grpcio, opensc,
  pkcs11-helper, libtorrent-rasterbar, libnet-ssleay-perl, freeradius, snort3,
  civetweb, lftp, imapfilter, boinc-client, thrift, znc, libesmtp, ntopng,
  libcoap and pjproject, and drop openssl-engines from the freediameter RDEPENDS
  (meta-oe, meta-networking, meta-python)
- Fix the build with OpenSSL 4.0 in kea, u-boot, serf and socat, and backport
  upstream OpenSSL 4.0 support to python3 (oe-core)
- Add a tinfoil prepared task runner and a bitbake -b mode that runs a single
  task, stop setConfig coercing bool values to truthy strings, include the task
  name in pending_hash_index, fix the prio_map init of the basic scheduler and
  treat a GCS GatewayTimeout as a fetch failure (bitbake)
- devtool ide-sdk: attach via extended-remote, default to all modified recipes,
  detect stale gcc python helpers in the recipe sysroot, fix the meson
  IntelliSense for the gcc toolchain and wait for gdbserver readiness, plus new
  oe-selftest coverage; devtool: handle symlinks when cleaning the source tree
  and pass tar -m in deploy-target (oe-core)
- boost: make ICU support configurable, kernel-fit-image: skip the signing key
  check for a PKCS #11 URI, grub: disable grub-protect for native builds,
  cmake-native: use the bundled nghttp2 with the bundled curl, and retain: allow
  certain tasks to be ignored (oe-core)
- initscripts: avoid the service dependency in mountnfs.sh, ccp-example: fix the
  PID file handling, ptest-perl: fix the overly greedy SKIP detection,
  license_finder: ignore non-files in license directories, and
  boost-build-native: work around the reproducibility issues (oe-core)
- CVE_PRODUCT mappings for dnsmasq, ldns, mariadb, jq, php, libssh,
  python3-ldap, python3-twisted, python3-ujson, python3-twitter, python3-flask,
  python3-flask-user, python3-aiohttp, python3-waitress and python3-werkzeug
  (meta-oe, meta-networking, meta-python), and for patch, vim, vim-tiny,
  python3-lxml and u-boot, which now shares its CVE_PRODUCT with u-boot-tools
  (oe-core)
- cve-exclusions: set the status of CVE-2019-14899, CVE-2021-3714,
  CVE-2021-3864, CVE-2022-0400, CVE-2022-1247, CVE-2022-4543, CVE-2023-3397,
  CVE-2023-6238 and CVE-2023-6240, and set the libevent status for
  CVE-2026-63380 (oe-core)
- Upgrade rust to 1.98.0, go to 1.27.0, gstreamer1.0 and its plugin set to
  1.28.6, cmake to 4.4.3, ccache to 4.14, pkgconf to 3.0.6, barebox to
  2026.08.0, vim to 9.2.0993, man-pages to 6.19, diffoscope to 329, libslirp to
  4.9.4, libxmlb to 0.3.29, libxfont2 to 2.0.9, netbase to 6.6, repo to 2.66.1,
  cargo-c to 0.10.25, utfcpp to 4.2.0, ed to 1.22.6, makedepend to 1.0.10,
  python3-cryptography to 50.0.1, python3-maturin to 1.15.0, python3-pip to
  26.2.1, python3-idna to 3.19, python3-pdm to 2.28.2, python3-git to 3.1.60,
  python3-uv-build to 0.12.6 and python3-imagesize to 2.0.1, and pick up the
  glibc stable 2.44 branch updates (oe-core)
- Upgrade php to 8.5.10, nodejs to 24.20.0, doxygen to 1.18.0, cockpit to 366,
  proftpd to 1.3.9d, srt to 1.5.7, mpd to 0.24.14, libmpdclient to 2.27, ncmpc
  to 0.54, libopenmpt to 0.8.9, libheif to 1.23.2, imagemagick to 7.1.2-30,
  libdeflate to 1.26, libmxml to 4.0.5, faad2 to 2.11.3, vboxguestdrivers to
  7.2.16, asyncmqtt to 10.3.1, swagger-ui to 5.32.14, ctags to 6.2.20260823.0
  and a batch of python3 modules including python3-evdev to 2.0.0 and
  python3-nanobind to 3.0.0 (meta-oe, meta-python)
- pipewire: add the pw-voiceui SVA voice-UI control/listen client, tinyalsa:
  dispatch pcm_ioctl() through the plugin ops, thermald: fix the build on 32-bit
  ARM, redis: fix the install prefix, and libfaketime: extend to nativesdk
  (meta-oe)
- Update the linux-qcom-next and linux-qcom-6.18 kernel tags, upgrade the
  shikra, sm8750 and kaanapali boot firmware, iris-video-dlkm, kgsl-dlkm,
  camera-service and userspace-resource-manager, backport A830v1 support to mesa
  and enable the qcomflash image type by default (meta-qcom)
- Update the Holoscan stack: holoscan-sdk and holohub-apps to 4.5.0,
  holoscan-sensor-bridge to 2.7.0 and gxf-core to 5.7.1, and add
  python3-wheel-native to the DEPENDS of python3-cuda and python3-cupy
  (meta-tegra-community)
- u-boot: fix the pylibfdt build with swig 4.5.0, and pick up the CI/CD
  auto-merger updates (meta-ti)
- arm/uefi-secureboot: fix the race with the secureboot keys, and enable CMA for
  the Ethos-U on corstone1000 (meta-arm)
- Document the INSANE_SKIP exceptions and fix the variable spacing and
  multi-line indentation flagged by oelint across the i.MX and QorIQ recipes
  (meta-freescale)
- docs: add the JetPack 6.2.3 / L4T R36.5.2 release notes and update
  Which-branch for the latest scarthgap (meta-tegra)
- Fix the ptest failures caused by pytest, CPython and dependency version skew
  in python3-pytest-sugar, python3-time-machine, python3-wrapt, python3-uvicorn,
  python3-typing-inspection, python3-typer, python3-rapidjson, python3-pyzmq,
  python3-pylint, python3-pydbus, python3-pydantic, python3-orjson,
  python3-flask, python3-filelock and python3-bleak (meta-python)
- fitimage.bbclass: add a command line property, srt: match the SRCREV to its
  tag, and upgrade googletest to 1.18.0 (meta-oe)
- Upgrade openssl to 3.5.8, qemu to 11.1.1, the lttng stack (lttng-tools,
  lttng-ust and lttng-modules) to 2.16.0, harfbuzz to 14.4.0, vte to 0.84.1,
  dos2unix to 7.5.7, python3-click to 8.5.0, python3-websockets to 17.1 and
  python3-scons to 4.11.1 (oe-core)
- wget: fix CVE-2026-58470, bluez5: fix the ABORT response being discarded in
  gobex transfers, improve_kernel_cve_report: fix the backported-patch check,
  and correct the homepage of golang and python3-certifi (oe-core)
- Fix the OP-TEE coexistence, migrate the gst-plugins-imsdk-common source
  repository to qimsdk, and cut the cost of building the qcomflash tarball by
  skipping the OTA images it already contains (meta-qcom)
- aide: fix the unstable install task hash and the build with nettle 4.x,
  samhain: fix the server startup on systemd-based systems, suricata: handle the
  oe_cargo_build removal, and tpm2-tools: fix the PACKAGECONFIG typo
  (meta-security)
- Fill in the missing HOMEPAGE/SUMMARY in the meta-tpm recipes, fix the
  ima-evm-utils LICENSE and the LICENSE syntax QA warnings, set the CVE status
  for tpm2-tss (CVE-2024-29040) and tpm2-tools (CVE-2017-7524, CVE-2024-29039),
  drop an unused dm-verity variable and fix the broken README URLs and wic doc
  paths (meta-security)
- optee-test: fix the build against OpenSSL 4.0, l4t_deb_pkgfeed: drop the use
  of the tar wrapper workaround, and strip the trailing whitespace from the
  optee and gcc-for-nvcc recipes (meta-tegra)
- weston: fix the PACKAGES order so xwayland.so stays in weston-xwayland, and
  ignore the known out-of-layer requires in oelint (meta-freescale)
- Update the submodule refs on the 6.11 branch (meta-qt6)
- Update to JetPack 7.2.1 / L4T 39.2.1: rename the l4t recipes from 39.2.0,
  refresh the BSP and nvidia-l4t-\* deb checksums, update the kernel and
  nvidia-kernel-oot SRCREVs, the edk2-nvidia UEFI sources to r39.2.1, CUDA to
  13.2.2 / 595.71.05, and vpi and pva-sdk, plus the matching release notes
  (meta-tegra)
- l4t-usb-device-mode: mark l4tbr0 as not required for online and use
  SYSTEMD_WANTS instead of a synchronous systemctl call, tegra-nvpower: split
  pylibjetsonpower into its own python subpackage, nvgstapps: fix audioconvert
  being skipped for list-type format caps in nvgstplayer, tegra-common: add
  kernel-module-spidev to RRECOMMENDS, tegra-uefi-prebuilt: skip when
  TEGRA_MINIMAL_BOOT is set, and factor out the vendor kernel check (meta-tegra)
- gst-plugins-imsdk-common: add App Builder SDK packaging support, update the
  linux-qcom-6.18 kernel to the qcom-6.18.y-20260828 tag (v6.18.37), and
  introduce weekly CI builds (meta-qcom)
- vpi4-samples: update to 4.1.4 (meta-tegra-community)

### Added

- Add the e2fsprogs-ext4sparse-native recipe, which builds ext2simg using
  android-tools-native (meta-oe)
- Add the llhttp and expected-lite recipes, needed by restinio 0.7.x
  (meta-networking)
- Add the exempi, python3-python-xmp-toolkit and python3-glances recipes, the
  latter with ptest support (meta-oe, meta-python)
- Add the coremark-pro, ramspeed-smp, sockperf, wrk2, unixbench, hackbench and
  cyclictest benchmark recipes (meta-oe)
- Add a python_pbr class for the Python Build Reasonableness backend, and switch
  python3-pbr to it (oe-core)
- Add bitbake-registry configurations for nodistro and poky on master to every
  meta-openembedded sub-layer (meta-oe)
- Add the imx93-11x11-lpddr4x-frdm machine configuration (meta-freescale)
- Add the mesa-libclc recipe, a fork of libclc for Rusticl in mesa (oe-core)
- Add AGENTS.md, documenting the conventions for AI coding agents (oe-core,
  bitbake)
- Import the libtracefs recipe from meta-oe (oe-core)
- Add the lg and python3-lgpio recipes (meta-raspberrypi)
- Add the python3-msgspec recipe (meta-python)
- Add a monitor-disk-space configuration fragment (oe-core)
- Import the libclc recipe from the removed oe-core recipe (meta-ti)
- Add the cuda-culibos recipe (meta-tegra)
- Add the cudnn-samples and cudnn-tests recipes for the cuDNN 9.20.0 sample
  applications, and the freeimage recipe for FreeImage 3.19.11
  (meta-tegra-community)

### Removed

- Removed the linux-kernel-base bbclass, whose remaining code now lives in
  kernel-arch and lib/oe/kernel.py (oe-core)
- Removed the gptfdisk recipe and wic's dependency on it (oe-core)
- Removed the stale qcs615, qcs6490, qcs8300 and qcs9100 boot firmware recipes
  and the recipes whose LICENSE was set to CLOSED (meta-qcom)
- Removed the libclc recipe, superseded by mesa-libclc, and the broken wic link
  in scripts/esdk-tools (oe-core)
- Removed the libtracefs recipe, which now lives in oe-core (meta-oe)
- Removed the linux-atm recipe, and stopped building and delivering ntpdate
  (meta-networking)
- Removed support for the GROUPMEMS_PARAM variable from useradd.bbclass, along
  with its useradd_base, useradd-staticids, package.bbclass and
  documentation.conf references (oe-core)
- Removed the xdp-tools-ti recipe (meta-ti)
- Removed the tar-l4t-workaround-native recipe (meta-tegra)

## [2026.07] - 2026-07-31

### Changed

- python3-wxgtk4: use a valid SPDX identifier (LGPL-2.0-or-later WITH
  WxWindows-exception-3.1) for the wxWindows license to fix the license-exists
  QA failure (meta-python)
- Intel: upgrade linux-intel and linux-intel-rt to 6.18.33, intel-media-driver
  to 26.2.3, intel-compute-runtime to 26.22.38646.4, intel-graphics-compiler to
  2.36.3, level-zero to 1.31.0 and linux-npu-driver to 1.33.0 (meta-intel)
- Qualcomm: upgrade linux-qcom-6.18 to v6.18.37, u-boot to 2026.07, the Adreno
  GPU driver to 1.877.2, the Adreno KGSL driver to v1.0.9, the iris video driver
  to v1.0.22, the CamX driver to v1.0.4 and firmware-qcom-boot to 00135, and
  enable the FastCV DSP packages for Shikra, Glymur and IQ-615 (meta-qcom)
- i.MX: update the i.MX opencv fork to 4.13.0 and mcore to lf-6.18.20-2.0.0, and
  apply a layer-wide oelint metadata cleanup (meta-freescale)
- TI: migrate mesa-pvr to v25.2.8, update the K3 TF-A to 2.15 and relocate
  linux-firmware from meta-arago (meta-ti)
- TI: bump linux-ti-mainline to v7.1 and u-boot-ti-mainline to v2026.07
  (meta-ti)
- Tegra: expose the Tegra264 fTPM to Linux, add t264 initrd-flash --erase-nvme
  and forward DEBUG_PREFIX_MAP flags to nvcc (meta-tegra)
- Tegra: add tegra264 support to linux-yocto 6.18 via the tegra-kernel-cache
  kmeta, add TEGRA_MINIMAL_BOOT and FMP image type GUID controls for UEFI
  capsules, refactor the devkit audio/wifi/ethernet handling and fix WiFi,
  Bluetooth and Ethernet on p3768 (meta-tegra)
- Tegra community: update PyTorch to 2.13.0 and torchvision to 0.28.0
  (meta-tegra-community)
- Raspberry Pi: switch linux-raspberrypi to 6.18 (pinning RPi4 to 6.12) and
  update rpi-eeprom and bootfiles firmware (meta-raspberrypi)
- RISC-V: update u-boot-spl-k3 and esos-k3 to 1.0.2 (meta-riscv)
- meta-arm: update the Arm GNU toolchain and OpenCSD to 1.8.3, refresh the
  Corstone-1000 A320 FVP to 11.31 and fix u-boot UEFI secure boot on v2026.04
- Variscite: update linux-variscite and u-boot-variscite to the latest revisions
  (meta-variscite-bsp)
- Rockchip: update the rauc keyring path for the meta-rauc relocation
  (meta-rockchip)
- swupdate: add SWUPDATE_CMS_MD to select the CMS digest and support multiple
  CMS signers (meta-swupdate)
- xfce4-dev-tools: upgrade 4.21.1 to 4.21.2 (meta-oe)
- Convert recipe licenses to valid SPDX expressions and fix license-format
  errors across meta-qt6, meta-odroid, meta-oe and oe-core (glib-networking,
  linux-firmware, ktx-software, liboauth, mimic and others)
- Upgrade glibc to 2.44 release and fix the resulting m4 ptest hang
- Upgrade binutils to 2.47 release
- Upgrade perl to 5.44.0
- Upgrade systemd to 261.1 and enable coredump by default
- Upgrade qemu to 11.0.3
- Upgrade cmake to 4.4.1 and pseudo to 1.9.10
- Upgrade linux-yocto/6.18 to v6.18.39 and bump linux-yocto-dev to v7.2
- Upgrade opensbi to 1.9
- Upgrade libpsl to 0.23.0, convert it to meson and enable it in curl and wget
- Upgrade libarchive to 3.8.9, ethtool and btrfs-tools to 7.1, sqlite3 to
  3.53.4, gnupg to 2.5.21, dropbear to 2026.94, bind to 9.20.26 and libseccomp
  to 2.6.1 (oe-core)
- Security fixes for patch (CVE-2026-56288, CVE-2026-56289), python3
  (CVE-2026-4360) and wget (CVE-2026-58469, CVE-2026-58472) (oe-core)
- xorg-libs: build with meson where possible (oe-core)
- kernel-arch: add KERNEL_TOOLCHAIN to switch the whole kernel toolchain and
  fall back to GNU ld unless ld-is-lld is in DISTRO_FEATURES (oe-core)
- rust: refactor source handling into a shared work-shared recipe and fix
  reproducibility with shared source trees (oe-core)
- testimage: capture systemd coredumps on test failures (oe-core)
- kernel-fit-image: introduce FIT_OS to override the 'os' field and make the
  kernel entry point and load address optional (oe-core)
- bitbake: vendorize the bundled third-party libraries, add PyPI packaging for
  bitbake-setup, accept sha256 revisions and fix command argument construction
  in the git, az, svn, sftp, repo and gitannex fetchers
- meta-oe upgrades: fwupd 2.1.7, tmux 3.7, zfs 2.4.3, freerdp3 3.30.0, xfsprogs
  7.1.1, nss 3.126, poppler 26.07.0, cryptsetup 2.8.7, transmission 4.1.3, redis
  8.8.1, nodejs 24.18.1 and gst-editing-services 1.28.4
- Qt6: backport a qtwebengine build fix and skip the buildpaths QA check for the
  qtbase, qtdeclarative and shiboken src/ptest packages (meta-qt6)
- meta-clang: pin perf via KERNEL_TOOLCHAIN instead of TOOLCHAIN in
  nonclangable.conf so kernel-arch inheritors keep matching signatures
- Upgrade the Vulkan stack to 1.4.357.0 - vulkan-headers, vulkan-loader,
  vulkan-tools, vulkan-utility-libraries, vulkan-validation-layers, vulkan-volk,
  spirv-headers, spirv-tools and glslang (oe-core)
- libgit2: add a nativesdk variant for the cargo and rust components that use it
  instead of a bundled copy (oe-core)
- oe-selftest: drop a duplicated KVM presence test from the u-boot tests
  (oe-core)

### Added

- Qualcomm: add the Shikra-EVK machine and modem-firmware packaging recipes for
  RB3 Gen2 and QCM6490-IDP (meta-qcom)
- RISC-V: add the k3-com260 machine (meta-riscv)
- Tegra community: add DeepStream 9.1 (L4T R39.2) and the holoscan-sensor-bridge
  and nvcomp recipes (meta-tegra-community)
- Add the python3-pytest-relaxed recipe (meta-python)
- Import the libzip recipe from meta-oe and add the gstreamer1.0-plugins-rs
  package (oe-core)
- Add nativesdk-packagegroup-sdk-host-clang,
  nativesdk-packagegroup-sdk-host-rust and packagegroup-core-buildessential-rust
  (oe-core)
- Add the python3-pytest-httpserver, python3-devtools, python3-pytest-examples,
  python3-ruff, python3-canopen and python3-canmatrix recipes (meta-python)
- Add the memory-control-config recipe for per-service systemd memory limits
  (meta-oe)
- Qt6: add python3-pyqt6 6.11.0, python3-pyqt6-sip 13.11.1 and
  python3-pyqt-builder-native 1.19.1 (meta-qt6)
- Tegra: add the tegra-nvsci-headers, tegra-libraries-vulkan-sc and
  tegra-vulkan-sc-samples recipes (meta-tegra)
- Tegra community: add the vkcube, rendercheck, stream and schbench recipes
  (meta-tegra-community)

### Removed

- Removed recipes - proxy-libintl, uml-utilities (meta-oe), libxfont (oe-core),
  ti-cgt6x-7, ti-cgt470 (meta-ti) and the obsolete tegra-wifi and
  tegra-bluetooth recipes (meta-tegra)

## [2026.06] - 2026-06-30

### Changed

- Upgrade GCC to 16.1 release
- Upgrade glibc to 2.43 stable branch
- Upgrade clang/llvm to 22.1.8 release
- Upgrade rust to 1.96.0
- Upgrade go compiler to 1.26.4
- Upgrade gdb to 17.2
- Upgrade binutils to 2.46.1 release
- Upgrade perl to 5.42.2
- Upgrade qemu to 11.0.1
- Upgrade python to 3.14.6
- Upgrade busybox to 1.38.0
- Upgrade mesa to 26.1.2
- Upgrade openssl to 3.5.7
- Upgrade gnutls to 3.8.13 and nettle to 4.0
- Upgrade vulkan recipes to 1.4.350.0
- Upgrade glib-2.0 to 2.88.1
- Upgrade gstreamer and plugins to 1.28.4
- Upgrade ffmpeg to 8.1.2
- Upgrade linux-yocto/6.18 to v6.18.35 and bump linux-yocto-dev to v7.1
- Upgrade linux-firmware to 20260622
- Upgrade reference u-boot to 2026.04
- Upgrade wayland to 1.25.0 and wayland-protocols to 1.49
- Upgrade weston to 15.0.1
- Upgrade harfbuzz to 14.2.1
- Upgrade gtk4 to 4.22.4 and gtk+3 to 3.24.52
- Upgrade libadwaita to 1.9.1 and librsvg to 2.62.3
- Upgrade curl to 8.20.0
- Upgrade git to 2.54.0 and raise minimum required git to 2.22.0
- Upgrade cmake to 4.3.3 and meson to 1.11.1
- Upgrade valgrind to 3.27.1
- Upgrade libxml2 to 2.15.3 and expat to 2.8.1
- Upgrade ruby to 4.0.5
- Upgrade tzdata/tzcode to 2026b
- Upgrade strace, ethtool, iproute2 and btrfs-tools to 7.0
- Upgrade QT6 6.10 -> 6.11 and enable KMS support in qtbase by default
- Upgrade nodejs to 24.16.0 LTS
- Upgrade PHP to 8.5.7
- Upgrade MariaDB to 11.4.12 and PostgreSQL to 17.10
- Upgrade XFCE components to 4.21.2
- Upgrade gnome-shell to 48.8 and gdm to 50.1
- Upgrade octave to 11.3.0, graphviz to 15.0.0 and doxygen to 1.17.0
- Upgrade freerdp3 to 3.27.1, nginx to 1.30.3 and apache2 to 2.4.67
- Upgrade wireshark to 4.6.6 and botan to 3.12.0
- Upgrade valkey to 9.0.4 and python3-redis to 8.0.0
- Upgrade plymouth to 26.124.222 and dracut to 111
- Upgrade 7zip to 26.01
- Upgrade swupdate to 2026.05.1
- Upgrade util-linux to 2.42.2, parted to 3.7, man-pages to 6.18 and inetutils
  to 2.8
- Upgrade python3-numpy to 2.5.0, elfutils to 0.195, bind to 9.20.24 and
  libinput to 1.31.3
- Upgrade lttng (tools/ust/modules) to 2.15.1, vte to 0.84.0 and native ovmf to
  edk2-stable202605
- Upgrade crash to 9.0.2 and add the crash-memory-driver recipe (meta-oe)
- Use dbus-broker to provide D-Bus on systemd distros
- bitbake fetcher hardening: drop shell=True from runfetchcmd and convert all
  fetchers and unpack() to use argument lists instead of shell strings
- bitbake: improve crate fetcher to use CDN and skip yanked versions, and
  validate unihash values in hashserv
- Switch Yocto Project source mirrors to HTTPS
- useradd: switch from --root to --prefix and add USERMOD_PARAM support
- glibc/gcc-runtime: disable automatic libatomic linking
- ovmf: add Clang toolchain support
- Disable kernel module deploy tarball by default
- BSP: update OP-TEE to 4.10.0, trusted-firmware-a LTS to 2.14.2 and
  edk2-firmware to 202605 (meta-arm)
- Tegra: update L4T from R36.5.0 to R39.2.0 (JetPack 7.2) with CUDA 13.2, cuDNN
  9.20 and TensorRT 10.16, and switch Orin DEFAULTTUNE to aarch64
- Tegra community: update PyTorch to 2.11.0 and torchvision to 0.26.0, and split
  python3-cuda into python3-cuda-bindings, python3-cuda-pathfinder and
  python3-cuda-python
- i.MX: bump linux-fslc-imx BSP to LF6.18.2_1.0.0, imx-gpu-viv to 6.4.11.p4.4,
  firmware-imx to 8.31 and Weston to v14 (meta-freescale)
- Qualcomm: upgrade linux-qcom-6.18 to v6.18.30, u-boot to 2026.07, Adreno GPU
  to 1.855.5, QAIRT SDK to 2.47.0, the iris video driver to v1.0.20 and rmtfs to
  release 1.3, and switch Ride platforms to Gunyah virtualization (meta-qcom)
- RISC-V: upgrade linux-mainline kernel to 7.0 (meta-riscv)
- TI: upgrade Rogue GPU driver to 26.1 and BeagleBoard kernel to 6.12.57
- Intel: restructure intel-oneapi-toolkit into a unified 2026.0.0.198 recipe
  with mkl/ipp split into sub-packages
- Raspberry Pi: upgrade linux-raspberrypi/6.12 to 6.12.87
- Security: upgrade suricata to 8.0.4, clamav to 1.4.4 and crowdsec to 1.7.7
- Security: fix CVEs in libssh2 (CVE-2026-55199, CVE-2026-55200) and binutils
  (CVE-2026-6846)

### Added

- Added recipes - assimp, vkmark, cloudflared, ssh-audit, lsd, playerctl,
  libyuv, librav1e, svt-av1, octave, xdp-tools, pegtl, python3-qemu-qmp,
  python3-cyclonedx-python-lib, python3-packageurl-python
- Add upstream-stable-release-point and python_uv_build classes in oe-core
- Add devtool upgrade --stable option with changelog extraction
- Add 64-bit time/file-offset (time64) support for 32-bit nativesdk
- Add ptest support for go, googletest, lcms, hunspell and openjpeg
- Add SBOM (CycloneDX) generation support to QT6
- Tegra: add Tegra264 (Thor) / AGX Thor SOM machine support, initrd-flash for
  Orin, and python3-jetson-io
- Qualcomm: add SDX75 SoC/IDP and IQ-8275-AC STARTER EVK board support, FIT boot
  support and Hamoa CamX camera module
- RISC-V: add machines k3-pico-itx (SpacemiT K3), dc-roma-fml13v01
  (DeepComputing ROMA laptop) and bananapi-cm6-io
- meta-arm: add trusted-firmware-a v2.15.0, trusted-firmware-m 2.3.0 and a
  standalone corstone1000-a320-fvp machine
- meta-freescale: import fsl-image-\* images, packagegroups and imx-gpu-sdk from
  meta-freescale-distro, and add i.MX91/i.MX93 imx-boot-container support
- meta-ti: add meta-ti-test layer and initramfs-module-netsetup for NFS boot
- Raspberry Pi: add linux-raspberrypi recipe for the 6.18 kernel

### Removed

- Removed recipes - libsoup-2.4, libpcre, webrtc-audio-processing, android-tools
  5.x
- Drop libpcre (PCRE1) packageconfig from wget and slang in favor of libpcre2
- Drop pyinotify and git-make-shallow from bitbake
- Drop do_package_write_tar and related package_manager code from oe-core
- Remove linux-yocto CVE exclusion lists (handled by sbom-cve-check)
- Tegra: remove nvidia-docker and tegra-libraries-dla-compiler recipes
- meta-arm: remove older trusted-firmware-a LTS and trusted-firmware-m 2.1.4
- meta-intel: drop archived i965 intel-vaapi-driver backend
- meta-clang: remove obsolete bbappends (ncurses, mdadm, valgrind)

## [2026.04] - 2026-04-30

### Changed

- Upgrade QT6 6.10 -> 6.11
- Convert confusing append to assignment in several recipes
- Fix build issues seen with use of autoconf 2.73
- Upgrade OSTree to 2026.01
- Fix reproduciblity issues with autoconf 2.73
- Do not override system linker to not be LLD
- Use rpi distro provided vlc and ffmpeg on rpi machines
- Drop libhugetlbfs dependency in memcached
- Add ptest support to several recipes
- Fix kernel selftests
- Update linux-yocto to 6.18.24
- Upgrade OpenSSH to 10.3p1
- Fix build issues seen with clang-22

### Added

- Added recipes - isocline, coremark

### Removed

- Removed recipes - netcf, libgdata, openct

## [2026.03] - 2026-03-31

### Changed

- Upgrade binutils to 2.46 release
- Upgrade perl to 5.42.0
- Upgrade linux-yocto/6.18 to v6.18.19
- Add recipes for sbom-cve-check
- Upgrade systemd to 259.3
- Upgrade ccache to 4.12.3
- Upgrade go to 1.26.1
- Upgrade lua to 5.5.0
- Upgrade gettext to 1.0
- Upgrade glibc to 2.43 release
- Fix recipes to work with glibc 2.43
- Enable rust in kernel
- Enable dynamic LLVM linking by default in rust compiler
- Upgrade XFCE to 4.21
- Upgrade nodejs to 22.22.1
- Update layers to support YP 6.0 (wrynose) release
- Update weston to 15.0.0
- Upgrade musl to 1.2.6
- Update linux-mainline-k1 to 7.0-rc5
- Include tag in SRC_URI for several recipes using git fetcher
- Update packing commands to match modern git in git fetcher
- Upgrade mesa to 26.0.3
- Upgrade clang/llvm to 22.x
- Drop soup2 support for few recipes

### Added

- Add kas project for beagleV-ahead
- Add check-layer to CI workflow in meta-riscv
- add new MACHINE muse-pi-pro
- New recipes - sd, python3-kirk

### Removed

- Remove support for pkgconfig in favor of pkgconf
- Remove SPDX 2.2 support
- Removed recipes - python3-pyzstd

## [2026.02] - 2026-02-28

### Changed

- Add CVE_PRODUCT product name entries in several recipes
- Upgrade PHP to 8.5.3
- Upgrade rpidistro ffmpeg to 7.1.13
- Switch kerel for K1 SOCs to linux-mainline-k1 6.19
- Update L4T from R36.4.4 to R36.5.0
- Update affected recipes to build with Jetpack R36.5.0
- Add recipe for linux-yocto 6.12 in tegra layer
- Upgrade coreutils to 9.10
- Upgrade go compiler to 1.26.0
- Disable TLS 1.0/1.1 by default in OpenSSL
- Upgrade mesa to 26.0.0
- Update linux-yocto/6.18 to v6.18.8

### Added

- Added recipes - thermald, redis-8,hotdoc, python3-dbus-deviation
  python3-wheezy-template, python3-toposort, python3-schema drm-framebuffer,
  python3-pytest-env, media-types, mailcap glaze, cjose, onboard, tmon,
  tegra-kernel-makefile

### Removed

- Removed recipes - redis-6.2.21, can-isotp, mime-support openssl111, jquery,
  linux-yocto/6.16, linux-yocto/6.12
- Drop sysvinit PACKAGECONFIG from systemd
- Drop default-versions.inc

## [2026.01] - 2026-01-30

### Changed

- Set CVE_PRODUCT for meta-openembedded layers
- Introduce k1 include and SOC_FAMILY in RISCV layer
- Package fuse and dram-info tools in tegra-tools
- Upgrade LLVM/Clang to 21.1.8 release
- Upgrade rust to 1.92.0
- Upgrade spirv-llvm-translator to 21.1.3
- Upgrade Qemu to 10.2.0
- Upgrade QT to 6.10.3
- Add ptest support for python3-django, nanomsg and nng python3-filelock,
  python3-send2trash
- Update GRPC to 1.76.0
- Update recipes to enable gnome 49 support
- Upgrade nodeJS to 22.22.0
- Add kas support for qemuriscv64
- Upgrade go compiler to 1.25.6
- Upgrade mesa to 25.3.3
- Upgrade python to 3.14.2 release
- Upgrade linux-yocto/6.12 to 6.12.64 and linux-yocto/6.18 to v6.18.5
- Upgrade OpenSBI to 1.8.1
- Use libtool to install test binaries for several core layer recipes
- Handle openat2 in pseudo

### Added

- Add new recipes for - python3-bumble, python3-pyee, u-boot-spl-k1 kmscon,
  libtsm, python3-pytokens, python3-tblib
- Add new machines for bananapi-f3 and orangepi-rv2-mainline and eswin-ebc77

### Removed

- Removed recipes - python3-django 4.2

## [2025.12] - 2025-12-31

### Changed

- Update mpd to 0.24.6
- Update dbus-broker to 37 and add ptest support
- Upgrade linux-raspberrypi-6.12 to 6.12.58
- Add kas project for orangepi-rv2 in meta-riscv
- Upgrade gstreamer 1.26.5 -> 1.26.7
- Upgrade clang to 21.1.7
- Switch recipes which need PCRE to use libpcre2 as first choice
- Add ptest support for gupnp-av and gssdp
- Add support for swupdate 2025.12 release
- Add support for llvm-libgcc
- Upgrade gtk4 to 4.20.2
- Add ptest support for gupnp-igd, libcheck
- Fix recipes to build with upcoming glibc 2.43+
- Upgrade PHP to 8.5.0
- Disable LTO with clang for some recipes e.g. bluez, zlib, systemd-boot
- Add -ffat-lto-objects to clang LTO settings
- Add HOMEPAGE entry in several recipes
- Normalizing <cmath> usage in cuda-cccl to fix macros
- Upgrade systemd to 258.1
- Add clock group in base filesystem
- Upgrade sqlite to 3.51.1
- Upgrade go compiler to 1.25.5
- Upgrade linux-yocto/6.12 to v6.12.62
- Upgrade valgrind to 3.26.0
- Fix packagegroups contents to exclude packages not building for riscv32
- In ripgrep limit libstd-rs dependency to apply for target alone
- Enable fortran support at distro scope for yoe
- Drop LLVMVERSION in meta-clang
- Add ptest support to wireplumber, freerdp3, crossguid, libmediaart-2.0,
  uriparser python3-pyconnman, python3-priority, python3-hyperframe,
  python3-hpack, python3-h2 botan
- Fix ltp and strace to build/test with linux 6.18
- Upgrade alsa recipes to 1.2.15
- Upgrade linux UAPI headers to 6.18
- Allow out-of-tree builds for libseccomp
- Disable workspaces in go recipes
- Upgrade gstreamer recipes to 1.26.9
- Enable 802.11be support in wpa-supplicant
- Upgrade meson to 1.10.0
- Remove \*.la from FILES for recipes using meson
- Upgrade rust to 1.91.1
- Change GOTMPDIR to improve reproducibility of go recipes

### Added

- New recipes - python3-fastapi[-cli], python3-annotated-doc, python3-soundcard
  python3-mpv, python3-svglib, python3-cssselect2, python3-tinycss2
  python3-reportlab, colortail, holohub-apps, ngc-cli, ucxx, matx
  concurrentqueue, claraviz, ripgrep, fd-find,
  python3-sphinxcontrib-svg2pdfconverter python3-pyro5, linux-yocto/6.18

### Removed

- Removed recipes - yasm, lowpan-tools, libconfig-tegra, python3-pyro4,
  linux-yocto/6.17
- Remove dleyna support and recipes from meta-openembedded
- Drop PTEST_EXPECT_FAILURE from core-image-ptest
- Remove obsolete oelint class

## [2025.11] - 2025-11-30

### Changed

- Update linux-yocto/6.12: to 6.12.55
- Introduce linux-yocto/6.17 and update to v6.17.6
- Apply --print-multiarch omission in python to non-native builds with clang
- Update gnome-software to 49.1
- Fix uuu build with clang-21 and cmake-4
- Fix linux-firmware and perf build with linux-variscite 6.1
- Add UPSTREAM_CHECK_PYPI_PACKAGE for several packages in meta-openembedded
- Switch variscite imx8 projects to use scarthgap release with 6.6.52 kernel
- Upgrade curl to 8.17.0
- Upgrade clang/llvm to 21.1.5 release
- Upgrade openSSH to 10.2p1
- Use SRC_URI from gnomebase for several recipes in OE-core
- Upgrade go compiler to 1.25.4
- Fix Nezha/RISCV machine build and boot
- Fix yoe updater for VisionFive2 project
- Remove php-phar from PHP to support reproducible build
- Upgrade VisionFive2 to use JH7110_VF2_6.12_v6.0.0 SDK and 6.12 kernel
- Fix weston crash on RPI machines
- Upgrade QT6 to 6.10.2
- Fix building visionfive2 SDK firmware fetching location
- Fix -fcanon-prefix-map handling
- Use native gawk to fix glibc reproducibility

### Added

- Added recipes - python3-checksec-py, python3-pylddwrap, python3-icontract fex,
  gpp, gtk-layer-shell,

### Removed

- Removed tcp-wrappers recipes and support in other packages

## [2025.10] - 2025-10-31

### Changed

- Use clang for native pieces for qtpdf as well
- Upgrade mariaDB to 11.4.8
- Upgrade reference u-boot 2025.07 -> 2025.10
- Upgrade OpenSSL to 3.5.4
- Separate clang and llvm into separate recipes
- Upgrade Clang/LLVM to 21.1.4 release
- Update musl to tip of trunk
- Require mimimum gcc version on build host to 10.1
- Upgrade abseil-cpp to 20250814.1 release and fix its dependents
- Add dmem support in OpenOCD for am64xx and j784s4 platforms
- Fix tegra-storage-layout to work with UNPACKDIR change
- Upgrade go compiler to 1.25.3
- Add persisten /data partition to AGX platforms, reduce rootfs size to 8GB
- Update LVGL recipes to 9.4.0
- Update rtorrent to 0.16.1
- Fix failing ptests in meta-oe, meta-perl layers
- Update PHP to 8.4.14
- Upgrade NodeJS to 22.21.0
- Upgrade linux-yocto/6.16 to 6.16.11 and linux-yocto/6.12 to 6.12.52
- Use llvm instead of rust-llvm in rust recipe
- Upgrade openssh to 10.0p1 -> 10.1p1
- Upgrade OPKG 0.7.0 -> 0.8.0
- Fix cross-canadian packages to work with clang in SDK environment

### Added

- Added recipes - touchpademulator, gni, python3-pcpp, python3-questionary
  python3-pyfiglet, python3-pybase64, python3-orjson, python3-mmh3 libpisp
- Add new machine for Raspberry Pi 2B V1.2 (64-bit)
- Add support for OrangePi RV2 with mainline Linux
- Add zsh-completion-pkgs image feature

### Removed

- Removed recipes - rust-llvm

## [2025.09] - 2025-09-30

### Changed

- Reduce use of --undefined-version with lld, fix recipes
- Upgrade to Clang 21.1.0 major release
- Fix and upgrade recipes to build with clang-21
- Upgrade bpftrace to 0.24.0
- Upgrade boost to 1.89.0 and fix recipes for API changes
- Check recipes needing opengl distro feature
- Upgrade klibc to 2.0.14
- Upgrade nodejs to 22.19.0
- Fix beaglev-ahead support and upgrade kernel to 6.15
- Update NVCC GCC to 13.2
- Add support for OVERLAYS for tegra platforms
- Bump default kernel reference for QEMU machines to 6.16
- Upgrade mesa to 25.2.2
- Upgrade linux-yocto/6.16 to 6.16.9 and linux-yocto/6.12 to 6.12.49
- Upgrade ruby to 3.4.5
- Upgrade rust compiler to 1.89.0
- Address all failures in core-image-ptest-all for qemux86-64/musl
- Upgrade apt to 3.0.3
- Upgrade QT6 to use 6.10 release
- Upgrade ffmpeg to 8.0 and fix recipes to build with ffmpeg 8.0 APIs
- Fix beaglev-ahead kernel builds
- Enable GPU backends for the opencl DISTRO_FEATURE
- Upgrade clang to 21.1.1 release
- Upgrade binutils on to latest on 2.45 release branch
- Remove fcntl-lock from util-linux
- Provide virtuals for vulkan and opencl drivers in mesa-pvr-riscv
- Update curl to 8.16.0
- Update mesa to 25.2.3
- Use OE-core + bitbake instead of poky repo for core layer

### Added

- New recipes - python3-pre-commit, python3-nodeenv, python3-identify
  python3-ukkonen, python3-cfgv, libnvjpeg, tinycompress, libtatsu
- Add opencl new distro feature
- Add erofs filesystem types support to Runqemu

### Removed

- Delete COMPILER_RT and LIBCPLUSPLUS variables and its use

## [2025.08] - 2025-08-27

### Changed

- Upgrade binutils to 2.45 release
- Upgrade bash to 5.3
- Cleanup setuptools3 class and enable parallelism in build step
- Upgrade Rust from 1.87.0 -> 1.88.0
- Fix recipes to build with glibc 2.42
- Update NodeJS to 22.18.0
- Update pydantic core to 2.37.2 and fix build on RISCV32
- Use correct Python build backend class in several python module recipes
- Split lld into a separate recipe out of clang
- Enable ccache for all recipes if it is in HOSTTOOLS
- Add +nocrypto to -mcpu when crypto not in features
- Upgrade glibc to 2.42 release
- Default to zstd compressed image output
- Update musl to tip of trunk
- Tweak nftables, networkmanager, wireguard, yoe-simple-image to shed bash,
  readline libgmp, from image
- Update linux-raspberrypi to 6.12.41
- Update L4T from R36.4.3 -> R36.4.4, JetPack 6.2.1
- Update OpenSSL to 3.5.2
- Upgrade golang compiler to 1.25.0
- Fix GCS annotations in compiler-rt on aarch64
- Upgrade systemd to 257.8
- Upgrade vulkan recipes to 1.4.321
- Fix several recipes to work with x86-64-v3 tune
- Upgrade gstreamer to 1.26.5
- Handle USE_NLS in systemd and related dependencies
- Switch qemux86-64 machine defaults to use x86-64-v3 tune
- Update linux-yocto/6.12 to v6.12.41
- Switch linux UAPI headers to v6.16
- Devtool fixed for upgrading recipes which use git submodules
- Upgrade cmake to 4.1.0
- Upgrade GCC to 15.2.0 release
- Musl ptests fixes for elfutils, strace
- Upgrade LTTng and related recipes to 2.14.0
- Use nocrypto default tunes for raspberrypi3-64,raspberrypi4-64
- Fix several musl ptests in core-image-ptest-all
- Introduce 6.16 reference kernels

### Added

- Add xz to HOSTTOOLS
- Add PEP517 build class for PDM
- Add yoe env function to setup direct eSDK
- Add runqemu support for running compressed .zst rootfs images
- New recipes: clight, clightd, libmodule
- Add nocrypto tune variant for cortex-a53 and cortex-a72 CPUs

### Removed

- Remove runtime-llvm override
- Drop var-undefined QA check from package class
- Remove distro_alias file
- remove nghttp2-proxy from remove nghttp2
- Remove babeltrace in favor of babeltrace2

## [2025.07] - 2025-07-31

### Changed

- Adjust for S changing defaults to be in UNPACKDIR
- Upgrade protobuf to 6.31.1
- Upgrade clang to 20.1.7
- Upgrade rust compiler from 1.86.0 to 1.87.0
- Enable glvnd in mesa if it is enabled in DISTRO_FEATURES
- Update uninative to 4.8 for GCC 15.1
- Upgrade go compiler to 1.24.4
- Fix several recipes to build with Cmake 4+
- Update Linux UAPI libc headers to v6.15
- Enable TUNE_FEATURES based KERNEL_FEATURES for RISCV
- Update linux-yocto/6.12 to v6.12.38
- Handle workspaces for multiconfig in devtool
- Add support for xz archives for XFCE components tarballs in SRC_URI
- Upgrade go compiler from 1.24.4 -> 1.24.5
- Fix building with clang-native when using compiler-rt
- Upgrade openSSL from 3.5.0 -> 3.5.1
- Fix compiler-rt nativesdk builds when using clang and llvm runtime
- Split libclc into a independent recipe out of clang
- Upgrade cmake to 4.0.3
- Upgrade clang to 20.1.8 release
- Upgrade QT6 to latest 6.9 release

### Added

- Added recipes - gpicview, pstack, opensbi-revyos, python3-colorama
  python3-sphinx-argparse, python3-sphinx-copybutton, python3-pytest-sugar
  systemd-repart-native, nilfs-utils, python3-rich-argparse, python3-genson
  cpp-argparse, python3-jsonschema-default, python3-rstr, lldb
  llvm-tblgen-native, tailscale
- Add systemd-sysext image class
- Add OrangePi RV2 machine support
- Add Tegra holoscan SDK support
- Add TCOVERRIDE for toolchain selection at recipe scope
- Add whinlatter to compatible layers
- Add support for required TUNE_FEATURES in features_check.bbclass
- Add XFCEBASEBUILDCLASS in xfce bbclass
- Fix several recipes to build with clang from oe-core
- Add ptest support for icu and dosfstools

### Removed

- Deleted recipes - msr-tools
- Remove obsolete 'terminfo' PACKAGECONFIG from clang
- Drop CCACHE_COMPILERCHECK

## [2025.06] - 2025-06-30

### Changed

- Upgrade clang to 20.1.6
- generate preset for templates using systemd bbclass
- Upgrade musl to latest tip of trunk
- Upgrade bind to 9.20.9
- Upgrade ICU to 77-1

## [2025.05] - 2025-05-31

### Changed

- Upgrade GCC to 15.1.0
- Fix several recipes to build with GCC-15
- Upgrade GDB to 16.3 and fix build on mingw
- Fix binutils build for musl target
- Upgrade meson to 1.8.0
- Let wget use libpcre2 and not libpcre
- Upgrade python3-numpy to 2.2.5
- Use virtual/libsdl2 in recipes needing libsdl2
- Refactor qemu.bbclass functions into library functions
- Move clang recipes from meta-clang to core
- Upgrade qemu to 10.x
- Upgrade mesa to 25.0.5
- Adapt recipes to qemu.bbclass refactoring
- Fix ppc32 builds with clang
- Upgrade linux-yocto/6.12 to v6.12.27
- Enable musl based riscv32 in OE-Core
- Update dropbear to 2025.88
- Upgrade openSSH to 10.0p1
- Move libsoup-2.4 to met-oe
- Upgrade go compiler to 1.24.3
- Add option for fips support in openssl
- Upgrade gstreamer to 1.26.1
- Upgrade python3-cython 3.1.0
- Let libglvnd provide virtual packages e.g. libegl
- Upgrade nodejs to 22.16.0
- Switch to using libsoup 3.0 wherever possible instead of libsoup-2
- Upgrade linux-raspberrypi to 6.12.25
- Upgrade clang to 20.1.5 release
- Upgrade mesa to 25.1.0 and add support for asahi drivers
- Upgrade linux-yocto/6.12 to v6.12.30
- Update coreutils to 9.7
- Upgrade QT6 to 1.9.1

### Added

- Add entries for virtual/libsdl2 as default providers
- add recipe for nmap 7.92
- New recipes: blktests, testdisk, libserialmodule, python3-pillow-heif
  socketcand, bvi, libnvfatbin

### Removed

- Remove md5 checksums from oe-core recipes
- Drop supporting 32bit SDK and build hosts
- Removed recipes - xserver-xorg-cvt, gfbgraph, librest
- Remove distutils classes
- Drop dri3 PACKAGECONFIG from mesa
- Remove OSMesa support from mesa

## [2025.04] - 2025-04-30

### Changed

- Add whitespace around assignments in recipes in all layers
- Fix compiler-rt multilib build regression
- Fix recipes to build with GCC 15
- Use go module fetcher for crucible
- Upgrade meson to 1.7.1
- Upgrade gstreamer components to 1.26.0
- Upgrade rust to 1.85.1
- Compile rust llvm to use dynamic libraries
- Upgrade bluez to 5.80
- Upgrade tzdata to 2025b
- Update clang to 20.1.2
- Fix rust compiler and packages to build on riscv32
- Enable NVPTX and SPIRV clang targets
- Migrate several meta-python recipes to use PEP-517 build backend
- Add support for RustiCL to mesa enabled with opencl packageconfig
- Upgrade mesa to 25.0.2
- Update linux-yocto/6.12 to v6.12.23
- Update openssl to 3.5.0
- Upgrade systemd to 257.5
- Fix target rust compiler, cargo and rust packages to build on riscv32
- Remove initramfs-framework's hard dependency with busybox
- Fix whitespaces around assignment operator in several layers
- Update recipes R36.4.0/JetPack 6.1 -> 36.4.3/JetPack 6.2
- Update PHP to 8.4.6
- Upgrde libunwind to 1.8.1
- Add recipes for libsdl3 and libsdl2-compat and define virtual/libsdl
- Upgrade nodejs to 2.15.0
- Switch prefix mapping to use -ffile-prefix-map
- Enable getty generator by default in systemd
- Add pam_env support openssh

### Added

- Added recipes - minizip-ng, python3-typing-inspection, bit7zi,
  source-highlight qhull, b4, libsimplelog, libxmp
- Add support for using alternative runtime D-Bus e.g. dbus-broker

### Removed

- Drop styhead from LAYERSERIES_COMPAT
- Removed recipes: pmtools

## [2025.03] - 2025-03-31

### Changed

- Update linux-hardkernel to latest on hk 4.9 branch
- Add ptests for Wolfssl
- Fix recipes to remove obsolete use of acpaths needed by latest autoconf
  bbclass
- Fix qtwenengine 6.8 build with clang-20
- Fix WiFi on Raspberry Pi 5
- Upgrade OpenSSH to 9.9p2
- Upgrade rust compiler to 1.83.0
- Upgrade Go compiler to 1.24.0
- Add charconv lib build in boost
- Update Go compiler to 1.24.1
- Use avahi as mdns provider
- Upgrade fluentbit 3.2.1 -> 3.2.8
- Upgrade PHP from 8.2.26 to 8.4.4
- Switch to QT 6.9 release
- Upgrade several Gnome peices to 48 release
- Fix several recipes to build with C23 standard
- Stop allowing non-autotooled recipes to inherit autotools
- Upgrade systemd to 257.4
- Upgrade clang to 20.1.1
- Upgrade protobuf to 5.29.4
- Update linux-yocto/6.12 to 6.12.19
- Update lvgl to 9.2.2 release
- Use https:// in HOMEPAGE variable instead of http:// in several recipes in
  meta-openembedded
- Upgrade iperf3 to 3.18
- Upgrade PHP to 8.4.5
- Fix several recipes to work with upcoming GCC-15 release with C23 standard
  defaults
- Update gimp to 3.0 release

### Added

- Added recipes - clpeak, python3-pyasyncore, python3-gpt-image, libsdl3,
  libsdl2-compat minizip, scdoc
- Add support for DNG files in libcamera
- Add clean-hashserver-database script
- Add Jetson Orin AGX to CD pipeline

### Removed

- Removed recipes - iksemel
- Eliminate needless linux-libc-headers and binutils version defaults
- Drop symlinking gold linker in gcc

## [2025.02] - 2025-02-28

### Changed

- Fix several recipes in meta-python to use ptest-python-pytest class
- Correct Licenses for libdvbcsa, fatresize, znc, ndpi
- Upgrade linux-yocto/6.12 to v6.12.11, linux-yocto/6.6 to v6.6.74
- Enable high precision arithmetic support in gawk
- Do not use git submodule fetcher in protobuf
- Upgrade sip to 6.10.0
- Separate out mdns-libnss-mdns package from mdns and rename nss-mdns recipe to
  avahi-libnss-mdns
- Upgrade opencv to 4.11.0
- Enable '-o pipefail' for the SDK installer
- Upgrade libseccomp to 2.6
- Upgrade Glibc to 2.41
- Upgrade GDB to 16.2
- Upgrade binutils to 2.44
- Enable Sv39 memory address scheme by default for qemuriscv machines
- Upgrade LLVM to 19.1.7
- Upgrade Gstreamer to 1.24.12
- Fix RPI-5/CM5 boot issue
- Enable create-spdx to build SPDX manifests
- Update linux-yocto/6.12 to v6.12.13
- Upgrade python to 2.13.2
- Upgrade Go compiler to 1.22.12
- Switch p7zip to 7zip in classes
- Upgrade musl to latest and fix failing recipes
- Update coreutils to 9.6
- Update OpenSSL to 3.4.1
- Include xz support by default in GDB
- Fix PACKAGECONFIG handling for cross recipes
- Upgrade rust to 1.82.0
- Drop net-tools from busybox defconfig
- Drop ifconfig in favor of ip
- Update uninative to 4.7 which uses glibc 2.41

### Added

- Added recipes - libspdm, spdm-utils, python3-cairocffi
- Add linux-raspberrypi 6.12 recipe

### Removed

- Deleted recipes - pipewire-0.2, linux-yocto/6.6
- Drop ld-is-gold support

## [2025.01] - 2025-01-31

### Changed

- Upgrade nss to 3.107 and nspr to 4.36
- Upgrade bingen-cli to 0.71.1
- Use ptest-python-pytest class in meta-python recipes for ptests
- Upgrade mpd to 0.23.16
- Use go module fetcher for crucible recipe
- Fix recipes in meta-openembedded to build with fmt 11.1.x
- Upgrade QT 6.8 to latest
- Update linux-yocto/6.12 to v6.12.9 and linux-yocto/6.6 to v6.6.69
- Update reference u-boot to 2025.01
- Disable recipes not compatible with boost 1.87 in meta-oe
- Upgrade systemd to 257.1 and enable create-log-dirs
- Upgrade python to 3.13.1
- Upgrade cmake to 3.31.3
- Support usrmerge in toolchain SDK builds
- Lower the length of TMPDIR limit to 400 in sanity class
- Fix absolute paths in go-vendor class
- Upgrade LLVM and Clang to 19.1.7
- Use ptest-python-pytest class in several python package recipes
- Update polkit to 126
- Upgrade mariadb to 11.4.x LTS release
- Switch visionfive2 to efi boot
- Upgrade python3-numpy to 2.2.2
- Switch several recipes using virtual/XXX-gcc to virtual/cross-cc
- Upgrade rust to 1.81.0
- Update rust data layouts for ppc , riscv64 , aarch64 and loongaarch64 targets
- Fix ??= bitbake operator for variable flags
- Fix include poisoning GCC patch to be fatal again in gcc/g++
- Bump swupdate to release 2024.12.1
- Update tzdata to 2025a
- Upgrade GDB to 16.1
- Upgrade Go compiler to 1.22.11

### Added

- Add new recipes - libheif, yyjson, ctre, jsoncons, cxxopts, pistache,
  spectre-meltdown-checker, python3-nanobind python3-lief, cheese, opencl-cts
- add Go mod h1 checksum support to bitbake fetcher
- Add UBI support to initrdscripts
- Add support for qemuriscv64 and qemuriscv32 to formfactor
- Add a new class to consolidate pytest ptest functionality
- Add squish support to QT6

### Removed

- Remove ACLOCALDIR and ACLOCALEXTRAPATH from autotools class
- Remove recipe - blktool, mozjs-115

## [2024.12] - 2024-12-31

### Changed

- Upgrade openssl to 3.4.0
- Upgrade gnu-efi to 4.0.0
- Improve bitbake's setscene performance
- Enable GCC sanitizers for riscv64
- Fix Qt5/6 wireshark configuration
- Add 6.12 linux-yocto reference kernel
- Upgrade 6.6 kernel to v6.6.64
- Upgrade curl to 8.11.1
- Upgrade linux-raspberrypi-6.6 to 6.6.63
- Fix external kernel modules for 6.12 kernel e.g. emlog, vboxdrivers
- Upgrade LLVM and Clang to 19.1.6
- Introduce recipe for libpeas 2.x and make it cohabit with libpeas-1
- Update XFCE base components to 4.20 release
- Revert python3-numpy from 2.2 back to 2.1
- Upgrade Qemu to 9.2.0
- Upgrade systemd to 256.9
- Add linux-yocto 6.10 to meta-tegra
- Upgrade musl to latest master at 61399d4bd02ae1ec03068445aa7ffe9174466bfd
- Run aclocal cleanup on expect,tcl,bash recipes
- Use 7zip 24.09 to replace p7zip 16.02
- Add fido and apparmor packageconfigs to systemd
- Upgrade meson to 1.6.1
- Drop debug tweaks setting from meta-odroid
- Update VisionFive2 SDK to JH7110_VF2_6.6_v5.13.1
- Update VisionFive2 kernel to 6.6.20
- Bump OpenSBI to 1.6

### Added

- Added recipes - pam-radius, lua-lgi, cbindgen
- Add include_all conf file bitbake directive

### Removed

- Removed recipes - xserver-common, autoconf-2.13-native
- Remove gpe bbclass
- Drop linux-yocto 6.10

## [2024.11] - 2024-11-30

### Changed

- Refresh FILESEXTRAPATHS for meta-oe recipes
- Upgrade bluez to 5.79
- use lz4 instead of lz4c in bitbake compress
- Upgrade busybox to 1.37 and refresh defconfigs
- Selectively enable GObject introspection in libgpiod
- Don't use debug-tweaks in image features
- Add ptests for openvpn
- Fix gdm to launch with plymouth
- Set CVE_PRODUCT for libestr, librelp, rsyslog, libfastjson u-boot, tcpdump,
  net-snmp
- Inherit cython class in several recipes
- Package libswupdate into separate package
- Add TEGRA_UEFI_MINIMAL support
- Update linux-yocto/6.6 to v6.6.62
- Require lz4 instead of lz4c in bitbake.conf
- Update kernel-devsrc to 6.12+
- Upgrade rust to 1.80.1
- Add itstool-native dependency to several recipes in meta-gnome
- Start using 6.12 for linux libc headers
- Fix taisei, keepalived build on musl
- Fix several recipes to work with ICU-76
- Disable ARM64_SME in linux-yocto
- Fix GCC build with tzdata 2024b
- Fix weston-init to work with seatd
- Fix qemu build for riscv64/musl and upgrade to 9.1.1
- Upgrade systemd to 256.8
- Upgrade LLVM to 19.1.4
- Use the new xserver-abi.inc to generate Xserver ABI dependencies
- Update clang to 19.1.4 release

### Added

- Added recipes for - drm-info, asyncmqtt, swagger-ui python3-rouge-score,
  python3-nltk, python3-fuse raspi-utils4, canopenterm, pocketpy, libpanel,
  libdex python3-mlcommons-loadgen, python3-inline-snapshot python3-black,
  python3-scikit-build-core, pytesseract
- Add recipes for tcl/tk 9.0 and tcl/tk 8.x to live side-by-side
- Add cython bbclass to abstract cython usage during build
- Add SECURITY.md file to various layers

### Removed

- Removed debug_tweaks image feature
- Drop unnecessary SRC_URI md5sum from the recipes in meta-oe
- Drop support for BB_DANGLINGAPPENDS_WARNONLY
- Remove python3-isodate

## [2024.10] - 2024-10-31

### Changed

- Fix all enabled ptests for meta-multimedia layer
- Enable go plugins to build in netdata
- Upgrade systemd to 256.6
- Enable systemd-boot on RISCV64
- Update linux-yocto/6.10 to v6.10.14 and linux-yocto/6.6 to v6.6.54
- Update llvm from 18.x to 19.x
- Upgrade OpenSSH to 9.9p1
- Use clang to build u-boot
- Fix useless rpaths in several recipes
- Updat egdb to 15.2
- Several fixes for python 3.13 migration
- Update Gnome components to version 47
- Fix ptests in meta-filesystems and meta-multimedia
- Upgrade clang to 19.1.2 release
- Fix several recipes to work with python 3.13
- Drop unnecessary SRC_URI md5sum in meta-python
- Fix do_fetch error for vlock and wireguard-tools recipes
- Upgrade musl to latest SHA 047a16398b29d2702a41a0d6d15370d54b9d723c
- Upgrade Qt6.8 recipes to latest on 6.8 release
- Fix LLDB python path in SDK
- Fix several ineffective overrides in meta-clang
- Change references to search.cpan.org to use metacpan.org in meta-perl
- Use CPAN_MIRRORS for several recipes in meta-perl
- Fix upstream status tags for beagleV kernel and uboot patches
- Update busyvbox to 1.37
- Update python to 3.13
- Update meson to 1.6.0
- Update gnome componets to 47.1
- Disable perl support in graphviz
- Fix ptests in meta-python to work with python 3.13
- Add ztd compression type option to SDK_ARCHIVE_TYPE
- Upgrade go compiler to 1.22.8
- Uphgrade systemd to 256.7
- Drop openssl/riscv workarounds to add libatomic

### Added

- Added recipes for - fastfloat, glad, python3-pytest-codspeed tomlplusplus,
  snapper, tegra-cuda-utils
- L4T R36.4.0/JetPack 6.1 support
- Add class for building Unified Kernel Images (UKI)
- Add WIC_SECTOR_SIZE variable to wic
- Add tegra support for linux-yocto 6.10 kernel

### Removed

- Removed VOLATILE_TMP_DIR and VOLATILE_LOG_DIR
- Drop unnecessary SRC_URI md5sum entries in meta-perl
- Skip rust setftests on all MIPS platforms
- Removed recipes - python3-whoosh

## [2024.09] - 2024-09-30

### Changed

- Fix systemd to not set polkit permissions manually
- Support testing over serial connection in textexport
- Always use BFD linker to build u-boot
- Fix several recipes to build with Clang-19
- Fix more buildpaths QA error in meta-openembedded
- Update QT6 to latest on 6.7 series
- Update bpftrace to 0.21.2
- Switch to support 'styhead' ( yocto 5.1 ) release codename
- Fix license field to reflect current state in several recipes
- Update linux-yocto v6.6.50, v6.10.8
- Fix python3-cude build breaks
- Fix python3 ptest runs on some recipes
- Use KMS instead of FKMS on pi4/pi5 non-eglfs distros
- Upgrade Clang to 19.1.0 major release
- Fix several recipes to build for RISCV32 architecture
- Switch QT6 to 6.8 release
- Upgrade glib-2.0 to 2.82.1
- Upgrade gtk4 to 4.16
- Upgrade OpenCV to 4.10
- Use GNU C++ runtime for building vte
- Fix all ptest failures in meta-python layer

### Added

- Added recipes - libspelling, imx-cst, freeipmi, valkey python3-trio,
  python3-python-multipart, python3-outcome python3-pdm-build-locked,
  python3-starlette python3-setproctitle
- Add gomodule fetcher
- Add genimage support

### Removed

- Drop TCLIBCAPPEND
- Removed cmem and ti-osal recipes

## [2024.08] - 2024-08-31

### Changed

- Fix native builds for sanitizer version of compiler-rt
- Upgrade linux-yocto 6.6 to 6.6.45
- Update linux-kernel-headers to 6.10
- Update linux-yocto/6.10 6.10.3
- Fix clang compiled apps reproducibility issue w.r.t. clang version
- Switch several python recipes to use PEP-517 build backend
- Fix buildpaths build QA error in several recipes
- Add UPSTREAM_CHECK_COMMITS to meta-openembedded recipes
- Upgrade go to 1.22.6
- Upgrade rust to 1.79.0
- Upgrade GCC to 14.2
- Upgrade binutils to 2.43
- Set CVE_PRODUCT in several recipes
- Use imx-boot from NXP 6.6.23-2.0.0 BSP
- Pin weston to 12.0.4.imx for IMX
- Upgrade systemd to 256.5
- Upgrade rust to 1.78
- Fix reproducibility issues in several meta-openembedded recipes
- Set umask to 0022 on build directories on bitbake invocation
- Upgrade binutils to 2.43.1
- Fix QT 6.7 builds with Clang-19
- Upgrade libxml2 to 2.13.3 and address ABI breakges due to it in meta-oe
- Fix several multimedia recipes to work with ffmpeg 7
- Fix recipes to work with fmt 11.x
- Correct LICENSE field of several recipes in meta-python
- Upgrade musl to latest on trunk 1.2.5+
- Upgrade automate to 1.17
- Add swupdate OTA support on tegra platforms

### Added

- Introduce 6.10 reference kernel
- Added vex class for CVE management
- Added recipes:
  - drgn, vdpauinfo, python3-psycopg, libplacebo, cpuset

### Removed

- Removed VOLATILE_TMP_DIR and VOLATILE_LOG_DIR bitbake variables

## [2024.07] - 2024-07-30

### Changed

- Fix several packages to build with clang fortify and glibc 2.40
- Add ptest support for unbound
- Stop overriding unprefixed \*FLAGS variables for native and nativesdk
- Update linux-yocto/6.6 to v6.6.35
- Use objdump instead of readelf to compute SONAME during image generation
- Adjust metadata to remove True option in getVar calls
- Fix exceptions with -mbranch-protection on ARM64/Libc++
- Enable build-id for systems built with clang compiler
- Upgrade QEMU to 9.0.1
- Update MACHINE in jetson-agx-orin-devkit
- Always use lld linker with clang for qt6 recipes
- Ignore various issues fatal with gcc-14
- Upgrade linux-raspberrypi to 6.6.36
- Pin runtime type to GCC runtime in cuda-gcc and define TOOLCHAIN variable
- Upgrade Go compiler to 1.22.5
- Upgrade systemd to v256
- Upgrade util-linux to 2.40.1
- Enforce default remote name to "origin" in git fetcher
- Enable GTK in OpenCV with wayland as well
- Switch Jetson platforms to use Yoe distro with wayland instead of EGLFS
- Update blueZ to 5.77
- Upgrade GDB to 15.1
- Enable kprobes in tegra kernel
- Add python3-cuda to tegra based images
- Do not manage wifi with systemd-networkmanager
- Disable audit subsystem in kernel for tegra platforms
- Add networkmanager and wireguard to all yoe images
- Fix busybox/tc compilation with 6.9 linux kernel headers
- Fix buildpaths QA error checks in several meta-oe recipes
- Fix several recipes in meta-oe for correct UPSTREAM_CHECK vars
- Update OpenSSH to 9.8p1
- Upgrade to glibc 2.40

### Added

- Added new recipes - libabigail, include-what-you-use, dediprog-flasher
- Added DEBUG_LEVELFLAG variable to contain default debug level e.g. -g1, -g,
  etc.
- Add packageconfig knob to control tegra gallium driver in mesa
- Add nospdx class
- Add and switch default SPDX version to 3.0
- Add meta-tegra-community layer

### Removed

- Drop generating a static libpython
- Remove /etc/ethertypes in iptables
- Drop obsolete debug compiler option -feliminate-unused-debug-types
- Drop deprecated configs from android-driver.cfg for rpi kernel

## [2024.06] - 2024-06-30

### Changed

- Fix libclc build
- Bump fsl kernel to 6.6.32
- Disable -Wincompatible-pointer-types as error in few recipes to build with
  GCC-14
- Upgrade libcamera to 0.3.0
- Adjust several recipes to build with libtool 2.5
- Update linux-yocto/6.6 v6.6.32
- Upgrade QEMU to 9.0.0
- Upgrade OpenSSL to 3.3.1
- Update wayland to 1.23.0
- Bump QT to 6.7.3
- Fix kernel build for Jetson orin-nano
- Update clang to 18.1.8 release
- Upgrade libgpiod-1.x to 1.6.5 and fix build with musl
- Upgrade fwupd-efi to 1.6 and move py-pefile to meta-oe
- Allow using LLVM libc++ with GCC compiler
- Move fmt package from meta-oe -> core layer
- Fix libstdc++ unicode header typo regression found with clang
- Update rpidistro-ffmpeg to 5.1.4
- Fix contains reference to TMPDIR [buildpaths] warning in several recipes
- Upgrade PHP to 8.2.20
- Upgrade go compiler to 1.22.4
- Add PACKAGECONFIG for bpf-framework to systemd

### Added

- Added new recipes for - sexpect, trompeloeil, cabextract udpcast,
  python3-typer, magic-enum
- Add ptests support for python3-dasbus, python3-flask
- Add support for BeagleV-Ahead SBC
- Add support for jetson-agx-orin-devkit

### Removed

- remove g77/f77
- drop the old 1.4 bootstrap C version for go compiler

## [2024.05] - 2024-05-31

### Changed

- Upgrade GCC to 14.1 major release
- Enable LLD linker as default for RISCV
- Upgrade strace to 6.8
- Upgrade clang compiler to 18.1.6
- Upgrade nginx to 1.26.0
- Fix several recipes to build with GCC-14
- Refactor composefs recipe
- Fix visionfive2-pvr-graphics sysvinit support
- Fix milkv-duo support in meta-riscv
- Update recipes in multiple layers for UNPACKDIR migration
- Update recipes to move away from S = WORKDIR assignments
- Introduce GO_SRCURI_DESTSUFFIX for go based recipes
- update Simple IoT to v0.16.0
- default `IMG_VERSION` to Yoe release: 2024.04 -> 24.04.x
- add `ca-certificates` to `yoe-simple-image`
- Upgrade valgrind to 3.23.0
- Upgrade QT6 to 6.7.2
- Upgrade vulkan SDK to 1.3.283.0
- Upgrade spirv-llvm-translator 18.1.0
- Fix renaming of network interfaces on rpi projects using systemd
- Upgrade go to 1.22.3

### Added

- Introduce UNPACKDIR bitbake variable
- New recipes
  - glib-testing, opentelemetry-cpp, malcontent python3-dasbus

### Removed

- Removed recipes
  - orrery, libtirpc126, usbinit, libomxil
- Drop using LLVMVERSION
- Drop unused 5.15 linux-raspberrypi version

## [2024.04] - 2024-04-30

### Changed

- Upgrade webkitgtk3 to 2.44
- Fix packaging conflicts between mesa and mesa-pvr for RISCV64
- Upgrade linux-yocto to v6.6.23
- Upgrade gstreamer to 1.22.11
- Fix openssl crash on aarch64 w/o crypto instructions
- Accomodate llvm in readelf and objdump commands in oe packaging
- Enable OPTEE for var-som-mx8 project
- Upgrade Golang to 1.22.2
- Upgrade webkit to 2.44.0
- Fix ptests for several meta-openembedded recipes
- Update QT6 to latest 6.7
- Upgrade clang compiler to 18.1.3
- Switch to use http/https instead of ftp in SRC_URIs
- Update linux-variscite to include DT fix to enable PCIE
- Upgrade clang to 18.1.4
- Support 6.6 kernel and u-boot 2024.04 on upstream odroid machines
- Update several gnome components to 46.1
- Add GPT partition names to partitions on rockchip machines
- Fix ptest runs for pv, psqlodbc, unixdoc, ostree
- Add fido2 support to openSSH
- Make predictable name mac policy opt-out in systemd

### Added

- New Recipes
  - highway, libjxl, python-libusb1, libfido2, avro-c++, python3-flexcache
    python3-flexparser, composefs, aravis, ydotool

### Removed

- Removed recipes
  - libxml++, python3-websockets

## [2024.03] - 2024-03-31

### Changed

- Adjustments for bmap-tools -> bmaptool rename
- Major update of clang compiler to 18.1.2
- Add fixes to build recipes with clang-18
- Upgrade vlc to 3.0.20
- Fix reproducibility issues in gnome recipes
- Fix several recipes to work with libxml2 2.12+
- Upgrade PHP to 8.2.16
- Upgrade systemd from 255.1 -> 255.4
- Bump Go compiler to 1.22
- Upgrade GDB to 14.2
- Update linux-yocto to v6.6.22
- Add ptests to several python recipes
- Upgrade LVGL to 9.0 major release
- Upgrade to using QT 6.7.1 in yoe-kiosk-browser
- Update to use 6.1 kernel on all IMX8/IMX9 projects
- Fix var-som-mx8 project to use 6.1 kernel
- Generate versioned shared libraries from LVGL
- Upgrade frr to latest on 9.1 stable
- set TNSPEC_BOOTDEV_DEFAULT for jetson-orin-nano-devkit
- Upgrade some portions of Gnome to 46.0
- Add linux-raspberrypi 6.6 LTS kernel recipe and default to it
- Update meta-tegra to use R35.5.0 nvidia SDK
- Upgrade golang compiler to 1.22.1
- Update to LLVM 18.1.1
- Fix vala to work with gtk < 4.14
- Use +nocrypto with -mcpu compiler options for rpi3/rpi4
- Fix qttools 6.x build with clang
- Update simpleIOT to 0.15.3
- Fix libcamera crashes due to clang patches
- Fix musl builds for openflow, liburing, tracker-miners, libcamera plocate
- Bump linux-raspberrypi to 6.6.22
- Add rpi hifiberry-dacplusadc overlay
- Add apache preset mpm=prefork by default

### Added

- Add new recipes
  - python3-wsproto, python3-httptools, python3-a2wsgi python3-a2wsgi,
    python3-responses, python3-pytest-localserver python3-tomli-w,
    python3-invoke, python3-icecream python3-types-python-dateutil,
    python3-freezegun buildtools-imagemagick, spandsp, sngrep, bluez-tools
    freerdp3, python3-dbus, msgraph, gtk4mm, aer-inject microsoft-gsl, libcpr,
    gnome-user-share

- Add genericarm64 MACHINE

### Removed

## [2024.02] - 2024-02-29

### Changed

- Update linux-raspberrypi to 6.1.74
- Fix VisionFive2 u-boot and linux kernel builds with GCC-14
- Fix support for large rootfs on tegra platforms
- Fix several packages to build with GCC-14 and clang-18
- Upgrade linux-yocto-dev to 6.8+
- Avoid using -march when -mcpu is chosen for armv8/armv9 architectures
- Update Golang to 1.20.13
- Update pseudo to pull in gcc14 fix and missing statvfs64 intercept
- Upgrade OpenSSL to 3.2.1
- Upgrade glibc to 2.39
- Upgrade binutils to 2.42
- Upgrade linux-yocto to v6.6.18
- Improve running default image ptests on RISCV
- Upgrade opkg to 0.6.3
- Fix build race in xfstests
- Fix compiler-rt sanitizers build
- Make clangd compilation optional
- Update LLVM to 18 RC2
- Upgrade openSSH to 9.6p1
- Update mesa to 24.x release
- Upgrade valgrind to 3.22.0
- Fix various python pieces to work with python 3.12
- Update layers for scarthgap release to be series compatible
- Switch meta-python repcipes to use pytest --automake enmass
- Upgrade linux-raspberrypi to 6.1.77
- Enable RTC in RISCV qemu kernel configs
- Fix yocto compatible status for meta-clang
- Fix dav1d build on RISCV
- Improve vscode IDE support
- Add images to enable BBCLASSEXTEND parallel execution for meta-networking,
  meta-multimedia, meta-filesystems layers

### Added

- New packages - python3-moteus, python3-google-auth-oauthlib, python3-janus
  flatcc, python3-aiohappyeyeballs, bonnie++. e2tools, python3-strenum
  python3-httpx, python3-httpcore, python3-sniffio, python3-anyio
  python3-socksio, python3-pyyaml-include, whitenoise, wavemon, libdaq, snort3
  sdmon, python3-looseversion
- Add cortexa78 tune files

### Removed

- Remove meta-elm-binary layer, its not needed anymore for simpleIOT
- Delete LLVMVERSION
- drop using PYTHON_PN variable
- Removed recipes - libencode-locale-perl, libencode-perl

## [2024.01] - 2024-01-31

### Changed

- Fix llvm-config to work in cross-compilation environment
- Fix several recipes to work with python 3.12
- Update rust compiler to 1.74.1
- introduce 6.6 reference kernel and make it default for Qemu machines
- Update linux-kernels to v6.1.70 and v6.6.9
- Require bitbake 2.7.1 minimum
- Update mesa to 23.3.2
- Update visionfive2 firmware to JH7110_VF2_6.1_v5.10.3
- Disable mongodb build until its ported to python 3.12
- Add udev-bash-completion package to systemd
- Upgrade reference u-boot to 2024.01
- Use pkg-config in the meson cross files
- Backport opkg fix to drop --numeric-owner parameter
- don't exclude gtkdocize in autotools class, fix several recipes to inherit
  gtk-doc
- Distable incompatible-function-pointer-types warning as error with clang 17 on
  python3-lxml and python3-kivy
- Update VisionFive2 u-boot to JH7110_VF2_6.1_v5.10.3
- Fix evolution-data-server fallout with inherit_defer
- Add check for rv32 musl support being absent in Core layer
- Undo the musl/rv32 host compatible check in meta-riscv
- Update weston to 13.0.0
- Update autoconf to 2.72d -> 2.72e
- Fix openssl build on riscv32
- Update to python 3.12 major release
- Improve go-vendor support in recipetool
- Add build time QA check for "virtual/" in RPROVIDES and RDEPENDS
- Fix the mozjs-115 build on ARMv5
- Update linux-yocto versions to v6.1.73, v6.6.12
- Upgrade uftrace to 0.15.2, adds support for rust and python
- Add ptest support for xz
- Upgrade rpm to 4.19.1
- upgrade systemd to 255.1
- Upgrade Qemu to 8.2.0
- Update QT6 to 6.6.2 and add build fixes to QTWebengine with latest clang

### Added

- New recipe - ssd1306, dropwatch, python3-apscheduler
- Added machines - orangepi-5-plus, rock-4c-plus, rock-3a, roc-rk3308-cc
  roc-rk3328-cc, Raspberrypi5
- Add Darwin platform support to cmake class
- Add a new `inherit_defer` keyword support to bitbake
- add devtool support for multiple source in SRC_URI
- Add new project for rpi4 32bit machine

### Removed

- Removed recipes: zvariant, polkit-0.119, mozjs-102, python3-jsonrpcserver
  python3-oslash, python3-kmod, python3-xmlrunner, linux-yocto/6.1

## [2023.12] - 2023-12-30

### Changed

- Fix mesa-gl conflict with mali-g31 driver KHR/khrplatform.h header
- Enable utmp support in busybox on musl systems
- Support qemu for cmake via cmake-qemu.bbclass
- Update clang to 17.0.6
- Disable lld for x32 ABI, it does not have support
- Upgrade autoconf to 2.72d
- Unset CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES in cmake
- Upgrade rust to 1.71.1
- Update go compiler to 1.20.12
- Update linux-yocto versions to v6.1.68, v6.5.13
- Prepate several recipes for working with python 3.12
- Fix meta-tegra to build with musl
- Use clang to compile openSSH again
- Fix build issues in bpftrace ptests
- Add ptests for c-ares
- Switch to 6.1 kernel for linux-starfive from 3.9.3 SDK
- Ensure features don't get backfilled for nativesdk
- Switch to using zstd compression in core layer
- Update gdb to 14.1 release
- Fix several packages to use right basename POSIX or GNU option

### Added

- Added recipes - monocypher, xorg-docs, xcursor-themes python3-maturin, cyaml,
  pkcs11-provider
- Devtool now supports git submodules for SRC_URI
- Add python recipe writing support to recipetool
- Add python maturin support
- Add project for jetson-orin-nano with NVME boot media

### Removed

- Removed recipes - vte9, systemtap-uprobes
- Remove unused SRC_DISTRIBUTE_LICENSES variable
- Drop removed IMA option from linux-yocto

## [2023.11] - 2023-11-30

### Changed

- Revive patchreview script
- Add python_hatchling support to recipetool
- Upgrade QEMU to 8.1.2
- Drop dependecy on libcroco in openbox and gnome-shell
- Update QT6 to 6.6.2
- Upgrade clang to 17.0.5
- add nativesdk version of acpica
- Use correct targets for rust binaries in meson
- Update openSBI to 1.3.1
- Update linux-yocto/6.5 to v6.5.9 and linux-yocto/6.1 to v6.1.60
- Fix arm arch mapping issues in libdnf
- Fix ODROID-C4 broken SD cards by dropping use of IMAGE_NAME_SUFFIX
- Upgrade linux-hardkernel-4.9 to latest upstream
- Fix WKS_FILE assignment which lets it use yoe wks template now
- Pin minimum kernel to 4.9 for C4
- Fix librsvg for RISCV32 architecture
- Fix libarchive build inconsistency w.r.t. libb2 presence
- Fix ptest-packagelists for RISCV32
- Fix spidev-test on kernel 4.9
- Add ptest support to nlohmann-json
- Use meson as default buildsystem for gnomebase.bbclass
- Adjust recipes in meta-openembedded to work with meson defaults for
  gnomebase.bbclass
- Obsolete dleyna related recipes
- Update linux-raspberrypi to 6.1.61
- Add systemd startup to yoe-kiosk-browser to run it usin linuxfb
- Add G31 mali driver and make it work with ODROID-C4
- Update rpi-config to tip of tree
- Fix mesa-gl build with LLD
- Drop PE, PR from /usr/src/debug paths in recipes from multiple layers
- Use nonarch libdir for tmpfiles.d in multiple recipes
- Process installed dependencies in deterministic order during staging
- Add sysvinit to distro features when using busybox init system
- Fix mesa for ODROID-C4 with G32 Mali userspace driver
- Upgrade gstreamer to 1.22.7
- Add minimal configuration for VS Code
- Add htop to yoe-simple-image

### Added

- Add nanopi-m4b machine
- Added recipes for:
  - python3-pcodedmp, python3-olefile, python3-oletools
  - python3-multivolumefile, python3-pymemcache, python3-jsbeautifier
  - python3-inflate64, python3-colorclass, python3-rarfile
  - reptyr, python3-unoconv, python3-screeninfo, python3-zopeevent
  - python3-flask-restx, exiftool, python3-pdm, python3-pdm-backend
  - python3-wand, python3-py7zr, python3-pyppmd, python3-pybcj
  - bindfs, kmsxx, python3-file-magic, btop
- Add KAS support in meta-riscv
- Add handler to create go recipes Add go-vendor class
- Add recipetool handler to create go recipes
- Add initial support to use RISCV64 build host
- Add websocket support and SQLalchemy hashserv backend in bitbake
- Add new project for orin nano tegra board
- Add initial support for Milk-V Duo board
- Add new project for NVIDIA jetson orin-nano

### Removed

- Remove ${CCACHE} from FORTRAN compiler in bitbake config file
- Removed recipes - libcroco, netkit
- Drop obsolete SERIAL_CONSOLES_CHECK for all machines
- Dropped recipes:
  - python3-nacl, toscoterm

## [2023.10] - 2023-10-30

### Changed

- Upgrade clang to 17.0.3
- Fix libcgroup and kernel-selftest to build with lld linker
- Fix ptest images to match core layer naming convention
- Fix ptest reporting issues in meta-oe packages
- Upgrade mason to 1.2.2
- Upgrade u-boot to 2023.10
- Add 6.5 kernel and switch to using it as default for qemu machines
- Add kernel-selftest to slow ptest image for x86 and enable bpf tests
- Upgrade cryptodev to build with kernel 6.5
- Use ttyrun to get getty on busybox init and sysvinit init systems
- Add static-passwd and static-group files for meta-openembedded layers
- Fix ptest failures in poco, libtevent, and libnet-idn-encode
- Add ptests for libldb, cjson, re2
- Upgrade linux-yocto recipes to v6.1.57, v6.5.7
- Upgrade go compiler to 1.20.10
- Upgrade curl to 8.4.0
- Fix ptests for python3-py-cpuinfo and python3-pytest-mock
- Add ptest for libtext-diff-perl
- Update QT6.5 to latest
- Upgrade openSSH to 9.5p1
- Update dtb path for qemuarmv5 in linux-yocto 6.5 onwards
- Fix pvr drivers to work with musl on visionfive2
- Fix pvr visionfive2 drivers on musl
- Update nodejs to 20.8.1
- Make systemd packaging more granular
- Replace RUNTIME variable with TC_CXX_RUNTIME
- Do not set powersave as the default CPU governor in linux-raspberrypi
- Update simpleIOT to 0.13.1
- Switch to using QT 6.6
- Update ostree to 2023.7 and add ed25519-openssl support

### Added

- Added recipes - tayga, ttyrun, python3-arrow, python-git-pw
  - libexosip2, libosip2, pcapplusplus
- Add bblock feature to core
- Add Yoe updater support for VisionFive2 board

### Removed

- Dropped recipes for linux-yocto/6.4, po4a, debsums
- Remove bitbake-whatchanged bitbake utility
- Drop DEPLOY_DIR_TAR variable

## [2023.09] - 2023-09-30

### Changed

- Reset DOCKER_REPO inside interactive docker shell
- Add glibc 2.38 stable updates
- Switch glib-networking to use gnuTLS for TLS needs
- Fix KCONFIG_CONFIG_COMMAND in menuconfig task
- Fix python, tcl ptest runs on musl
- Fix multilib builds of few packages in meta-oe
- Fix several packages to build for non-neon arm targets
- Fix multilib support in clang to search lib32
- Fix fetching bcc recipe to not modify .gitconfig on build host
- Explicitly disable JIT in webkitgtk for armv7\* with softfp
- Fix rust targets for ppc64 architecture
- Improve loongarch support in go compile and gcc toolchain
- Update linux-yocto/6.4 to v6.4.14 and 6.1 to v6.1.51
- Upgrade qemu to 8.1.0
- Review CVE_STATUS for kernel vulnerablity list
- Fix several ptests in core to work on musl
- Upgrade weston to 12.0.2
- Switch to using "nanbield" layer series compat
- Update VisionFive2 SDK to V3.6.1
- Fix -fstack-protector GCC on aarch64
- Mark RISCV32 incompatible architecture in goarch.bbclass
- Upgrade coreutils to 9.4
- Add ptest support to mariadb
- Enable 64 bit shell arithmetic in busybox, helps 64bit time_t
- Fix build race in piglit and groff
- Use mtime checks instead of inotify in bitbake
- Use 64 bit integers across all targets in perl
- Upgrade clang to 17.0 major release series
- Upgrade gnome recipes to 45.0
- Update linux-raspberrypi kernel to 6.1.54
- Update OpenSSL to 3.1.3
- Improve oeqa/runtime/parselogs
- Enable yocto sstate feed server
- Upgrade to systemd 254.4
- Reduce debuf info size of webkitgtk3 and webkitgtk
- Fix mesa to build with LLVM 17
- Fix recipes to build with kernel 6.5
- Add missing upstream status for all recipes in meta-openembedded
- Update nodejs to 20.5.1
- Bump VF2 SDK to v3.7.5

### Added

- Added new recipes
  - microcom, vsomeip, libei, python3-apiflask python3-webargs,
    python3-flask-httpauth, python3-apispec python3-flask-marshmallow,
    webrtc-audio-processing, python3-flask-jwt-extended tecla, python3-pyu2f,
    python3-uritools, python3-beartype, musl-legacy-error python3-spdx-tools,
    python3-flask-cors, python3-boto3, python3-botocore python3-nacl
- Add gpt-hybrid partition layout to wic
- Enable generating spdx manifest by default

### Removed

## [2023.08] - 2023-08-31

### Changed

- Move projects to toplevel conf directory
- Implement new project detection logic in envsetup
- Upgrade Simple IoT to v0.12.2
- Fix dependencies for yoe-kiosk-browser
- Convert CVE_CHECK_IGNORE to CVE_STATUS in meta-openembedded
- Fix cross builds for python3-pyaudio
- Enable wayland/x11/opengl configs based corresponding distro features in
  mesa-pvr
- Move libadwaita to core layer
- Move gcr3 to meta-oe
- Upgrade systemd to 254
- Upgrade FSL graphics stack to 6.4.11.p1.2 BSP release
- Use libgpiod 1.x for VAR-SOM based projects e.g. var-som-mx8
- Switch Qemu based projects to use QT6 instead of QT5
- Upgrade musl to tip of trunk
- Upgrade binutils to 2.41 release
- Fix syntax error in image_types_sparse
- Bump libcamera to latest tip of trunk
- Fix conversion errors in cve_check
- Fix poco ptests run
- Fix ptests runs on qemu inside container
- Do not use lld on riscv with binutils 2.41
- More LLD fixes e.g. elfutils and gnu-efi
- Use yoe-kiosk-image instead of yoe-qt5-image for CI
- Bump libcamera-apps to latest
- Do not use internal assembler with clang for qtbase
- Restart yoe-kiosk-browser service on failure
- Update linux-yocto/6.4 to v6.4.11 and 6.1 to v6.1.46
- Pass /dev/vhost-net to build container from envsetup
- Upgrade openssh to 9.3p2
- Upgrade go compiler to 1.20.7
- Fix recipe_sysroot_check_ld_is_lld to not trigger on allarch recipes
- Fix rust features for vfpv3d16
- Adjust commman to work with interface renaming with kernel 6.4 and systemd 254
- Switch RPI4 to use QT6
- Wrap more bitbake commands in container e.g. bitbake-getvar
- Enable i2c and disable rpi boot logo for rpi4-64
- Add needed host SDK bits for QT6 to yoe-kiosk-image
- Define SRCREV_FORMAT for recipes with multiple git SRC_URIs
- Upgrade to glibc 2.38
- Upgrade openSSL to 3.1.2
- Fix unnessary clang rebuild when enabling MULTILIBS
- Add ptests to librelp and run them by default in meta-oe ptest image
- Upgrade mariadb to 10.11.5
- Fix musl build for riscv32
- Allow building some native recipes with ccache
- Do not use LLD linker to build go-runtime on aarch64, subsequent apps linking
  with this go-runtime crashes go linker
- Switch from GNU-TLS to openssl transport by default on rsyslog
- Update to latest on QT6 6.5 LTS
- Improve taskhash reproducibility in bitbake/siggen
- Add new srcrev fetcher API to fetch2
- Disable perl support in perf
- Do not define TESTIMAGE_AUTO for qemu machines
- Fix allarch override syntax in cmake class
- Fix recipes to work on arm without neon systems
- Update contribution guidelines
- Upgrade cmake to 3.27.4
- Increase python thread stack size to 2M on musl

### Added

- Added recipes
  - webkitgtk3, libnvme, python3-telnetlib3, mstpd, bolt python3-types-psutil,
    python3-types-setuptools, qad ttf-google-fira, python3-oauth2client,
    python3-schedule spice-guest-vdagent, aml, phodav, gnome-boxes, libosinfo
    gnome-remote-desktop, libcacard, usbids, qcbor python3-sdbus, libfaketime,
    python3-piccata, python3-gspread
- Add script to generate kernel CVE_STATUS entries for linux-yocto
- Add packageconfig to support colored logs in journald
- Add DOCKER_PORTS variable in setenv to forward ports between docker and host
- Add GCP fetcher to list of supported protocols
- Add yocto sstate mirror as default backup for public sstate feeds
- Add MESON_TARGET to meson class which can be defined in recipes
- Add DOCKER_EXTRA_ARGS to envsetup to pass custom options to docker
- Add vfat image type

### Removed

- Remove version-going-backwards from build QA errors
- Remove unused AUTHOR variable from recipes in meta-openembedded and core

## [2023.07] - 2023-07-31

### Changed

- Fix parallel build issue with external modules on visionfive2
- Move xcb-util-cursor from meta-oe to core layer
- Upgrade ostree to 2023.5
- Upgrade bcc to 0.28.0
- Update visionfive2 SDK components to V3.1.5
- Upgrade openCV to 4.8.0
- Upgrade bpftrace to 0.18.0
- Upgrade linux-raspberrypi to 6.1.38
- Update linux-yocto 6.1 to v6.1.38 and 6.4 to v6.4.3
- Upgrade bluez5 5.66 -> 5.68
- Enable JIT on RISCV64 for webkitgtk
- Add -Wl,--undefined-version when using lld for few recipes
- Upgrade opkg to 0.6.2
- Upgrade go compiler to 1.20.6
- Improve pybootchartgui rendering
- Add -mbranch-protection=standard for all aarch64
- Configure gcc without --enable-standard-branch-protection
- Upgrade qemu to 8.0.3
- Upgrade linux-firmware to 20230625
- Add rust selftests
- Fix network restrictions for glibc-testsuite ptests
- Add the disable-wifi overlay for RPI machines
- Improve glibc testing over nfs root
- Upgrade GCC to 13.2 release
- Upgrade autoconf to 2.72c
- Fix freertos-variscite compile failure when do_compile is rerun

### Added

- Added recipes - python3-pyqt5, python3-pyqt5-sip, python3-pyqt-builder wtmpdb,
  lastlog2
- Yoe logo in psplash

### Removed

## [2023.06] - 2023-06-30

### Changed

- Add missing run-time dependencies in several python recipes
- Stop using PYTHON_PN in several python recipes
- Add 44.2 gnome recipes
- Fix REQUIRED_DISTRO_FEATURES gobject-introspection-data in several recipes
- Upgrade linux-yocto/6.1 to v6.1.35
- Document SPLASH_IMAGES variable
- Do not search host paths for find_program() in cmake.bbclass
- Don't force PAHOLE=false in linux-yocto
- Upgrade OpenSSL 3.1.1
- Enable fullscreen and disable startup-msg in psplash
- Fix spdx license parsing
- Make built-in libtraceevent plugins from perf cohabit with external
  libtraceevent
- Fix vulkan-samples build on 32-bit platforms
- Make OpenSBI FW_TEXT_START=0x40000000 specific to jh7110
- Use python3 in oe-stylize
- Upgrade wireshark to 4.0.x
- remove -fcanon-prefix-map in scp-firmware recipe
- Use IMAGE_LINK_NAME in updater and yoe-initramfs-image
- Upgrade gstreamer1.0 to 1.22.3
- Update rust to 1.70.0
- Switch meta-qt6 to 6.5 branch instead of 6.5.1 point release branch
- Update clang to 16.0.6 tag
- Fix enabling lld as distro linker in clang.bbclass
- Upgrade go compiler to 1.20.5
- Fix recipes to build issues found using lld linker
- Drop setting ARM_INSTRUCTION_SET explicitly, it can build in thumb mode and
  upgrade to 8.2.7
- Use BFD linker for libgcc and glibc explicitly
- Replace Yocto .h by .png splashscreen in psplash
- Add weston user to wayland and render groups
- Upgrade libubootenv to 0.3.4
- Fix several recipes to link with LLD linker
- Use llvm-strip system-wide for STRIP utility for RISCV targets
- Fix ntpd systemd service type forking -> simple
- Fix OpenSBI build for visionfive2 SBC
- Upgrade GDB to 13.2
- Drop using tunctl in runqemu/qemu-helper
- Upgrade python to 3.11.3
- Upgrade mesa to 23.1.1
- Fix gn to build with gcc-13
- Backport fix for linking failures using LLD linker for RISCV
- Migrate to use markdown format for READMEs in meta-openembedded
- Fix vpu and pvr-graphics build and packaging issues on visionfive2
- Bump LLVM in core layer to 16.0.6
- Fix several recipes to build when LLD is default distro linker
- Add Upstream-Status tags to meta-openembedded, meta-rpi, meta-odroid
  meta-freescale, meta-clang and meta-yoe layers
- Add support for mbedTLS v3.x
- Bump QT6 packages to 6.5.3
- Fix weston booting issues on visionfive2 SBC and update to use StarFive SDK
  v3.0.4 components
- Improve patch-status layer filtering in insane.bbclass QA checks
- Update rpi kernel to 6.1.34
- Enable glx/opengl support in gstreamer1.0-plugins-base
- Update python3 to 3.11.4

### Added

- Added recipes - python3-ninja-syntax, python3-lazy, python3-classes
  python3-pypng, stopit, vulkan-validation-layers, python3-meson-python
- Add support for loongarch64 to initramfs
- Add QT6 layer and enable it for var-som-mx8
- Add LGPL-3.0-with-zeromq-exception to common-licenses
- Add python_mesonpy class
- Add new project for VisionFive2
- Add support for Variscite VAR-SOM-MX8M-NANO
- Add layer-<layername> override support
- Enable largefile and 64bit time_t support systemwide for 32 bit platforms

### Removed

- Removed recipes - u-boot-bb.org
- Drop QT5 layer

## [2023.05] - 2023-05-30

### Changed

- Upgrade clang to 16.0.4+
- Fix stale SRC_URI locations in several meta-openembedded recipes
- Drop crosssdk suffix from virtual binutils, gcc, go and clang recipes
- Fix SRC_URI locations for several recipes in meta-openembedded
- Switch to using upcoming debian "bookworm" based container for building
- Enable LoongArch support in clang
- Upgrade lvgl recipes and support wayland and fbdev backends
- Fix buildpath QA errors in many meta-openembedded recipes
- Fix recipes to build without gobject-introspection-data
- Upgrade Gstreamer to 1.22.2
- Update musl to 1.2.4
- Add CPE_NAME to /etc/os-release
- Set minimum required target kernel to 5.15
- Upgrade rust compiler to 1.69.0
- Upgrade QEMU to 8.0.0 and fix ppc32 emulation bug
- Default to https git protocol where possible in SRC_URI
- Add --libfiles option to llvm-config
- Add systemd unit file for etcd
- Uprev libplist to 2.3.0, fix several dependent recipes to support API changes
  from 2.3.0
- Fix rpi-libcamera-apps recipe for ARM64
- Fix linux-bb.org to build with gcc 13
- Fix several recipes in meta-oe to remove TMPDIR in output packages
- Update libfmt to version 10 and fix dependencies to support new APIs
- Use autoconf-archive-native as m4 macros dependencies during build instead of
  target autoconf-archive during build
- Enable zbb manip extensions for rv32/rv64 in ffmpeg build
- Fix few of buildpath issues in meta-openembedded recipes
- Simplify MACHINEOVERRIDES definitions for rpi
- Add missing run-time dependencies in several ptython module recipes
- Mandate gobject-introspection-data DISTRO_FEATURE
- Let clang override the llvm provided by OE-Core
- Remove unused patch files in core and meta-openembedded layers
- Add ptest support to hiredis and uprev to 1.1.0
- Upgrade go compiler to 1.20.4
- Upgrade binutils to latest top of 2.40 branch
- Upgrade zfs to latest master which is 2.1.11+
- Requires gobject-introspection-data DISTRO_FEATURE in dependent recipes
- Update curl to 8.1.1
- Update busybox to 1.36.1
- Upgrade to GCC 13.1

### Added

- New recipes
  - etcd, python3-tomlkit, python3-pytest-mock, python3-calver
    python3-trove-classifiers, python3-platformdirs, python3-uswid
    python3-pefile, libcbor, psutils, libpaper, serial, libisoburn libisofs,
    paprefs, openfortivpn, networkmanager-fortisslvpn mbpoll, python3-bleak

### Removed

- Drop MIPS Edgerouter support
- Removed recipes
  - xorriso, python3-async, linux-yocto 5.15
- Drop lzop from linux-imx defaults

## [2023.04] - 2023-04-29

### Changed

- Fix meta-clang towards meeting yocto layer compatible status
- Fix clang packaging issue where installing clang-tools would pull in whole
  compiler
- Simplify imx-boot container
- Add 6.1 linux-ti-staging
- Update tzdata 2023c
- Make EXCLUDE_FROM_WORLD boolean
- Fix recipes to build with upcoming 2.72 autconf release
- Remove double protocol= from SRC_URIs in meta-oe
- Correct the license information for several recipes in meta-oe
- Update several gnome recipes to 44.0
- Add ptest images for meta-oe, meta-python, meta-perl
- Update rust to 1.68.1
- Add missing dependency on glib-2.0-native in several recipes
- Add fixes to several recipes to build with autoconf 2.72
- Update clang to llvmorg-16.0.1 release
- Fix bindgen-cli and python3-pyruvate to work with new crate updated class
- Fix upstream patch status in meta-webserver, meta-perl, meta-xfce meta-gnome,
  and meta-multimedia
- Improve cargo-update-recipe-crates to specify two different versions of same
  crate in given recipe
- Use 3.20 version for OPTEE components
- Update VisionFive2 firmware to 2.11.5
- Upgrade pipewire to 0.3.68
- Fix recipes to build with multilib on
- Switch beaglebone and beagle-x15 to bb.org kernel/u-boot
- Add support for creating bootable SD card for visionfive2 board
- Use 6.2 for linux-ti-mainline kernel
- Use shlex instead of deprecated pipe in python scripts
- Upgrade u-boot to 2023.04
- Update ffmpeg to 6.0
- Update musl to latest trunk
- Update rust to 1.68.2
- Update FSL u-boot to 2023.04 release
- Update QT5 to v5.15.9-lts-lgpl
- Add new Assimp submodule to qt3d
- Fix visionfive2 wic file generation
- Upgrade systemd 253.1 -> 253.3
- Fix several ptests to work on musl systems
- Fix runtime dependencies for clang scanbuild
- Update linux-yocto to v6.1.25, v5.15.108, v6.1.24
- Fix bunch pf ptests on musl to fix core-image-ptests-fast

### Added

- Add new CVE database fetcher cve-update-nvd2-native
- Added new recipes:
  - libpcsc-perl, polkit-gnome, libnfs, adw-gtk3, etcd-cpp-apiv3
- Add ptests for libtinyxml2, python3-lorem, python3-path and dc bitwise
- Enable hashserve distro-wide for yoe
- Add support for Raspberry Pi Camera Module v3

### Removed

## [2023.03] - 2023-03-30

### Changed

- Upgrade raspberrypi kernel to 5.15.103
- Upgrade linux-yocto to v6.1.20
- Upgrade openSBI to 1.2 and fix cyclic dependency for fitImage based boards
- Create machine-id with "uninitialized" text
- Upgrade simpleIOT to 0.9.0 release
- Refresh fixes for android-tools
- Upgrade linux-hardkernel to 4.9.337
- Upgrade nodejs to 18.14.2
- Enable mesa-demos build with userland graphics drivers on rpi
- Enable kms plugin for visionfive2
- Fix gdb intermittent build issue
- Allow overwrite of QB_CPU for qemux86
- Add PROVIDES and RPROVIDES for virtual/opencl-icd
- Enable --enable-new-dtags in binutils for DT_RUNPATH
- Add missing binutils dependency in glibc
- Yoe updater now supports tmpfs as well as persistent overlays
- Add yoe-installer-image to create SD card installer for eMMC
- Switch to using ext4.xz for rootfs in updater
- Update arm optee-os to 3.20.0
- Upgrade bpftrace to 0.17.0
- Fix serveral recipes in meta-freesclale to build world
- Enable parallel execution of ptest images and fix ptest dependencies
- Handle spaces within user $PATH in SDK installers
- Upgrade systemd to 253.1
- Upgrade visionfive2-firmware to VF2_v2.10.4
- Fix nodejs build on older build hosts eg. centos8
- Move android-tools from meta-clang to meta-oe
- Update openssh to 3.1.0
- Update matchbox recipes to latest
- Upgrade networkmanager to 1.42.4
- Upgrade clang to 16.0.0
- Fix building various packagegroups in meta-openembedded
- Use python3-unittest-automake-output in python recipes for ptest integration
- Fix qtpdf with clang-native from 16.0.0 release
- Update android-tools to 29.0.6.r14
- Disable warnings as errors when building glibc
- Update mesa to 23.0.0
- respect IMAGE_LINK_NAME in seftests
- Upgrade RPI kernel to 6.1
- Fix some linkshared regression introduced in go 1.20
- Upgrade openssh to 9.3p1
- Fix rpi specific vlc and ffmpeg with clang16
- Update clang to 16.0.1
- Fix libunwind compile failures on 32-bit arm with Clang 16

### Added

- Add kernel specific KERNEL_OBJDUMP variable
- Add VOLATILE_TMP_DIR variable
- Add support for visionfive2 board
- Add recipes - python3-rich, xdg-dbus-proxy, libavif, dav1d pgpool2,
  python3-unittest-automake-output, debugedit, reboot-mode python3-executing,
  python3-pure-eval, python3-stack-data exfatprogs
- Add yoe updater support for MX8-VAR-SOM symphony board
- Add ptest support for mbedTLS
- Add buildstats-summary script
- Add support for loongarch64
- Add find-debuginfo support back

### Removed

- Removed recipes - quagga, jhi, exfat-utils

## [2023.02] - 2023-02-28

### Changed

- Update busybox to 1.36, disable SHA accelarators for 32bit x86
- Bundle libc++abi archive into static libc++.a, improves static linking
- Bump kernel to linux-yocto 6.1 for odroid devices
- Add ptest support for python3-pillow
- Fix several recipes to build with upcoming GCC13 release
- Upgrade mongodb to 4.4.18 and fix build with ccache enabled
- Fix recipes to use target python config for target during cross compile
- Pass MAXLINELENGTH to scons invocation, helps with large cmdline lengths
- Upgrade rust to 1.67.1
- Upgrade linux-raspberrypi to 5.15.90
- Add ptest support to gnuTLS
- Upgrade linux-yocto/5.15 to v5.15.91, linux-yocto/6.1 to v6.1.9
- Fix Yoe Updater to use correct boot device after upgrade
- Upgrade glibc to 2.37
- Fix several recipes to work with upcoming gcc 13 release
- Improve on target locale generation
- Fix clang recipe for multilib build
- Enable PIC for static archives with clang runtime libs
- Fix several recipes to build with clang-16/c++17
- Add ptest for minicoredumper
- Add PACKAGECONFIG for video-codecs in mesa
- Provide missing tools during cross compiling openmp
- Sync dtc tree with kernel for nezha/riscv
- Add a PACKAGECONFIG for arm_neon in graphene
- Upgrade gstreamer1.0 to 1.22.0
- Update go compiler to 1.20.1
- Fix wireless on model 3B and Zero W
- Use LLVM_ENABLE_RUNTIMES to build llvm runtime libs
- Speedup nodejs native compilation by not during cross builds
- Improve idle thread exception handling in bitbake
- Do not use xz parallelism options with zstd
- Enable systemd-time-wait-sync.service when timesycd is enabled
- Improve build-appliance-image target
- Upgrade Upgrade to 13.1
- Fix QEMU build with 6.2 kernel headers
- Fix ffmpeg build with vulkan
- Improve resulttool reporting
- Upgrade musl to latest tip of trunk
- Fix Upstream-Status for several patches

### Added

- New recipes
  - python3-pycups, extract-cert, rtkit, system-config-printer rpi-eeprom,
    libdeflate, python-daemon, smemstat, linux-serial-test libgpiod v2.0-rc2,
    python3-gpiod, plocate
- Add initial support for loongarch64 architecture
- Add artifact signing infrastructure class ( signing.bbclass )
- Add weston kiosk shell

### Removed

- Remove rock-pi-4 MACHINE
- Remove image SPDX and index from deploydir
- Remove clang-offload-wrapper from clang, gone in clang 16 as well
- Remove glib site cached values
- Removed recipes
  - crda, linux-yocto-5.19

## [2023.01] - 2023-01-30

### Changed

- Switch to using 'mickledore' for LAYERSERIES_COMPAT
- Fix clang recipes to work without LFS64 functions
- Use gcc to compile pixman on aarch64
- Fix several recipes for 64bit time_t on 32bit arches
- Update musl to latest tip ( drops LFS64 interfaces )
- Use binutils objcopy in BSP linux kernel builds
- Use gcc for all u-boot forks
- Upgrade usbguard to 1.1.2
- Switch qemux86-64 to x86-64-v3 tune
- Include "c" in IMAGE_LINGUAS for glibc
- Upgrade ruby for 3.2.0
- Upgrade curl to 7.87.0
- Switch ostree to use fuse3
- Fix QT5 builds with 64bit time_t
- Update concurrencykit to latest to support RISCV
- Update nezha (rv64 board) support
- Fix EGT recipe to work with clang in meta-atmel
- Improve sstate reuse of llvm-project-sources
- Fix meta-freescale BSP recipes to work with clang compiler
- Fix various python modules to migrate from picobuild to python3-build
- Fix freedom-u540 opensbi dependency loop in meta-riscv
- Improve shutdown handling and lockfile handling in bitbake at exit
- Set ac_cv_sys_file_offset_bits=64 for musl builds globally, enables 64-bit
  off_t on autotool based packages
- Unify rust patches into rust-source.inc
- Update linux-yocto kernels to v5.15.87 and v6.1.5
- Add libgcc to uninative-tarball
- Fix several recipes to work with powerpc32 architecture
- Bump linux-libc-headers to 6.1
- Add webp packageconfig knob for libtiff
- Upgrade rust to 1.66.1
- Improve reproducibility in clang build
- Apply C++17 portability fixes in several recipes
- Fix C++11(Alignof) issues in several packages
- Update clang to 15.0.7
- Update bcc to 0.26.0
- Fix create-spdx handling for clang
- Fix several recipes to work with upcoming GCC 13 compiler
- Fix Upstream-Status format of several patches
- Use 6.1 kernel for Qemu machines
- Upgrade binutils to 2.40
- Upgrade u-boot to 2023.01

### Added

- Added recipes - xdg-desktop-portal-gtk, eog libdecor, biodbc, python3-build,
  python3-pyproject-hooks python3-reedsolo, lvgl-demo-fb, nv-codec-headers,
  webp-pixbuf-loader gnome-chess
- Add GLIBC_64BIT_TIME_FLAGS on ppc/x86
- Introduce v6.1 reference linux-yocto kernel recipes

### Removed

- Removed recipes - boost-url, python3-strict-rfc3339, python3-picobuild
- Remove package_tar.bbclass from classes-global

## [2022.12] - 2022-12-31

### Changed

- Update clang to 15.0.6 and fix build for 32bit LFS64 systems
- Fix compiler and binutils tools options for kernel and u-boot
- Add protocol= explicitly to github SRC_URI for linux-odroid
- Add opengl to REQUIRED_DISTRO_FEATURES in recipes from meta-oe
- Add ipv6 in PACKAGECONFIG to libwebsockets
- Rename gcr to gcr-3 to accomodate gtk4 and dependencies
- Move GTK4 support to core from meta-oe/meta-gnome layers
- Improve reproduciblity patch in go compiler
- Avoid host contamination in go cross SDK compiler
- Update minimum python version needed to 3.8 on build hosts
- Fix several recipes for lfs64 support
- Ports gtk3+ to use meson
- Update rust compiler to 1.66.0
- Conevert bitbake to use argparse
- add -DUSE_X11 Flag to qtbase to work with latest mesa
- Use python3targetconfig in recipes to use right python for target
- Fix waf-samba to use target python3-config
- Fix openCV build with ffmpeg 5.1+
- Update qemu to 7.2.0
- Update cmake to 3.25.1
- Use rm from HOSTTOOLS in rm_work explicitly
- Update wireplumber to 0.4.13 and use dbus defaults
- Update XFCE recipes to 4.18.0 release
- Update python to 3.11.1
- Add rust to SDK toolchain language selection
- Update systemd to 252.4
- Fix several recipes to work with LFS64 functions removal from musl
- Update several gnome recipes to latest
- Update go compiler to 1.19.4
- Fix rust recipes to work with musl without LFS64 functions

### Added

- New recipes - xdg-desktop-portal-wlr, basu, gnome-software,
  xdg-desktop-portal, editorconfig, python3-rapidjson, tuna, sip,
  python3-uefi-firmware, python3-linux-procfs, python3-schedutils, gcr-4,
  python3-watchdogdev, appstream, libtraceevent, libtracefs, flatpak,
  flatpak-xdg-utils, libslirp
- Add time64.conf to enable 64bit time_t on 32bit glibc systems
- Add x86-64-v3 tunes (AVX, AVX2, BMI1, BMI2, F16C, FMA, LZCNT, MOVBE, XSAVE)

### Removed

- Drop OEBasic siggen from sstate signature
- Remove RRECOMMENDS to rng-tools for sshd package
- Remove SERIAL_CONSOLE variable

## [2022.11] - 2022-11-30

### Changed

- Upgrade clang to 15.0.4
- Upgrade Nodejs to 16.18.1
- Fix libpcre dependent packages build e.g. ettercap
- Upgrade various python package versions
- Add opengl to REQUIRED_DISTRO_FEATURES for various packages
- Fix several packages build with python 11
- Enable ipv6 support in nginx
- Add build support to build golang compiler on ppc64le
- Add savedefconfig task in u-boot
- Upgrade openssl to 3.0.7
- Upgrade rust to 1.65.0
- Upgrade weston to 11.0.0
- Add libsoup-3.0 dependency to webkitgtk
- Upgrade systemd to 251.8
- Fix uboot on ae350-ax45mp
- Enable glvnd support in mesa
- Add selinux PACKAGECONFIG to several recipes in core

### Added

- Added recipes - gtk-vnc, libglvnd, python3-brotli, minio jwt-cpp, spice-gtk,
  python3-kmod, python3-aioserial
- Add libc testsuite for musl
- Add 7-Zip support in conversion types for image_types
- Add crate in own-mirrors

### Removed

- Removed recipes - sip3

## [2022.10] - 2022-10-30

### Changed

- Bump LAYERSERIES_COMPAT to langdate ( yocto 4.1 )
- Enforce using libgcc for fmt package for float128 support
- Allow creating src-pkgs when using clang compiler globally
- Update clang to 15.0.2 release tag
- linux-starfive-dev bumped to 6.0.0
- Tweak libcamera to build for Raspberry Pi
- Build u-boot-starfive outside source tree
- Improve manuals with reference to familiar tasks
- Assorted package version upgrades
- Update clang to 15.0.3
- Fix bpftrace on RISCV64
- Fix linux-hardkernel 4.9 with GCC 12
- Update documentation for oe-core

### Added

- Add ptest support for bpftrace
- Add new recipe - rpi-libcamera-apps, python3-pytest-json-report Perfetto, md4c

### Removed

- Removed recipes: onboard
- Remove -ffile-compilation-dir from global clang options

## [2022.09] - 2022-09-30

### Changed

- Move clang-native.bbclass to classes/ folder to unbreak other layers
- Fix function used in AC_CHECK_LIB multiple recipes, do not use 'main'
- Fix type mismatches in multiple packages found with clang-15
- Add missing headers for function prototypes in many packages
- Fix buildpaths issues in several more recipes
- Pass -D_GNU_SOURCE to packages needing gnu extentions on musl
- Always set CC and LD for the kernel build
- Fix i686 toolchain relocation issues in gcc-multilib-config
- Fix npm to use https rather than http fetcher
- Fix rust crossbeam-utils for arches without atomics
- Update rust to 1.63.0 and fix build on musl
- Rework llvm handling in mesa
- Add llvm-config wrapper to improve flags handling
- Fix many recipes to build with clang-15
- Define wayland packageconfig for opengl-es-cts,vulkan-cts
- Major version upgrade for assorted recipes
- Upgrade bpftrace to 0.16.0
- Add rpidistro VLC and ffmpeg build
- Update K & R stype functions in autoconf
- Avoid bad checksum race issues in wget fetcher
- Add no-dns-fallback packageconfig to systemd
- Upgrade major version of clang compiler from 14.0.6 to 15.0.0
- Use gcc to build openssh and webkitgtk for now
- Move python3-lxml from meta-python -> core
- Update raspberrypi-firmware to 20220830 snapshot
- Fix target rust with LLVM runtime
- Do not package gprofng.rc in binutils-cross-canadian
- Address sox intermittent build issue
- Fix wireless on Raspberry Pi 4
- Prefer += instead of :append operator in several recipes in core
- Fix weston and gstreamer-plugins-base imx recipes to build with clang
- Fix llvm-objdump crash seen on aarch64/musl golang compiler
- Fix xserver builds on IMX8
- Limit rpidistro-vlc,rpidistro-ffmpeg to rpi machines only
- Fix bunch of CVEs, refer to commits for details
- Update mozjs-91 91.13.0 and fix build with python 3.11
- Update clang to latest on 15.x release
- Fix buildpaths warning on more recipes e.g. exiv2, fltk
- Ubreak opensbi dependencies being added to u-boot for non-riscv machines
- Enable ZSTD as default compression backend for opkg for yoe
- Enable clang for more applications which were marked non clangable Notable
  recipes e.g. u-boot, python3
- Update simpleIOT to 0.5.0 release
- Fix compiler-rt-sanitizers builds on non-x86 builds
- Fix Yoe graphical images with musl to work on IMX8 devices
- Fixes for logger debug() calls
- Fix gcompat on aarch64
- Upgrade mesa to 22.2.0
- Mark simpleIOT builds on riscv32 incompatible since golang support does not
  exist yet
- Fix recipes in meta-arm to build with clang-15
- Update clang to 15.0.2
- Logic in gtk-icon-cache class fixed for GTK4
- Update tzdata to 2022d
- Update rpm to 4.18.0-release
- Fix weston imx version packageconfig appending syntax error

### Added

- New recipes
  - libconfig-tiny-perl
- Add layer setup tool in OE-Core
- Add documentation for numa machine feature
- Add support for a ARMv8 machine supporting multiple Raspberry Pi boards
- Add yoe-ptest-image target for ptests
- Add enable_loopback_networking() function in bitbake utilities

### Removed

- Remove ypbind-mt on musl
- Remove unifex recipe
- Drop capstone support in ruby
- Remove mozjs-78 recipe
- Drop sqlite2 recipe

## [2022.08] - 2022-08-31

### Changed

- Switch to poky for providing core layer and bitbake
- Fix fluentbit builds on 32bit machines without 64bit atomics
- Upgrade binutils to 2.39 release
- Clean sourced from workspace after devtool finish
- Update python3-setuptools to 65.x
- Add support for config snippet includes to ssh and sshd
- Address recipes with -Wimplicit-function-declaration as error in
  pedantic-errors with clang 15
- Update optee to 3.18
- Update musl to tip of trunk
- Fix klibc with 5.19 kernel headers
- Fix RWX permission error in optee
- Update pipewire to v0.3.56
- Update u-boot and kernel recipe for starfive
- Upgrade gcc to 12.2.0
- Updated linux-yocto to v5.15.68, v5.19.9
- Fix rng-tools to drop wrong dependencies which delayed boot
- Fix several recipes for musl builds missing -D_GNU_SOURCE
- Several fixes for clang-15 found errors
- Enable SDL backend for host QEMU to allow UI option along with vnc
- Disable O2 in systemd when using clang for now
- Do not use llvm-strip system-wide for now due to bugs
- Enable installing libc++.so as linker script
- Fix libgcrypt ptests and install
- Update glibc to have mount.h conflicts solved on 2.36 release branch
- Fix several recipes to compile with clang-15 on musl

### Added

- Add recipe for mdio-tools, usbmuxd, libusbmuxd, libimobiledevice, libplist,
  gst-editing-services, uutils-coreutils, python3-asgiref
- Added clang-native class to build native compoennts with clang
- Add test for debuginfod
- Add devmem 128-bit support in busybox
- Add tune-neoversen2 based on armv9a

### Removed

- Drop has-elf-tls option from rust-target-config

## [2022.07] - 2022-08-19

### Changed

- Update clang to 14.0.6
- Fix compiler-rt build for ARMv5
- Fix native and nativesdk builds for armhf targets
- Fix absolute interpreter paths in php, libdbi-perl, libparse-yapp-perl
  libdev-checklib-perl
- Update mariadb to 10.8.3
- Update qtwebengine to v5.15.10-lts and use chromium-87
- Update reference kernels linux-yocto/v5.10.134 v5.15.59
- Add recipe for linux-yocto 5.19
- Update gstreamer to 1.20.3
- Add selftest for shebang overflow
- Upgrade openssl to 3.0.4
- Fix multiple recipes for too long shebang
- Filter build paths on statically linked go arches
- Fix reproducibility issues in perf, gperf
- Fix recipes to build with kernel 5.19+
- Update wayland to 1.21.0
- Upgrade rust to 1.62.0
- Add ptests for curl
- Switch glmark2 build system to use meson
- Distribute sample-config-files with openvpn
- Remove logs from ltp installs, disable -mfpmath=sse on x86
- Fix kernel source handling when not using externalsrc
- Use the python3 ThreadPoolExecutor instead of the OE ThreadedPool
- Fix missing MLPREFIX in debug mappings in gcc runtime
- Use picobuild in python_pep517 class
- Backport a fix for gcc bug 105039
- Upgrade glibc to latest 2.35 branch and binutils to 2.38 branch tip
- Add PACKAGECONFIG for capstone in ruby recipe
- Fix gcc-runtime build when using gold linker
- Fix bunch of recipes to remove buildpath QA warnings
- Upgrade python3-picobuild to 0.2 fixes build of some of the
  python_setuptools_build_meta inheriting recipes
- Add many unrelated/patched CVEs to ignore list in meta-oe
- Disable cache for g-ir-scanner in gobject-introspection-data class
- Fix newlib and baremetal toolchain builds when using gcc-12
- Update go to 1.19
- Update u-boot to 2022.07
- Update meson to 0.63.0
- Fix rust SDK generation
- Fix sanitizers build with glibc 2.36
- Fix several recipes for mount.h conflict in glibc 2.36
- Fix supplier field in create-spdx
- Use tools from cross-binutils in wic operations
- Fix LTP build with ld-is-gold in DISTRO_FEATURES
- Rework rust recipes to facilitate nativesdk builds
- Fix glibc builds with DEBUG_BUILD turned on
- Override LIC_FILES_CHKSUM for starfive_v2021.04 u-boot
- Update linux-raspberrypi to 5.15.56
- Backport patch to fix CYW43455 and various CVEs for bluez-firmware-rpidistro
- Fix the buildpaths issue in several recipes
- Fix insufficent entropy in sigtask file names
- Fix many packages for configure tests failing with clang-15
- Add fixes for packages to build with glibc 2.36
- Address linux 5.19 fails in multiple recipes
- Add memory pressure regulation in runqemu
- Update OPTEE to 3.18
- Specify -ffile-compilation-dir to omit absolute file paths in debug info
- Remove-libtool inherits from recipe namespace
- Update rust to 3.62.1
- Upgrade glibc to 2.36
- Resolve relative prefix-map filenames and symlinks in GCC
- Prepare several recipes to build with upcoming clang-15
- Switch debug source handling to use prefix map

### Added

- Added recipes: libspiro, python3-picobuild, python3-oslash
  python3-jsonrpcclient, python3-aiodns, python3-pycares waylandpp,
  python-requests-unixsocket, sshpass
- Add support for visionfive board in meta-riscv
- Add QA check for shebangs
- Add buildpaths to WARN_QA by default
- Introduce UBOOT_MKIMAGE_KERNEL_TYPE
- Add cpu/io pressure regulation to bitbake runqueue
- Implement recipe and global classes in bitbake
- add Andeas RISCV ae350-ax45mp machine support

### Removed

- Remove obsolete PEP517_BUILD_API
- Remove the ThreadedPool implementation in oe/utils
- Remove recipe for xf86-input-keyboard
- Remove historical movement of libz.so to /lib
- Remove CMAKE_ASM_FLAGS variable in toolchain file
- Drop v5.10 reference linux-yocto kernel recipes
- Remove largefile distro feature

## [2022.06] - 2022-07-04

### Changed

- Bump bitbake to 2.0.1
- Build clang_rt.profile compiler-rt library when possible
- Use nftables instead of iptables by default in networkmanager
- Bump riscv linux-mainline to 5.18
- Update perl to 5.36.0
- Update systemd to 251.2
- Add zstd dependencies in gcc recipes
- Set RebootWatchdogSec to 60s as watchdog in systemd
- Major version upgrades for multiple recipes
- Compile ptests with parallelism, disable packages where it fails
- Fix networkmanager build when ppp is enabled
- Upgrade PHP to 8.1.7
- Switch polkit back to mozjs from duktape
- Upgrade strace to 5.18
- Upgrade alsa recipes to 1.2.7.1
- Upgrade major versions of assorted recipes
- Upgrade go to 1.18.3
- Upgrade mesa to 22.1.2
- Fix udev-extraconf lvm automount
- Upgrade python to 3.10.5
- Add support for Ignored CVEs in cve-check
- Enable xwayland in weston init
- Enable gnu-efi for riscv64
- Add SDK support to image-buildinfo
- Fix systemd to build without utmp support
- Upgrade linux-yocto to v5.10.119, v5.15.44
- Enable MDIO bus config in linux-yocto

### Added

- Added recipes libavtp, libtomcrypt, flite
- Add QB_KERNEL_CMDLINE to runqemu

### Removed

## [2022.05] - 2022-05-31

### Changed

- Update meta-ti recipes to SDK 08.02.00.005
- Let the user drive the update interval for CVE database
- Correctly handle file names containing colons in bitbake
- Fix firmware autoloading for rpi by creating
  brcmfmac43455-sdio.raspberrypi,4-model-b.bin symlink
- Update qemu to 7.0.0 = Upgrade musl to tip of trunk
- Upgrade 250.5
- Use arm-versatile-926ejs KMACHINE for qemuarmv5
- Make git intercept global
- Upgrade GCC to 12.1
- Add openssh-sftp-server to openssh RDEPENDS
- Upgrade linux-firmware to 20220509
- Upgrade linux-raspberrypi to 5.15.38
- Various native recipes fixed to bulld with GCC 12
- Upgrade GDB to 12.1
- Build bash to use proper getcwd() on musl
- Fixes for meta-qt5/meta-intel build failures seen with GCC-12
- Enable using private fonts in wxwidgets
- Fix rare sysroot corruption issue during staging
- Add fspassno parameter to partition in wic
- Fix osc fetcher to support quering latest revision
- Update clang to 14.0.4
- Update mariadb to 10.7.4
- Move lzop from core to meta-oe
- Upgrade QT5 to latest 5.15.4 and fix with musl
- Disable lzo support by default in various recipes
- Fix native builds to use right linker paths in go bbclass
- Update linux-yocto to v5.10.114, v5.15.38
- Upgrade gstreamer to 1.20.2
- Upgrade go to 1.18.2
- Upgrade setuptools to 62.3.1
- Upgrade curl to 7.83.1
- Various recipe version bumps

### Added

- Enable updater support for raspberrypi2 machine
- `meta-raspberrypi` now supports enabling 1-wire bus on GPIO4 with
  `ENABLE_W1 = "1"` in `local.conf`
- Add meta-python to meta=gnome layer dependencies
- Add support for building python recipes which use hatchling
- Add recipe for cpulimit, openzfs, ulog2, libcoap, btrfsmaintenance
  python3-web3, python3-lru-dict, python3-eth-account, python3-eth-abi
  python3-parsimonious, python3-eth-rlp, python3-rlp, python3-hexbytes
  python3-eth-keyfile, python3-eth-keys, python3-eth-utils python3-eth-typing,
  python3-eth-hash, python3-decouple python3-cytoolz, python3-toolz,
  python3-inotify, nodejs-oe-cache-native overlayfs-progs, overlayfs-tools,
  python3-uinput, xfstests python3-editables, python3-hatchling,
  python3-pathspec python3-setuptools-scm-git-archive

### Removed

- Remove meta-networking dependency on meta-python by re-arranging recipe
  locations
- Drop GPL-3.0 license from libgcrypt
- Remove uclibc remnants from DISTRO_FEATURES
- Removed recipes: speedtest-cli
- Remove libsrvg rv32 patch

## [2022.04] - 2022-05-01

### Changed

- Use clang for python3 compilation and many other recipes
- Use internal version fo ffmpeg for omxplayer
- Update linux-rapberrypi to 5.15.34
- Add ability to specify CPUs to add to the isolcpus list for rpi-cmdline
- Upgrade uninative to 3.6 with gcc 12 support
- Upgrade linux-yocto/5.15 to v5.15.36, linux-yocto/5.10 to v5.10.112
- Fix gcc thread sanitizer against glibc 2.34
- Update python3 to 3.10.4
- Update tzdata to 2022a
- Fix specific version handling for ipk and deb package types
- Upgrade gtk4 to 4.6.2
- Various python module recipe upgrades
- Gnome and XFCE recipe upgrades
- Enable usrmerge feature distro wide
- Switch default docker build to use bullseye/debian-11
- Enable overlayfs to mount r/w parition on rootfs
- Bump simpleiot to 0.0.45
- Enable persistent logs across reboots
- Build own bmaptool-native and remove depending on build host for it
- Assorted recipe major version upgrade
- Allow auto detection of the correct graphics options in runqemu
- Use https with github for SRC_URIs in meta-riscv
- Fix several recipes to compile with GCC-12
- Upgrade Go compiler to 1.18
- Upgrade OpenSSH to 9.0p1
- Fix nativsdk builds for LLVM runtime
- Fix several recipes to buils on ppc/ppc64 with clang
- Fix several recipes to build properly with usrmerge distro feature
- Upgrade GCC to 11.3 release
- Fix several recipes to build with out X11
- Upgrade glibc to latest bugfixes on 2.35 release
- Upgrade rust compiler to 1.60
- Upgrade Clang to 14.0.3
- Enable xz compression in kmod
- Switch linux-raspberrypi to have compressed kernel modules

### Added

- Add recipes for OpenThread
- Add recipes for idevicerestore, libadwaita, frr
- Add support for nezha-allwinner-d1 machine
- Add os-release-initrd package
- add UBOOT_ENTRYPOINT to match LOADADDR in linux-raspberrypi
- Add MCP3008 ADC overlay for RPI machines
- Add tune include for armv8.4a
- Add tunes for rv64 without compressed instructions
- Introduce git intercept script due to fakeroot issues in devshell
- Add recipe for musl-locales

### Removed

- Drop meta-96boards layer, its unused
- Remove recipes for rpi-hwup-image and rpi-basic-image
- Drop GOBUILDMODE
- Remove invalid GLIBC_EXTRA_OECONF for ppc32

## [2022.03] - 2022-03-30

### Changed

- Update clang to 14.0.0
- Fix multilib support in clang based toolchain
- Improve llvm-config detection logic in cross builds
- Enable llvm runtime for ppc32
- Disable altivec intructions when using clang on qemuppc
- Fix python module recipes to support PEP-517 packaging
- Update nodejs to 16.14.0 LTS
- Fix gyp to work with python 3.10+
- Upgrade linux-raspberrypi 5.15 to 5.15.30
- Bump riscv linux-mainline to 5.17
- Update linux-yocto to v5.10.107, v5.15.30
- Update SRC_URIs for brcm firmware in meta-riscv
- Show warning for obsolete license usage
- Improve deterministic builds for perl, quilt, and cups
- Upgrade SQlite3 to 3.38.0
- Replace non-SPDX license identifiers in OE-core
- Use SPDX license identifiers in recipetool
- Enable networking in all icecc tasks
- Rework INCOMPATIBLE_LICENSE wildcard and variable handling
- Improve ssh fetcher to support path handling
- Use SPDX license identifiers in all meta-openembedded layers and meta-intel
- Fix recipes in meta-openembedded needing legacy setuptools support
- Reduce default dependencies for native sysroot, drop libarchive and util-linux
- Drop opt-1 and opt-2 pyc files in native python to reduce number of files
- Fix build race in binutils/assembler docs
- Improve eSDK layer path assumptions to support more layouts
- Enable systemtap for RISCV64
- Use SPDX license naming convention in meta-clang, meta-odroid, meta-riscv
- Enable riscv64 builds for bcc,libbpf
- Remove depenendency for virtual/libgl where possible, use virtual/egl
- Fix recipes to build without X11 in distro features
- Improve PYPA_WHEEL detection for wheel packaging and cleanup pip_install_wheel
- Upgrade go to 1.17.8
- Upgrade rust to 1.59.0
- Update cmake to 3.22.3
- Add AGPL-3.0 wildcard to expand_wildcard_licenses
- Upgrade QT5 to v5.15.3-lts-lgpl
- Improve pip_install_wheel to not need PIP_INSTALL_DIST_PATH and PYPA_WHEEL
- Bitbake fixes for toaster support
- Fix several recipes for ppc64 builds
- Upgrade gstreamer to 1.20.1
- Fix global ppc/ppc64 sitefiles for musl and glibc differences
- Bump bitbake to 2.0.0
- Fix more recipes to use branch and protocol parameters in github SRC_URI
- Move petry python packaging infrastructure from meta-python to core layer
- Fix qemuppc64 recipes and booting with 5.15 kernel
- Adjust recipes for renaming flit_core -> python_flit_core
- Fix rust packages to build for riscv32 and musl
- Update systemd to 250.4
- Fix several recipes to build when LIBDIR != lib by default, fixes ppc64
- Convert virtual/libgl to virtual/egl dependencies where possible
- Upgrade libtool to 2.4.7, needed few recipes to re-generate macros
- Update musl to latest master
- Fix rust toolchain for SDK environment
- Fix weston 10.x build for TI socs using sgx driver
- Add GLES3/GL headers to SGX DDK

### Added

- Add poetry_core helper class for supporting poetry for python packages
- Add snapshot checksums for powerpc64le hosts
- Add support to build on FIPS enabled build hosts
- Added setuptools3_legacy bbclass to keep pre PEP-517 behavior
- Add nativesdk support to cargo and rust compiler tools
- Add Dockerfile in bitbake repo for building PR service
- Add MOUNT_COPYBIND_AVOID_OVERLAYFS env var to skip OverlayFS
- New recipes
  - hstr, python3-qface, python3-path, python3-antlr4-runtime
  - python3-crc32c, gosu,

### Removed

- Drop AVAILABLE_LICENSES variable
- Remove the available_licenses() function from license.bbclass

## [2022.02] - 2022-02-28

### Changed

- Upgrade simpleiot to 0.0.42
- Enable network during compile/configure step of simpleiot
- Build kernel with initramfs for sifive/unmatched
- Use renamed terms for variables for inclusive language changes
  - BB_ENV_PASSTHROUGH_ADDITIONS
  - LICENSE_FLAGS_ACCEPTED
  - SKIP_RECIPE
  - CVE_CHECK_IGNORE
  - LICENSE_EXCLUSION
- Use yocto URL for testing CONNECTIVITY_CHECK_URIS
- Switch to kirkstone ( yocto 3.5 ) codename across layers
- Only allow network access in do_fetch tasks
- Cleanup use of distutils in oe-core, replace with setuptools
- linux-yocto updated to v5.10.99, v5.15.22
- Update busybox to 1.35 release
- Enable threading in perl
- Update various gnome recipes to 41.1 release
- Upgrade strace to 5.16
- Switch raspberrypi4-64 to cortexa72 tune
- Upgrade ffmpeg to 5.0
- Upgrade meson to 0.61.1 and fix packages to build with this version
- Update PHP to 8.1.3
- Upgrade gstreamer to 1.20.0
- Use arm BSPs to use linux-yocto 5.15
- Update clang to 14.0.0-rc1
- Use LLVM binutils by default e.g. nm, strip, objcopy, objdump etc.
- Set precise BSD license in various recipes
- Upgrade glibc to 2.35
- Upgrade binutils to 2.38 release
- Upgrade gdb to 11.2
- Upgrade go to 1.17.7
- Upgrade musl to tip of master/f8bdc3048216f41eaaf655524fa286cfb1184a70
- Upgrade weston to 10.0.0
- Disable sse4.1 and sse4.2 in openCV on x86
- Upgrade linux-firmware to 20220209
- Bump bitbake version to 1.53.1
- Use 5.15 as default kernel for RPI machines
- Add support for gtkmm4
- Disable optimizations for libvorbis,x264,dcadec,graphviz on mips to avoid
  clang bug
- Migrate many python recipes to use wheels packaging format
- Upgrade ruby to 3.1.1
- Move distutils bbclasses to meta-python

### Added

- Add example to generate username/password in image and local.conf
- Add recipe for python3-gammu, duktape, python3-picamera, seatd
  googlebenchmark, python3-pytest-xdist, python3-pytest-xdist python3-pytest-qt
- Introduce cortexa73-crypto tune
- Add the support for the Neoverse N2 core
- Add tune include for armv8.5a
- Add setuptoools Rust plugin
- Add class for PyO3 cross-compilation
- Add crate fetcher in bitbake
- Add recipe for 5.15 LTS linux-raspberrypi kernel

### Removed

- Prelinker support
- Drop the redundant cortexa72-crc tune
- Remove recipes for mailx, libjs-jquery, python3-anyjson, python3-nose
- Remove libsegfault and catchsegv
- Remove bogus CMAKE_LDFLAGS_FLAGS definition from cmake toolchain file

## [2021.12] - 2021-12-17

### Changed

- Fix qtwayland vulkan build on GLES2
- Upgrade libcamera to latest
- Add new recipe for 2.6 version trusted-firmware-a
- Use GCC runtime on ppc32 and armv5 when using clang compiler
- Support building clang based compilers on OE build hosts
- Upgrade RPI kernel (linux-raspberrypi) to 5.10.83
- Upgrade WebKit to 2.34.2
- Upgrade linux-yocto - linux-yocto/5.15 - v5.15.10 linux-yocto/5.10 - v5.10.87
  linux-yocto/5.14 - v5.14.21
- Upgrade mesa to 21.3.1 and fix build for RPI0W and vulkan
- Upgrade Go to 1.17.5
- Upgrade rust to 1.57.0
- Upgrade opkg to 0.5.0
- Remove crypto for the default cortex-a72 tune
- Add redirectauth parameter to wget fetcher
- Ensure dumpsig output is deterministic in siggen
- Improve lockfile handling race in bitbake runqueue
- Update clang to 13.0.1 RC1
- Use 5.15 kernel for linux-ti-mainline
- Improve lttng-tools ptests determinism
- Let mesa provide virtual/libgles3
- Fix kmscube build on OpenGL ES 3
- Update and enhance netdata 1.32.1
- Update php to 8.1
- Update openSSL to 3.0.1
- Fix oe-stylize script to address new override syntax
- Update QEMU to 6.2 and add selinux PACKAGECONFIG
- drop OLDEST_KERNEL reference in qemu-usermode
- Cleanup tzdata recipe
- Add Inactive-Upstream to Upstream-Status
- Update clang to latest 13.x branch
- Assorted recipe upgrades

### Added

- Added recipes
  - gutenprint, usbip-tools, pycups

### Removed

- Removed recipes
  - rustfmt

## [2021.11] - 2021-12-01

- Use https protocol in github SRC_URI
- Use branch setting in git uris explicitly
- Update clang to latest on 13.x release branch
- Fix recipes to not install /var/log /var/run during build time but create them
  at runtime
- Fix mdns on musl
- Fix Gnome recipes in meta-gnome
- Update musl to tip of trunk which has qsort_r now
- Add a new build QA check to check for empty folders
- Fix recipes e.g. mctp, sdbus to compile against 5.15 kernel headers
- Update gdb to 11.1
- Show warnings for append/prepend/remove operators combined with +=/.=
- Specify protoc explicitly when building protobuf-c, helps cross compile
- Use https protocols for github SRC_URIs in meta-raspberrypi
- Introduce Linux 5.15 based linux-libc-headers
- Fix recipes to work with 5.15 headers e.g. ppp
- Update linux-yocto v5.10.79, v5.15.2, v5.14.18
- Drop using lnr in favor of ln -rs in recipes
- Fix wic image generation by reverting to using os.rename
- Add uninative mirror on kernel.org
- Build target qemu on musl targets as well
- improve SDK's wrapper to make Wraps work in meson
- Use wayland distro feature for native builds
- Fix task-depends.dot for multiconfig targets
- Adjust recipes using meson to work with meson 0.60+
- Upgrade linux-raspberrypi to 5.10.81
- Fix parselogs regular expressions for 5.10 kernel
- Add Pi Zero 2 Wifi 64bit yocto machine in meta-raspberrypi
- Upgrade php to 8.x
- Upgrade linux-staging-ti to 5.10.65
- Drop compatibility mappings and dbus dependency in core packagegroups
- Support read-only rootfs in QEMU machines
- Refresh PREMIRRORS/MIRRORS settings in metadata, some of them were stale
- Update rust to 1.56.1
- Update patch status, many of them are submitted upstream
- Use https:// instead of git:// for github.com SRC_URIs in meta-qt5
- Fix github SRC_URIs to have explicit branch names
- Use usermode qemu to run minilua during php8 build
- Change the default cipher to AES-256-GCM for openvpn server configurations
- Fix rust runtime library and librsvg on riscv32/musl
- Add sanity check for allarch packagegroups
- Use bullseye branch for linux-firmware-rpidistro package
- Set precise BSD license for meta-openembedded recipes
- Remove introspection as this is not valid meson 0.60+ option
- Fix missing installation of cups sysv init scripts
- Upgrade and fix freerdp 2.3.0 -> 2.4.1
- Fix mozjs on centos7 build hosts
- Add Wi-Fi/BT drivers for CM4 and Pi 400 to Raspberrypi4 machine configs
- Upgrade mesa to 21.3.0
- Fix OEQA warnings for append operators combined with +=
- Improve rust support in meson based builds
- Upgrade go to 1.16.10
- Support rootdev identified by partition label in wic
- Do not use CET on i586 and c3 tunes
- Switch TI SOCs to use PVR graphics
- Fix PVR drivers to work with 5.10+ kernel
- Add ar wrapper for determinism for native/cross recipes
- Add needed sysroot dependencies for repo fetcher
- Fix launching weston without keyboard and mouse on BBB and RPI
- Update Go to 1.17 release
- Assorted recipe upgrades
- New recipes
  - ntpsec, mozjs-78, gtk4, python3-imgtool, fwupd, fwupd-efi
  - python3-pytz-deprecation-shim, python3-aiosignal, python3-frozenlist
  - python3-charset-normalizer, python3-cchardet, python3-email-validator
  - python3-gcovr

## [2021.10] - 2021-11-01

- Update vc-intrinsics to latest
- Fix gattlib with latest pkgconfig changes and upgrade recipe
- Fix multiple build determinism reproducibility issues in oe-core
- Add Unified Kernel Image option for bootimg-efi wic image
- Drop broken pyc files in python3 package
- rockchip use uuid for /boot during fstab-update in wks file
- Define new libnfs PACKAGECONFIG for QEMU
- Fix cross compilation of grpc
- Enable system instance of pipewire-media-session in pipewire
- Avoid sysroot race issues when multilib is enabled
- Fix no longer valid URLs in oeqa manual
- Replace http with https for URLs in bitbake
- Improve npm fetcher to support archives missing directory mode
- Drop libcidn package from glibc
- Add fcntl64 wrapper to pseudo
- Default to xz compresison for archiver
- Add explicit branch= in recipes in oe-core
- Fix simpleIOT build race and update to 0.0.37
- Add support for big endian 64-bit PowerPC to rust
- Fix librsvg on rv32
- Disable seccomp on systemd/mips32
- disable LLD usage in clang
- Drop libcidn package from glibc
- Update python recipes
- Recipe Updates
  - gpsd - 3.23.1, cmark - 0.30.2, cifs-utils - 6.14
  - phpmyadmin - 5.1.1, intel-graphics-compiler - 1.0.8744
  - strace - 5.14, intel-compute-runtime - 21.37.20939
  - linux-yocto - v5.10.75,v5.14.14
  - linux-raspberrypi - 5.10.76, raspberrypi-firmware - 20211007
  - hiredis - 1.0.2, redis-plus-plus - 1.3.2, atftp - 0.7.5
  - links - 2.25, autofs - 5.1.8, mozjs - 91.2.0, cryptsetup - 2.4.1
  - waffle - 1.7.0, asciidoc - 10.0.0, tzdata - 2021e
  - ncurses - 6.3, vte - 0.66.0, libcap - 2.60, diffoscope - 188
  - wpebackend-fdo - 1.12.0, webkitgtk - 2.34.1, mpg123 - 1.29.2
  - libinput - 1.19.2, gi-docgen - 2021.8, msmtp - 1.8.18
  - python3-setuptools - 58.3.0, createrepo-c - 0.17.7
  - bdwgc - 8.0.6, samba - 4.14.8, intel-mediasdk - 21.3.5
  - intel-media-driver - 21.3.5, libva - 2.13.0, gmmlib - 21.3.1
  - leptonica - 1.82.0, u-boot - 2021.10, lttng-tools - 2.13.1
  - libdnf - 0.65.0, file - 5.41, dnf - 4.10.0, dhcpcd - 9.4.1
  - vboxguestdrivers - 6.1.28, rust - 1.56.0, librsvg - 2.52.2
  - mesa - 21.2.4, gnupg - 2.3.3, libsoup-2.4 - 2.74.0, libmd - 1.0.4
  - libcap - 2.59, libatomic-ops - 7.6.12, iso-codes - 4.7.0
  - fribidi - 1.0.11, libwpe - 1.12.0, mpg123 - 1.29.0
  - wireless-regdb - 2021.08.28, linux-firmware - 20210919
  - libinput - 1.19.1, pango - 1.48.10, harfbuzz - 3.0.0
  - libdazzle - 3.42.0, json-glib - 1.6.6, sudo - 1.9.8p2
  - gsettings-desktop-schemas - 41.0, gobject-introspection - 1.70.0
  - msmtp - 1.8.17, libarchive - 3.5.2, asciidoc - 9.1.1
  - acpica - 20210930, vala - 0.54.2, librepo - 1.14.2
  - libedit - 20210910-3.1, libcomps - 0.1.18, ccache - 4.4.2
  - btrfs-tools - 5.14.2, sysvinit - 3.00, openssh - 8.8p1
  - ofono - 1.33, git - 2.33.1, cmake - 3.21.3, bison - 3.8.2
  - libxcrypt - 4.4.26, libgit2 - 1.3.0, curl - 7.79.1
  - ca-certificates - 20211016, liberation-fonts - 2.1.5
  - libva - 2.13.0, libgit2 - 1.3.0, curl - 7.79.1
  - liberation-fonts - 2.1.5, valgrind - 3.18.1, meson - 0.59.2
  - systemd - 249.5, ovmf - 202108, bluez5 - 5.62
  - lighttpd - 1.4.60, ghostscript - 9.55.0, kea - 2.0.0
  - libjitterentropy - 3.3.0, lua - 5.4.3, rpm - 4.17.0
  - qemu - 6.1.0, gnupg - 2.3.2, pinentry - 1.2.0
  - spirv-tools - 2021.3, glslang - 11.6.0, shaderc - 2021.2
  - inetutils - 2.2, lsof - 4.94.0, libpam - 1.5.2, rt-tests - 2.2
  - libgit2 - 1.2.0, libssh2 - 1.10.0, libhandy - 1.4.0
  - iproute2 - 5.14.0, gzip - 1.11, harfbuzz - 2.9.1
  - vulkan - 1.2.191, help2man - 1.48.5, wayland-protocols - 1.23
  - python3 - 3.10, ethtool - 5.14, xf86-input-libinput - 1.2.0
  - libinput - 1.19.0, acpid - 2.0.33, ell - 0.44, go - 1.16.8
  - libseccomp - 2.5.2, gstreamer1.0 - 1.18.5, busybox - 1.34.1
  - 41.0, openssl - 3.0.0, glib-2.0 - 2.70.0, libexif - 0.6.23
  - wget - 1.21.2, coreutils - 9.0, itstool - 2.0.7
  - epiphany - 41.0, libsolv - 0.7.20, libxi - 1.8
  - libxkbcommon - 1.3.1, xkeyboard-config - 2.34, xorgproto - 2021.5
  - man-pages - 5.13, at-spi2-core - 2.42.0
- New recipes
  - gn, lv-drivers, lvgl, python3-posix-ipc, libxcvt
  - libjs-jquery-globalize, libjs-jquery-cookie
- Removed recipes
  - chipsec

## [2021.09] - 2021-09-30

- Implement data partition resize feature in yoe updater
- Add initial support to generate SBOMs
- Set precise BSD linceses in recipes in OE-Core and meta-openembedded
- Let updater machine files be defined in layers outside meta-yoe
- Fix bpftrace build with clang 13
- Avod task graph corruption when trying to avoid deadlocks in runqueue
- Drop obsolete oe_machinstall function utility
- Update simpleIOT to v0.0.34
- Fix fcntl in pseudo with glibc 2.34
- Add selinux packageconfig for tar,findutils,coreutils
- Allow upstream for local hash equivalence server in bitbake
- Make externalsrc work with reproducible_build
- Ensure XZ_THREADS doesn't change sstate checksums
- Add packageconfig for wheel-group in systemd
- Avoid problems with recipes using SRCPV when fetching sstate
- Enable ftps in wget fetcher
- Add tpm2 packageconfig to systemd
- Prepare bitbake for python 3.10 compatibility
- Enable lima with rock64
- Change one of licenses from expat to MIT in ffmpeg
- Fix qtwayland build with clang
- Fix missing pkgconfig inherit in QT5 recipes
- Use uuid instead of hard-coding root device for rockchip devices
- Remove obsolete intltool-native dependency from recipes
- Add missing pkgconfig inherit in oe-core and meta-openembedded
- Remove useless class from meta class, reduces amount of sstate needed
- Ensure task checksums reflect site files
- Delete dead entries from site files for Orbit2 and libidl
- Delete site file extentions from meta-openembedded layers
- Fix vboxguestdrivers build on kernel 5.14+
- Let user specify target for vk-gl-cts
- Switch linux-yocto defaults to 5.14 kernel
- Use 5.14 as default kernel for odroid
- Allow shutdown/database flush of pseudo server at task exit helps builds using
  containers for build machines
- Fix clang SDK builds when using llvm runtime
- Fix openCV dnn with protobuf-3.18
- Assorted python module updates
- Recipe Updates
  - simpleiot - 0.0.33, go - 1.16.7, unclutter-xfixes - 1.6
  - uhubctl - 2.4.0, nlohmann-json - 3.10.2, monit - 5.29.0
  - libwebsockets - 4.2.2, cjson - 1.7.15, wireshark - 3.4.8
  - gsl - 2.7, xf86-video-nouveau - 1.0.17, ctags - 5.9.20210905
  - avro-c - 1.10.2, ntopng - 5.0, ndpi - 4.0, redis - 6.2.5
  - libjcat - 0.1.8, libeigen - 3.4.0, libbytesize - 2.6, dash - 0.5.11.5
  - crash - 7.3.0, spdlog - 1.9.2, fmt - 8.0.1, msgpack-c - 4.0.0
  - poppler - 21.09.0, poppler-data - 0.4.11, lockfile-progs - 0.1.19
  - libqmi - 1.30.2, dfu-util - 0.11, cppzmq - 4.8.0, mosquitto - 2.0.12
  - fuse3 - 3.10.5, lttng - 2.13.0, linux-yocto/5.10 - 5.10.63
  - linux-yocto/5.13 - 5.13.15, libxmlb - 0.3.2, dnf-plugin-tui - 1.3
  - zchunk - 1.1.16, xterm - 368, unbound - 1.13.2, dnsmasq - 2.86
  - postgresql - 13.4, libbpf - 0.5.0, ndisc6 - 1.0.5
  - clang - 13.0.0-rc3, linux-raspberrypi - 5.10.63, libgcrypt - 1.9.4
  - span-lite - 0.10.1, protobuf - 3.18.0, fio - 3.28, apache2 - 2.4.49
  - nghttp2 - 1.45.1, samba - 4.14.7, gd - 2.3.3, poco - 1.11.0
  - cppzmq - 4.8.1, byacc - 20210808, systemtap - 4.5-latest
  - libc-headers - 5.14, valijson - 0.6, sassc - 3.6.2, sanlock - 3.8.4
  - libsass - 3.6.5, snort - 2.9.18.1, smcroute - 2.5.3
  - unionfs-fuse - 2.2, libqb - 2.0.3
- New recipes
  - python3-pytest-subtests, python3-kivy, pahole, smarty
  - libjs-jquery-icheck, chipsec
- Removed recipes
  - assimp

## [2021.08] - 2021-09-02

- Update to bitbake 1.51.1
- Remove meta-rust layer as rust is in Core now
- Switch to using new override syntax
- Add read-only mode to prserver
- Require python 3.6.0 mininum for bitbake
- Add yocto 3.4 ( honister ) to compatible releases
- Move architecture tune files to arch specific directories
- Upgrade clang to 13.x release
- Make shared library builds of grpc optional
- Drop all custom patches from c-ares and update to 1.17.2
- Delete bootchart recipe
- Link mpich with static libgcc
- Use GNUInstallDirs in cereal and boost-url
- Rename takao-fonts to match other ttf font recipe naming conventions
- Remove unneeded dependency on takao-fonts in uim
- Add flags to enable adbd services in android-tools
- Add selinux as packageconfig knob in networkmanager and augeas
- Add ptest support for jemalloc
- Move opus-tools to meta-multimedia and upgrade to 0.2
- Update SRC_URI for bigbuckbunny-1080p
- Add missing runtime dependencies for mycroft
- Fix image_types_sparse corruption
- Fix fvwm interpreter runtime paths in python/perl script during build
- Drop uclibc remnants from recipes e.g. lua
- Disable building apitrace/libhugetlbfs with glibc 2.34, need porting
- Fix evtest output timestamps
- Fix multiple recipes to build with glibc 2.34 e.g. ntp, autofs, fuse etc.
- Fix qtwebengine build with glibc 2.34
- Add compatibility for non-systemd builds of pi-bluetooth
- Remove connection caching in PR Service
- add tune support for all Arm Cortex-M processors
- Fix SDK relocation symlink
- Use different keys to sign kernel-fitimage and configuration
- Package extlinux.conf separately in u-boot
- Enable RISCV32 for baremetal-helloworld
- Fix reproducibility issues with LTO
- cve-check update link to NVD website for CVE details
- Use BFD linker in systemd-boot ( gold segfaults )
- Upgrade glibc to 2.34 and fix metadata and recipes to build with it
- More granular packaging for gpsd docs
- Extend libkcapi to build natively as well
- Use vc4-kms-v3d device-tree on rpi4 machines to boot into graphics
- Drop target flex/bison from build dependencies in binutils
- Fix pseudo to work with glibc 2.34 systems
- Move odroid kernel to use linux-yocto 5.13
- Fix metacity for out of tree builds
- Migrate odroid-c4 to mainline kernel
- Re-enable apitrace recipe for glibc >= 2.34
- Update BSD licenses to be specific in recipes e.g. BSD -> BSD-3-Clause
- Add RDP packageconfig to weston
- Stop using ext2simg in image_types_sparse
- Stop using "virtual/" in RPROVIDES and RDEPENDS
- Assorted list of python module version updates
- Recipe Upgrades
  - mariadb - 10.6.4, libencode-perl - 3.12, sedutil - 1.15.1.01
  - opensc - 0.22.0, live555 - 20210809, libqmi - 1.30.0, vsftpd - 3.0.5
  - ctags - 5.9.20210815.0, netplan - 0.103, icewm - 2.7.0, udisks2 - 2.9.3
  - networkmanager - 1.32.10, network-manager-applet - 1.24.0
  - fltk - 1.3.7, gpsd - 3.23, fetchmail - 6.4.21, catch2 - 2.13.7
  - audit - 3.0.5, iwd - 1.16, vorbis-tools - 1.4.2, thrift - 0.14.2
  - xwd - 1.0.8, valijson - 0.5, poppler - 21.08.0, monit - 5.28.1
  - libqmi - 1.28.8, libblockdev - 2.26, apache - 2.4.48, mongodb - 4.4.7
  - raspberrypi-tools, raspberrypi-firmware, userland
  - linux-raspberrypi - 5.10.59, rust - 1.54.0, rng-tools - 6.14
  - re2c - 2.2, enchant - 2.3.1, diffoscope - 181, boost - 1.77.0
  - webkitgtk - 2.32.3, libwebp - 1.2.1, wireless-regdb - 2021.07.14
  - linux-firmware - 20210818, xserver-xorg - 1.20.13, libxft - 2.3.4
  - libxfont2 - 2.0.5, libinput - 1.18.1, mesa - 21.2.1, pango - 1.48.9
  - libepoxy - 1.5.9, libjpeg-turbo - 2.1.1, libgudev - 237, epiphany - 40,3
  - sudo - 1.9.7p2, stress-ng - 0.13.00, libidn2 - 2.3.2, acpica - 20210730
  - squashfs-tools - 4.5, pkgconf - 1.8.0, patchelf - 0.13, mtools - 4.0.35
  - log4cplus - 2.0.7, libedit - 20210714-3.1, help2man - 1.48.4
  - e2fsprogs - 1.46.4, linux-yocto - v5.13.12, linux-yocto/5.10 - v5.10.60
  - libconvert-asn1-perl - 0.31, ell - 0.43, strace - 5.13, cmake - 3.21.1
  - util-linux - 2.37.1, iputils - 20210722, shadow - 4.9, bind - 9.16.19
  - i2c-tools - 4.3, gcc - 11.2, curl - 7.78.0, libio-socket-ssl-perl - 2.072
  - linuxptp - 3.1.1, harfbuzz - 2.9.0, bind - 9.16.20, json-glib - 1.6.4
  - gi-docgen - 2021.7, libnsl2 - 2.0.0, vala - 0.52.5, openssh - 8.7p1
  - git - 2.33.0, ccache - 4.4, util-linux - 2.37.2, glib-2.0 - 2.68.4
  - gnu-efi - 3.0.14, openssl - 1.1.1l, bluez - 5.61, libbpf - 0.4.0
  - xmlsec1 - 1.2.32, sedutil - 1.20.0, live555 - 20210824, iwd - 1.17
  - gensio - 2.2.9, doxygen - 1.9.2, can-utils - 2021.08.0
  - xfsprogs - 5.13.0, busybox - 1.34.0, rdma-core - 36.0
  - xf86-input-tslib - 1.1.1, pipewire - 0.3.34, nftables - 1.0.0
  - uninative - 3.4
- New recipes
  - bmon, libconfuse, ttf-ipa, jemalloc, python3-pkcs11
  - python3-cached-property, bluealsa
- Removed recipes
  - libnss-nisplus

## [2021.07] - 2021-07-30

- Check for wayland distro feature before enabling egl in qtwayland
- Introduce armv8r64 compiler flags in arch-armv8r64
- Fix openssh key generation
- Fix pulseaudio build on non-neon ARM CPUs
- Add error diagnostics for generating multiconfig eSDKs
- Upgrde python3 to 3.9.6
- Fix race condition in building bash
- Fix race in sstate/staging directory creation
- Fix multilib enabled clang builds
- Use GNUInstallDirs in portaudio-v19 to fix ppc64 builds
- Disable JIT in sysdig for ppc64
- Fix vboxguestdrivers build with kernel 5.13
- Fix samba dependency on pidl
- Fix bats when multilib is enabled
- Fix testsuites for util-linux
- Allow controlling zoneinfo binary format in tzdata
- Fix test races in multiprocesslauch and dwarfsrcfiles
- Add ARC support to dhcpcd
- Assorted python package/recipe version upgrades
- Run git fetcher garbage collector in foreground to avoid race with tar
- Update u-boot to 2021.07 in meta-arm
- Fix checksums in ARM toolchain recipes
- Fix native recipes to use libcxx+compiler-rt runtime when using clang
- Assorted recipe updates in meta-perl and meta-python
- Fix sysbench memory test
- Fix ltrace build on mips with kernel 5.13+
- Fix systemd service start failure
- Use qemu to run cross-compiled binaries during build
- Fix gimp build race and qemu segfaults by disabling pango on native builds
- Update raspberrypi firmware to 20210527
- Ramp up tcl recipe and fix several build time issues e.g. races
- Do not exclude pseudo from sstate and update to latest
- Update update-rc.d to get support for non-bash shells
- Disable chfn-chsh on non-target builds in util-linux
- Drop pulseaudio-conf
- Add workaround to fix hang on boost-build-native
- Fix build failures in glibc-testsuite
- Drop adding RRECOMMENDS for license packages
- Upgrade and port libseccomp for RISCV32
- Fix install race in python3
- Fix signature of close_range() in util-linux
- Add support for s3:// scheme in SOURCE_MIRROR_URL
- Support mounting swap via labels in busybox
- Fix early parsing errors preventing zombie bitbake
- Build native versions of libcxx and compiler-rt
- Fix build issues with freedom-u540 BSP support
- Add systemd unit for netperf
- Add convert-overrides.py script for new overrride syntax conversion
- Include pzstd in zstd build
- Add MAINTAINERS.md file
- Fix glew Makefile race
- Set UBOOT_MACHINE for mips/mips64 qemu in u-boot_2021.07 recipe
- Fix Fix v3d & vc4 dmabuf import in mesa
- Recipe Upgrades
  - python3-importlib-metadata - 4.6.0, libffi - 3.4.2
  - xf86-input-libinput - 1.1.0, stress-ng - 0.12.11, libglu - 9.0.2
  - gpgme - 1.16.0, cmake - 3.20.5, intel-mediasdk - 21.2.3, gmmlib - 21.2.1
  - libva-intel - 2.12.0, babl - 0.1.88, dlt-daemon - 2.18.7
  - ctags - 5.9.20210627.0, can-utils - 2021.06.0, suitesparse - 5.10.1
  - redis - 6.2.4, mpd - 0.22.9, pango - 1.48.7, mesa - 21.1.4
  - libdrm - 2.4.107, texinfo - 6.8, rt-tests - 2.1, man-pages - 5.12
  - linux-yocto - 5.13.4, linux-libc-headers - 5.13, linux-yocto/5.4 - v5.4.134
  - linux-yocto/5.10 - v5.10.52, logcheck - 1.3.23, strongswan - 5.9.3
  - xscreensaver - 6.01, opencl-clhpp - 2.0.15, firewalld - 0.9.4
  - audit - 3.0.2, fftw - 3.3.9, keepalived - 2.2.2, poppler - 21.07.0
  - libgusb - 0.3.7, ristretto - 0.11.0, networkmanager - 1.32.2, cmark - 0.30.0
  - pipewire - 0-3.31, blueman - 2.2.1, mariadb - 10.5.11,
  - linux-ti-mainline - 5.13, at-spi2-core - 2.40.3, vulkan - 1.2.182
  - gnome-desktop-testing - 2021.1, xwayland - 21.1.2, webkitgtk - 2.32.2
  - stress-ng - 0.12.12, ruby - 3.0.2, mtools - 4.0.32, mpg123 - 1.28.2
  - libgit2 - 1.1.1, iproute2 - 5.13.0, harfbuzz - 2.8.2, gtk+3 - 3.24.30
  - ethtool - 5.13, createrepo-c - 0.17.4, bluez5 - 5.60, libmodulemd - 2.13.0
  - xserver-xorg - 1.20.12, llvm - 12.0.1, cups - 2.3.3op2, mesa - 21.1.5
  - btrfs-tools - 5.13, onevpl-intel-gpu - 21.3.0, qt5-creator - 4.15.2
  - libencode-perl - 3.11, libdbd-sqlite-perl - 1.68, libcurses-perl - 1.38
  - vboxguestdrivers - 6.1.24, libmbim - 1.26.0, gensio - 2.2.8, php - 7.4.21
  - networkmanager - 1.32.4, bats - 1.4.1, libtest-warnings-perl - 0.031
  - live555 - 20210720, postfix - 3.6.2, wireshark - 3.4.7, nghttp2 - 1.44.0
  - libtalloc - 2.3.3, libnet-dns-perl - 1.32, ctags - 5.9.20210718.0
  - cmark - 0.30.1, gnome-desktop3 - 3.38.8, gnome-backgrounds - 3.38.0
  - evince - 40.4, fluidsynth - 2.2.2, jack - 1.19.19, mtd-utils - 2.1.3
  - cmake - 3.21.0, libuv - 1.42.0, systemd - 249.1, llvm - 12.0.1
  - binutils - 2.37,
- New Recipes
  - ospray, openvkl, ispc, libyang, oidn, mbw, lmdb

## [2021.06] - 2021-06-30

- Update beagleV quickstart documentation
- Switch libuncontext to use meson
- Add support for erofs filesystems
- Fix mongodb, mariadb, vk-gl-cts, ovmf to build on musl/clang combination
- Fix dhcp-relay to build for musl
- Fix dovecot, heaptrack
- Fix libgpiod ptests
- Various packages fixed for set but unused clang warning
- Remove clutter, Cogl, and mx and its use from Core recipes
- Fix 96-boards tool to resize disks with GPT
- Use linux-starfive-dev kernel for beagleV
- Use u-boot device tree for OpenSBI fix SD card boot freeze on beagleV
- Use GPT again for beagleV wic image
- Fix wrong type for mutex in boost
- Upgrade clang to trunk/13.0 release
- Add recipes for native libcxx and compiler-rt
- Switch default compiler to clang and c/c++ runtime to llvm
- Do not force libgcc libunwind in rv32 and rv64 when using clang
- Add WM8960 soundcard support to RPI
- Remove deprecated linux-4-17 option from dbus-broker
- Fix klibc build with clang/compiler-rt
- Fix ffmpeg build on riscv32
- Add ppc64 SDK machine
- Re-add armv4 architecture support
- Add zsync conversions to image_types
- Package sysext in systemd-extra-utils
- Cleanup odroid-hardkernel recipes
- Fix overrides for IMAGE_FSTYPES in initramfs-debug-image generation
- Fix kernel do_sizecheck compare function
- Use 4 cores for qemuriscv32/qemuriscv64 emualation
- Move glibc ldso provider from musl to gcompat
- Backport fixes for ARC GCC
- Use Apache-2.0 implementation for `__stack_chk_fail`
- Fix libjpeg-turbo build on neon-less ARM
- Fix mariadb, mongodb, flashrom builds when using clang/musl
- Add rock64 machine in meta-rockchip
- Make rpi-cmdline machine specific
- Add ARC support to GDB
- Enable debuginfod on cross GDB
- Fix pkg-config for cross-canadian builds
- Fix rocksdb on riscv32, mips, and armv6+
- Make granular packageconfigs for czmq
- Add native build for net-snmp
- Add missing dbus dependency
- Fix QTbase for rk3399 wayland and eglfs builds
- Add second qmp port to qemurunner
- Enable multilib for do_populate_sdk
- Improve ARC support in toolchain components
- Fix Glibc Aarch64 MTE support
- Enhance devtool to rebase override-only patches as well
- Fix libpfm4 on aarch64
- Fix mpich and libc-bench to respect ldflags
- Add RISC-V support to ldconfig-native
- Fix SRC_URI for cantarell-fonts and libgudev
- Fix errors about read-only sstate mirrors
- Fix ntpdate to wait for subprocesses
- Recipe Upgrades
  - Curl - 7.77.0, kmod - 29, linux-firmware - 20210511, libxcrypt - 4.4.22
  - iproute2 - 5.12.0, libepoxy - 1.5.8, libpcre2 - 10.37
  - xorgproto - 2021.4.99.1, embedTLS - 2.26.0, poppler - 21.06.1
  - grpc - 1.38.0, libstemmer - 2.1.0, mpich - 3.4.2, gupnp - 1.2.6
  - thunar - 4.16.8, icewm - 2.3.4, dbus-broker - 29, nftables - 0.9.9
  - libx11 - 1.7.1, linux-intel-dev - 5.12.0, python3-setuptools - 57.0.0
  - linux-yocto/5.4 - v5.4.125, linux-yocto/5.10 - v5.10.43
  - opensaf - 5.21.06, fio - 3.27, gensio - 2.2.7, glog - 0.5.0
  - linux-fslc-imx - v5.4.126, linux-fslc-lts - v5.10.44, linux-fslc - v5.12.11
  - u-boot-fslc - v2021.07-rc4, at-spi2-core - 2.40.2
  - intel-microcode - 20210608, iozone3 - 492, pipewire - 0.3.30
  - modemmanager - 1.16.6, yelp - 40.2, gvfs - 1.48.1, libsigc++-2.0 - 2.10.7
  - libmediaart-2.0 - 1.9.5, toybox - 0.8.5, protobuf - 3.17.3
  - abseil-cpp - 20210324.2, speedtest-cli - 2.1.3, rasdaemon - 0.6.7
  - p11-kit - 0.23.24, vala - 0.52.4, epiphany - 40.2, diffoscope - 177
  - opkg - 0.4.5, git - 2.32.0, dtc - 1.6.1, go - 1.16.5, less - 590
  - ethtool - 5.12, gnutls - 3.7.2, liburcu - 0.13.0, rocksdb - 6.20.3
  - c-ares - 1.17.1, nodejs - 14.17.1, libpfm4 - 4.11.0
  - nfs-utils - 2.5.4, createrepo-c - 0.17.3, enchant2 - 2.3.0
  - blktrace - 1.3.0, alsa - 1.2.5.1, libpcap - 1.10.1, util-linux - 2.37
  - libX11 - 1.7.2, mpg123 - 1.28.0, xorgproto - 2021.4.99.2, apt - 2.2.4
  - meson - 0.58.1, ell - 0.41, m4 - 1.4.19, nettle - 3.7.3, grub - 2.06
  - glib-2.0 - 2.68.3, erofs-utils - 1.3, gptfdisk - 1.0.8, connman - 1.40
  - libwpe - 1.10.1, sudo - 1.9.7p1, wpebackend-fdo - 1.10.0, rng-tools - 6.13
  - libnss-mdns - 0.15.1, libksba - 1.6.0, rsyslog - 8.2106.0, nano - 5.8
  - rsnapshot - 1.4.4, mg - 20210609, googletest - 1.11.0
  - fsverity-utils - 1.4, ctags - 5.9.20210613.0, mosquitto - 2.0.11
  - evince - 40.2, fuse3 - 3.10.4, libzip - 1.8.0, iwd - 1.15, satyr - 0.38
  - libconfig - 1.7.3, grpc - 1.38.1, fwts - 21.06.00, function2 - 4.2.0
  - ctags - 5.9.20210620.0, snort - 2.9.18, openvpn - 2.5.3, qwt-qt5 - 6.1.5
  - mesa - 21.1.3, libxcrypt - 4.4.23, libva - 2.12.0, libhandy - 1.2.3
  - libcap - 1.2.3, libcap - 2.51, vte - 0.64.2, sqlite3 - 3.36.0
  - mtools - 4.0.31, libxi - 1.7.99.2, libpcre - 8.45, libdnf - 0.63.1
  - dejagnu - 1.6.3, bluez5 - 5.59, bind - 9.16.18, dnf - 4.8.0
  - bash - 5.1.8, cmake - 3.20.4, monit - 5.28.0, sshfs-fuse - 3.7.2
  - libtinyxml2 - 9.0.0, iputils - 20210202, shaderc - 2021.1
  - glslang - 11.5.0, spirv-tools - 2021.2
  - Various python recipe version bumps
  - Various gnome recipe version bumps
- New recipes
  - qperf, evemu-tools, zsync-curl, gcompat, gatord

## [2021.05] - 2021-05-31

- Add RISCV based BeagleV as supported board
- Add support for linux-starfive-dev kernel
- Fix xwayland dependency for weston in meta-freescale
- Add progress handler for S3 copy
- Upgrade imx firmware to 8.10.1
- Fix recipes for building with -ffile-prefix-map
- Upgrade to GCC 11.1.0
- Upgrade GDB to 10.2
- Fix patchelf note section alignment issues in uninative
- Upgrade mesa to 21.0.3
- Improve reproducibility for libjpeg-turbo
- Enable -Wdate-time to detect use of DATE TIME macros
- Enable long options for enabled applets in busybox
- Improve ptests for libpam and bash and valgrind
- Switch clang to use Dwarf-5 by default like GCC 11
- use 0x80008000 as the UBOOT_ENTRYPOINT for mx6ul, mx6ull and mx6ulz
- Update linux-fslc-imx to v5.4.122 and linux-fslc-lts to v5.10.40
- Add linux-fslc 5.12.7
- Enable serial and usbhost machine features for NanoPi-M4
- Bump linux-ti-mainline to 5.12
- Fix reproducibility for busybox
- Update linux-yocto trains to v5.4.119 and v5.10.38
- Fix kernel configs for qemuriscv32 to support only 1GB physical mem
- Fix SVN fetcher's parsing revision of SVN repos with redirects
- Update external-arm-toolchains to latest
- Add src files to nativesdk rust
- Use bb.utils.rename() instead of os.rename() in scripts
- Bump minimum required bitbake version to 1.51
- gdk-pixbuf updated to 2.42.6, glib-2.0 to 2.68.1, strate to 5.12
- Upgrade webkitgtk to 2.32.0
- Fix qtwebengine to build with gcc11 and upgrade to use chromium-87
- arm/trusted-firmware-m is updated to 1.3.0
- Upgrade XFCE components - xfce4-panel, xfce4-clipman-plugin,
  xfce4-systemload-plugin
- Fix CVE checks in QEMU, openssh, logrotate, jquery
- Upgrade busybox to 1.33.1
- Fix recipes to build with new definitions of SIGSTKSZ in glibc trunk
- Fix trusted-firmware-a for rockchip using GCC11/Clang12
- Backport DWARF-5 support for gold linker
- Update btrfs-tools to 5.12, ffmpeg to 4.4 and epiphany to 40.1
- Enable RISCV64 port for baremetal sample application helloworld
- Enhance yoe-sdk-image to include tools to build kernel on-device
- Update go to 1.16.4
- Update meson to 0.58.0
- Upgrade python to 3.9.5
- use 4 cores in qemu guests
- Update some of gnome components to facilitate 0.40.x release series
- Update bluez and wifi firmwares for RPI to rpt8 and rpt11 respectively
- Upgrade qemu to 6.0.0
- Handle sstate manifest 'corruption' issue
- Remove mklibs feature and support from core
- Fix default gcc search paths for musl configs and relocatable SDK fix
- CVE fixes in several packages
- Add compiler-rt-sanitizers, clang based sanitizers
- Upgrade uninative to 3.2 (gcc11 support)
- Fix `__NR_fstatat` syscall name for riscv/musl
- Upgrade U-Boot to 2021.04
- Fix clang static analyzer viewer for missing python module
- Update arm trusted-firmare-a to version 2.5
- Update gcc11 to latest on upstream GCC 11 release branch
- Update glibc to 2.33.1
- Enable memory tagging in glibc on aarch64
- Update systemd to 248.3
- Allow using gold linker with gcc-cross-canadian in SDK
- Various recipe version upgrades

## [2021.04] - 2021-04-27

- Upgrade linux-ti-staging kernel to 5.4.106
- Add new IMX8 machine imx8mp-ddr4-evk imx8mp-lpddr4-evk
- Upgrade hardkernel linux and u-boot to latest
- Fix linux-hardkernel build with GCC 11
- Disable qtwebkit and capnproto for RISCV32
- Update nodejs to 12.21.0
- Various recipe version upgrades
- Fix sstate reuse regression while building clang-native
- Fix native/host configuration in gobject-introspection
- Upgrade git to 2.31.1
- Add PR service support in eSDK
- Swich ODROID-C4 to use cortex-a55 tunes
- Fix and cleanup ODROID-N2 support
- Do not mark recipes commercial when the depndencies are commercial but not the
  package itself
- Make bpftool reproducable
- Update clang to 12.0.0-RC5 and do not use LLD to build nativesdk-clang
- Introduce support for armv8-4a arch
- Update linux-intel to 5.10.25 and v5.4.102
- Fix gcc 11 patch for odroid-c4-hardkernel kernel
- Add updater support for 32bit pi4
- Disable using u-boot for RPI images
- Always format disk after partitioning, avoids directory corruption
- Re-organize images to re-use common pieces
- Remove dosfstools to favor busybox mkfs.vfat applet in initramfs image
- Remove meta-altera BSP layer
- Fix huge wifi delay on imx6qdl-variscite-som
- Update linux-raspberrypi to 5.10.31
- Fix mesa-gl build regression on RPI
- Cleanup duplicate bbappends in meta-rockchip
- Add a knob for OpenMP threads in bitbake configuration
- Fix creation and generate new perl-rdepends.txt
- Upgade ptest-runner to 2.4.1
- Update mesa to 21.0.1
- Adjust for swrast being dropped from DRI drivers in mesa
- Fix sbsa-acs with clang
- Upgade syslog-ng to 3.31.2 and fix debug build
- Bump python to 3.9.4
- Update ICU to 69.1
- Upgrade go to 1.16.3
- Fix sysvinit-inittab getty launch on virtual consoles
- Upgrade ell to 0.39
- Upgrade webkitgtk to 2.30.6, wpebackend-fdo to 1.8.2, epiphany to 3.38.3
- Upgrade valgrind to 3.17.0 and fix valgrind ptests for DWARF-5/GCC11
- Update GCC to 10.3.0
- Fix glibc-src package name
- Fix DEBUG_PREFIX_MAP for gcc-runtime/libstdc++
- glib-2.0 upgraded to 2.68.0
- External src now detects code changes in submodules
- Add support for 8DXLite EVK with DDR3
- Cleanup Xorg recipes and patches for FSL boards
- Update linux-fslc to v5.10.32 and linux-fslc-imx to v5.4.114
- Update nodejs to 14.x LTS release
- Move libmicrohttpd to OE-Core
- Update PHP to 7.4.16
- Update linux-yocto kernels to v5.4.112 and v5.10.30
- Fix openssl dependencies in ca-certificate
- Use openssl as defualt SSL/TLS implementation where possible
- Add standalone xwayland and use it in weston images
- Add debuginfod distro feature
- Add --fetchdir parameter to layerindex-fetch
- Upgrade LLVM to 12.0.0
- Update musl to latest
- Upgrade openssh 8.5p1 -> 8.6p1
- Add support for ARMv5/ARMv4 in rust
- Fix yocto-check-layer script to work on multi layer repositories
- Override package default opts (-O2) with distro default opts for unzip/lz4
- Cleanups build dir before running configure for packages using cmake
- Do not export custom CLANG_TIDY variable
- Clean up meta-openembedded repositories for Yocto compatibility
- Move libseccomp to Core layer and enable it by default in DISTRO_FEATURES
- Fix nativesdk-clang build
- Update FSL EULA to v22
- Adjust recipes which were moved to OE-core
- Enable LTO linker plugin with binutils nm/ar/ranlib
- Fix qtwebengine with GCC 11
- Update qt5-creator to 4.14.2 and fix build with Clang 12

## [2021.03] - 2021-03-26

- Add Tinkerboad support
- Add Azure Storage fetcher implementation
- Add qemuppc64 machine
- Add REQUIRED_VERSION to bitbake
- Add NanoPi-M4 machine in rockchip soc layer
- Update go to 1.16.2 and remove go-dep
- Let linunwind on musl use libucontext
- Move qemuriscv32 machine as core machine
- Fix SRCREV for linux-altera-lts-5.4
- Compile musl on riscv64 when using meta-clang
- Update clang to 12.0.0-RC2
- Add recipe for spirv-llvm-translator
- Add opencv_4.4.0.imx recipe
- Bump linux-boundary to 5.4 2.3.0
- Bump linux-fslc to v5.10.30 and linux-fslc-imx to v5.4.112
- Drop 4.19 linux-fslc-lts
- Upgrade linux-yocto to v5.10.25 and v5.4.107
- Update openSSL to 1.1.1k
- Fix libtool race running autoheader before autoconf
- Update linux-ti-mainline to v5.11
- Fix qtwebkit build with riscv64
- QTbase fixes for build with GCC 11
- Fix recipes in meta-openembedded to work with GCC 11
- Fix sdcard_image-rpi to work with latest dosfstools
- Add adafruit python3 modules for raspberrypi
- Fix rust compiler and libstd-rs to work on riscv64/riscv32
- Disable CPU ISA level requirement check in glibc
- Add PSEUDO_IGNORE_PATHS foor SDK and image types
- Fix musl and busybox for RISCV32
- Fix systemd-container recipe
- Update Clang to 12.0.0 RC3
- Prevent fetching git hook during do_configure for ceres-solver
- Fix meta-qt5 recipes to compile with GCC 11 and RISCV fixes
- Fix a regression in glibc w.r.t. \_SC_LEVEL1_ICACHE_LINESIZE
- Add QB_GRAPHICS option to runqemu tool
- Add options to turn --enable-poison-system-directories fatal in GCC
- Reduce linker memory usage while building webkitgtk when using BFD linker
- Assorted XFCE package upgrades
- Fix several recipes for ppc64le
- Add imx-boot-container class to provide boot container for iMX
- Drop gatesgarth from compatible releases for layers
- Fix webkitgtk/JSC stack size on musl, add option to compile for size
- Update vulkan packages to 1.2.170.0
- Detect code changes in submodules when using externalsrc
- Fix bitbake documentation
- Update openSSH to 8.5p1
- Update gstreamer to 1.18.4
- Fix CPU tune file for rpi0w
- Fix compiler-rt for armv6/rpi0w
- Update rust to 1.51.1
- Fix PEP8 double aggressive warnings and errors in python scripts
- Make space for using IMX_DEFAULT_BOOTLOADER in meta-freescale-3rdparty
  machines
- Fix xorg and weston to adopt to mesa 21.x changes
- Improve bitbake documentation, add information on REQUIRED_VERSION
- Version upgrades for several recipes

## [2021.02] - 2021-02-26

- Upgrade autotools to 2.71
- Disable sanitizer builds in compiler-rt
- linux-fslc updated to v5.10.18, linux-fslc-imx updated to v5.4.100
- Fix qtwayland for mx6 and mx7 machines
- Enable DRI swrast driver for NXP BSPs
- Weston updated to 9.0.0
- Update linux-intel-rt to v5.10.12 and linux-intel/5.10 to v5.10.14
- Do not pin gcc for odroid-c4-hardkernel
- Upgrade binutils to 2.36.1
- Upgrade glibc to 2.33
- Update clang and llvm to 11.1.0
- Update to go 1.16 release
- Update busybox to 1.33
- Update python3 to 3.9.2
- Fix recipes to work with autotools 2.71, binutils 2.36
- Add 5.10 recipe for linux-raspberrypi and make it default
- Add overlays for pi 400 and cm4
- Fix compile issues in LTP, linux-yocto-5.10 for RISCV32
- Upgrade rust to 1.49.0
- Upgrade linux-yocto to v5.10.16 and v5.4.98
- Upgrade glslang to 11.1.0 and fix shaderc
- Detect code changes in submodules while using externalsrc
- Upgrade cmake to 3.19.3
- Various recipe version upgrades
- Use bitbake 1.49.2 and add support for BB_DEFAULT_UMASK
- Fix riscv32 u-boot, tcf-agent, and rust builds
- Use rust 1.49.x
- Update linux-ti-staging and u-boot to latest
- Fix glibc for faccessat2 seccomp filters
- Fix security flags and compiler opt level
- Upgrade u-boot to 2021.01
- Fix pseudo to handle faccessat
- Add recipe for libclc
- Merge llvm-common into clang
- Update linux-altera-lts_5.4 to 5.4.84
- Drop support for GCC 9.2 arm toolchain
- Pseudo fixes for glibc 2.33
- Update go to 1.15.8
- Update musl to latest master
- Fix various recipes for deterministic builds
- Various recipe version upgrades
- Add missing 'or-later' GPL license mappings
- Fix glibc multilib headers
- Use uboot 2021 release on odroid machines
- Fix bitbake providers processing
- Fixes for powerpc64 architecture in Core
- Enable gdbserver for riscv architecture

## [2021.01] - 2021-01-25

- Make meta-python dependency optional for meta-raspberrypi
- Upgrade raspberrypi-firmware and linux-raspberrypi to 5.4.79
- Fix zsh support in envsetup
- Fix install conflicts between canutils and can-utils recipes
- Refactor cdrkit and extend to build native version
- Update linux-at91 to linux4sam-2020.10-rc5
- Bump egt to 1.1-rc
- Bump linux-fslc to v5.10.6 and linux-fslc-imx to v5.4.88
- Update u-boot-toradex to 2020.07
- Fix RB5 board support
- linux-raspberrypi use linux-yocto tooling
- Fix X11 and wayland image builds with userland graphics
- Use relative symlinks for anything pulled from PREMIRRORS in fetchers
- Sam-ba is upgraded to 3.3.1
- u-boot-at91 updated to linux4sam-2020.10
- Added firmware for BCM43456
- linux-ti-staging updated to 5.4.78
- Update linux yocto to v5.4.87 and v5.10.4
- Assorted package version updates and reprodubility improvements
- Make busyboxinit work as an alternative to sysvinit
- Use util-linux provided fsck/fdisk in Yoe updater/installer
- Update go to 1.15.6 and disable internal linker for native apps
- Switch pulseaudion to use meson build system
- Update rust to 1.47 and enable separate build directory when using cargo
- Update clang to 11.1.0-rc2
- Update to qemu 5.2.0
- Add linux-intel-rt recipe for 5.10 and switch it as default kernel
- Switch odroid machine defaults to use 5.10 kernel
- Drop odroid-c2 from u-boot-hardkernel
- Upgrade XFCE to 4.16.0
- Assorted recipe upgrades
- Drop several old algorithms in OpenSSL
- Add finer packaging of sudo/iproute2/procps/net-tools
- Upgrade binutils to 2.35.1
- Upgrade mesa to 20.3.2
- Fix meson to work in nativesdk environment
- Add LFS support in bitbake fetcher
- Update Freescale EULA to v17
- Add new board i.MX DXL EVK
- Add i.MX 6ULZ EVK board
- Update gstreamer to 1.18.3
- Update bash to 5.1
- Fix ccache usecases, disable for native recipes
- Add support for VHD/VHDX rootfs in runqemu
- Upgrade linux-raspberrypi to v5.4.83
- Upgrade musl to 1.2.2
- Upgrade timezone data to 2021a
- Upgrade mariadb to 10.5.8

## [3.3.0-beta] - 2020-11-24

- Updater support added for beaglebone, rpi4-64, rpi3, and sama5d27
- Add yoe-install-image for factory install
- Use kernel+initramfs always for non-qemu machines
- Fix LTO builds with clang
- Fix Perf on IMX platforms
- Update intel-microcode to 20201112
- mchp-wireless-firmware: bump to 15.4.1
- Clang updated to 11.0.1
- Fix Numpy runtime issue when build with clang
- Update ODROID-N2 to use u-boot 2020.10
- Fix touchscreen with linux-hardkernel on C4
- Many packages fixed to build for RISCV32
- Update linux-yocto to v5.4.75 v5.8.18
- Enable Qemu Usermode on RISCV32
- Update linux-altera to 5.4.64
- Update linux-fslc to v5.4.80
- Disable LTO for qtbase
- Various package version upgrades
- Update golang to 1.15.5
- Update linux-yocto to latest 5.4.78
- Fix world builds for RISCV-32

## [3.3.0-alpha] - 2020-11-11

- Add new UBOOT_CONFIG to support ATF on QSPI boot for altera SOCs
- Fix gstreamer1.0 builds on iMX SOCs
- Upgrade hardkernel uboot to lates 2015 release and kernel to 4.9.236
- Use DTB Overlay on Odroid-C4
- Fix QT builds with clang and on 32bit arches with 64bit time_t e.g. riscv32
- Fix Qtwebkit build with python 3.9
- Update linux-ti-staging to 5.4.74
- Update linux-fslc to v5.4.75
- Install vpu fw for mx8qm/mx8qxp based machines
- Fix gstreamer1.0-omx build with 1.18 gstreamer upgrade
- Add harknott (3.3) compatiblity to riscv layer
- Add swupdate support for odroid-c4
- Add Updater support for odroid-c4

## [3.2.0] - 2020-11-04

- Fix yoe-debug-image for riscv32
- Add sama7g5ek-emmc machine
- Fix using clang-tidy
- Misc Python updates
- Fix userland package

## [3.2.0-rc.1] - 2020-10-18

- Migrate documentation to use sphinx
- Handle backslash support in file:// URIs
- Switch arm-bsp to 5.4 based kernel
- Bump components for sama7g5ek-sd
- Create symlinks with cross compile tuples for clang
- Update FSL EULA to LA_OPT_NXP_Software_License v11 February 2020
- Fix asound.conf for cubox-i
- Update linux-ti-staging to 5.4.69
- Update linux-fslc-imx/linux-fslc to v5.4.111 and v5.10.29
- Update linux-altera to 5.7
- systemd upgraded v246.2 -> v246.6
- Fix perf on arm/musl
- mesa updated 20.1.6 -> 20.1.8
- Fix ptest-runner to detatch tty correctly
- Use modcacherw always for go modules
- Fix clang/musl SDK
- Improve cve-check to detect applied CVEs
- Add ESDK_MANIFEST_EXCLUDES for eSDK to filter conf/ dir
- Fix zephyr support for arm BSPs
- Update clang to 11.0.0-RC6
- Update intel-mediasdk to 20.3.0
- Update linux-intel to v5.4.68
- Start using yocto kernel tooling for linux-raspberrypi
- Update RPI firmware to 20190114-1+rpt8
- Update linux-raspberrypi to 5.4.69
- Enable LTP builds on riscv32/musl
- Support ARMv8.2a tunes
- Add faster 34Kf-64tlb Qemu machines
- Update linux-yocto v5.8.13/v5.4.69
- Add ttarget RISCV64/RISCV32 builds for clang
- Fix GCC11 patch for odroid-c4-hardkernel kernel
- Common cleanups for meta-odroid layer
- Use XFCE for desktop on X11 kiosk image

## [3.2.0-beta] - 2020-09-23

- Update go compiler to 1.15.2
- Improve error and cleanup handing in cooker
- Update linux-fslc to v5.4.66
- Various recipe version upgrades
- Remove help2man from early build depenencies
- Update linux-altera-lts 5.4.54 and u-boot-socfpga to 2020.04
- Various recipe version upgrades in meta-openembedded
- Update linux-intel to 5.4.59
- ARMv8 tune cleanups
- Add RISCV32 support for musl
- Documentation converted to sphinx
- python3-pyqt5 updated to 5.15.1
- QTWebengine bison 3.7 fix, and sanbox freeze fixed
- Fix mutter launch with vc4graphics on raspberrypi
- linux-yocto updated to v5.8.9, v5.4.65
- Add support for sama7g5ek-sd in meta-atmel
- Clang updated to 11.0.0 RC3
- Various Recipe upgrades

## [3.2.0-alpha] - 2020-09-05

- Dropped meta-webkit from default distro layers
- Update glibc to 2.32 and binutils 2.35 major versions
- Systemd upgaded to 246
- Musl upgraded to 1.2.1
- Go upgraded to 1.14.7
- Several packages fixed to work with -fno-common ( gcc10 defaults )
- RPI kernel defaults to 5.4 instead of 4.19
- Yocto 5.4 kernel upgraded to 5.4.57
- imx kernel update to 5.4.56
- Clang update to 11.0.0-rc2
- Clang SDKs are now relocatable
- Switch linux to 5.8 for kernel UAPI
- GCC updated to 10.2.0
- SWitch gcc to use -fno-common ( upstream default )
- Use upstream master branch for RISCV-32
- Fix RPI X11 builds with Userland graphics
- Update Vivante driver to 6.4.0.p2.0 based release
- Add 5.4 android common kernel for meta-arm
- Add tune files for cortexa73-cortexa35/ARMv8-2a
- Fix meta-openembedded test images e.g. meta-oe-ptest-image
- Use glibc master for RISCV32
- Move kea/dhcpcd from meta-openembedded to opemebedded-core
- Fix QT5 recipes with clang-11
- Move meta-yoe into yoedistro repo

[unreleased]: https://github.com/YoeDistro/yoe-distro/compare/2021.12...HEAD
[2021.12]: https://github.com/YoeDistro/yoe-distro/compare/2021.11...2021.12
[2021.11]: https://github.com/YoeDistro/yoe-distro/compare/2021.10...2021.11
[2021.10]: https://github.com/YoeDistro/yoe-distro/compare/2021.09...2021.10
[2021.09]: https://github.com/YoeDistro/yoe-distro/compare/2021.08...2021.09
[2021.08]: https://github.com/YoeDistro/yoe-distro/compare/2021.07...2021.08
[2021.07]: https://github.com/YoeDistro/yoe-distro/compare/2021.06...2021.07
[2021.06]: https://github.com/YoeDistro/yoe-distro/compare/2021.05...2021.06
[2021.05]: https://github.com/YoeDistro/yoe-distro/compare/2021.04...2021.05
[2021.04]: https://github.com/YoeDistro/yoe-distro/compare/2021.03...2021.04
[2021.03]: https://github.com/YoeDistro/yoe-distro/compare/2021.02...2021.03
[2021.02]: https://github.com/YoeDistro/yoe-distro/compare/2021.01...2021.02
[2021.01]: https://github.com/YoeDistro/yoe-distro/compare/3.3.0-beta...2021.01
[3.3.0-beta]:
  https://github.com/YoeDistro/yoe-distro/compare/3.3.0-alpha...3.3.0-beta
[3.3.0-alpha]:
  https://github.com/YoeDistro/yoe-distro/compare/3.2.0...3.3.0-alpha
[3.2.0]: https://github.com/YoeDistro/yoe-distro/compare/3.2.0-rc.1...3.2.0
[3.2.0-rc.1]:
  https://github.com/YoeDistro/yoe-distro/compare/3.2.0-beta...3.2.0-rc.1
[3.2.0-beta]:
  https://github.com/YoeDistro/yoe-distro/compare/3.2.0-alpha...3.2.0-beta
[3.2.0-alpha]: https://github.com/YoeDistro/yoe-distro/releases/tag/3.2.0-alpha
