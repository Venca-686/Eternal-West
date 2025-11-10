CZECH

# Eternal West

**Builder/scene-editor pro Red Dead Redemption 2**
*„Eternal West — věčný západ nikdy nezhasne, dokud jej tvoří naše ruce.“*

## Přehled

Eternal West je pokročilý nástroj pro stavění scén v RDR2. Není to jen spawner objektů, ale kompletní “studio” se správou tisíců rekvizit, chytrým klonováním, ukládáním do JSONu a panely pro chování NPC i zvířat. Cíl: rychlé a přesné stavění bez kompromisů.

## Hlavní funkce

* **Builder / Scene-Editor** s okamžitým spouštěním objektů.
* **Knihovna ~3k+ objektů** seřazená do kategorií (skály, rostliny, ploty, dveře, nábytek, zbraně, světla, atd.).
* **Auto-Offset klonování**: coarse/fine/micro posuny, rychlé skládání plotů, mostů, schodů.
* **Ukládání/načítání staveb do JSON** pro sdílení a opakované použití.
* **UNDO/REDO** pro bezpečné experimentování.
* **Panely ANIMAL_CTL / NPC scénáře**: jednoduché nastavení chování a pozic.
* **EW_STAIRS** pomocník na schodiště a pravidelné struktury.
* **PTFX dictionary**: přístup k efektům (déšť, kouř, mlha, prach…).
* **Hinty a popisky** u položek (CZ), barevné tagy ~t1 až ~t8 pro rychlou orientaci.

> Projekt je aktivně ve vývoji. API a názvy se mohou měnit mezi verzemi 2.2.x.

## Požadavky

* **PC verze RDR2.**
* **Lua-schopný mod menu** (testováno s prostředím umožňujícím spouštět Lua skripty).
* Singleplayer. Online používáš na vlastní riziko.

## Instalace (stručně)

1. Zkopíruj `EternalWest.lua` do složky se skripty tvého mod menu.
2. Spusť hru a otevři menu.
3. Najdi položku **Eternal West** a zapni builder.

> Konkrétní cesta a klávesy závisí na tvém mod menu. Pokud používáš jiné názvy složek, drž se jeho dokumentace.

## Rychlý start

1. Otevři **Kategorie** a spusť objekt.
2. Použij **Klonování s Auto-Offsety** pro přesné řady.
3. **Ulož scénu do JSON**.
4. **Načti** uložený JSON a pokračuj ve stavbě.

## Struktura repozitáře (doporučeno)

```
/EternalWest/
  ├─ EternalWest.lua
  ├─ data/
  │   └─ samples/            # ukázkové JSON scény
  ├─ docs/
  │   └─ screenshots/        # náhledy a postupy
  └─ CHANGELOG.md
```

## Roadmap (výběr)

* EW_VFX balíček (efekty jako samostatná sada nástrojů).
* Rozšíření kategorií, přesnější snapping, víc presetů offsetů.
* Vylepšené exporty: „lite“ pro mobil, „print“ s vyšším kontrastem.
* Další panely pro NPC/zvířata a šablony scén.

## Přispívání

* Issues: bugy, návrhy kategorií, chybné názvy/hashe.
* PR: drž se existujícího stylu, žádné auto-řazení bez domluvy.
* Prosím neposílej externí tabulky bez vysvětlení; preferujeme ruční kurátorství.

## Licence

Zatím **nevybrána** (WIP). Do zveřejnění licence platí **no-redistribution bez souhlasu autora**.

## Poděkování

Komunita RDR2 modderů, testerům za trpělivost, a všem, kdo věří, že nástroje mají sloužit tvůrcům, ne naopak.

---

### English (short)

**Eternal West** is a scene-building toolkit for RDR2 with a curated library of 3k+ props, smart clone offsets, JSON save/load, undo/redo, animal/NPC control panels, stairs builder, and a PTFX dictionary.
Requirements: PC RDR2 and a Lua-capable mod menu. Singleplayer only; online at your own risk.
Installation: drop `EternalWest.lua` into your menu’s scripts folder, launch the game, open the menu, and enable Eternal West.
License: pending; no redistribution without permission.

--------------------------------------------------------------------------------------------------------------
English

# Eternal West

**Builder/scene-editor for Red Dead Redemption 2**
*“Eternal West — the West never fades as long as our hands keep building it.”*

## Overview

Eternal West is a powerful scene-building toolkit for RDR2. It’s not just an object spawner but a full “studio” with a large curated prop library, smart cloning offsets, JSON save/load, and control panels for NPCs and animals. Goal: fast, precise building without compromises.

## Key Features

* **Builder / Scene Editor** with instant object spawning.
* **Library of 3k+ props**, neatly categorized (rocks, plants, fences, doors, furniture, weapons, lights, etc.).
* **Auto-Offset cloning**: coarse/fine/micro increments for fast placement of fences, bridges, stairs.
* **Save/Load scenes to JSON** for sharing and re-use.
* **UNDO/REDO** for safe experimentation.
* **ANIMAL_CTL / NPC scenario panels** to set behavior and positions.
* **EW_STAIRS** helper for staircases and regular structures.
* **PTFX dictionary**: access to effects (rain, smoke, mist, dust, …).
* **CZ hints and labels** with color tags `~t1` to `~t8` for quick orientation.

> Active development. APIs and names may change across 2.2.x releases.

## Requirements

* **PC version of RDR2**
* **Lua-capable mod menu** (tested in an environment that can run Lua scripts)
* **Singleplayer**. Using this online is at your own risk.

## Installation (short)

1. Copy `EternalWest.lua` to your mod menu’s scripts folder.
2. Launch the game and open the menu.
3. Find **Eternal West** and enable the builder.

> Exact paths and hotkeys depend on your mod menu. Follow its documentation if folders differ.

## Quick Start

1. Open **Categories** and spawn an object.
2. Use **Auto-Offset cloning** for precise rows.
3. **Save** your scene to JSON.
4. **Load** the JSON and keep building.

## Suggested Repository Layout

```
/EternalWest/
  ├─ EternalWest.lua
  ├─ data/
  │   └─ samples/            # example JSON scenes
  ├─ docs/
  │   └─ screenshots/        # previews and guides
  └─ CHANGELOG.md
```

## Roadmap (highlights)

* EW_VFX bundle (effects as a dedicated toolset).
* More categories, better snapping, additional offset presets.
* Improved exports: “lite” for mobile, “print” with higher contrast.
* Extra NPC/animal panels and scene templates.

## Contributing

* Use **Issues** for bugs, category suggestions, wrong names/hashes.
* For **PRs**, keep the existing style; no auto-sorting without prior discussion.
* Please avoid unsolicited external tables; we prefer curated, manual listings.

## License

**TBD** (WIP). Until a license is published, **no redistribution without the author’s permission**.

## Acknowledgments

RDR2 modding community, patient testers, and everyone who believes tools should serve creators, not the other way around.

--------------------------------------------------------------------------------------------------------------
GERMAN


# Eternal West

**Builder/Scene-Editor für Red Dead Redemption 2**
*„Eternal West — der Westen verlischt nie, solange unsere Hände weiterbauen.“*

## Überblick

Eternal West ist ein leistungsstarkes Toolkit zum Bauen von Szenen in RDR2. Es ist nicht nur ein Objekt-Spawner, sondern ein komplettes „Studio“ mit kuratierter Requisiten-Bibliothek, smarten Klon-Offsets, JSON-Speichern/Laden sowie Panels für NPC- und Tierverhalten. Ziel: schnelles, präzises Bauen ohne Kompromisse.

## Hauptfunktionen

* **Builder / Scene-Editor** mit sofortigem Objekt-Spawn.
* **Bibliothek mit 3k+ Props**, sauber kategorisiert (Felsen, Pflanzen, Zäune, Türen, Möbel, Waffen, Beleuchtung usw.).
* **Auto-Offset-Klonen**: grob/fein/mikro für schnelle Reihen, Brücken, Zäune, Treppen.
* **Szenen in JSON speichern/laden** zum Teilen und Wiederverwenden.
* **UNDO/REDO** für sicheres Experimentieren.
* **ANIMAL_CTL / NPC-Szenario-Panels** für Verhalten und Positionen.
* **EW_STAIRS** Helfer für Treppen und regelmäßige Strukturen.
* **PTFX-Wörterbuch**: Zugriff auf Effekte (Regen, Rauch, Nebel, Staub …).
* **CZ-Hinweise und Labels** mit Farbtags `~t1` bis `~t8` für schnelle Orientierung.

> Aktive Entwicklung. APIs und Bezeichnungen können sich innerhalb der 2.2.x-Releases ändern.

## Anforderungen

* **PC-Version von RDR2**
* **Lua-fähiges Mod-Menü** (getestet in einer Umgebung, die Lua-Skripte ausführen kann)
* **Singleplayer**. Nutzung online auf eigenes Risiko.

## Installation (kurz)

1. `EternalWest.lua` in den Skript-Ordner deines Mod-Menüs kopieren.
2. Spiel starten und das Menü öffnen.
3. **Eternal West** finden und den Builder aktivieren.

> Exakte Pfade und Hotkeys hängen von deinem Mod-Menü ab. Beachte dessen Dokumentation.

## Schnellstart

1. **Kategorien** öffnen und ein Objekt spawnen.
2. **Auto-Offset-Klonen** für präzise Reihen verwenden.
3. Szene **als JSON speichern**.
4. JSON **laden** und weiterbauen.

## Empfohlene Repository-Struktur

```
/EternalWest/
  ├─ EternalWest.lua
  ├─ data/
  │   └─ samples/            # Beispiel-JSON-Szenen
  ├─ docs/
  │   └─ screenshots/        # Screenshots und Kurzanleitungen
  └─ CHANGELOG.md
```

## Roadmap (Auszug)

* EW_VFX-Bundle (Effekte als eigener Werkzeugsatz).
* Mehr Kategorien, besseres Snapping, zusätzliche Offset-Presets.
* Verbesserte Exporte: „lite“ (mobil) und „print“ (hoher Kontrast).
* Weitere Panels für NPCs/Tiere sowie Szenen-Vorlagen.

## Beitrag

* **Issues** für Bugs, Kategorievorschläge, falsche Namen/Hashes.
* **PRs**: am bestehenden Stil orientieren, kein Auto-Sortieren ohne vorherige Absprache.
* Bitte keine unaufgeforderten externen Tabellen; kuratierte, manuelle Listen sind bevorzugt.

## Lizenz

**Ausstehend** (WIP). Bis zur Veröffentlichung einer Lizenz gilt: **keine Weiterverbreitung ohne Zustimmung des Autors**.

## Danksagungen

RDR2-Modding-Community, geduldige Testerinnen und Tester und alle, die glauben, dass Tools den Kreativen dienen sollen – nicht umgekehrt.
