# TencentOS Tiny: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V1.2** | CH32L103EVT.ZIP | openwch/ch32l103 `264ec45` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32v10x | **V2.1** | CH32V103EVT.ZIP | openwch/ch32v103 `0071c38` | `TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32v20x | **V2.2** | CH32V20xEVT.ZIP | openwch/ch32v20x `6209b6e` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32v4x7 | **V1.3** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `3229683` | `CPU/OS/TencentOS/TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32x035 | **V1.7** | CH32X035EVT.ZIP | openwch/ch32x035 `62c1e62` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 0 |
| ch32x3x5 | **V1.1** | CH32X315EVT.ZIP | openwch/ch32x315 `1b288e0` | `CPU/OS/TencentOS/TencentOS_Tiny` | 83 | 2 |

## Our changes

* **ch32x3x5** `0001-Set-hw_pop_off-before-a-task-switch-hardware-stack.patch`: Set hw_pop_off before a task switch (hardware stack).
* **ch32x3x5** `0002-Run-SysTick-from-HCLK-not-the-core-clock.patch`: Run SysTick from HCLK, not the core clock.
