# TencentOS Tiny: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V2.1** | CH32L103EVT.ZIP | openwch/ch32l103 `bcef80d` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32v10x | **V2.8** | CH32V103EVT.ZIP | openwch/ch32v103 `2c29cbd` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32v20x | **V2.5** | CH32V20xEVT.ZIP | openwch/ch32v20x `284c257` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32v4x7 | **V1.5** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `136144c` | `CPU/OS/TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32x035 | **V2.2** | CH32X035EVT.ZIP | openwch/ch32x035 `63c94c3` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |
| ch32x3x5 | **V1.2** | CH32X315EVT.ZIP | openwch/ch32x315 `9870dc5` | `CPU/OS/TencentOS/TencentOS_Tiny` | 83 | 4 |
| ch643 | **V2.2** | CH643EVT.ZIP | openwch/ch643 `6460fed` | `TencentOS/TencentOS/TencentOS_Tiny` | 83 | 2 |

## Updates

| Series | From | To | Notes |
|---|---|---|---|
| ch32l10x | V1.2 | V2.1 |  |
| ch32v10x | V2.1 | V2.8 |  |
| ch32v20x | V2.2 | V2.5 |  |
| ch32v4x7 | V1.3 | V1.5 |  |
| ch32x035 | V1.7 | V2.2 |  |
| ch32x3x5 | V1.1 | V1.2 |  |
| ch643 | – | V2.2 | new |

## Our changes

* **ch32l10x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v10x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v20x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v30x** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32v4x7** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32x035** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32x3x5** `0001-Set-hw_pop_off-before-a-task-switch-hardware-stack.patch`: Set hw_pop_off before a task switch (hardware stack).
* **ch32x3x5** `0002-Run-SysTick-from-HCLK-not-the-core-clock.patch`: Run SysTick from HCLK, not the core clock.
* **ch32x3x5** `0003-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch643** `0001-Run-interrupt-handlers-on-the-interrupt-stack-withou.patch`: Run interrupt handlers on the interrupt stack without inline switches.
* **ch32l10x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v10x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v20x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v30x** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v4x7** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x035** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x3x5** `0004-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch643** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
