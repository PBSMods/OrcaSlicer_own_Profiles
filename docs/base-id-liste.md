# base_id-Liste – OrcaSlicer Generic-Profile

Stand: 15.12.2026, Entwurf in Branch `new`.
Die `base_id`-Werte werden nicht geraten, sondern aus den von Erich in OrcaSlicer
(nach dem Update) neu angelegten Generic-Elternprofilen übernommen.

## Regeln

- Ein Elternprofil pro Basismaterial, Kindprofile pro Drucker (Bambi / Snappy).
- CF- und GF-Varianten laufen beim Elternprofil und bei der `base_id` unter
  PLA beziehungsweise PETG. Unterschieden wird erst im Kindprofil
  (z. B. `Elegoo PLA-CF – Bambi`) und in Spoolman, damit Auto-Refill
  kein CF/GF mit normalem PLA/PETG verwechselt.
- CF/GF sowie Marble, Wood und Metallic auf Bambi erst mit der gehärteten Düse.
  Snappy hat bereits eine gehärtete Düse.
- Dateinamen nur mit einfachem Bindestrich `-`; der Halbgeviertstrich `–`
  darf im sichtbaren Profilnamen bleiben.
- PET und PCTG haben kein echtes Generic-Systemprofil in Orca – Sonderfälle,
  siehe Bemerkung. Dort steht, was Orca beim Anlegen tatsächlich hineinschreibt.

## Liste

| Material | Generic-Elternprofil | base_id (aus Orca) | Bambi | Snappy | Bemerkung |
|---|---|---|---|---|---|
| PLA | Generic PLA | _noch übernehmen_ | ja | ja | CF/GF-, Marble-, Wood- und Metallic-Varianten laufen über diese base_id; Unterscheidung im Kindprofil und in Spoolman, auf Bambi nur mit gehärteter Düse |
| PETG | Generic PETG | _noch übernehmen_ | ja | ja | CF/GF-Varianten laufen über diese base_id; Unterscheidung im Kindprofil und in Spoolman, auf Bambi nur mit gehärteter Düse |
| PET | Generic PET | _noch übernehmen_ | ja | ja | Sonderfall: kein echtes Generic-Systemprofil |
| TPU | Generic TPU | _noch übernehmen_ | ja | ja | |
| ABS | Generic ABS | _noch übernehmen_ | nein | ja | |
| ASA | Generic ASA | _noch übernehmen_ | nein | ja | Filament noch nicht vorhanden, Profil als Vorlage |
| PC | Generic PC | _noch übernehmen_ | nein | ja | Filament noch nicht vorhanden, Profil als Vorlage |
| PCTG | Generic PCTG | _noch übernehmen_ | nein | ja | Sonderfall: kein sauberes Generic-Systemprofil; Filament noch nicht vorhanden |
| PVA | Generic PVA | _noch übernehmen_ | möglich | ja | Support-Material, noch nicht vorhanden; auf Bambi Feuchtigkeit/AMS-Verhalten beachten |
| PA | Generic PA | _noch übernehmen_ | nein | ja | Snappy kann PA drucken; Filament noch nicht vorhanden, Profil als Vorlage |

## Beim Übernehmen prüfen

1. Schreibt Orca eine Wurzel-ID (z. B. `GFSG99`) oder eine druckerspezifische
   Variante mit Suffix (z. B. `..._07`)? Genau den geschriebenen Wert eintragen
   und die Quelldatei daneben notieren.
2. `base_id` nicht mit `filament_id` verwechseln.
3. Nach dem Eintragen: ein Test-Elternprofil an Bambi schicken und prüfen,
   ob BamBuddy das Generic-Material ohne Mismatch akzeptiert, bevor alle
   Profile umgeschrieben werden.
