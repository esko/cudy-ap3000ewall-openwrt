# Cudy AP3000E Wall v1 (R95) OpenWrt port

This branch adds an OpenWrt image profile for the Cudy AP3000E Wall v1, board codename R95.

## Status

The image builds, installs, boots, initializes both Wi-Fi radios, preserves the vendor bootloader/recovery layout, and runs LuCI. The internal MT7981 1 GbE PHY (`eth1`) works bidirectionally.

The external Motorcomm YT8821 2.5 GbE path (`eth0`) still has an unresolved receive-path defect:

- copper link negotiates successfully;
- `eth0` transmits and its TX counters increase;
- an attached managed switch receives those transmitted frames;
- switch-originated broadcast and ARP traffic does not reach the AP;
- `eth0` RX packet and byte counters remain exactly zero.

Do not present this branch as production-ready or upstream-ready until bidirectional `eth0` traffic is demonstrated.

## Hardware facts confirmed on Unit A

- SoC: MediaTek MT7981B
- NAND: ESMT F50L1G41LC, 128 MiB
- external PHY: Motorcomm YT8821 at MDIO address 1
- internal PHY: MT7981 gigabit PHY at MDIO address 0
- external PHY reset: GPIO39, active low
- external PHY interrupt: GPIO38, active low
- external port MAC: `bdinfo` base address + 1
- internal port MAC: `bdinfo` base address
- both MT7915 radios initialize from the declared factory calibration cell

## Current source design

Relevant files:

- `target/linux/mediatek/dts/mt7981b-cudy-ap3000ewall-v1.dts`
- `target/linux/mediatek/image/filogic.mk`
- `target/linux/mediatek/base-files/etc/board.d/02_network`
- `target/linux/mediatek/base-files/lib/upgrade/platform.sh`

The DTS currently uses:

- `gmac0` with `phy-mode = "2500base-x"`
- an exact `ethernet-phy-id4f51.ea19` YT8821 node
- GPIO39 reset on the PHY node with 100 ms assertion/deassertion delays
- GPIO38 interrupt on the PHY node

The PHY-node reset placement is required by OpenWrt's YT8821 MDIO address-0 collision workaround.

## Tests already performed

The following did **not** restore receive traffic:

1. Generic Clause 45 probing versus exact YT8821 ID binding.
2. Reset on the MDIO bus versus reset on the PHY node.
3. GPIO39 assertion/deassertion and manual `eth0` down/up cycles.
4. `2500base-x` versus `sgmii` MAC/PHY mode.
5. All four MediaTek PCS TX/RX polarity combinations.
6. Removing the upstream `mediatek,pnswap` setting.
7. YT8821 forced BX2500 versus automatic BX2500/SGMII mode.
8. YT8821 analog/tuning register values recovered from stock firmware 2.5.15.
9. The stock DT's `phy-handle` plus 2500 Mbps `fixed-link` topology.
10. The MediaTek downstream SGMII0 reset sequence.
11. A YT8821 SerDes-side loopback attempt; the MAC RX counter still remained zero.

These results make DHCP, VLAN, bridge setup, MAC assignment, userspace configuration, copper autonegotiation, and the basic YT8821 reset workaround unlikely root causes.

## Current investigation boundary

The first unverified stage is the MT7981 receive path:

```text
YT8821 SerDes -> SGMII0 analog/PCS -> GMAC0 -> GDM1/PSE -> QDMA/PDMA -> eth0
```

MediaTek downstream diagnostics define:

```c
#define MTK_SGMII_FALSE_CARRIER_CNT(x) (0x10060028 + ((x) * 0x10000))
```

The SGMII0 false-carrier counter remained zero while traffic was sent toward the AP, and the Linux `eth0` RX counter also remained zero. Further work should localize the failure with PCS symbol/error counters and GMAC/GDMA ingress counters before changing more DTS properties.

Useful upstream files:

- `drivers/net/pcs/pcs-mtk-lynxi.c`
- `drivers/net/ethernet/mediatek/mtk_eth_soc.c`
- `drivers/net/ethernet/mediatek/mtk_eth_path.c`
- `drivers/net/ethernet/mediatek/mtk_eth_soc.h`
- `drivers/net/phy/motorcomm.c`

Useful downstream reference:

- MediaTek `mtk-openwrt-feeds`, `mtk_eth_dbg.c` and `mtk_eth_dbg.h`
- `MTK_SGMII_FALSE_CARRIER_CNT(0)` at physical address `0x10060028`
- GDM1/GDM2 debug and FSM registers in the Frame Engine register block

## Build

Use the existing OpenWrt build process. The tested profile is:

```text
cudy_ap3000ewall-v1
```

Expected sysupgrade artifact:

```text
bin/targets/mediatek/filogic/openwrt-mediatek-filogic-cudy_ap3000ewall-v1-squashfs-sysupgrade.bin
```

## Safety

The repository intentionally excludes:

- private signing keys;
- stock and generated firmware images;
- device backups and configuration archives;
- extracted proprietary root filesystems and kernels;
- credentials and device-specific secrets;
- build directories and downloaded toolchains.
