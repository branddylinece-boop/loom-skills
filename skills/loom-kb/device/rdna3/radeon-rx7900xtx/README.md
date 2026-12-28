# Radeon RX 7900 XTX (gfx1100, 24 GB)

Navi 31, 96 CUs, GDDR6 on a 384-bit bus: 960 GB/s peak, 123 TFLOP/s dense f16 WMMA. **All values are AMD spec, none measured**:
no DevLab runner is known for this device, so `runner.labels` is empty and no number of this device may appear on a card as measured.

- Family: `rdna3` (gfx11-generic): the programs are the base target's, byte-identical to the Strix Halo ones. This row adds no kernels.
- Pool: `memory_bytes` is a conservative estimate of 24,000,000,000 bytes. There is no dedicated XTX fit table yet.
  From the repository root, run `python3 .github/scripts/fit.py --device radeon-rx7900xtx --approx` for an offline estimate.
  By default it applies the XTX budget to package sizes from the R9700 fit table. These estimates do not validate serving on the XTX.
  See [Adding a device row](../../../../loom-fleet/reference/campaign.md#adding-a-device-row-no-new-kernels).
- Preset: `<first>-rx7900xtx` (`preset_suffix`), only created when a package needs serving settings that differ from the default.
- Roofline: `roofline.py --device radeon-rx7900xtx` (spec preset; replace the bandwidth with a measured value once a runner exists).

Data: `device.json`.
