# pinephone-kernel

postmarketOS kernel for the **PinePhone (Allwinner A64)** — upstream pmOS kernel plus a
patch series that makes **monitor mode + frame injection work on the built-in Realtek
rtl8723cs Wi-Fi through BOTH configuration paths**: modern `nl80211` (`iw`) and legacy
WEXT (`iwconfig`). Verified on real hardware: `aireplay -9` reports
`Injection is working!` **30/30 (100%) on both entries**, while STA (managed) mode keeps
working without regressions.

## Why

The in-tree `rtl8723cs` staging driver (megi's tree) partially supports monitor mode,
but a frame injected through an `nl80211`-created monitor interface never leaves the
radio: the interface shows `NO-CARRIER`, aireplay gets 0/30. Only the legacy WEXT path
(`iwconfig mode monitor`) injected frames. This repo fixes that.

| Entry path | Before (pkgrel 9) | After (pkgrel 10, this series) |
|---|---|---|
| `iw set type monitor` (nl80211) | 0/30, NO-CARRIER | **30/30**, carrier=1, LOWER_UP |
| `iwconfig mode monitor` (WEXT) | 30/30 | 30/30 (no regression) |
| STA / managed | OK | OK (no regression) |

## Patches (0013–0017)

Applied on top of the upstream pmOS series 0001–0012. All target
`drivers/staging/rtl8723cs/` only — no mainline kernel code is touched.

| Patch | What it does | Status |
|---|---|---|
| [0013](patches/0013-staging-rtl8723cs-monitor-tx-injection.patch) | TX injection on nl80211-created monitor interface | device-tested |
| [0014](patches/0014-staging-rtl8723cs-fix-nl80211-monitor-iface-deadlock.patch) | Fix self-deadlock of `wiphy->mtx` when creating `mon0` via `iw phy add ... type monitor`: the driver called legacy `register_netdevice()` while the nl80211 path already holds the wiphy mutex → replaced with `cfg80211_register_netdevice()` / `cfg80211_unregister_netdevice()` | device-tested |
| [0015](patches/0015-staging-rtl8723cs-activate-monitor-rx-on-cfg80211-paths.patch) | Activate real monitor RX on cfg80211-created interfaces: run the same internal sequence as WEXT (PS-deny, `LeaveAllPowerSaveMode`, infrastructure-mode → `Ndis802_11Monitor`, opmode cmd, indicate-connect) and deliver monitor RX to the mon0 netdev instead of hardcoding `wlan0` | device-tested |
| [0016](patches/0016-staging-rtl8723cs-get-freq-reports-rf-channel-in-monitor.patch) | `rtw_wx_get_freq` reports the actual RF channel (`dvobj->oper_channel`) in monitor state instead of a stale value — fixes aireplay channel checks | device-tested |
| [0017](patches/0017-staging-rtl8723cs-nl80211-monitor-carrier.patch) | Enable `CONFIG_MONITOR_MODE_XMIT` in `include/drv_conf.h`: nl80211 monitor entry gets `rtw_indicate_connect()` → carrier on, same as WEXT. This is what makes `iw`-created monitor interfaces transmit | device-tested, **final: both entries 30/30** |

Known pre-existing (not a regression of this series): a `WARNING` in
`rtw_mlme_ext.c:12213` when leaving monitor mode — present before 0017 as well;
upstream-report candidate.

## Base / provenance

- pmaports **v26.06** (base commit `b72b169`), aports path
  `device/community/linux-postmarketos-allwinner`
- Kernel: **6.18.3** (`pkgver=6.18.3_git20260105`), source =
  [Arnavion/linux](https://github.com/Arnavion/linux) tag `orange-pi-6.18-20260105-0049`
  (megi's PinePhone tree + pmOS patches 0001–0012, which stay unchanged)
- This series ships as pmOS **pkgrel 10**; build stamp `#10-pprescue7`
- Verified build artifacts (reproducible via the recipe below):
  - apk `linux-postmarketos-allwinner-6.18.3_git20260105-r10.apk`
    sha256 `abce9bcab4be020fbdafc087b117cb74315db7adb4443fafcf992255f627f283`
  - `vmlinuz` sha256 `97980efe9d398b68e2da1b6895ef981b1ca5ffb01aa611fba84e3f0075f61ae3`
- The whole series was verified to apply cleanly (`patch -p1 --dry-run` + apply,
  step by step) on a pristine extraction of the source tarball.

## Repo layout

```
patches/    0013-0017 — the rtl8723cs monitor/injection series (patch -p1)
config/     working aarch64 kernel config (what pkgrel 10 was built with)
config/fragments/  optional kconfig fragments (Kali NetHunter, CARsenal CAN/SDR,
                   extra drivers, hardening) merged with scripts/kconfig/merge_config.sh
pmaports/   the working APKBUILD (pkgrel 10) — drop-in replacement for the
            pmOS v26.06 one
LICENSE     GPL-2.0 (same as the kernel)
```

## Build (pmOS way, 6 steps)

Tested inside an Alpine 3.24 container with pmbootstrap 3.12.1; a normal pmbootstrap
host works the same. The container recipe used for these builds:

```sh
# 1. Container (any alpine with pmbootstrap; the original: alpine 3.24 + pmbootstrap 3.12.1)
docker run -d --name forge -v "$PWD/forge":/work -v forge-pmhome:/home/build \
  pprescue-forge:v1 sleep infinity   # or: alpine:3.24 + apk add pmbootstrap
docker exec -it forge sh

# 2. pmaports v26.06
git clone -b v26.06 --depth 1 https://gitlab.postmarketos.org/postmarketOS/pmaports.git /work/pmaports

# 3. Overlay our series
cp patches/00{13,14,15,16,17}-*.patch /work/pmaports/device/community/linux-postmarketos-allwinner/
cp pmaports/APKBUILD   /work/pmaports/device/community/linux-postmarketos-allwinner/APKBUILD
cp config/config-postmarketos-allwinner.aarch64 \
   /work/pmaports/device/community/linux-postmarketos-allwinner/

# 4. (optional, NetHunter/CARsenal/SDR extras) merge fragments into the config:
#    see config/fragments/README.md (merge_config.sh inside the native chroot,
#    then make ARCH=arm64 olddefconfig with the clang toolchain — host gcc
#    resolution loses CONFIG_CFI=y / ARM64_BTI_KERNEL=y)

# 5. Build
pmbootstrap --aports /work/pmaports build linux-postmarketos-allwinner --arch aarch64

# 6. Verify: confirm patching in the build log ('patching file drivers/staging/rtl8723cs/...')
#    and the stamp in the produced vmlinuz:
#    strings vmlinuz | grep '10-pprescue7'
```

The `build()` in `pmaports/APKBUILD` pins `KBUILD_BUILD_VERSION/HOST/TIMESTAMP`
(the UTS stamp), so rebuilds stay byte-comparable against the official pmOS builder
(the payload matches ~99.7%, self-determinism within 29 bytes).

## Install on a PinePhone (postmarketOS)

```sh
scp linux-postmarketos-allwinner-6.18.3_git20260105-r10.apk user@172.16.42.1:/tmp/
ssh user@172.16.42.1
sudo cp /boot/vmlinuz /boot/vmlinuz.bak           # keep a rollback copy
sudo apk add --allow-untrusted /tmp/linux-postmarketos-allwinner-*.apk
sudo reboot
uname -v   # expect: #10-pprescue7
```

## Versioning

Kernel **№N = pkgrel N+3** (`№1→r4 … №7→r10`, upstream v26.06 base is r3), build stamp
`#(pkgrel)-pprescue(№)`. When rebasing onto a newer upstream release, the plan is to
jump to `pkgrel=1000+N` so our series never collides with upstream `rN` numbers.

## Related

- **svoboda-boot-pinephone-allwinner-a64** (private, ex-svarog-recovery-pinephone): the parent project — Linux-native recovery for the PinePhone,
  the build pipeline (docker forge), device test protocols and evidence logs. The
  kernels built from this series boot it.
- Upstream: [postmarketOS pmaports](https://gitlab.postmarketos.org/postmarketOS/pmaports),
  [megi's kernel tree](https://github.com/megous/linux),
  [Kali NetHunter](https://www.kali.org/docs/nethunter/) (config fragments).

## License

GPL-2.0 — same as the kernel these patches apply to.
