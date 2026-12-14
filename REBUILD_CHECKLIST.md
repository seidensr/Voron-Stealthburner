# Stealthburner - Neuaufbau-Checkliste (r2, Revo Voron HFX)

Vorlage: Stealthburner-Repo Tag r2, Fork seidensr/FYSETC-VORON-2.4-R2-Pro, Branch `r2-stealthburner-fystec-voron2.4r2pro`.
Drucker: FYSETC Voron 2.4 R2 Pro (direct drive, ECAS04, Z-Tap - kein Hall-Mount, kein Akzelerometer).

## Druckteile - alle neu drucken (nichts wiederverwenden)

### Printhead - E3D Revo Voron High Flow X
- [ ] [`stealthburner_printhead_revo_voron_front.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/Printheads/revo_voron/stealthburner_printhead_revo_voron_front.stl)
- [ ] [`stealthburner_printhead_revo_voron_rear_cw2.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/Printheads/revo_voron/stealthburner_printhead_revo_voron_rear_cw2.stl)

### Stealthburner-Basis
- [ ] [`[a]_stealthburner_main_body.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/[a]_stealthburner_main_body.stl)
- [ ] [`[o]_stealthburner_LED_carrier.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/[o]_stealthburner_LED_carrier.stl)
- [ ] [`[c]_stealthburner_LED_diffuser.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/[c]_stealthburner_LED_diffuser.stl)
- [ ] [`[o]_stealthburner_LED_diffuser_mask.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Stealthburner/[o]_stealthburner_LED_diffuser_mask.stl)

### Clockwork2.5 - Direct Drive (ECAS04)
- [ ] [`main_body_ecas04.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/main_body_ecas04.stl) (statt `main_body_collet.stl`)
- [ ] [`motor_plate.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/motor_plate.stl)
- [ ] [`[a]_guidler_a.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/[a]_guidler_a.stl)
- [ ] [`[a]_guidler_b.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/[a]_guidler_b.stl)
- [ ] [`[a]_latch.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/[a]_latch.stl)
- [ ] [`[a]_latch_shuttle.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/Direct_Drive/[a]_latch_shuttle.stl)

### Clockwork2.5 - Sonstiges
- [ ] [`[a]_pcb_spacer.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/[a]_pcb_spacer.stl)
- [ ] [`cable_cover.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Clockwork2.5/cable_cover.stl)

### Fork-Import (X-Achse/Rear Umbilical)
- [ ] [`Chain_Anchor_3_Hole_X.STL`](https://raw.githubusercontent.com/seidensr/FYSETC-VORON-2.4-R2-Pro/r2-stealthburner-fystec-voron2.4r2pro/STLs/Gantry/AB_Drive_Units/Rear_Umbilical/Chain_Anchor_3_Hole_X.STL) (`STLs/Gantry/AB_Drive_Units/Rear_Umbilical/`)

### Nicht benötigt
- Hall-Mounts (`[a]_hall_effect_bracket.stl`, `[a]_hall_effect_bracket_diy.stl`) - Z-Tap statt Hall
- ADXL345-Mounts + `sb_adxl_washer_x2.stl` - kein Akzelerometer
- `main_body_collet.stl` - ersetzt durch `main_body_ecas04.stl`
- Rear-Umbilical-Beine (`front_cover.STL`, `rear_mounting.STL`) - nur Chain-Anchor übernehmen
- Schutzhülle/`light_weight_cable_door_for_pcb.stl` (KNOMI-Variante, obsolet)

### Optional
- [ ] [`SB_5015_Cutting_Tool_A.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Tools/SB_5015_Cutting_Tool_A.stl) / [`SB_5015_Cutting_Tool_B.stl`](https://raw.githubusercontent.com/seidensr/Voron-Stealthburner/r2-stealthburner-fystec-voron2.4r2pro/STLs/Tools/SB_5015_Cutting_Tool_B.stl) - zum Herausziehen des 5015-Heatsets

## Montage-/Druckhinweise
- Alle Teile aus diesem Repo drucken (keine wiederverwendeten Originalteile)
- Clockwork2.5 (CW2.5) - **nicht** Clockwork2 (cw1/cw2-Teile aus dem alten Stand)
- Nomenklatur prüfen: `[a]` = accent, `[o]` = opaque, `[c]` = clear
- 3-Loch-Chain-Anchor (X-Achse) verwenden - **nicht** die 2-Loch-Variante
- Z-Tap statt Hall: Hall-Mount, ADXL345-Mounts und washer weglassen
- Manual PDF aus `Manual/Assembly_Manual_SB.pdf` zur Kontrolle der Montageschritte
- LED-Chain: 3 Pixel, GRBW - `Firmware/stealthburner_leds.cfg` entsprechend einrichten

## Hinweise / Offene Punkte
- Legende für `Chain_Anchor_3_Hole_X.STL` aus dem Fork (nicht aus diesem Stealthburner-Repo)
- `Firmware & OS/SB_CAN/readme.md` im Fork ist ein Case-Collision-Paar (nicht angefasst) - falls aktiv
- Optional: README im Stealthburner-Ordner an Clockwork2.5 + ECAS04 anpassen
