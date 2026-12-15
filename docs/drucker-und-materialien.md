# Drucker und Materialien

Stand: 15.12.2026, Entwurf in Branch `new`.

## Druckergrenzen

| Drucker | Heizbett max. | Düse max. | Druckvolumen |
|---|---:|---:|---|
| Bambi (Bambu Lab A2L) | 80 °C | 300 °C | 330 × 320 × 325 mm |
| Snappy (Snapmaker U1) | 100 °C | 300 °C | 270 × 270 × 270 mm |

## Materialfreigabe nach Ausbaustufe

Grün = möglich, Rot = nicht vorgesehen.

| Ausbaustufe | ABS | ASA | PA | PC | PCTG | PET | PETG | PLA | PVA | TPU | CF | GF |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Basic | 🔴 | 🔴 | 🔴 | 🔴 | 🟢 | 🔴 | 🟢 | 🟢 | 🔴 | 🟢 | 🔴 | 🔴 |
| With Cover | 🟢 | 🟢 | 🟢 | 🟢 | 🔴 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | 🔴 | 🔴 |
| With Cover + Hardened | 🟢 | 🟢 | 🟢 | 🟢 | 🔴 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 |

## Multimaterial-Kompatibilität

`+` = kombinierbar, `-` = nicht kombinierbar, `×` = gleiches Material.

|  | ABS | ASA | PA | PC | PET | PETG | PLA | TPU |
|---|---|---|---|---|---|---|---|---|
| ABS | × | + | + | + | + | + | - | - |
| ASA | + | × | + | + | + | + | - | - |
| PA | + | + | × | + | - | - | - | - |
| PC | + | + | + | × | + | + | + | - |
| PET | + | + | - | + | × | + | - | + |
| PETG | + | + | - | + | + | × | - | + |
| PLA | - | - | - | + | - | - | × | - |
| TPU | - | - | - | - | + | + | - | × |
