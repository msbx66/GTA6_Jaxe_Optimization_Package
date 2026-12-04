# GTA6_Jaxe_Optimization_Package

================================================================================
  GTA VI (Xbox Series v1.0.2.1) - JAXE v2026.12.04.3 OPTIMIZATION PACKAGE
  Prepared by: https://www.youtube.com/@msbx66  |  Discord: musab66_yt
================================================================================

LICENSE AND CONTACT:
  This optimization package has been prepared by the
  https://www.youtube.com/@msbx66 channel. If anything happens while using it,
  or before sharing it, please ask, consult, and obtain permission.
  (For details: LICENSE_AND_CONTACT.txt)
  Discord: musab66_yt

This package is a tested, one-click, portable optimization package containing
no personal files or paths, designed for systems with RTX 20 / 30 / 40 / 50
series graphics cards and 16 GB+ RAM.

NOTE: This package DOES NOT CONTAIN copyrighted game files
(game_scarlett_master.exe, .rpf, etc.). You only need to select your own
game folder on the first launch.

--------------------------------------------------------------------------------
1. PACKAGE CONTENTS
--------------------------------------------------------------------------------
- Jaxe\
    * Jaxe v2026.12.04.3 (NVIDIA build: diagnostics, dlss, mimalloc)
    * Microsoft D3D12 Agility SDK 1.614.1 (D3D12Core.dll - SHA-256 verified)
    * NVIDIA DLSS + Streamline DLLs (no additional downloads required)
    * Signed AMD FidelityFX FSR 3 Frame Generation DLLs (2x FG for RTX 20/30)
    * 1,034 Ray-Tracing shader filter (scripts\rt_off_hashes.txt)
- data\7952987A\saves\ and Ozel_Save_Jason_Evi\
    * Save file that skips the introduction mission and starts directly from
      Jason's open-world house.
    * Comes PRE-INSTALLED in the "data\" folder within the package
      (no additional steps required).
- 1_BASLAT_RTX20_30_FSR3_16GB_RAM.cmd
    * Main launcher for RTX 2060 / 3060 / 3070 / 3080 and 16 GB RAM /
      6-core CPU systems.
    * DLSS + AMD FSR 3 2x Frame Gen + LOD=0.5 + 1,034 RT shader skips
      + 0 ms pipeline wait.
- 2_BASLAT_RTX40_50_DLSS_FG.cmd
    * DLSS Frame Gen 2x launcher for RTX 40 / 50 series and 32 GB+ RAM.
- 3_HIZLI_BASLAT_ON_DERLEMESIZ.cmd
    * For launching in 2 seconds after the initial shader compilation
      is complete (-NoPrecompile).
- VIvidia_Ayar_Ornegi\play_rtx3060_vividia_taslak.cmd
    * Settings template for users of RedLightDOWN/VIvidia, providing
      2+ hours of gameplay with zero crashes
      (the 6b82bc7d22016cb5 and 6832a9da15c2e584 VFX compute shaders,
       which cause 0x887A0006 crashes on RTX 3060, have been excluded).
- Ekstra_Araclar\TDR_10sn_Cokme_Onleyici.reg
    * Optional: Increases the Windows 2-second GPU timeout (0x887A0006)
      to 10 seconds.
      (You must restart your PC after double-clicking and confirming.)

--------------------------------------------------------------------------------
2. INSTALLATION AND LAUNCH (3 STEPS)
--------------------------------------------------------------------------------
STEP 1 (IMPORTANT - SSD!):
  Extract this folder to an INTERNAL SSD (NVMe or SATA SSD), if possible.
  Reading 25,000 small shader files from an external USB hard drive can
  cause momentary stuttering (drops) while driving.

STEP 2:
  - If you are using an RTX 20 / 30 series card (e.g. RTX 3060):
      Double-click "1_BASLAT_RTX20_30_FSR3_16GB_RAM.cmd".
  - If you are using an RTX 40 / 50 series card:
      Double-click "2_BASLAT_RTX40_50_DLSS_FG.cmd".

  In the window that opens on the first launch, select your GTA 6 folder
  containing "game_scarlett_master.exe" (it will be saved once in the
  "oyun_klasoru.txt" file).

STEP 3:
  On the first launch, the shader cache is compiled once, which takes
  a few minutes (do not close it; the game will launch automatically
  when finished).
  On subsequent launches, you can use "3_HIZLI_BASLAT_ON_DERLEMESIZ.cmd"
  to enter the game directly within seconds.

--------------------------------------------------------------------------------
3. KEYBOARD CONTROLS
--------------------------------------------------------------------------------
- Walking / Driving       : W A S D
- Running (Sprint)        : F (L3 - press or hold)
- Jump / A                : Enter
- B / Cancel              : Backspace
- X / Y                   : X / Y
- LB / RB                 : Q / E
- LT / RT (Aim/Fire - Brake/Accelerate): Z / C
- Menu / Map              : Esc / Tab
- Settings Menu           : F1
- FPS Panel               : F3 (hide / show)

--------------------------------------------------------------------------------
4. IMPORTANT WARNINGS (F1 MENU)
--------------------------------------------------------------------------------
- On RTX 20/30 cards, "FSR 3 FRAME GEN 2X (RTX 20/30)" in the F1 menu
  must remain ON. The "FRAME GEN" option above it is only for RTX 40/50.
- Leave the "CONSOLE" setting as "SERIES S" (Series X is much more demanding).
- On Series S, do not set "RENDER SCALE" to 0.333 / 0.5 (the game crashes
  while loading; the default 720p->1080p DLSS setting is the fastest
  and most stable option).
- If you have 16 GB RAM, closing heavy browser tabs while entering the game
  will significantly reduce momentary stuttering (micro-drops).
- NVIDIA Control Panel -> Manage 3D Settings -> It is recommended to set
  "Shader Cache Size" to "Unlimited".

Enjoy the game!
================================================================================
