# Cudy AP3000E Wall v1 (R95) OpenWrt port

This branch adds an OpenWrt image profile for the Cudy AP3000E Wall v1, board codename R95.

## Status

The image builds, installs, boots, initializes both Wi-Fi radios, preserves the vendor bootloader/recovery layout, and runs LuCI. Both Ethernet ports work bidirectionally.

The external Motorcomm YT8821 path (`eth0`) was fixed by deleting the inherited `mediatek,pnswap` property from `sgmiisys0`. The common MT7981 device tree enables both TX and RX polarity inversion, but the R95 vendor device tree has no polarity-swap property. With the inherited swap, carrier and TX worked while every RX counter remained zero. After a clean build, flash, and boot without the swap:

- `SGMSYS_QPHY_WRAP_CTRL` changed from `0x00000503` to `0x00000500`;
- `eth0` RX immediately advanced from zero;
- the AP answered 100/100 LAN pings with zero loss;
- the AP reached `1.1.1.1` with 5/5 replies;
- DNS resolution through `127.0.0.1` returned `openwrt.org`;
- `eth0` RX increased from 1,781 packets / 587,805 bytes to 1,822 packets / 594,328 bytes during the internet test.
- 64 MiB SSH streams completed in both directions over the repaired path.

The attached switch currently negotiates the copper side at 1 Gbps. A separate 2.5 GbE copper peer is still required for a throughput/2.5G-negotiation test; the SoC-to-PHY interface remains configured as 2500BASE-X.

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
- inherited `mediatek,pnswap` explicitly deleted on `sgmiisys0`

The PHY-node reset placement is required by OpenWrt's YT8821 MDIO address-0 collision workaround.

## Root cause and tests

The root cause is the inherited `mediatek,pnswap` property in the common MT7981 device tree. It sets both low polarity bits in `SGMSYS_QPHY_WRAP_CTRL`. The R95 stock device tree does not request a polarity swap.

The earlier live four-state polarity test was misleading because changing the live PCS register did not reproduce a clean reset/initialization boundary. A clean firmware boot with the property absent produced the decisive result: wrapper register `0x500`, immediate RX traffic, bidirectional LAN traffic, internet reachability, and working DNS.

The following alternatives were tested and did not restore receive traffic:

1. Generic Clause 45 probing versus exact YT8821 ID binding.
2. Reset on the MDIO bus versus reset on the PHY node.
3. GPIO39 assertion/deassertion and manual `eth0` down/up cycles.
4. `2500base-x` versus `sgmii` MAC/PHY mode.
5. Live writes of all four MediaTek PCS TX/RX polarity combinations.
6. YT8821 forced BX2500 versus automatic BX2500/SGMII mode.
7. YT8821 analog/tuning register values recovered from stock firmware 2.5.15.
8. The stock DT's `phy-handle` plus 2500 Mbps `fixed-link` topology.
9. The MediaTek downstream SGMII0 reset sequence.
10. A YT8821 SerDes-side loopback attempt.
11. Clearing the OpenWrt 6.18 `SGMII_TRXBUF_THR=0x3112` field live.
12. Setting downstream SGMII framing bit 0 at the 3.125 GBd line rate.
13. Writing the downstream PCS register `0x108 = 0x02283248`.
14. Setting `SGMII_REF_CK_SEL`.
15. Quiescing the internal PHY before cycling `eth0`.
16. Applying the complete stock 2.5.15 YT8821 tuning sequence and mode 5.

The image also contains OpenWrt's YT8821 MDIO address-0 collision workaround. Its requirements are satisfied by the exact PHY ID and GPIO39 reset on the PHY node.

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
