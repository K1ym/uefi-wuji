# uefi-wuji (Mu-Silicium fork for Lenovo Legion Y700 Gen 5 / Wuji)

Companion open-source UEFI firmware repository for the main UniXNU device repository:

- **Main device repo**: [K1ym/UniXNU-wuji](https://github.com/K1ym/UniXNU-wuji)
- **AI flashing & bring-up guide**: [docs/AI_FLASHING_GUIDE.md](https://github.com/K1ym/UniXNU-wuji/blob/ipados27/docs/AI_FLASHING_GUIDE.md)
- **Upstream base**: [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) (`30cadfb4`)

## Target Hardware

| Item | Value |
| --- | --- |
| Device | Lenovo Legion Y700 Gen 5 (Wuji, `TB324ZC`) |
| SoC | Qualcomm SM8850 (`qcom,canoe` v2) |
| FD Region | Base `0xC6900000`, Size `0x300000` (from stock `xbl_config`) |
| Boot Image | Header v4, gzip kernel + appended DTB |

## Important: Proprietary Binaries Are Excluded

Stock Qualcomm DXE binaries (`Binaries/wuji/`) are **intentionally not included** in this public repository.
Extract them from your own tablet's `xbl_config` / firmware backup and place them under `Binaries/wuji/` locally before building, following [`docs/AI_FLASHING_GUIDE.md`](https://github.com/K1ym/UniXNU-wuji/blob/ipados27/docs/AI_FLASHING_GUIDE.md).

## What Was Changed vs Upstream Mu-Silicium

- `Platforms/Lenovo/wujiPkg/` — Board DSC/DEC/FDF, `DXE.inc`, `APRIORI.inc`, `RAW.inc`, `ConfigurationMapLib`, `MemoryMapLib`
- `Resources/Configs/wuji.toml` — Boot shim and FD geometry
- `BootShim/BootShim.S`, `Silicon/Silicium/SiliciumPkg/Sec/` — Entry argument & cache maintenance adjustments for Wuji handoff
