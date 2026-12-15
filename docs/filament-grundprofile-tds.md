# Filament-Grundprofile TDS

Stand: 2026-12-15. Lokale Entwürfe, kein GitHub-Push. Elternprofile: `filament_vendor=Generic`, keine `base_id`, kein `inherits`, Preis 25 CHF. Düsentemperatur Startwert ist, wo kein Hersteller-Einzelwert existiert, ein unkalibrierter Mittel-/Erich-Wert und kein TDS-Empfehlungswert.

| Filament | Refill-Gruppe | Dichte g/cm3 | Düse C | Bett Start C | Trocknung | Noch produziert | Quelle | Offene Punkte |
|---|---|---:|---:|---:|---|---|---|---|
| eSUN PETG Matte | PETG | 1.35 | 240-260 (Start 248/257) | 70 | 60 C, Dauer Hersteller unbekannt | ja, Produktseite aktiv | [Hersteller](https://www.esun3d.com/petg-matte-product?language_url_market=en_US&language_url_store_code=en_US) | Eltern 248/257 nach Erich; Bambi-Kind 252/248 FR0.95 PA0.016 MVS14.18 nicht uebernommen |
| Elegoo PLA Matte | PLA | 1.26 | 190-230 (Start 210/215) | 55 | 50+-5 C, 8 h | ja | [Hersteller](https://eu.elegoo.com/collections/lcd-printers/products/pla-matte-filament-1-75mm-colored-10kg) | Dichte-Konflikt: aeltere Elegoo-Seite 1.31 |
| eSUN PET Basic | PET | 1.28 | 250-280 (Start 265/270) | 80 | 60 C, >8 h | gelistet | [Hersteller](https://www.esun3d.com/basic-series) | TDS v2.0 Jul 2025; aelteres TDS 225-265 |
| Sunlu PETG Basic | PETG | 1.27 | 240-260 (Start 249/255) | 65 | 60 C, mind. 6 h (Erich/Spoolman); Hersteller 60-65 C ohne Dauer | ja | [Hersteller](https://de.store.sunlu.com/en/collections/basic-filament-serie-pla-petg-abs-1-kg/products/ueber-6kg-buendelverkaeufe-petg-3d-drucker-filament-1-75mm-1kg-rolle) | Luefter 30-50 nach Erich |
| eSUN PLA Basic | PLA | 1.24 | 210-230 (Start 220/225) | 55 | 50 C, 8-12 h | ja | [Hersteller](https://www.esun3d.com/pla-basic-product?language_url_market=en_US&language_url_store_code=en_US) |  |
| Snapmaker PLA High Speed | PLA | 1.23 | 210-230 (Start 220/225) | 55 | 55 C, 6 h | ja | [Hersteller](https://eu.snapmaker.com/products/snapspeed-pla-filament?variant=46217784492171) | High-Speed-Bereich 210-230; Classic 190-210; Bett Spec 25-65, FAQ 25-60 |
| eSUN PETG Basic | PETG | 1.27 | 240-260 (Start 250/255) | 80 | 60 C, >8 h | als Farbvariante ja; eigenstaendig unbekannt | [Hersteller](https://www.esun3d.com/petg-product?language_url_market=en_US&language_url_store_code=en_US) | Kein separates Herstellerprodukt gefunden; Translucent-Farben unter eSUN PETG |
| eSUN TPU 95A | TPU | 1.21 | 220-250 (Start 235/240) | 50 | 55 C, >4 h; bei langer Lagerung 60 C, >8 h | Produktseite aktiv | [Hersteller](https://www.esun3d.com/etpu-95a-product) |  |
| Elegoo PLA CF | PLA-CF | 1.24 | 210-240 (Start 225/230) | 55 | 50+-5 C, 8 h, erforderlich | ja | [Hersteller](https://eu.elegoo.com/en-it/products/pla-cf-filament-1-75mm-black-1kg) | Gehaertete Duese >=0.4 mm |
| eSUN ABS CF | ABS-CF | 1.06 | 240-270 (Start 255/260) | 100 | 70 C, >8 h | Produktseite aktiv | [Hersteller](https://www.esun3d.com/eabs-cf-product) | Bett TDS 100-110; Bambi max 80, Snappy max 100 |
| eSUN ABS+ | ABS+ | 1.06 | 230-270 (Start 250/255) | 100 | unbekannt / TDS N/A | unbekannt fuer ABS+ Basic; ABS+ aktiv | [Hersteller](https://www.esun3d.com/abs-pro-product) | Exakter Name beim Hersteller nicht gefunden; Werte eSUN ABS+, Gleichheit unbestätigt; Bett 95-110 |
| eSUN PETG High Speed | PETG | 1.26 | 220-260 (Start 240/245) | 80 | 60 C, >8 h | Produktseite aktiv | [Hersteller](https://www.esun3d.com/epetg-hs-product) | Herstellername PETG+HS |
| eSUN PET Translucent | PET | 1.28 | 250-280 (Start 265/270) | 80 | 60 C, >8 h | gelistet | [Hersteller](https://www.esun3d.com/basic-series) | Als PET-Basic Translucent interpretiert, TDS v2.0 |
| Bambu Lab PETG Translucent | PETG | 1.25 | 230-260 (Start 250/255) | 70 | 65 C, 8 h (TDS); Wiki 60-65 C, 8 h | ja | [Hersteller](https://us.store.bambulab.com/products/petg-translucent) | TDS Duese 230-270, Wiki 230-260; Profil-Max konservativ 260 |

## Offene Punkte

- Elegoo PLA Matte: Dichte aktuell 1.26, ältere Herstellerseite 1.31.
- eSUN ABS+: exakter Name beim Hersteller nicht gefunden, Werte von eSUN ABS+ übernommen, Gleichheit unbestätigt.
- eSUN PETG Basic: kein separates Herstellerprodukt, Translucent-Farben unter eSUN PETG.
- Bambu Lab PETG Translucent: TDS Düse max 270 C, Wiki max 260 C, Profil konservativ 260 C.
- eSUN PET Basic/PET Translucent: TDS v2.0 Jul 2025 Düse 250-280 C, älteres TDS 225-265 C.
- eSUN PETG Matte: Trocknungsdauer Hersteller unbekannt. Eltern 248/257, Bambi-Kind 252/248 FR 0.95 PA 0.016 MVS 14.18 getrennt führen.
- ABS CF/ABS+: Bett über Bambi-Maximum 80 C, Snappy max 100 C.
- Alle Profile vor Einsatz kalibrieren: FR, PA, MVS und Temperatur pro Bambi/Snappy als Kindprofile.
