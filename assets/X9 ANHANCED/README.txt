X9 XAUUSD DZ TRADER v1.02 — Dual Theme Assets
==============================================
Themes: 02 Neumorphic Tactile | 08 Hybrid Neon Neumorphic

INSTALL
-------
Copy this whole "X9 ANHANCED" folder to:
  C:\Users\DZTrader\AppData\Roaming\MetaQuotes\Terminal\50CA3DFB510CC5A8F28B48D1BF2A5702\MQL4\Images\X9 ANHANCED

Result on your PC:
  ...\Images\X9 ANHANCED\theme02\*.bmp   (102 files)
  ...\Images\X9 ANHANCED\theme08\*.bmp   (102 files)

EA SETTINGS
-----------
InpSkinFolder = C:\Users\DZTrader\...\MQL4\Images\X9 ANHANCED  (already default)
InpTheme      = 1  (1 = Hybrid Neon 08, 0 = Neumorphic 02)
InpUseImageSkin = true

THEME SWITCH
------------
Bottom bar button "THEME 02 / THEME 08" toggles instantly (wipes + re-renders all panels).
Or change InpTheme and re-attach the EA.

CONTENTS PER THEME
------------------
- icon_*.bmp (16)        : sliced icons (close, buy, sell, delete, breakeven, trail, pause, play, reset, save, refresh, chart, grid, clock, dollar, percent)
- btn_*_n/_h/_p.bmp (81) : EA-ready 3-state button aliases (same image in 3 states for v1.02)
- themeXX-*-set.bmp (5)  : full 1024x1024 sheets (panels/headers, cards, buttons, controls, icons) — reference / export hud.bmp, pa.bmp, eq.bmp, bar_*.bmp, pa_row*.bmp from these sheets

NOTE
----
hud.bmp / pa.bmp / eq.bmp / bar_track / bar_fill / pa_row are panel backgrounds.
Export them from the A/B/D sheets at the sizes the EA requests, into the same theme02/theme08 folders.
Until then the EA falls back to vector panels for those backgrounds; buttons already use the BMP icons above.
