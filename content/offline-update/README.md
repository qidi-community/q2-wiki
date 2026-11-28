# Flashing Offline Update to Q2

>[!IMPORTANT]
> - There are two generations of firmwares: 3-numbered (`1.0.0`, `1.1.1`) and 4-numbered (`01.01.02.01` and later). 
> - When upgrading from 3-digit, you should first upgrade to [1.1.1](https://github.com/qidi-community/q2-wiki/releases/tag/V1.1.1), next upgrade to [01.01.02.01](https://github.com/qidi-community/q2-wiki/releases/tag/V01.01.02.01), next to what you want (ex, `01.01.03.04`).
> - Earliest stock firmware is `1.0.0`. It can be recovered with [Recovery](../stock-firmware-flash/).
> - Qidi Box is upgraded during firmware upgrade. Keep it connected and powered on.

- Format USB drive as `FAT32`. You should use <32 GB USB Flash drive: Windows does not let you format larger USB drives as `FAT32`.
- Create `QD_Update` folder on root of flash drive
- If your current firmware is 3-digit, you should extract all files to `QD_Update` folder, so you should have contents like this:
  - X:\QD_Update\QD_Q2_SOC_V1.1.1_20260109_Release
  - X:\QD_Update\QD_Q2_THR
  - X:\QD_Update\QD_Q2_MCU
  - etc.
- If your current firmware is 4-digit, you should NOT extract files, and place .zip to `QD_Update`, so you should have contents like this:
  - X:\QD_Update\QD_Q2_01.01.03.04_20261123_Release.zip
