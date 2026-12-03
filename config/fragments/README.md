# config-фрагменты форжа PinePhone (паттерн W11b / merge_config.sh)

База = pmOS-конфиг `pmaports/device/community/linux-postmarketos-allwinner/config-postmarketos-allwinner.aarch64`
(linux 6.18.3, aarch64). Фрагменты накладываются ПОСЛЕ базы — мердж через in-tree
`scripts/kconfig/merge_config.sh` (Yocto/KernelCI-паттерн, W11 §4.4).

## Фрагменты

| Файл | Содержание | Размер эффекта |
|---|---|---|
| `nethunter.fragment` | Kali NetHunter: USB-gadget-атаки (HID/serial/аудио/UVC), внешний monitor+injection WiFi (in-tree), BT-донглы, TTL/HL DPI-фиксы, NFS-сервер, hwsim | умеренный |
| `carsenal-sdr.fragment` | CARsenal: CAN-стек + все USB-CAN адаптеры; SDR/DVB (AirSpy/HackRF/RTL-SDR) | большой — включать по потребности |
| `drivers-extra.fragment` | rtw88 USB-семейство (8812AU и др. — in-tree с 6.13), NCM, USB-serial добор | умеренный |
| `linux-os.fragment` | Не-NetHunter перенос из begonia: pstore/ramoops, KPROBES, AppArmor, KEXEC_FILE, туннели (OVS/Geneve/GRE/FOU/XDP/VSOCKETS), BFQ+BBR | умеренный |

## Применение (в контейнере форжа, в корне ядерного дерева)

```sh
# 1. База
cp <путь>/config-postmarketos-allwinner.aarch64 .config
# 2. Мердж. ГРАБЛЯ (begonia kbuild-31): merge_config.sh пишет результат в
#    KCONFIG_CONFIG или .config CWD, НЕ в первый аргумент — указываем KCONFIG_CONFIG явно.
KCONFIG_CONFIG=.config scripts/kconfig/merge_config.sh -m .config \
    ../../configs/fragments/nethunter.fragment \
    ../../configs/fragments/linux-os.fragment
# 3. Дорезолвить и проверить
make ARCH=arm64 olddefconfig
# 4. ГЕЙТ: каждая строка фрагмента обязана попасть в итоговый .config
grep -E '^CONFIG_(USB_CONFIGFS_F_HID|ATH9K_HTC|IP_NF_TARGET_TTL|PSTORE_RAM)=' .config
```

Правила:
- Инлайн-комментарии после `CONFIG_X=y` запрещены (урок begonia kbuild: протекают в парсер) —
  во всех фрагментах этого каталога комментарии вынесены на отдельные строки; сохранять стиль.
- Набор фрагментов на таргет — переменная `_fragments` в APKBUILD (см. W11 §5), не правки конфига руками.
- `=y` только для USB-gadget-функций и родительских пунктов; остальное `=m` (pmOS доставляет модули apk).
- Символ, отсутствующий в Kconfig 6.18, merge_config только ПРЕДУПРЕЖДАЕТ — финальный grep обязателен.
- Родители прежде детей: если vendor-меню (WLAN_VENDOR_MEDIATEK, CAN, MEDIA_SDR_SUPPORT…) выключено,
  дочерний символ не резолвится — в фрагментах родительские строки уже проставлены.
- НЕ включать: MODVERSIONS, ZSWAP (swap на PP = zram), SELinux, AUTOFS4_FS (удалён), CPU_FREQ_GOV_INTERACTIVE
  (удалён), CRYPTO_*_ARM64_CE SHA/ChaCha-семейство (переведено в crypto-lib, символов в 6.18 нет).

Статусы и обоснование каждой группы — `~/pinephone-research/docs/ru/research/W12-begonia-to-pinephone-features-2026-12-01.md`.
Ядро этими фрагментами НЕ собиралось (задача W12 — только фрагменты+ресёрч).
