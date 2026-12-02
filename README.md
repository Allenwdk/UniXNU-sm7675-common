# UniXNU SM7675 support

Shared Qualcomm SM7675 (Cliffs) support for UniXNU: CPU topology, GICv3, UFS,
Adreno 732 (`0x43030b00`) resources, GMU operations, GPU SMMU integration,
remoteproc/SCM/QRTR services, and XNU patches.

`soc.toml` selects the shared GPU and platform stack; device repositories (such
as [UniXNU-uke](https://github.com/Allenwdk/UniXNU-uke), using
[Adreno735](https://github.com/Allenwdk/Adreno735) and
[NativeMetal](https://github.com/Allenwdk/NativeMetal) /
[AdrenoMetal](https://github.com/Allenwdk/AdrenoMetal)) supply board memory
layout, peripherals, firmware, OPP/power policy, and packaging.

Hardware descriptions derive from the `uke` `vendor_boot` device tree and the
Xiaomi kernel sources at revision `5712080a4b0c0b1a879e6d145c601c649ddaddfd`
of [Xiaomi_Kernel_OpenSource](https://github.com/MiCode/Xiaomi_Kernel_OpenSource).

Build through the [UniXNU CLI](https://unixnu.com/building).
Read the [device repository specification](https://unixnu.com/porting/device-repository),
[device-tree specification](https://unixnu.com/porting/device-tree),
and [component catalog](https://unixnu.com/reference/components).

## Contents

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC profile and component selection |
| `configs/` | Kernel configuration fragments |
| `dts/sm7675.dtsi` | Shared hardware resources |
| `patches/xnu/series` | Ordered SoC patches |
