# android_kernel_xiaomi_sm8350-devicetrees

Xiaomi Mi 11i (haydn) board devicetrees on top of
`android_kernel_qcom_sm8350-devicetrees`: this branch contains the Qcom branch's
history and tree, plus the Xiaomi additions below.

- `qcom/haydn-sm8350-overlay.dts` – the device overlay (built as `haydn-sm8350-overlay.dtbo`)
- `qcom/haydn-sm8350.dtsi`, `haydn-pinctrl.dtsi`, `haydn-audio-overlay.dtsi`
- `qcom/xiaomi-sm8350-common.dtsi` – Xiaomi board settings shared by sm8350 devices
- `qcom/display/` – Xiaomi DSI panels and their node overrides
- `qcom/camera/haydn-sm8350-camera-sensor.dtsi` – Mi 11i camera sensors
- `qcom/Makefile.xiaomi` – dtbo rules, included by `qcom/Makefile`

## Supported base

- Kernel: android12-5.10 GKI 5.10.272, KMI generation 9
- CLO tag: LA.UM.9.14.r1-26700-LAHAINA.QSSI16.0

## Consumption

Mount the repo as `arch/arm64/boot/dts/vendor` (symlink or kernel_dtstree) and
build with `CONFIG_ARCH_LAHAINA` and `CONFIG_BUILD_ARM64_DT_OVERLAY`. The overlay
targets `lahaina.dtb`, `lahaina-v2.dtb` and `lahaina-v2.1.dtb`.

See `android_kernel_qcom_sm8350-devicetrees` for the generic Lahaina base (bindings,
dt-bindings headers, the shared kernel header replacement note).
