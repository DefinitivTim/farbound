# Changelog (Deutsch)

Alle wichtigen Änderungen an Farbound, neueste Version zuerst. Diese deutsche Fassung beginnt bei 1.1.1. Ältere Versionen findest du im englischen [CHANGELOG](CHANGELOG.md). Sichere vor jedem Update deine Welten.

## 1.8.0: Sorted & Wired (2026-12-28)

*Hallo, Farbounder! Alles hat jetzt seinen Platz: Das Kreativ-Inventar ist in 41 Tabs nach Zweck sortiert, 26 neue Quests führen dich durch Computer, Stromleitungen und Pferde, und eine Handvoll neuer Mods kommt ins Pack. Obendrein haben 41 Mods ein Update bekommen.*

### Segel setzen
- **Ein sortiertes Kreativ-Inventar.** 41 neue Farbound-Tabs gruppieren Blöcke und Items nach Zweck, zum Beispiel Create, Kitchen, Trains & Coasters und Redstone, Displays & Computers. Jeder Tab ist in Abschnitte mit Titeln unterteilt.
- **26 neue Quests.** Bleeding Edge, Megawatt, Overland und Supply Chain sind um 6, 5, 8 und 7 Quests gewachsen, darunter Fly by Wire, Big Red Button, Howdy, Partner und Logic Board.
- **Neue Mods.** Papyrus, Create Radiologistics, Immersive Optimization, Async Particles, Sodium Leaf Culling und Display Works kommen ins Pack.
- **Pferde und der Wrangler.** Icy's Better Horses ist auf 2.5.0 gesprungen, mit vielen neuen Fähigkeiten für Pferderassen, und die neuen Quests stellen den Wrangler vor, einen Pferdehändler im Dorf.

### Neu an Bord
- Create Radiologistics 1.2.0
- Immersive Optimization 0.3.1
- Async Particles 21.1.4.14
- Sodium Leaf Culling 2.0.2
- Papyrus 1.0.0: eine Config-Bibliothek für andere Mods
- Display Works 1.20.0, in den Pack-Dateien mitgeliefert

### Unter der Haube
- Die Kreativ-Tabs wurden mit Tab Tailor neu gebaut. Die 41 Farbound-Tabs ersetzen die Tabs vieler Mods, und auch die Vanilla-Tabs wurden angepasst. Die Tab-Namen sind englisch.
- Die REMI-Stack-Groups wurden aktualisiert: 31 Gruppen sind neu und 17 sind weggefallen.
- Kupfer- und Eisendraht von Electroenergetics werden durch den Draht von Create: Power Grid ersetzt. Die Electroenergetics-Drähte verlieren ihre Rezepte und Draht-Tags, sodass Rezepte, die sie nutzten, jetzt Power-Grid-Draht nehmen. Beide Drähte sind im Rezeptbrowser ausgeblendet, was nur die Anzeige ändert.

### Abschied
- SuperMartijn642's Config Lib

### Config-Änderungen
**Server**
- Icy's Better Horses: viele neue Rassenfähigkeiten (alle an) sowie Optionen für wilde Herden, Kastration und eine Todesnachricht für Pferde. Die Option für Hufstaub ist weg.
- Amendments: Mobs, die ein Item aufheben, bleiben 600 Sekunden geladen (an), und Lohenfeuerbälle lassen sich wie Ghast-Feuerbälle wegschlagen.
- Create Dragons Plus: Fehlende Rezepte zum Wachsen mit dem Deployer werden erzeugt (an), Bulk Washing kann Blöcke um eine Oxidationsstufe altern lassen (aus), und Mechanical Mixers färben Items mit Farbflüssigkeiten (an).
- Oh The Biomes We've Gone: Schalter für die Asphodel Meadow, den Palisade Grove und die Tuscany Plains sowie für die Blumen auf den Ebenen.
- Better Nether: Häufigkeitseinstellungen für seine Biome.

**Client-Standards**
- Sodium Leaf Culling steht auf Solid Aggressive.
- Talking Heads: neue Animationseinstellungen für Kieferteilung, Nicken, Hüpfen und Quetschen.
- Foundation: Menüs und das Rezeptbuch der Let's-Do-Mods nutzen detaillierte Texturen (an).
- Sound Physics Remastered: Schallraten für die Vögel von Oh The Biomes We've Gone.

**Neue Optionen aus aktualisierten Mods**
- Immersive Optimization: Entitäten werden optimiert (an), Blockentitäten nicht (aus), und Culling nach Distanz, Tracking und Sichtfeld ist an.
- Papyrus: Config-Dateien werden bei laufendem Spiel neu geladen (an), und Server-Configs lassen sich von einem Client aus bearbeiten.
- Farm & Charm: Mozzarella stellt 3 Hungerpunkte wieder her, und ein Tooltip zeigt Infos zu Essen auf dem Herd (an).

**Neue Configs**
- Immersive Optimization, Papyrus und Sodium Leaf Culling.

### Mod-Regal
41 Mods wurden aktualisiert.

- **Almost Unified:** `1.5.0` → `1.5.1`
- **Amendments:** `2.3.7` → `2.3.8`
- **Asphodel API:** `1.5.0` → `1.5.1`
- **Bandwidth Optimizer:** `5.11.36.180` → `5.11.36.185`
- **BCLib:** `21.0.35` → `21.0.37`
- **Better End:** `21.0.44` → `21.0.47`
- **Better Nether:** `21.0.35` → `21.0.36`
- **CC: Tweaked:** `1.122.0` → `1.123.0`
- **Create Coaster Seats:** `1.2` → `1.3`
- **Create Dragons Plus:** `1.11.9` → `1.11.10`
- **Diegesis:** `1.0.0-beta.30` → `1.0.0-beta.35`
- **DnD Aero Compat:** `1.0.0` → `1.1.1`
- **DragonLib:** `3.1.1` → `3.1.2`
- **Fusion:** `1.3.18.1` → `1.3.20`
- **Hands-On Delight:** `1.11.0` → `1.11.1`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.8` → `0.6.9`
- **Icy's Better Horses:** `2.1.8` → `2.5.0`
- **ImmediatelyFast:** `1.6.15` → `1.6.16`
- **Kotlin for Forge:** `5.13.0` → `5.14.0`
- **Lazyyyyy:** `0.16.4` → `0.16.5`
- **LDLib2:** `2.2.52` → `2.2.53`
- **Let's Do Alpine Whispers:** `1.0.6` → `1.0.7`
- **Let's Do Farm & Charm:** `1.1.31` → `1.1.32`
- **Let's Do Foundation:** `1.1.3` → `1.1.5`
- **ModernFix:** `5.29.1` → `5.29.2`
- **Moonlight:** `3.9.7` → `3.9.9`
- **Oh The Biomes We've Gone:** `2.6.4` → `2.7.0`
- **Reflex:** `2.1.5` → `2.1.6`
- **Sodium Options API:** `2.2.0` → `2.2.1`
- **Sophisticated Backpacks:** `3.26.27.2292` → `3.26.28.2310`
- **Sophisticated Core:** `1.5.52.2544` → `1.5.55.2561`
- **Sophisticated Storage:** `1.6.31.2284` → `1.6.32.2295`
- **Sophisticated Storage Create Integration:** `0.1.25.260` → `0.1.26.279`
- **Sophisticated Storage In Motion:** `0.10.40.413` → `0.10.41.431`
- **SSRD:** `2.1.1-beta` → `2.1.2`
- **Starcatcher:** `6.1` → `6.4`
- **SuperMartijn642's Core Lib:** `1.1.29.1` → `1.1.30`
- **Supplementaries:** `4.1.8` → `4.1.9`
- **Talking Heads:** `1.2.0` → `1.2.2`
- **Vista:** `7.1.4` → `7.1.7`
- **WorldWeaver:** `21.0.37` → `21.0.38`

*Alles an seinem Platz, alles verdrahtet. Wir sehen uns da draußen!*
*Tim*

## 1.7.5 (2026-12-25)

*Ein Patch mit einem Dutzend neuer Mods, einem überarbeiteten Vista und einer langen Liste an Mod-Updates.*

### Neu an Bord
- Locked In Slots 21.1.0
- Stonecutting Upgrade 21.1.0
- Electroenergetics 1.1.5
- Horns and Whistles 0.2.0
- Talking Heads 1.2.0
- Iris Veil 0.3.0
- BBE 1.3.5
- Deployer 1.4.0
- Extra Gauges 2.5.0
- Farwheel 1.1.0
- Faster Shadow Mapper 1.0.2
- Radiance 0.1.6 Alpha, ausgeschaltet geliefert
- Catalyst 0.17.0, in den Pack-Dateien mitgeliefert

### Unter der Haube
- Greased Gears 0.15.0 bringt Optionen für den Biom-Cache, die Biom-Priorität im Atlas, die Streuung beim Entity-Culling, die Schrank-Attrappe der Möbel und die Lautsprecher-Geometrie. Die Cache-Option für Subtle Effects ist weg.
- Euphoria Patcher 1.11.8: Beide Complementary-Shaderpacks wurden damit aktualisiert.
- MemGuard und Catalyst werden in den Pack-Dateien statt als Downloads geliefert.
- Sodium Options API ist jetzt aktiv. Vorher wurde es ausgeschaltet geliefert.
- Fresh Animations hat sechs weitere Add-ons bekommen: Drodi's Villagers, Drodi's Slimes, Quivers, More Piglins, Vanilla Backport und 3D Harness. Das Basispaket ist auf 1.11.3, Refined Torches auf 2.2.2, AA4 Structure Markers auf 1.8.3 und Fluid & Foolish auf 1.0.2.
- Electroenergetics und Create: Power Grid haben gleich benannte Teile, und Power Grid hat Vorrang. Die Rezepte und Rezeptbrowser-Einträge der doppelten Electroenergetics-Teile (Diode, Electric Pump, Energy Meter, Fuse Holder, Redstone Relay, Relay und Resistor) sind entfernt.

### Abschied
- All The Heads
- DH Turbo
- MonoLib

### Config-Änderungen
**Server**
- Create Flight Control: Die Überschallknall-Wolke wurde überarbeitet, mit neuen Einstellungen für Größe, Luftfeuchtigkeit, Höhe, Lebensdauer und Triebwerks-Treibstoffarten. Die alten Mesh-Optionen sind weg.
- Bandwidth Optimizer: neue Hauptschalter für die Mod, den Client und den Cross-Frame-Modus. Die alten Optionen für Logging und Batch-Kompression sind weg.
- Distant Horizons: nutzt 16 Threads (vorher 8), und die LOD-Renderdistanz beträgt 128 Chunks (vorher 256).
- Starcatcher: Die Create-Fische lassen sich auch ohne Create fangen (aus).
- Create Railways Navigator: Wartende Züge suchen alle 40 Ticks nach einer Route, mit einem zufälligen Versatz von 2 Ticks.
- Hexalia: Die Reichweite des Gateways beträgt 4096 Blöcke, und ein Waylock fängt Teleports innerhalb von 24 Blöcken ab.
- Submarine Hull: Werte für die neuen Blöcke von Horns and Whistles und Let's Do Alpine Whispers. Die Einträge von All The Heads sind weg.

**Client-Standards**
- Die Standard-Ressourcenpakete enthalten jetzt auch die Continuity-Standards, die Korrektur für das Culling von Glasscheiben und die Unterstützung für Meadow Connected Textures.
- Immersive Overlays: Das Thermometer muss nicht in deiner Hand sein, das Homeostatic-Thermometer funktioniert, und die Windfahne aus Supplementaries zählt für den Wind.
- Sound Physics Remastered: Schallraten für Electroenergetics und Horns and Whistles.
- Fancy World Animations: neue Optionen für Schwinggeschwindigkeit und -stärke (0.5).

**Neue Optionen aus aktualisierten Mods**
- Vista: neue Optionen, um Ton an Suchern aufzunehmen (Auto), eine gebrannte Kassette, die eine URL abspielt (aus), und eine Einstellung dafür, was Fernseher und Projektoren mit Strom versorgt.
- Loconautics: Scheinwerferstrahlen mit schlichtem Licht als Ersatz, eine Option, die gekoppelte Züge geladen hält, eine Option für die Neigung der Wagen, die Belastung der Industrial Pump und eine Option für Portal-Zwillinge (aus).
- Foundation: Landansprüche, standardmäßig aus. Ein Spieler kann 3 Gebiete von bis zu 256 Chunks beanspruchen.
- Hands-On Delight: Die Backmatte von Ube's Delight funktioniert als Station. Hands-On Let's Do: Die Palmenbar von Beach Party funktioniert als Station.
- Extra Gauges: Grenzen und Muster für die Schnurmesser.
- Farwheel: Das Zusammenführen von Modellen steht auf Safe.
- DragonLib: Grenzen für das Aufteilen und Zusammensetzen großer Nachrichten.
- Durability Tooltip: eine leere Zeile über dem Tooltip und das Ersetzen der erweiterten Tooltip-Zeile (beides aus).
- Fancy Tab Sections: merkt sich, welche Abschnitte ein- oder ausgeklappt sind.

**Neue Configs**
- Asphodel API, BBE, Catalyst, Create Avionics, Deployer, DragonLib, Electroenergetics, Extra Gauges, Farwheel, Horns and Whistles, Locked In Slots, Stonecutting Upgrade und Talking Heads.

### Mod-Regal
62 Mods wurden aktualisiert.

- **Akilib:** `0.5.0` → `0.6.2`
- **Almost Unified:** `1.4.2` → `1.5.0`
- **Ambient Sounds:** `6.4.0` → `6.4.1`
- **Asphodel API:** `1.4.5` → `1.5.0`
- **Bandwidth Optimizer:** `5.10.35.170` → `5.11.36.180`
- **Collective:** `9.3` → `9.8`
- **Create Avionics:** `0.7.0` → `0.8.3`
- **Create Deco:** `2.1.3` → `2.2.0`
- **Create Factory Logistics:** `1.6.1` → `1.6.2`
- **Create Furniture Seats:** `5.0` → `6.0`
- **Create Railways Navigator:** `0.10.1` → `0.10.2`
- **Curios:** `9.6.1` → `9.5.1`
- **Diegesis:** `1.0.0-beta.28` → `1.0.0-beta.30`
- **Distant Horizons:** `3.4.1` → `3.5.0`
- **Distant Thunders:** `1.6.2` → `1.6.5`
- **DragonLib:** `3.0.29` → `3.1.1`
- **Durability Tooltip:** `1.2.0` → `1.3.0`
- **Entity Model Features:** `3.3.16` → `3.3.17`
- **Entity Texture Features:** `7.2.10` → `7.2.11`
- **Euphoria Patcher:** `1.11.7` → `1.11.8`
- **Fancy Tab Sections:** `6.2.1` → `7.0`
- **Friends & Foes:** `5.0.8` → `5.0.9`
- **Fusion:** `1.3.18` → `1.3.18.1`
- **Greased Gears:** `0.14.1` → `0.15.0`
- **Hands-On Delight:** `1.10.1` → `1.11.0`
- **Hands-On Let's Do:** `1.3.4` → `1.4.0`
- **Hexalia:** `1.3.8.3` → `1.3.9`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.6` → `0.6.8`
- **Immersive Lanterns:** `2.0.1` → `2.0.3`
- **Immersive Overlays:** `1.8.9` → `1.8.10`
- **Kotlin for Forge:** `2.20.2` → `2.22.0`
- **Lazyyyyy:** `0.16.3` → `0.16.4`
- **LDLib2:** `2.2.51` → `2.2.52`
- **Let's Do Alpine Whispers:** `1.0.5` → `1.0.6`
- **Let's Do Foundation:** `1.1.1` → `1.1.3`
- **Let's Do Meadow:** `1.4.12` → `1.4.13`
- **Let's Do Vinery:** `1.5.6` → `1.5.7`
- **Loconautics:** `0.1.4BETA` → `0.1.5BETA`
- **Mezz Config:** `0.7.5` → `0.7.6`
- **ModernFix:** `5.28.0` → `5.29.1`
- **Modonomicon:** `1.123.4` → `1.124.1`
- **Moonlight:** `3.9.6` → `3.9.7`
- **Optimized Block Entities:** `1.2.16-patch.1` → `1.3.4`
- **Particle Effects:** `2.0.0` → `2.0.1`
- **Player Animation Lib:** `1.1.6` → `1.1.7`
- **Preloading Tricks:** `4.0.0` → `4.0.1`
- **Reflex:** `1.2.1` → `2.1.5`
- **Sable:** `2.0.6` → `2.0.7`
- **Selling Bin:** `2.0` → `2.2`
- **Simple Voice Chat:** `2.6.22` → `2.6.28`
- **Sodium Options API:** `2.0.0` → `2.2.0`
- **Sophisticated Core:** `1.5.51.2541` → `1.5.52.2544`
- **Sophisticated Storage:** `1.6.30.2280` → `1.6.31.2284`
- **Starcatcher:** `5.4` → `6.1`
- **Starter Kit:** `9.2` → `9.3`
- **Structure Layout Optimizer:** `1.0.13` → `1.0.14`
- **SuperMartijn642's Core Lib:** `1.1.29` → `1.1.29.1`
- **Supplementaries:** `4.1.7` → `4.1.8`
- **Veil:** `4.6.0` → `4.6.1`
- **Villages and Pillages:** `2.0.0` → `2.0.1`
- **Vista:** `6.1.0` → `7.1.4`
- **WaveyCapes:** `1.11.3` → `1.11.4`

## 1.7.4 (2026-12-19)

*Ein kleiner Patch mit einer Runde Mod-Updates und eingeschaltetem GPUTape.*

### Unter der Haube
- Afterburner wird in den Pack-Dateien statt als Download geliefert.
- GPUTape ist jetzt aktiv. Vorher wurde es ausgeschaltet geliefert.

### Config-Änderungen
**Server**
- Create Flight Control: Der Brass Accumulator hat eigene U-Boot-Rumpfwerte (maximale Wassertiefe 77).

**Neue Optionen aus aktualisierten Mods**
- Sophisticated Core: Die Liste deaktivierter Items ist standardmäßig leer, und die alte Liste aktivierter Items entfällt.

### Mod-Regal
16 Mods wurden aktualisiert.

- **Amendments:** `2.3.6` → `2.3.7`
- **Collective:** `9.2` → `9.3`
- **Create Flight Control:** `0.9.0` → `0.9.1`
- **DH Turbo:** `1.6.6` → `1.6.7`
- **Diegesis:** `1.0.0-beta.27` → `1.0.0-beta.28`
- **Fancy Toasts:** `1.6.0` → `1.6.1`
- **Hands-On Delight:** `1.10.0` → `1.10.1`
- **Lootr:** `1.11.38.127` → `1.11.38.128`
- **Mezz Config:** `0.7.4` → `0.7.5`
- **Modonomicon:** `1.123.3` → `1.123.4`
- **Particle Effects:** `1.7.0` → `2.0.0`
- **Reflex:** `1.2.0` → `1.2.1`
- **Sophisticated Core:** `1.5.49.2524` → `1.5.51.2541`
- **Sophisticated Storage:** `1.6.28.2278` → `1.6.30.2280`
- **SuperMartijn642's Core Lib:** `1.1.28.1` → `1.1.29`
- **Wakes:** `1.4.1` → `1.4.2`

## 1.7.3 (2026-12-18)

*Ein Patch mit frischen Gesichtern, einer großen Optimierungsrunde von Greased Gears und einer langen Liste an Mod-Updates.*

### Neu an Bord
- All The Heads 21.1.2: eine große Sammlung von Mob-Köpfen
- Lazyyyyy 0.16.3: verringert die Arbeit beim Spielstart, zum Beispiel indem Entity-Renderer erst beim ersten Gebrauch erzeugt werden
- Clayworks 4.0.4
- Distant Thunders 1.6.2
- GBF 1.1.0
- Veil 4.6.0, WaterMedia 3.0.4 mit WaterMedia Binaries, Preloading Tricks 4.0.0, Akilib 0.5.0 und Kotlin for Forge 2.20.2: Bibliotheken für andere Mods

### Unter der Haube
- Greased Gears 0.14.1 bringt viele weitere Performance-Korrekturen, in der Config jetzt pro Mod gruppiert. Sie betreffen unter anderem Distant Horizons zusammen mit Iris, Accessories, Create-Ballons und -Hypertubes, Diegesis, FancyMenu, Sable, Vista und Wakes.
- Fancy World Animations wird in den Pack-Dateien statt als Download geliefert.
- Euphoria Patcher 1.11.7: Die Farbound-Shader-Presets und beide Complementary-Varianten wurden damit aktualisiert.
- Woodworks-Truhen lassen sich wie die Quark-Truhen mit einem Hebel in Sophisticated Chests verwandeln.
- Das Skript, das beim Tod den Inhalt von Rucksäcken fallen ließ, wurde entfernt.
- Die Fresh-Animations-Erweiterungen sind auf 1.10.3 gewechselt.

### Config-Änderungen
**Server**
- Starcatcher: Das Angel-Minispiel lässt sich ein- und ausschalten, und die normale Angel ist deaktiviert.
- VS Fluid Link: neue Einstellung für die Entfernung, ab der eine Verbindung reißt (10 Blöcke).
- DH Turbo: nutzt 8 Threads und teilt sich die Weltgenerierung nicht.

**Client-Standards**
- Vista: Die Renderdistanz ist 32, die Auflösungsskala 4, und 2 betrachtete Chunks werden gesendet.
- Create: Die Config-Buttons im Hauptmenü und im Pausenmenü sind aus.
- Moonlight: Der eigene Config-Bildschirm ist aus, und die Configs anderer Mods werden nicht mehr umgewandelt.

**Neue Optionen aus aktualisierten Mods**
- Greased Gears: viele neue Optionen, alle an, pro Mod gruppiert.
- Foundation: Infos zum Wine Cooler und zum Toy Brick, während du sie ansiehst (an).
- Flerovium: Optionen für das Culling der Schalldistanz (aus) und für verschiedene Optimierungen (an).

**Neue Configs**
- All The Heads, Beach Party, Clayworks, Create Flight Control, Distant Horizons, Distant Thunders, GBF, Hearth & Timber, Iris, Lazyyyyy und WaterMedia.

### Mod-Regal
58 Mods wurden aktualisiert.

- **Advanced Core Info:** `1.6.0` → `1.7.0`
- **Advanced Loot Info:** `2.6.0` → `3.0.0`
- **Ambient Sounds:** `6.3.12` → `6.4.0`
- **Asphodel API:** `1.4.3` → `1.4.5`
- **BCLib:** `21.0.33` → `21.0.35`
- **Better End:** `21.0.43` → `21.0.44`
- **Better Nether:** `21.0.34` → `21.0.35`
- **Blueprint:** `8.2.2` → `8.2.5`
- **Cloth Config:** `15.0.140` → `15.0.166`
- **Collective:** `8.95` → `9.2`
- **Continuity:** `3.0.13` → `3.0.15`
- **Create Aeronautics Toolgun:** `0.3.9` → `0.4.0`
- **Create Better FPS:** `1.1.5` → `1.1.6`
- **Create Flight Control:** `0.8.5` → `0.9.0`
- **CreativeCore:** `2.13.58` → `2.13.59`
- **CWB:** `5.0.0` → `5.0.1`
- **DH Turbo:** `1.6.5` → `1.6.6`
- **Diegesis:** `1.0.0-beta.25` → `1.0.0-beta.27`
- **Drip Sounds:** `0.5.2` → `0.6.4`
- **Entity Texture Features:** `7.2.9` → `7.2.10`
- **Euphoria Patcher:** `1.11.6` → `1.11.7`
- **Fancy World Animations:** `1.3.10-patch.1` → `1.3.16-patch.1`
- **Fast Paintings:** `1.3.1` → `1.3.2`
- **Flerovium:** `1.1.2` → `1.2.1`
- **Friends & Foes:** `5.0.7` → `5.0.8`
- **Fusion:** `1.3.17` → `1.3.18`
- **Greased Gears:** `0.9.2` → `0.14.1`
- **Iceberg:** `1.3.2` → `1.3.3`
- **Immersive Armor HUD:** `1.0.1` → `2.0.0`
- **Immersive Lanterns:** `1.0.6` → `2.0.1`
- **Iron's Lib:** `2.4.0` → `2.5.0`
- **Ixeris:** `4.7.0` → `4.7.1`
- **LDLib2:** `2.2.49` → `2.2.51`
- **Let's Do Alpine Whispers:** `1.0.4` → `1.0.5`
- **Let's Do Beach Party:** `2.1.5` → `2.1.7`
- **Let's Do Foundation:** `1.1.0` → `1.1.1`
- **Let's Do Hearth & Timber:** `1.0.5` → `1.0.7`
- **Let's Do Meadow:** `1.4.11` → `1.4.12`
- **Mezz Config:** `0.7.3` → `0.7.4`
- **Moonlight:** `3.9.5` → `3.9.6`
- **Redirected:** `2.0.0` → `2.0.1`
- **Reese's Sodium Options:** `2.2.6` → `2.2.9`
- **REMI:** `4.9.3` → `4.10.0`
- **Sign Plates:** `1.1.2` → `1.2.1`
- **Sodium:** `0.8.13` → `0.8.15`
- **Sodium Dynamic Lights:** `1.0.10` → `2.0.2`
- **Sodium Extra:** `0.9.5` → `0.9.7`
- **Starcatcher:** `5.0` → `5.4`
- **Starter Kit:** `9.1` → `9.2`
- **SuperMartijn642's Core Lib:** `1.1.27` → `1.1.28.1`
- **Supplementaries:** `4.1.6` → `4.1.7`
- **Trashcans:** `1.1.2` → `1.1.3`
- **txnilib:** `1.0.24` → `2.1.0`
- **Veil Bonk:** `0.3.2` → `0.3.4`
- **Vista:** `6.0.4` → `6.1.0`
- **VS Sable Hose Connectors:** `0.2.2` → `0.2.3`
- **Woodworks:** `4.0.2` → `4.1.1`
- **WorldWeaver:** `21.0.36` → `21.0.37`

## 1.7.2 (2026-12-12)

*Ein Patch, der die Ragdolls nach Hause schickt, etwas Render-Arbeit spart und einen Stapel Mods auf den neuesten Stand bringt.*

### Behoben
- Der Update-Check meldete in Version 1.7.1 die Version 1.7.0. Er zeigt wieder die richtige Version an.

### Unter der Haube
- Greased Gears 0.9.2 überspringt unnötige Buffer-Flushes nach den Render-Durchgängen von Create: Overpressure, Create: Simulated Coasters und SeeU, wenn in dem Frame nichts gezeichnet wurde.
- Starcatcher 5.0 und libtooltips 4.0 sind große Versionssprünge.

### Abschied
- Sable Player Ragdoll
- Ragdoll Reactions

### Config-Änderungen
**Neue Optionen aus aktualisierten Mods**
- Greased Gears: Die Flush-Schutzfunktionen für Overpressure, Coasters und SeeU sind an, ein Debug-Log dafür ist aus.
- Starcatcher: neue Client-Optionen für das Hit-Timing, die Einheiten von Fischgröße und -gewicht, die Reihenfolge des Guides sowie Position und Skalierung des Minispiels und seiner Einblendungen.
- libtooltips: Ein Hinweis zum Gedrückthalten von Shift ist an, und die Standardfarbe wird jetzt als Hex-Text geschrieben.
- Moonlight: Der Config-Bildschirm zeigt eine Kachel für jede installierte Mod mit Config-Bildschirm (an).
- Starter Kit: Eine Option für FTB Team Bases (aus) ersetzt die für FTB Team Islands.

### Mod-Regal
24 Mods wurden aktualisiert.

- **BCLib:** `21.0.32` → `21.0.33`
- **Better End:** `21.0.42` → `21.0.43`
- **Better Nether:** `21.0.33` → `21.0.34`
- **Collective:** `8.92` → `8.95`
- **CreativeCore:** `2.13.57` → `2.13.58`
- **DH Turbo:** `1.6.4` → `1.6.5`
- **Diegesis:** `1.0.0-beta.24` → `1.0.0-beta.25`
- **Drippy Loading Screen:** `3.2.0` → `3.2.1`
- **Fast IP Ping:** `1.0.12` → `1.0.13`
- **Fancy World Animations:** `1.3.10` → `1.3.10-patch.1`
- **Greased Gears:** `0.9.0` → `0.9.2`
- **Hands-On Delight:** `1.9.1` → `1.10.0`
- **Hands-On Let's Do:** `1.3.3` → `1.3.4`
- **libtooltips:** `3.0` → `4.0`
- **Moonlight:** `3.9.4` → `3.9.5`
- **Optimized Block Entities:** `1.2.16` → `1.2.16-patch.1`
- **Reflex:** `1.1.6` → `1.2.0`
- **REMI:** `4.9.2` → `4.9.3`
- **Sophisticated Backpacks:** `3.26.26.2281` → `3.26.27.2292`
- **Sophisticated Storage:** `1.6.27.2261` → `1.6.28.2278`
- **Starcatcher:** `4.4` → `5.0`
- **Starter Kit:** `9.0` → `9.1`
- **WorldWeaver:** `21.0.35` → `21.0.36`
- **WunderLib:** `21.0.11` → `21.0.12`

## 1.7.1 (2026-12-11)

*Ein kleiner Patch, der dafür sorgt, dass die Video-Werkzeuge von Vista wirklich im Pack ankommen.*

### Behoben
- Die ffmpeg-Werkzeuge von Vista, die 1.7.0 als mitgeliefert aufgeführt hat, fehlten in den Pack-Dateien. Sie sind jetzt dabei, sodass das Wave Gate direkt funktioniert.

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

### Mod-Regal
Es wurden keine Mods aktualisiert.

## 1.7.0: Fresh Cargo (2026-12-11)

*Hallo, Farbounder! Frische Fracht ist da: Das Pack sieht dank Distant Horizons 3.4.1 und DH Turbo viel weiter, eine Kiste neuer Mods landet am Dock und zehn neue Quests warten im Questbuch. Obendrein haben 71 Mods ein Update bekommen.*

### Segel setzen
- **Distant Horizons 3.4.1 und DH Turbo.** Der Horizont wurde aktualisiert, und DH Turbo erzeugt ferne Landschaft direkt aus dem Weltrauschen.
- **Neue Mods.** Create Avionics, Vista, Create: Overpressure, Woodworks, Sable Player Ragdoll, Ragdoll Reactions und Create Diagram kommen ins Pack.
- **10 neue Quests.** Darunter Air Mail, Prime Time, Drive-In und Slide Show, in Supply Chain, Off Duty und Clockwork.

### Neu an Bord
- DH Turbo 1.6.4: erzeugt ferne Landschaft für Distant Horizons aus dem Weltrauschen
- Create Avionics 0.7.0: ComputerCraft-Peripheriegeräte für Create: Simulated und Create: Aeronautics
- Vista 6.0.4: Fernseher und Kameras, um einen anderen Ort aus der Ferne zu beobachten
- Create: Overpressure 0.1.7.4: Rohrpost für Items und Gleitschienen
- Sable Player Ragdoll 0.8.1: physikgesteuerte Ragdolls für Spieler
- Ragdoll Reactions 0.8.0: lässt dich zur Ragdoll werden, wenn du abstürzt, hart bremst oder bei hohem Tempo scharf abbiegst
- Create Diagram 0.2.1: ein Flussdiagramm-Editor im Spiel, mit dem du deine Fabriken planst
- Woodworks 4.0.2: ein Sägewerk und mehr Holzvarianten
- Blueprint 8.2.2 und Asphodel API 1.4.3: Bibliotheken für andere Mods
- Iris Bonk 0.1.5, Veil Bonk 0.3.2, Iris Shader Folder 1.4.5, Sable Fix Mod 1.1.0, Let It Walk Propulsion Fix 0.1.1 und DnD Aero Compat 1.0.0

### Unter der Haube
- Complementary Reimagined und Complementary Unbound sind auf r5.10.1 mit Euphoria Patcher 1.11.6 umgezogen. Die Farbound-Shader-Presets wurden darauf neu gebaut.
- Selling Bin 2.0, SSRD 2.1.1 Beta, Redirected 2.0 und Player Animation Lib 2.0 sind große Versionssprünge.
- Die REMI-Stack-Groups wurden überarbeitet: Es gibt neue gemeinsame Gruppen, und Woodworks und einige andere Mods haben eigene bekommen.
- Eisendraht wird jetzt direkt aus einem Eisenbarren gesägt. Vorher konnte das Sägen eines Eisenblechs stattdessen eine Create-Motorbaugruppe starten, statt Draht zu liefern.
- Rezepte mit Kabeljau, Lachs oder Tropenfisch akzeptieren auch die passenden Starcatcher-Fische.
- Doppelte Flüssigkeiten sind im Rezeptbrowser ausgeblendet. Es ändert sich nur die Anzeige.
- Die Beitrittshinweise von Overpressure und Veinminer sind abgeschaltet.
- Refined Torches ist auf 2.2.1 und die Fresh-Animations-Erweiterungen sind auf 1.10.2 gewechselt.
- Die ffmpeg-Werkzeuge von Vista werden mit dem Pack geliefert.

### Abschied
- Create Dynamic Light
- Distant Horizons SeedGen wird weiter mitgeliefert, ist aber deaktiviert

### Config-Änderungen
**Server**
- Create Propulsion: Lava als Triebwerks-Treibstoff hat jetzt einen eigenen Eintrag.
- Loconautics: neue Grenzen dafür, wie viel Auftrieb einen Waggon von der Schiene hebt, und für Schienenenden.
- Cosmonautics: Der Magnetic Stabilizer ist jetzt der Gyrodyne (Stärke 100), und das Jetpack beschleunigt sanfter.
- Starcatcher: Die Obergrenze der Fangwert-Optionen ist jetzt 10.

**Client-Standards**
- Distant Horizons: Der oberste Block ferner Klippen zeigt die Grastextur, und Bambus ist nicht mehr von den Texturen ausgenommen.

**Neue Optionen aus aktualisierten Mods**
- Selling Bin: Mülleimer können einmal am Tag alle Items verkaufen (aus), und die Lagergröße ist auf 1728 Items gesetzt. Die Preisanzeige im Client hat neue Optionen.
- Starcatcher: eine Einblendung der gefangenen Fische über der Hotbar (an).
- Fetzi's Displays: eine maximale Item-Skalierung von 500.

**Neue Configs**
- Blueprint, Create Avionics, DH Turbo, DnD Aero Compat, Iris Bonk, Iris Shader Folder, Let It Walk Propulsion Fix, Overpressure, Ragdoll Reactions, Sable Fix Mod, Sable Player Ragdoll, SSRD, Vista und Woodworks.
- Epic Structures Villages: Platzierungs- und Schalteroptionen für die Strukturen.

### Mod-Regal
71 Mods wurden aktualisiert.

- **Ambient Sounds:** `6.3.11` → `6.3.12`
- **Amendments:** `2.3.4` → `2.3.6`
- **Balm:** `21.0.67` → `21.0.68`
- **Bandwidth Optimizer:** `5.10.33.161` → `5.10.35.170`
- **BCLib:** `21.0.31` → `21.0.32`
- **Better End:** `21.0.40` → `21.0.42`
- **Better Nether:** `21.0.31` → `21.0.33`
- **Client Tweaks:** `21.1.15` → `21.1.16`
- **Collective:** `8.88` → `8.92`
- **Colorwheel:** `1.3.2` → `1.3.3`
- **Continuity:** `3.0.12` → `3.0.13`
- **Cosmonautics:** `26.08.307` → `26.12.310`
- **Create Advanced Optimization:** `1.6` → `1.7`
- **Create Lazy Tick:** `2.7.35` → `2.7.36`
- **Critters and Companions:** `2.7.0` → `2.7.1`
- **Curios:** `9.5.1` → `9.6.1`
- **Diegesis:** `1.0.0-beta.21` → `1.0.0-beta.24`
- **Distant Horizons:** `3.3.3` → `3.4.1`
- **Drippy Loading Screen:** `3.1.5` → `3.2.0`
- **Entity Culling:** `1.12.2` → `1.12.3`
- **Entity Model Features:** `3.3.15` → `3.3.16`
- **Entity Texture Features:** `7.2.8` → `7.2.9`
- **Epic Structures Dungeons:** `1.2.5` → `1.2.9`
- **Euphoria Patcher:** `1.11.2` → `1.11.6`
- **Extreme Sound Muffler:** `3.57` → `4.07`
- **FancyMenu:** `3.11.0` → `3.11.2`
- **Fetzi's Displays:** `1.1.1` → `1.2.0`
- **Flerovium:** `1.2.0` → `1.1.2`
- **Flowery Mooblooms:** `3.0.3` → `3.0.4`
- **Friends & Foes:** `5.0.6` → `5.0.7`
- **Fusion:** `1.3.16` → `1.3.17`
- **Greased Gears:** `0.8.1` → `0.9.0`
- **Hands-On Delight:** `1.8.0` → `1.9.1`
- **Hands-On Let's Do:** `1.3.2` → `1.3.3`
- **HAPI:** `1.2.0` → `1.2.1`
- **Hybrid Aquatic:** `1.7.4` → `1.7.5`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.5` → `0.6.6`
- **Immersive Melodies:** `0.8.5` → `0.8.6`
- **Immersive Overlays:** `1.8.7` → `1.8.9`
- **Iris Search:** `1.8.4` → `1.9.0`
- **Ixeris:** `4.6.11` → `4.7.0`
- **JEI Optimizer:** `1.2.2` → `1.2.3`
- **LDLib2:** `2.2.48` → `2.2.49`
- **Let's Do Blooming Nature:** `1.1.13` → `1.1.15`
- **Let's Do Brewery:** `2.1.14` → `2.1.15`
- **Let's Do Candlelight:** `2.1.16` → `2.1.17`
- **Let's Do Farm & Charm:** `1.1.30` → `1.1.31`
- **Lightspeed:** `2.0.14` → `2.0.16`
- **Loconautics:** `0.1.3BETA` → `0.1.4BETA`
- **Mezz Config:** `0.7.1` → `0.7.3`
- **Modonomicon:** `1.123.2` → `1.123.3`
- **Moonlight:** `3.9.2` → `3.9.4`
- **NERB:** `0.6.2` → `0.6.2.1`
- **Player Animation Lib:** `1.1.6` → `2.0.4`
- **Punchy:** `3.2b` → `3.2c`
- **Punchy Moves:** `1.0.9b` → `1.1`
- **Redirected:** `1.0.0` → `2.0.0`
- **REMI:** `4.9.0` → `4.9.2`
- **Selling Bin:** `1.6` → `2.0`
- **Skin Layers 3D:** `1.11.4` → `1.12.0`
- **Sophisticated Backpacks:** `3.26.23.2263` → `3.26.26.2281`
- **Sophisticated Core:** `1.5.44.2506` → `1.5.49.2524`
- **Sophisticated Inventory Interactions:** `0.1.16.239` → `0.1.17.241`
- **Sophisticated Storage:** `1.6.24.2256` → `1.6.27.2261`
- **Sophisticated Storage In Motion:** `0.10.39.401` → `0.10.40.413`
- **Sound Physics Remastered:** `1.5.2` → `1.5.5`
- **SSRD:** `1.8.8` → `2.1.1-beta`
- **Starcatcher Delight:** `3.2` → `4.0`
- **SuperMartijn642's Core Lib:** `1.1.26b` → `1.1.27`
- **Supplementaries:** `4.1.4` → `4.1.6`
- **WorldWeaver:** `21.0.34` → `21.0.35`

*Frische Fracht, weite Horizonte. Wir sehen uns da draußen!*
*Tim*

## 1.6.4 (2026-12-03)

*Ein schneller Patch, der die Standardeinstellungen wieder dorthin legt, wo sie hingehören.*

### Behoben
- Der Ordner mit den Standardeinstellungen, der in 1.6.3 entfernt wurde, war aus Versehen weg. Er ist zurück: Standard-Optionen, Serverliste, Distant-Horizons- und Iris-Standards und die Kopien der Shader-Presets.

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

### Mod-Regal
Es wurden keine Mods aktualisiert.

## 1.6.3 (2026-12-03)

*Ein Aufräum-Patch, der Altlasten entfernt und die Reihenfolge der Ressourcenpakete geraderückt.*

### Unter der Haube
- Der zusätzliche Ordner mit Standardeinstellungen (Standard-Optionen, Serverliste, Distant-Horizons- und Iris-Standards und eine zweite Kopie der Shader-Presets) wird nicht mehr mitgeliefert.
- Übrig gebliebene Config-Sicherungsdateien (.bak) werden nicht mehr mitgeliefert.
- Die kleinen Platzhalter-Textdateien der Shader-Presets sind entfernt.

### Config-Änderungen
**Geänderte Configs**
- Paxi: Die Ladereihenfolge der Ressourcenpakete führt jetzt die Fresh-Animations-Pakete (samt Erweiterungen und FreshCompats) sowie die Pakete von Drodi und Bray auf, und Refined Buckets zeigt auf 3.0.

### Mod-Regal
Es wurden keine Mods aktualisiert.

## 1.6.2 (2026-12-03)

*Ein Patch mit ein paar neuen Helfern, einem frischen Starcatcher und einem Bündel an Mod-Updates.*

### Neu an Bord
- libtooltips 3.0: eine Bibliothek, die andere Mods für Tooltips nutzen.
- Selling Bin 1.6: eine neue Mod zum Verkaufen von Items.
- SSRD 1.8.8: eine Erweiterung für Distant Horizons, die Physik-Konstruktionen behandelt.
- Fancy Tab Sections 6.2.1: eine Abhängigkeit von Starcatcher.

### Unter der Haube
- Complementary Reimagined und Complementary Unbound r5.10 gibt es wieder als Downloads, sodass die Farbound-Shader-Presets wieder funktionieren.
- Die Ressourcenpakete Fresh Animations samt Erweiterungen, FreshCompats und die Pakete von Drodi und Bray sind jetzt in den Pack-Dateien statt als Downloads.

### Config-Änderungen
**Neue Configs**
- Distant Horizons: ist jetzt eine Standard-Config des Packs, mit ausgeschaltetem Logging.

### Mod-Regal
10 Mods wurden aktualisiert.

- **Amendments:** `2.3.2` → `2.3.4`
- **Copper Overthrow:** `1.1.0` → `1.1.1`
- **Create Lazy Tick:** `2.7.34` → `2.7.35`
- **Create Propulsion:** `2.0` → `2.1`
- **CreativeCore:** `2.13.56` → `2.13.57`
- **Diegesis:** `1.0.0-beta.19.4` → `1.0.0-beta.21`
- **Epic Structures Villages:** `2.0.0` → `2.0.1`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.3` → `0.6.5`
- **Moonlight:** `3.9.0` → `3.9.2`
- **Starcatcher:** `3.3.10` → `4.4`

## 1.6.1 (2026-12-01)

*Ein kleiner Patch, der den Blick zum Horizont öffnet und ein paar Pakete und Tabs aufräumt.*

### Neu an Bord
- Distant Horizons 3.3.3: zeichnet ferne Landschaft in reduziertem Detail, sodass du weit über die normale Sichtweite hinaus siehst.
- Distant Horizons SeedGen 0.9.1: eine Erweiterung für Distant Horizons, die mit dem Weltseed arbeitet.
- EMI Recipe Sharing 1.0.4: eine EMI-Erweiterung, mit der du Rezepte im Chat teilst.

### Unter der Haube
- Complementary Reimagined und Complementary Unbound r5.10 werden nicht mehr als eigene Downloads geliefert.
- Die Stack-Groups von REMI wurden überarbeitet.
- Die Kupferlaternen von Copper Overthrow sind entfernt, weil sie vorhandene doppelt haben.
- Tab Tailor hat Tabs für Trade Works und Fetzi's Displays bekommen.
- Die Standard-Config von Iris wird nicht mehr mitgeliefert.

### Config-Änderungen
**Neue Optionen aus aktualisierten Mods**
- Punchy Moves: neue Gesichtsoptionen.
- Fetzi's Displays: neue Option für eine Chatnachricht.

**Neue Configs**
- Distant Horizons: ein Renderradius von 256 Chunks, mittlere Qualität und standardmäßig ausgeschaltetes Rendering.

### Mod-Regal
3 Mods wurden aktualisiert.

- **Bandwidth Optimizer:** `5.10.33.160` → `5.10.33.161`
- **GeckoLib:** `4.9.5` → `4.9.6`
- **Moonlight:** `3.8.5` → `3.9.0`

## 1.6.0: Thrust & Throttle (2026-11-30)

> [!IMPORTANT]
> Die Blitzableiter von Friends & Foes sind in diesem Update entfernt, weil Vanilla Backport schon eigene mitbringt. Sie verschwinden aus bestehenden Welten und Inventaren. Bitte sichere vor dem Update deine Welten.

*Ahoi, Farbounder! Wirf die Triebwerke an, such dir den Shader, der zu deinem Rechner passt, und lies die Welt von einem Display ab. Das Questbuch ist wieder gewachsen, und das Pack läuft jetzt auf NeoForge 21.1.268.*

### Segel setzen
- **Create Propulsion 2.0.** Die Triebwerke wurden gründlich überarbeitet: Die Abgasfahne lässt sich als Partikel, mit einem Shader oder als blockige Voxel-Fahne zeichnen, der Schub wurde neu abgestimmt, und die neuen Tablet-Apps können Kamerabilder zeigen.
- **Farbound-Shader-Presets.** Drei fertige Looks, Low, Medium und High, gebaut auf Complementary Reimagined und Euphoria Patches. Medium ist der neue Standard.
- **Neue Mods.** Fetzi's Displays, Trade Works, Better Beacons, Hands-On Let's Do und Bandwidth Optimizer kommen ins Pack.
- **15 neue Quests.** Darunter Bogie Nights, Let There Be Light, Laser Focus und Power Up, verteilt auf mehrere Kapitel. Grand Designs, Overland, Skyward, Supply Chain, Through the Flames und Where It Begins wurden überarbeitet.

### Neu an Bord
- Farbound-Shader-Presets: Low, Medium und High
- Fetzi's Displays 1.1.1
- Trade Works 1.0.8
- Better Beacons 2.1.1
- Hands-On Let's Do 1.3.2
- Bandwidth Optimizer 5.10.33.160
- Cerbon's API 1.3.0: eine Bibliothek für andere Mods
- Friends & Foes 5.0.6 bringt den Barnacle

### Unter der Haube
- Das Pack braucht jetzt NeoForge 21.1.268 (vorher 21.1.266).
- Die Säge von Create funktioniert nicht mehr als Steinsäge.
- Die Mehl-, Zwiebel- und Tomatensäcke von Farm & Charm brauchen jetzt Faden.
- Mehrere Gussform-Rezepte von Create Big Cannons und dem Autocannon-Addon wurden überarbeitet.
- Rezeptanpassungen für Möbel, Wege und ein paar andere Mods.
- Greased Gears 0.8.1: Die Chunk-Builder-Threads von Sodium nutzen den Index für dynamisches Licht ebenfalls, sodass das Neuaufbauen von Chunks mit bewegten Lichtern schneller geht.
- Übrig gebliebene Caches und erzeugte Daten werden nicht mehr im Pack mitgeliefert.

### Abschied
- Wither Spawn Animation
- Die Blitzableiter von Friends & Foes, Vanilla Backport behält seine eigenen

### Config-Änderungen
**Server**
- Create: Die Säge funktioniert nicht als Steinsäge (aus).
- Friends & Foes: Die Oxidation der Blitzableiter ist aus, der Barnacle spawnt mit Gewicht 4.
- Create Propulsion: Triebwerks- und Treibstoffwerte für Version 2.0 neu abgestimmt.

**Client-Standards**
- Iris: Der Standard-Shader ist das Farbound Medium Preset.
- Create Propulsion: Triebwerksfahnen werden standardmäßig als Partikel gezeichnet.
- REMI: Kategorisierte Tag-Seiten sind aus.
- Copper Overthrow: Die Brillen-Einblendung ist an.
- Greased Gears: Der Chunk Builder nutzt den Index für dynamisches Licht (an).

**Neue Optionen aus aktualisierten Mods**
- Create Railways Navigator: Option, die Zwischenablage des Computers zu nutzen (aus), und eine experimentelle Korrektur der Wegkosten (aus).
- Amendments: neue Optionen für das Drehen der Schallplatte und die Auswahlanimation.

**Neue Configs**
- Bandwidth Optimizer, Better Beacons, Fetzi's Displays und Hands-On Let's Do.

### Mod-Regal
36 Mods wurden aktualisiert.

- **Amendments:** `2.3.0` → `2.3.2`
- **BadOptimizations:** `2.4.1` → `3.0.1`
- **BCLib:** `21.0.30` → `21.0.31`
- **Controlling:** `19.0.5` → `19.0.7`
- **Copper Overthrow:** `1.0.2` → `1.1.0`
- **Create Connected:** `1.3.3` → `1.3.4`
- **Create Lazy Tick:** `2.7.33` → `2.7.34`
- **Create Propulsion:** `1.1.5` → `2.0`
- **Create Railways Navigator:** `0.10.0` → `0.10.1`
- **Create Ratatouille:** `1.4.0` → `1.4.1`
- **Entity Model Features:** `3.3.12` → `3.3.15`
- **Entity Texture Features:** `7.2.7` → `7.2.8`
- **Fancy Toasts:** `1.5.1` → `1.6.0`
- **Friends & Foes:** `5.0.5` → `5.0.6`
- **GeckoLib:** `4.9.4` → `4.9.5`
- **Greased Gears:** `0.8.0` → `0.8.1`
- **Hands-On Delight:** `1.7.2` → `1.8.0`
- **Immersive Melodies:** `0.8.4` → `0.8.5`
- **Just Enough Items:** `19.76.1.481` → `19.76.1.484`
- **LDLib2:** `2.2.47` → `2.2.48`
- **Lightspeed:** `2.0.7hotfix3` → `2.0.14`
- **ModernFix:** `5.27.27` → `5.28.0`
- **Modonomicon:** `1.123.1` → `1.123.2`
- **Oh The Biomes We've Gone:** `2.6.3` → `2.6.4`
- **Optimized Block Entities:** `1.2.15` → `1.2.16`
- **Petrol's Parts:** `1.3.7` → `1.3.8`
- **Petrolpark:** `1.5.12` → `1.5.14`
- **Random Optimization:** `1.7.7` → `1.8.0`
- **Smart Bounds:** `1.0.0` → `1.1.0`
- **Sophisticated Core:** `1.5.43.2504` → `1.5.44.2506`
- **Sophisticated Storage:** `1.6.22.2244` → `1.6.24.2256`
- **Sophisticated Storage Create Integration:** `0.1.24.252` → `0.1.25.260`
- **Sophisticated Storage In Motion:** `0.10.38.395` → `0.10.39.401`
- **Take a Seat:** `1.0.4` → `1.0.5`
- **VB Compat:** `2.3` → `2.4`
- **WorldWeaver:** `21.0.32` → `21.0.34`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*

## 1.5.4 (2026-11-26)

*Ein kleiner Patch für ein verregnetes Fenster und eine Versionsnummer, die endlich die Wahrheit sagt.*

### Behoben
- Der Update-Check meldete in allen Versionen von 1.5.1 bis 1.5.3 die Version 1.5.0. Er zeigt wieder die richtige Version an.

### Neu an Bord
- Weather Glass 0.6.2: Regen läuft an deinen Fenstern herunter, bei Kälte setzen sich Frost und Schneeflocken auf dem Glas ab, und in trockenen Biomen sammelt sich nach Staubstürmen Sand.

### Unter der Haube
- Greased Gears 0.8.0 beschleunigt dynamisches Licht: Sodium Dynamic Lights sortiert Lichtquellen nach Chunk-Abschnitt und merkt sich das Licht einer Blockposition für den Rest des Frames, sodass eine Abfrage nur nahe Quellen prüft.
- Greased Gears sorgt außerdem dafür, dass Sophisticated Backpacks die Renderdaten eines Rucksacks einmal pro Änderung statt zweimal pro Frame liest.
- Weather Glass wird in den Pack-Dateien statt als Download geliefert.

### Config-Änderungen
**Neue Optionen aus aktualisierten Mods**
- Greased Gears: Räumlicher Index und Frame-Cache für dynamisches Licht sowie der Render-Cache für Rucksäcke sind an, der Prüfmodus für dynamisches Licht ist aus.

**Neue Configs**
- Weather Glass: Atem beschlägt kaltes Glas, Staubstürme sind auf mittlerer Stufe, und das Glas anderer Mods wird automatisch gefunden.

### Mod-Regal
4 Mods wurden aktualisiert.

- **Diegesis:** `1.0.0-beta.19.3` → `1.0.0-beta.19.4`
- **Greased Gears:** `0.7.0` → `0.8.0`
- **Hexalia:** `1.3.8.2` → `1.3.8.3`
- **Lightspeed:** `2.0.7hotfix` → `2.0.7hotfix3`

## 1.5.3 (2026-11-25)

*Ein winziger Patch, der einen Export-Ausrutscher aufräumt und zwei Info-Mods auf den neuesten Stand bringt.*

### Behoben
- Extra Quests hatte sich in 1.5.2 aus Versehen eingeschlichen. Es ist wieder entfernt.

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

### Mod-Regal
2 Mods wurden aktualisiert.

- **Advanced Core Info:** `1.5.0` → `1.6.0`
- **Advanced Loot Info:** `2.5.0` → `2.6.0`

## 1.5.2 (2026-11-25)

*Ein kleiner Patch für geschmeidigere Standardwerte im Client.*

### Config-Änderungen
**Client-Standards**
- SeeU: maximale Renderdistanz 2033 Blöcke (vorher 4272) und Animationsdistanz 651 (vorher 2032).
- Sodium: Chunk-Aufbau wird immer verzögert (vorher null Frames).
- Gnetum: Die Config wird mitgeliefert, die Verteilung der HUD-Updates bleibt an.

## 1.5.1 (2026-11-25)

*Ein kleiner Patch, der die Shader-Standards zurückbringt und ein paar Quest-Belohnungen abstimmt.*

### Unter der Haube
- Mehrere Belohnungstabellen der Quests wurden angepasst.

### Config-Änderungen
**Client-Standards**
- Iris: neue Standard-Config, Shader sind an mit Complementary Reimagined + Euphoria Patches, die Schattenweite beträgt 32.

## 1.5.0: Tow & Tether (2026-11-25)

> [!IMPORTANT]
> Create Food ist in diesem Update entfernt. Die übrigen Lebensmittel, Zutaten und Blöcke verschwinden aus bestehenden Welten und Inventaren. Bitte sichere vor dem Update deine Welten.

*Ahoi, Farbounder! Spann an, bind fest und nimm die ganze Herde mit. Züge haben echtes Gewicht, Erzadern fallen mit einem Schlag, und die Welt ist ein Stück leichter zu überblicken.*

### Segel setzen
- **Create: Towed.** Binde Tiere und Mobs mit Physik-Seilen an deine Fahrzeuge und nimm sie mit auf die Fahrt. Standardmäßig zwei Seile pro Lebewesen.
- **Loconautics.** Züge mit echtem Gewicht. Sie fahren als physikalische Fahrzeuge auf den Schienen, angetrieben von einer Bearing Axle, die aus deinem Stressnetz zieht, und Stationen setzen auch normale Create-Züge zusammen. Noch in der Beta, rechne also mit rauen Kanten.
- **Biome Blends und Terralith Biome Saplings.** Mehr Leben an den Rändern der Welt. Biome Blends ist eine frühe Beta, ein Backup vor dem Update ist also doppelt klug.
- **Veinminer.** Schleich und baue eine ganze Ader mit einem Schlag ab, standardmäßig bis zu 64 Blöcke. Enchanted Veinminer bringt es als Verzauberung.
- **Leichteres Gepäck.** Create Food, Tree Physics und Particle Rain verlassen das Pack. Lies vor dem Update den Hinweis oben.

### Neu an Bord
- Create: Towed 1.3.0
- Loconautics 0.1.3 BETA
- Biome Blends und Terralith Biome Saplings
- Biome Spy: viel schnellere /locate- und Nature-Compass-Suchen
- Veinminer und Enchanted Veinminer
- Let's Do Foundation: die gemeinsame Bibliothek der Let's-Do-Mods

### Unter der Haube
- Ein neues Questkapitel, Hall of Fame, dazu Anpassungen in den meisten anderen Kapiteln.
- Lebensmittelrezepte wurden angepasst, damit alles auch ohne Create Food herstellbar bleibt: Rezepte von Farm & Charm, Cutting Board und Weizenteig, dazu ein Skript, das gemeinsame Zutaten vereinheitlicht.
- Fässer, Kisten und Tabletts von Deco Storage lassen sich mit Kupfernuggets füllen und wieder leeren.
- Die Rezepte für den Small Airplane Engine und den Radar Warning Receiver wurden angepasst.
- Mehrere Belohnungstabellen der Quests wurden überarbeitet.
- Du kannst diesen Changelog jetzt auch im Spiel lesen.

### Abschied
- Create Food
- Tree Physics
- Particle Rain
- Das Ressourcenpaket Fresh Compats
- Die Shader-Erweiterung Supplemental Patches

### Config-Änderungen
**Server**
- Create: Towed: neue Config, ein Lebewesen kann bis zu 2 Seile tragen.
- Loconautics: Stationen setzen sowohl Physik-Züge als auch normale Create-Züge zusammen (beides an).

**Client-Standards**
- REMI: Die Position des Kreativ-Tabs wird gespeichert.
- Punchy: Die Boombox des Music Disc Maker ist ausgenommen.
- Foundation: Kurze Schritt-für-Schritt-Tipps erscheinen oben am Bildschirm, jeder nur einmal.
- TRMT: Die Mipmap-Korrektur ist aus.

**Neue Optionen aus aktualisierten Mods**
- TRMT: neue Optionen für Schnee, freies Umherlaufen und einen Wege-Tempobonus (an).

**Neue Configs**
- Veinminer: höchstens 64 Blöcke pro Ader, Schleichen erforderlich.
- Create: Towed, Loconautics und Biome Blends.

### Mod-Regal
51 Mods wurden aktualisiert.

- **Amendments:** `2.2.7` → `2.3.0`
- **BCLib:** `21.0.29` → `21.0.30`
- **Better End:** `21.0.39` → `21.0.40`
- **Better Nether:** `21.0.30` → `21.0.31`
- **Climbable Ropes:** `2.2.2` → `2.2.3`
- **Collective:** `8.87` → `8.88`
- **Corn Expansion:** `1.3.0` → `1.3.1`
- **Create Aeronautics: Throwable Rope Connector:** `0.5.0` → `0.5.1`
- **Create Diesel Generators:** `1.3.15` → `1.3.16`
- **Create Nuclear:** `2.0.1` → `2.0.2`
- **Create Radar:** `5.1.1` → `5.1.3`
- **CreativeCore:** `2.13.54` → `2.13.56`
- **Diegesis:** `1.0.0-beta.14` → `1.0.0-beta.19.3`
- **Entity Culling:** `1.12.1` → `1.12.2`
- **Fancy World Animations:** `1.3.7-patch.2` → `1.3.10`
- **FancyMenu:** `3.10.0` → `3.11.0`
- **Fruits Delight:** `1.2.14` → `1.2.14+2`
- **GeckoLib:** `4.9.3` → `4.9.4`
- **Hands-On Delight:** `1.6.1` → `1.7.2`
- **HAPI:** `1.1.3` → `1.2.0`
- **Hybrid Birds:** `1.3.3` → `1.3.4`
- **Just Enough Items:** `19.71.0.470` → `19.76.1.481`
- **LDLib2:** `2.2.46.a` → `2.2.47`
- **Let's Do Bakery:** `2.1.11` → `2.1.12`
- **Let's Do Blooming Nature:** `1.1.12` → `1.1.13`
- **Let's Do Brewery:** `2.1.13` → `2.1.14`
- **Let's Do Candlelight:** `2.1.15` → `2.1.16`
- **Let's Do Farm & Charm:** `1.1.29` → `1.1.30`
- **Let's Do Furniture:** `1.1.10` → `1.1.11`
- **Let's Do Meadow:** `1.4.10` → `1.4.11`
- **Let's Do Wilder Nature:** `1.1.8` → `1.1.9`
- **Lightspeed:** `2.0.6hotfix` → `2.0.7hotfix`
- **Moonlight Lib:** `3.8.3` → `3.8.5`
- **OctoLib:** `0.6.3.2` → `0.6.3.3`
- **Offgrid:** `1.0.6` → `1.0.7`
- **Optimized Block Entities:** `1.2.13` → `1.2.15`
- **Particle Effects:** `1.6.0` → `1.7.0`
- **Punchy Moves:** `1.0.9` → `1.0.9b`
- **Quick Pack:** `1.5.1` → `1.5.2`
- **Reese's Sodium Options:** `2.2.4` → `2.2.6`
- **Right Click Harvest:** `4.7.1` → `4.7.2`
- **Scholar:** `1.2.10` → `1.2.11`
- **Sophisticated Backpacks:** `3.26.22.2257` → `3.26.23.2263`
- **Sophisticated Core:** `1.5.39.2489` → `1.5.43.2504`
- **Sophisticated Storage:** `1.6.20.2239` → `1.6.22.2244`
- **Sophisticated Storage Create Integration:** `0.1.23.246` → `0.1.24.252`
- **Supplementaries:** `4.1.3` → `4.1.4`
- **TRMT:** `0.5.1` → `0.6`
- **WorldWeaver:** `21.0.31` → `21.0.32`
- **Youkai's Feasts:** `1.1.2` → `1.1.3`
- **Zeta:** `1.1-40` → `1.1-41`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*

## 1.4.0: Bait & Barrel (2026-11-20)

*Ahoi, Farbounder! Wirf die Angel aus, lass ein Fass gären, koche mit eigenen Händen und tanke das Schiff an einer richtigen Zapfsäule. Die Kombüse ist voller geworden, das Questbuch länger und die Küchenregale aufgeräumter.*

### Segel setzen
- **Angeln mit Starcatcher.** Ein komplettes Angelsystem mit Fischen zum Sammeln, dazu Starcatcher's Delight fürs Kochen und eine Brücke zu den Fischen von Hybrid Aquatic.
- **Mit den Händen kochen.** Hands-On Delight macht aus der Küche von Farmer's Delight Stationen, an denen du in der Welt arbeitest, und Brewin' And Chewin' bringt das Fermentieren.
- **Youkai's Feasts.** Essen und Kochutensilien im Touhou-Stil für die Speisekammer.
- **Iron's Arms 'n Artifice.** Feuerwaffen im historisch-fantastischen Stil für den Artificer in dir.
- **Create: Western Pump.** Eine richtige Zapfsäule. Häng den Schlauch an einen Tank oder ein Fahrzeug, und er bleibt sogar an Aeronautics-Luftschiffen hängen, während sie sich bewegen.
- **Über 40 neue Quests.** Vor allem in Anchors Aweigh, Happy Hour und Broadside, und jedes Kapitel hat ein neues Logo.
- **Ein Gegenstand pro Gericht.** Doppelte Lebensmittel und Zutaten aus verschiedenen Mods sind weg, für jedes bleibt ein Gewinner. Lies vor dem Update den Hinweis oben.

### Neu an Bord
- Starcatcher, Starcatcher's Delight und Hybrid Aquatic Starcatcher Compatibility
- Hands-On Delight mit seiner Bibliothek Diegesis
- Brewin' And Chewin'
- Youkai's Feasts
- Iron's Arms 'n Artifice mit seiner Bibliothek Iron's Lib
- Create: Western Pump
- Stabilized: mehr Gyroskop- und Stabilisierungsblöcke für Create Simulated
- Gnetum: verteilt HUD-Updates auf mehrere Frames für flüssigere Performance
- More Culling ist zurück
- Create: Framed Fenster aus Messing, Kupfer und Zink sind wieder verfügbar

### Unter der Haube
- Create Aeronautics 1.3.3 kann Heißluft-Envelopes selbst einfärben, deshalb wurde das eigene Färbe-Rezept von Farbound entfernt.
- Create Radar 5.1.1: Das Zielen der Sable-Kanonen kann jetzt unzerstörbare Blöcke meiden.
- Create Hypertube 0.6.1 hat eine Option für die Röhren-Effekte in der Welt.
- Wenn mehrere Mods denselben Gegenstand hinzufügen, bleibt ein Gewinner: zuerst Farmer's Delight, dann Youkai's Feasts, die Let's-Do-Mods, Starcatcher's Delight, Hybrid Delights, End's und Nether Delight, Create Food und zuletzt More Delight.
- Youkai's Feasts: Die eigenen Hirsche, Thunfische und Krabben spawnen nicht mehr. Ihre besonderen Drops kommen jetzt von den Hirschen von Wilder Nature, den Thunfischen und Krabben von Hybrid Aquatic und der Krabbe von Friends & Foes, und Wildbret kommt von Youkai's Feasts.
- Der Truthahn von Wilder Nature ist weg, Hybrid Birds liefert den Truthahn.
- Schneidebrett-Rezepte wurden an die verbleibenden Gegenstände angepasst.
- Die REMI-Stack-Groups wurden für die neuen Mods und die entfernten Duplikate überarbeitet.
- Music Disc Maker und TT20 liegen jetzt in den Pack-Dateien statt als Download.
- Complementary Reimagined und Unbound sind auf r5.10 aktualisiert, zusammen mit Euphoria Patches 1.11.2.

### Abschied
- Async
- Doppelte Lebensmittel und Zutaten: 12 Gegenstände von Farm & Charm, 24 Kopien von Create Food und weitere Gegenstände von More Delight, Ratatouille, Create Factory, Herbal Brews, Bakery, Rustic Delight, Vinery, Brewery, Fruits Delight, Farmer's Delight und Hybrid Delights
- Truthahn und Wildbret von Wilder Nature sowie seine Donnerbüchse und Munition
- Slippery Copycat von Linear Bearing und das Normal Copycat mit Stufe und Treppe von Sim Copycats

### Config-Änderungen
**Server**
- ServerCore: Die dynamischen Performance-Prüfungen sind aus.
- Wilder Nature: Das Truthahn-Spawn-Gewicht ist 0.
- Create Radar: neue Option, das Zielen der Sable-Kanonen meidet unzerstörbare Blöcke (an).

**Client-Standards**
- Shader: Die eigenen Einstellungen werden wieder mitgeliefert, für Complementary Reimagined und Unbound (TAA und Vignette aus, Wolkenhöhe 348) und für Supplemental Patches (kein Regen über den Wolken, Regenatmosphäre an). Die Iris-Config aus 1.3.5 wird nicht mehr mitgeliefert, deine eigene Shader-Wahl bleibt also erhalten.
- Particle Rain: Partikelmenge 750 (vorher 1500), Sturmdichte 1,2 (vorher 1,5) und leiserer Regen.
- Particle Core: maximale Partikel pro Sheet 8192 (vorher 16384).
- Subtle Effects: weniger Pilzsporen, Pollen und Umgebungspartikel.
- SeeU: maximale Renderdistanz 4272 Blöcke (vorher 8192), Animationsdistanz 2032 und Namensschilder aus.
- Antique Atlas: Chunk-Tick-Limit 20 (vorher 100).
- Lightspeed: Die Startzeit wird angezeigt und Start-Empfehlungen sind aus.

**Neue Optionen aus aktualisierten Mods**
- TT20: Beschleunigung für Warden, Shrieker, Unverwundbarkeitsframes und Item-Abklingzeiten, alle an.
- Create Hypertube: visuelle Röhren-Effekte (an).
- Create Aeronautics: Heißluft-Darstellung in Ballons (an).
- Immersive Melodies: Zum Öffnen des Menüs muss man nicht mehr schleichen.

**Neue Configs**
- Starcatcher, Brewin' And Chewin', Hands-On Delight, Iron's Arms 'n Artifice, Youkai's Feasts, Create: Western Pump und More Culling.

### Mod-Regal
39 Mods wurden aktualisiert.

- **Architectury:** `13.0.11` → `13.0.12`
- **CC: Tweaked:** `1.121.0` → `1.122.0`
- **Cinematic Respawn:** `1.4.3` → `1.5.0`
- **Collective:** `8.86` → `8.87`
- **Complementary Reimagined:** `r5.9.3` → `r5.10`
- **Complementary Unbound:** `r5.9.3` → `r5.10`
- **Continuity:** `3.0.11` → `3.0.12`
- **Create Aeronautics:** `1.3.2` → `1.3.3`
- **Create Aeronautics: Encased Fluid Pipes:** `1.0.7` → `1.0.8`
- **Create Aeronautics: Throwable Rope Connector:** `0.4.3` → `0.5.0`
- **Create Encased:** `1.10.1` → `1.10.1-fix1`
- **Create Flight Control:** `0.8.3` → `0.8.5`
- **Create Hypertube:** `0.6.0` → `0.6.1`
- **Create Radar:** `5.0.3` → `5.1.1`
- **Create: Coasters Simulated:** `0.1.5` → `0.1.6`
- **Euphoria Patcher:** `1.10.5` → `1.11.2`
- **Fancy World Animations:** `1.3.7` → `1.3.7-patch.2`
- **Friends & Foes:** `5.0.4` → `5.0.5`
- **Immersive Melodies:** `0.8.2` → `0.8.4`
- **Just Enough Items:** `19.70.0.469` → `19.71.0.470`
- **Kerria:** `1.3.2` → `1.4.0`
- **Kotlin for Forge:** `5.12.0` → `5.13.0`
- **Lightspeed:** `2.0.5+hotfix` → `2.0.6hotfix`
- **Modonomicon:** `1.123.0` → `1.123.1`
- **Optimized Block Entities:** `1.2.1-patch.1` → `1.2.13`
- **Particle Rain:** `4.0.3` → `4.0.4`
- **Raise Sound Limit Simplified:** `1.1.17` → `1.1.18`
- **REMI:** `4.8.4` → `4.9.0`
- **Right Click Harvest:** `4.7.0` → `4.7.1`
- **Sophisticated Backpacks:** `3.26.21.2249` → `3.26.22.2257`
- **Sophisticated Core:** `1.5.35.2473` → `1.5.39.2489`
- **Sophisticated Inventory Interactions:** `0.1.15.233` → `0.1.16.239`
- **Sophisticated Storage:** `1.6.18.2229` → `1.6.20.2239`
- **Spelunkery:** `0.4.4` → `0.4.5`
- **Structure Layout Optimizer:** `1.0.12` → `1.0.13`
- **Subtle Effects:** `1.15.2` → `1.15.3`
- **SuperMartijn642's Core Lib:** `1.1.26a` → `1.1.26b`
- **Supplementaries:** `4.1.1` → `4.1.3`
- **TT20:** `0.8.5` → `0.9.2`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*

## 1.3.5 (2026-11-14)

*Ein Patch, der Every Compat nach schweren Problemen wieder entfernt und ein paar hilfreiche Neuzugänge mitbringt.*

### Behoben
- Mehrere Schneidebrett-Rezepte stritten sich um dieselbe Zutat (Kartoffel, Rind, Brot, Chorusfrucht, Tropenfisch, Pilze und Paprika). Die Versionen von Create Food brauchen jetzt eine Axt, die gewürfelten Kartoffeln von More Delight eine Schaufel, und das Messer bleibt bei den Rezepten der anderen Mods.

### Neu an Bord
- Afterburner: Optimierungen für Rendering, Beleuchtung und Speicher
- Async: Multi-Threading für Entitäten
- Tooltips Improved: lange Tooltips werden umgebrochen und scrollbar, mit exakter Haltbarkeit und Ausrüstungsvergleich
- 0Pack2Reload: überspringt Ressourcenpaket-Reloads, wenn sich nichts geändert hat
- Fancy World Animations 1.3.7 ist zurück

### Unter der Haube
- Every Compat hat schwere Probleme verursacht und ist deshalb wieder raus, samt den Schwestermods Stone Zone und Gems Realm.
- Die REMI-Stack-Groups und die Configs von Mods, die nicht mehr im Pack sind, wurden aufgeräumt.
- Der Download ist deutlich kleiner: etwa 49 MB statt 121 MB, weil übrig gebliebene Caches und Daten nicht mehr dabei sind.
- Async ist noch eine Alpha-Version. Wenn sich Mobs seltsam verhalten, gib uns bitte Bescheid.

### Abschied
- Every Compat, Stone Zone und Gems Realm
- Better Fishing und Enchanted Fishing Line
- Polytone
- GPUTape

### Config-Änderungen
**Client-Standards**
- Iris: neue Standard-Config, Shader sind an mit Complementary Reimagined + Euphoria Patches, die Schattenweite beträgt 32.
- Complementary Reimagined und Supplemental Patches: die eigenen Einstellungen aus 1.3.4 (TAA und Vignette aus, Wolkenhöhe 348, Regen-Anpassungen) werden nicht mehr mitgeliefert.
- NeoForge: die Kontrolle über das frühe Ladefenster ist aus.
- Ressourcenpaket-Reihenfolge: Just 3D Potions 1.2 ist enthalten, und der Eintrag Drigo 3D Lantern's x Punchy passt wieder zum Dateinamen.

**Neue Configs**
- Afterburner: alle Optimierungen sind an.
- Tooltips Improved: Tooltips werden am Cursor umgebrochen, die Haltbarkeit erscheint bei beschädigten Gegenständen und der Ausrüstungsvergleich ist immer an.

**Neue Optionen aus aktualisierten Mods**
- Subtle Effects: Blasen an verzierten Töpfen sind an, die Shrieker-Rotation lässt sich ausschalten.
- Supplementaries: neue Optionen für 2D-Flaggen, die Redstone-Laterne und die neuen Verzauberungen Whimsy und Carousel, dazu ein Schlammball-Effekt für Environmental.

### Mod-Regal
3 Mods wurden aktualisiert.

- **REMI:** `4.8.2` → `4.8.4`
- **Subtle Effects:** `1.15.1` → `1.15.2`
- **Supplementaries:** `4.0.2` → `4.1.1`

## 1.3.4 (2026-11-13)

*Ein kleiner Patch für die Versionsnummer und ein paar Shader-Standards.*

### Behoben
- Die Update-Prüfung meldete in 1.3.2 und 1.3.3 die Version 1.3.1. Sie zeigt wieder die richtige Version.
- Extra Quests hatte sich versehentlich in 1.3.3 eingeschlichen. Es ist wieder entfernt.

### Config-Änderungen
**Client-Standards**
- Create JEI Compat: neue Einstellung, die Seitenpfeile bei mehrseitigen Montage-Rezepten sind aus.
- Complementary Reimagined: TAA und Vignette sind aus, die Wolkenhöhe beträgt 348.
- Supplemental Patches: kein Regen über den Wolken, Regenatmosphäre ist an.

## 1.3.3 (2026-11-13)

*Ein kleiner Patch mit ein paar Updates und einem bekannten Gesicht.*

### Neu an Bord
- Extra Quests 2.0.1

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

### Mod-Regal
3 Mods wurden aktualisiert.

- **Continuity:** `3.0.10` → `3.0.11`
- **Entity Culling:** `1.12.0` → `1.12.1`
- **Just Enough Items:** `19.64.0.455` → `19.70.0.469`

## 1.3.2 (2026-11-13)

*Ein kurzer Patch, der den Rezeptbetrachter zurückbringt.*

### Neu an Bord
- Create JEI Compat

### Unter der Haube
- Just Enough Items 19.64.0.455 und JEI Optimizer 1.2.2 sind zurück. EMI bleibt.
- TooManyRecipeViewers, in 1.3.0 hinzugefügt, ist wieder entfernt.

### Abschied
- TooManyRecipeViewers

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

## 1.3.1 (2026-11-13)

*Ein winziger Patch, der einen Export-Ausrutscher aufräumt.*

### Behoben
- More Quest Types hatte sich versehentlich in 1.3.0 eingeschlichen. Es ist wieder entfernt.

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

## 1.3.0: Grain & Grit (2026-11-13)

> [!IMPORTANT]
> In diesem Update wurde Pipes n Physics entfernt, dazu mehrere weitere Mods. Damit gebaute Rohre und die Blöcke und Items der anderen entfernten Mods verschwinden aus bestehenden Welten. Bitte sichere deine Welten vor dem Update. FTB Quests, FTB Teams, FTB Library, FTB XMod Compat, Certain Questing Additions und Extra Quests müssen auf die neueste Version gebracht werden: FTB Quests 2101.1.38, FTB Teams 2101.1.12, FTB Library 2101.1.39, FTB XMod Compat 21.1.14 und Certain Questing Additions 1.2.0.5. Wenn du deine Mods selbst verwaltest oder einen Server betreibst, aktualisiere alle zusammen.

*Ahoi, Farbounder! Jede Holz- und Steinart passt jetzt zusammen, der Rezeptbetrachter hat einen neuen Motor, und ein paar alte Begleiter haben sich verabschiedet. Pack deine Sachen und bring etwas zum Bauen mit nach Hause.*

### Segel setzen
- **Every Compat, Stone Zone und Gems Realm.** Holz-, Stein- und Edelsteinblöcke deiner Mods gibt es jetzt in passenden Varianten, sodass mehr von dem, was du findest, in deine Bauten passt.
- **Pipes n Physics ist weg.** Die Mod hat das Pack verlassen. Lies den Hinweis oben, bevor du updatest.
- **Neuer Rezeptbetrachter-Motor.** Just Enough Items und JEI Optimizer sind raus. TooManyRecipeViewers bringt JEI-Plugin-Unterstützung zu EMI.
- **Klügere Tastenbelegung.** Das Tastenbelegungs-Script wurde neu gebaut, eine Datei pro Mod, sodass eine Änderung nur die betroffenen Mods anfasst und nicht mehr alles zurücksetzt. Das Create-Rotationsmenü liegt jetzt auf R.
- **Angeln und Wohnen.** Better Fishing, Enchanted Fishing Line, Chopper's Delight, Sooty Chimneys und Music Disc Maker ziehen ins Pack ein.
- **Sicherere Rucksäcke.** Andere Spieler können deinen Rucksack standardmäßig nicht mehr öffnen.
- **Create-Aeronautics-Updates.** Physics Gantry 1.2.1 und Toolgun 0.3.9, dazu Punchy 3.2 und Punchy Moves 1.0.9.

### Neu an Bord
- Every Compat, Stone Zone und Gems Realm
- Better Fishing, Enchanted Fishing Line, Chopper's Delight, Sooty Chimneys und Music Disc Maker
- TooManyRecipeViewers
- Neues Resource Pack: Just 3D Potions 1.2

### Unter der Haube
- Das Tastenbelegungs-Script hat jetzt eine Datei pro Mod und eine eigene Versionsnummer pro Mod. Nur Mods mit erhöhter Version werden bei Spielern neu gesetzt, deine eigenen Änderungen bleiben sonst unberührt.
- Doppelte Items wurden weiter aufgeräumt: Stahl-, Bronze- und Platinteile, Kupfernuggets, Kohlestaub und einige Copycat-Blöcke haben jetzt einen einzigen Gewinner.
- Ziegelbrücken von Stone Zone für Better End, Better Nether, Biomes We've Gone und Vanilla Backport sind gesperrt, weil sie ohne Texturen dargestellt werden.
- Petrolpark, Sophisticated Core und Sophisticated Backpacks Create Integration benötigen JEI nicht mehr.
- Die Quest-Mods müssen auf der neuesten Version sein: FTB Quests 2101.1.38, FTB Teams 2101.1.12, FTB Library 2101.1.39, FTB XMod Compat 21.1.14, Certain Questing Additions 1.2.0.5 und Extra Quests.

### Abschied
- Pipes n Physics, Ballast und The Lead Age
- Just Enough Items, JEI Optimizer, AeroPropBlur, Fancy World Animations, More Culling und OptiCore

### Config-Änderungen
**Server**
- Sophisticated Backpacks: Das Öffnen fremder Rucksäcke ist aus.
- Sophisticated Storage: neue Wood-Tank-Einstellungen mit 8000 Kapazität und einem Upgrade-Slot.
- Toolgun: neue Kraft-Einstellungen für die magnetische Survival-Variante und optionale Blocklimits beim Erfassen von Behältern.
- FTB Teams: neue Einstellung für die Gruppengröße, auf 0 gesetzt.
- Item Obliterator: weitere doppelte Metalle, Nuggets und Teile sind gesperrt, wie oben beschrieben.

**Client-Standards**
- Bad Optimizations: Partikelmanager-Optimierung und Entity-Renderer-Caching sind aus.
- Flerovium: Entity-Rückseiten-Culling und Terrain-Partikelreduzierung sind aus.
- Async Particles: neue Optionen für vereinfachtes Himmelslicht und Partikelsturm.
- Create: Extra Casing: Die Startmeldung ist aus.
- Create-Taste: Rotationsmenü auf R.

**Resource Packs**
- Hinzugefügt: Just 3D Potions 1.2.

### Mod-Regal
45 Mods wurden aktualisiert.

- **Apple Wood Rebarked:** `1.2.2` → `1.2.3`
- **BCLib:** `21.0.28` → `21.0.29`
- **Battle Music:** `1.2.2` → `1.2.3`
- **Climbable Ropes:** `2.2.0` → `2.2.2`
- **Collective:** `8.81` → `8.86`
- **Continuity:** `3.0.9` → `3.0.10`
- **Copycats:** `3.0.9` → `3.0.11`
- **Create Aeronautics Physics Gantry:** `1.1.1` → `1.2.1`
- **Create Aeronautics: Toolgun:** `0.3.8` → `0.3.9`
- **Create Encased:** `1.10.0-fix1` → `1.10.1`
- **Create Nuclear:** `2.0.0` → `2.0.1`
- **CreativeCore:** `2.13.52` → `2.13.54`
- **EMF Compat: Core:** `2.3.2` → `2.4.0`
- **EMF Compat: Create:** `2.1.0` → `2.1.1`
- **EMF Compat: Exposure:** `1.0.0` → `1.0.1`
- **EMF Compat: Gliders:** `2.0.0` → `2.0.1`
- **EMF Compat: Supplementaries:** `1.1.1` → `1.1.2`
- **EMF Compat: WATUT:** `1.0.0` → `1.1.0`
- **Enhanced Boss Bars:** `1.1.2` → `1.1.3`
- **Enhanced Celestials 2: Core:** `2.0.3.3` → `2.0.3.4`
- **Enhanced Celestials 2: Default Lunar Events:** `2.0.1.3` → `2.0.1.4`
- **Enhanced Celestials 2: Shaders:** `2.0.0.3` → `2.0.0.4`
- **Entity Culling:** `1.11.3` → `1.12.0`
- **Envelope:** `0.8.1` → `0.8.2`
- **Exposure:** `1.9.19` → `1.9.21`
- **FancyMenu:** `3.9.14` → `3.10.0`
- **Immersive Overlays:** `1.8.6` → `1.8.7`
- **LDLib2:** `2.2.45` → `2.2.46.a`
- **Mezz Config:** `0.6.9` → `0.7.1`
- **Moonlight Lib:** `3.8.1` → `3.8.3`
- **Not Enough Recipe Book:** `0.4.3` → `0.6.2`
- **Oh The Trees You'll Grow:** `5.3.5` → `5.3.6`
- **OctoLib:** `0.6.2` → `0.6.3.2`
- **Offgrid:** `1.0.4` → `1.0.6`
- **Polytone:** `5.3.4` → `5.3.8`
- **Punchy:** `3.1b` → `3.2b`
- **Punchy Moves:** `1.0.7` → `1.0.9`
- **REMI:** `4.8.1` → `4.8.2`
- **Random Optimization:** `1.7.6` → `1.7.7`
- **Right Click Harvest:** `4.6.1` → `4.7.0`
- **SeeU:** `0.9.5` → `0.9.6`
- **Sophisticated Backpacks:** `3.26.20` → `3.26.21`
- **Sophisticated Core:** `1.5.28` → `1.5.35`
- **Sophisticated Storage:** `1.6.16` → `1.6.18`
- **WorldWeaver:** `21.0.30` → `21.0.31`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*

## 1.2.5 (2026-11-06)

*Ein Aufräum-Patch nach zwei Export-Pannen. Sorry für das Durcheinander.*

### Behoben
- In 1.2.4 fehlten die KubeJS-Scripts. Sie sind zurück, sodass Rezepte, Tastenbelegungen und die übrigen Farbound-Scripts wieder funktionieren.

### Unter der Haube
- More Quest Types, in 1.2.3 hinzugefügt, ist wieder entfernt.
- Die Punchy-Moves-Tasten aus 1.2.3 bleiben: Kameraeinstellungen auf Pfeil hoch, Emote-Rad auf Pfeil runter, eigene Kamera auf Pfeil rechts und Orbit-Kamera auf Pfeil links.

### Abschied
- More Quest Types

### Config-Änderungen
- KubeJS-Scripts werden wieder mit dem Pack ausgeliefert.
- Iris, Punchy und Punchy Moves bleiben Standardwerte, wie in 1.2.4.

## 1.2.4 (2026-11-06)

*Ein ruhiger Patch, der dir deine eigenen Einstellungen zurückgibt.*

### Unter der Haube
- Die Einstellungen von Iris, Punchy und Punchy Moves werden wieder als Standardwerte mitgeliefert. Sie werden nur bei einer frischen Installation kopiert und überschreiben nicht mehr, was du selbst eingestellt hast.
- Keine Mod-Änderungen in dieser Version.

### Config-Änderungen
- Iris, Punchy und Punchy Moves: von Pack-Dateien zurück zu Standardwerten verschoben.

## 1.2.3 (2026-11-06)

*Ein kleiner Patch mit Kamera-Tasten und ein paar Updates.*

### Neu an Bord
- More Quest Types

### Unter der Haube
- Punchy Moves hat jetzt Standard-Tastenbelegungen: Kameraeinstellungen auf Pfeil hoch, Emote-Rad auf Pfeil runter, eigene Kamera auf Pfeil rechts und Orbit-Kamera auf Pfeil links. Die übrigen Tasten bleiben unbelegt. Deine Tastenbelegung wird nach dem Update noch einmal auf die Farbound-Standards gesetzt.

### Config-Änderungen
- Iris: Das Preset mit Complementary Reimagined und Euphoria Patches wird als Pack-Datei mitgeliefert. Es kann deine Shader-Auswahl einmalig zurücksetzen.
- Tastenbelegung: Die Marke für die einmalige Anwendung wurde erhöht, damit alle die neuen Punchy-Moves-Tasten bekommen.

### Mod-Regal
2 Mods wurden aktualisiert.

- **Punchy Moves:** `1.0.6-hotfix` → `1.0.7`
- **Reflex AntiLag:** `1.1.5` → `1.1.6`

## 1.2.2 (2026-11-05)

*Ein kleiner Patch für Punchy und ein aufgeräumteres Menü.*

### Behoben
- Die Einstellungen von Punchy und Punchy Moves werden jetzt als Pack-Dateien mitgeliefert, damit auch bestehende Installationen sie erhalten.

### Config-Änderungen
- Punchy: neue Tastenbelegung "Map Look" auf G, dazu die mitgelieferten Einstellungen von Punchy und Punchy Moves.
- FancyMenu: Das Anpassungs-Overlay ist ausgeblendet.
- Keine Mod-Änderungen in dieser Version.

## 1.2.1 (2026-11-05)

*Ein kurzer Patch, der die Scripts wieder an Bord holt.*

### Behoben
- In 1.2.0 fehlten die KubeJS-Scripts, daher wurden eigene Rezepte und Tastenbelegungen nicht geladen. Sie sind wieder da.

### Unter der Haube
- Neue Rezepte zum Recyceln von Copycats und zum Verdichten von Waben.
- Die Rezepte für Glider-Upgrades wurden aktualisiert.
- Keine Mod-Änderungen in dieser Version.

### Config-Änderungen
- KubeJS-Scripts werden wieder mit dem Pack ausgeliefert.

## 1.2.0: Hearth & Hull (2026-11-05)

> [!IMPORTANT]
> In diesem Update wurden mehrere Mods entfernt, darunter Construction Wand und Scribble. Ihre Items verschwinden aus bestehenden Welten. Bitte sichere deine Welten vor dem Update.

*Ahoi, Farbounder! Dreiunddreißig neue Quests, mehr Create in Küche und Werkstatt und ein Download, der nur noch halb so groß ist. Zeit, in See zu stechen und mit ein paar Geschichten heimzukommen.*

### Segel setzen
- **33 neue Quests.** Neue Stationen für deine Reise, von der Küche bis zur Werft. Sieben Quests der aufgegebenen Orgel-Questreihe sind entfallen.
- **Ratatouille.** Mehr Create-Kochen für die Heimküche.
- **Create: Extra Casing und Simulated Copycats.** Mehr Blöcke für den Bau von Fahrzeugen und Basen.
- **Create-Aeronautics-Updates.** Toolgun 0.3.8, Transmission & Linkage 0.2.9 und Physics Gantry 1.1.1.
- **Punchy 3.1 und Punchy Moves.** Neue Kameraoptionen für Leitern, Zäune, Elytra und Bögen, standardmäßig aus.
- **Trash Cans und Copper Overthrow.** Zwei neue Ergänzungen für deine Basis.
- **Halber Download.** Das Pack ist von etwa 82 MB auf 41 MB geschrumpft.
- **Längere Tage.** Ein Tag dauert jetzt 30 Minuten.

### Neu an Bord
- Ratatouille, Create: Extra Casing, Aeronautics: Simulated Copycats, Create More: Parallel Pipes und Create: Advanced Optimization
- Punchy Moves, Trash Cans, Copper Overthrow, Scholar und Offgrid
- Bobber Detector, OptiCore, Flerovium, ThreatenGL und fuck Sable

### Unter der Haube
- Sophisticated Storage sprang von 1.6.10 auf 1.6.16 und Sophisticated Core von 1.5.19 auf 1.5.28.
- Überarbeitete Questkapitel: Anchors Aweigh, Clockwork, Grand Designs, Kitchen Confidential, More Chests Moooore, Off Duty, Skyward, Survival Kit und Where It Begins.
- Die Standarddateien wurden verschlankt, was den Großteil der kleineren Downloadgröße ausmacht.
- Der FancyMenu-Changelogtext wurde entfernt.

### Abschied
- Async, Animated Hearts, Construction Wand und Scribble
- Not Enough Animations samt EMF-Compat, Effect Descriptions und Sophisticated GUI

### Config-Änderungen
**Server**
- Better Days: Die Tageslänge wird jetzt in Minuten angegeben, 30 pro Tag (vorher ein Verhältnis von 20 Minuten).
- Collective: Befehle der Serilum-Mods fragen zuerst nach Bestätigung.
- Amendments: Getragene Behälter lassen sich mit der Nebenhand aufheben, mit Aufhebe-Sound und zusätzlichen Partikeln.
- Item Obliterator: Die Energy und Ultimate Trash Cans sind gesperrt.
- U-Boot-Rumpf: Laternen von Copper Overthrow hinzugefügt.

**Client-Standards**
- Flywheel: Lichtglättung ist Tri-Linear (vorher Smooth).
- Sodium Dynamic Lights: Blockentitäten leuchten nicht mehr.
- Pipes n Physics: Flüssigkeitsoberfläche mit Auflösung 16 (vorher 64), Flywheel-Tankdarstellung aus.
- Subtle Effects: Manche Effekte erscheinen nur in passenden Lebensraum-Biomen.
- Dungeon Config: Der Titelbildschirm-Button ist aus.
- Particle Rain: neues Config-Layout, Dichteeinstellungen wurden umbenannt.

**Resource Packs**
- Hinzugefügt: Fluid & Foolish 1.0.1 und HyperPunchy 2.8.
- Entfernt: Bray's Zombie Overhaul, Drodi's Blazes, Drodi's Illagers und das Fresh-Animations-Spielerpack.

### Mod-Regal
32 Mods wurden aktualisiert.

- **Almanac:** `1.26.10.3` → `1.26.11.1`
- **Amendments:** `2.2.4` → `2.2.7`
- **Balm:** `21.0.66` → `21.0.67`
- **CC: Tweaked:** `1.120.2` → `1.121.0`
- **Collective:** `8.68` → `8.81`
- **Colorwheel:** `1.3.0` → `1.3.2`
- **Create Aeronautics Physics Gantry:** `1.1.0` → `1.1.1`
- **Create Aeronautics: Toolgun:** `0.3.6` → `0.3.8`
- **Create Aeronautics: Transmission & Linkage:** `0.2.8` → `0.2.9`
- **CreativeCore:** `2.13.51` → `2.13.52`
- **Data Anchor:** `2.0.0.17` → `2.0.0.18`
- **Entity Texture Features:** `7.2.6` → `7.2.7`
- **Fancy World Animations:** `1.2.31` → `1.3.4`
- **Icy's Better Horses:** `2.1.7` → `2.1.8`
- **Immersive Melodies:** `0.8.0` → `0.8.2`
- **IrisSearch:** `1.8.3` → `1.8.4`
- **Ixeris:** `4.6.10` → `4.6.11`
- **KubeJS:** `2101.7.2-build.377` → `2101.7.2-build.381`
- **LetMeDespawn:** `1.26.10.2` → `1.26.11.1`
- **LowDragLib2:** `2.2.44` → `2.2.45`
- **Modonomicon:** `1.121.0` → `1.123.0`
- **Moonlight Lib:** `3.7.2` → `3.8.1`
- **More Culling:** `1.0.10` → `1.0.11`
- **Optimized Block Entities:** `1.2.0` → `1.2.1-patch.1`
- **Particle Rain:** `4.0.2` → `4.0.3`
- **Punchy:** `3.0` → `3.1b`
- **Reflex AntiLag:** `1.1.3` → `1.1.5`
- **Sophisticated Backpacks:** `3.26.17` → `3.26.20`
- **Sophisticated Core:** `1.5.19` → `1.5.28`
- **Sophisticated Storage:** `1.6.10` → `1.6.16`
- **Sophisticated Storage In Motion:** `0.10.36` → `0.10.38`
- **SuperMartijn642's Core Lib:** `1.1.26` → `1.1.26a`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*

## 1.1.1fix4 (2026-10-30)

*Ein kurzer Patch, der die Scripts wieder an Bord holt.*

### Behoben
- In 1.1.1fix3 fehlten die KubeJS-Scripts. Sie sind wieder enthalten, sodass Rezepte, Tastenbelegungen und die übrigen Farbound-Scripts wie vorgesehen funktionieren.
- Shader sind bei neuen Installationen wieder standardmäßig an, wie vor 1.1.1fix3.

### Config-Änderungen
- KubeJS-Scripts werden wieder mit dem Pack ausgeliefert.
- Iris: Das Preset mit Complementary Reimagined und Euphoria Patches wird wieder mitgeliefert.

## 1.1.1fix3 (2026-10-29)

*Ein kleiner Patch für einen leichteren ersten Start.*

### Unter der Haube
- Shader sind bei neuen Installationen nicht mehr standardmäßig an. Du kannst Complementary Reimagined mit Euphoria Patches weiterhin in den Videoeinstellungen aktivieren.
- Keine Mod-Änderungen in dieser Version.

### Config-Änderungen
- Iris: Das Preset, das Shader standardmäßig aktivierte, wird nicht mehr mitgeliefert.
- Distant Horizons: Die mitgelieferte Config entfällt wieder, das Mod nutzt seine eigenen Standardwerte.

## 1.1.1fix2 (2026-10-29)

*Ein weiterer kleiner Schritt für mehr Stabilität.*

### Behoben
- Player Animation Library wurde auf 1.1.6 zurückgesetzt.
- Ein veraltetes Glider-Script aus älteren Installationen wurde entfernt. Glider-Slot-Tags werden jetzt an einer Stelle verwaltet.

### Config-Änderungen
- Keine Config-Änderungen in dieser Version.

### Mod-Regal
**Downgrade**
- **Player Animation Library:** `2.0.4` → `1.1.6`

## 1.1.1fix (2026-10-29)

*Ein schneller Patch, damit Tastenbelegungen und Distant-Horizons-Einstellungen wieder stimmen.*

### Behoben
- Alte Tastenbelegungs-Scripts aus früheren Versionen konnten mit den neuen Standardwerten kollidieren. Sie werden jetzt geleert, und die Farbound-Tastenbelegung wird nach diesem Update einmal erneut angewendet.
- Die Distant-Horizons-Config fehlte in 1.1.1. Sie ist zurück.

### Config-Änderungen
- Distant Horizons: Der Generator-Plan ist Surface Then Chunks (vorher deaktiviert), und die Warnung bei wenig Arbeitsspeicher beim Start ist aus.
- Tastenbelegung: Die Marke für die einmalige Anwendung wurde erhöht, damit alle die aktuellen Standardwerte bekommen.

## 1.1.1: Eyes on the Horizon (2026-10-29)

> [!IMPORTANT]
> In diesem Update wurden mehrere Content-Mods entfernt. Ihre Items und Blöcke verschwinden aus bestehenden Welten. Bitte sichere deine Welten vor dem Update. Außerdem wird deine Tastenbelegung nach dem Update einmalig auf die neuen Farbound-Standardwerte gesetzt.

*Ahoi, Farbounder! Das Radar sieht weiter, das Pack trägt weniger Ballast, und deine Update-Notizen erscheinen jetzt im Spiel. Zeit, den Himmel abzusuchen und aufzubrechen.*

### Segel setzen
- **Create: Radar 5.0.** Ein großer Sprung: Sable-Schiffe erscheinen als Silhouetten auf dem Radar, dazu gibt es einen neuen Zielcomputer für die automatische Kanonenfeuerung, Düppel (Chaff) und Lautstärkeregler für die Radar-Sounds.
- **Update-Notizen im Spiel.** Modpack Update Checker meldet, wenn eine neue Version da ist, und zeigt, was sich geändert hat.
- **Ein Zuhause für Tastenbelegungen.** Fahrzeuge, Pferde, Voice Chat, Pings und mehr folgen jetzt einem einheitlichen Satz Farbound-Standards.
- **Schlankeres Pack.** Sechzehn Mods sind weg, darunter Async Particles, Chunky, BBE und Create: Copper and Zinc.
- **Ruhigere Server.** ServerCore ist jetzt aktiv, mit niedrigerem Monster-Limit.
- **Frischer Look für Mobs.** Neue Resource Packs für Zombies, Illager und Blazes.
- **Icy's Better Horses 2.1.7.** Pferde können pflügen, einen "Wander"-Befehl beim Absteigen befolgen und Fähigkeits-Banner zeigen.

### Neu an Bord
- Just Enough Items mit JEI Optimizer und IrisSearch
- Modpack Update Checker, Raise Sound Limit Simplified, Cubes Without Borders, Nowheel und Reflex AntiLag
- Battle Music, Animated Hearts, Corn Expansion, Create Furnace Lava Adapter und Simply Create Model
- Optimized Block Entities ist zurück
- Neue Resource Packs: Bray's Zombie Overhaul 1.5, Drodi's Blazes 1.4.1, Drodi's Illagers 5.3.2 und Fresh Weapons and Tools Compat

### Unter der Haube
- Enhanced Celestials 2 nutzt jetzt sein Core-Modul statt Default Lunar Events.
- REMI-Stack-Groups überarbeitet, etwa 100 Dateien weniger als zuvor.
- Fünf Quests, die zu entfernten Mods gehörten, sind weg, sechs Kapitel wurden angepasst, und aus Corner Cafe wurde Cafe Corner.
- Update-Notizen kommen jetzt vom Modpack Update Checker statt vom FancyMenu-Bildschirm.

### Abschied
- Async Particles, BBE, Chunky, Dynamic Sound Culling, Particle Interactions, Chunk Activity Tracker, Does It Tick und SSRD
- Create: Copper and Zinc (die Rezepte für Asurine und Veridium bleiben), Molten Metals, Pipe Organs, Visual Workbench, Peaceful Moon 2, In Control und Supplemental Patches
- Sable Photomancy

### Config-Änderungen
**Server**
- ServerCore ist jetzt aktiv: Dorfbewohner-Lobotomie und dynamische Leistungsprüfung sind an, das Monster-Limit liegt bei 50 (vorher 70), und Glares sowie Rascals von Friends & Foes haben eigene Limits. Das behebt auch die Config-Warnung zu Glares.

**Client-Standards**
- Sodium Extra: Wolkenhöhen-Override ist an (319), System- und Tutorial-Toasts sind aus.
- VanillaBackport: Fallende Blätter und die Schafwoll-Unterschicht sind aus.
- Soft Imprints: Abdruck-Modellkontakt ist aus.
- Punchy: neue Option für Kameraanimationen, standardmäßig an.
- Distant Horizons: Die Config-Datei entfiel in dieser Version und kehrt in 1.1.1fix zurück.

**Neue Optionen aus aktualisierten Mods**
- Create Radar: Einstellungen für Zielcomputer, Düppel, Sable-Silhouetten und Radar-Sounds.
- Amendments: Haustiere folgen Teleports, Blasensäulen gehen durch Gitter.
- Icy's Better Horses: Pflügen, Absteige-Befehl, Radialstil und Fähigkeits-Banner.
- Foundation: Attribut-Symbole. Sophisticated Inventory Interactions: Versatz des Sortierknopfs für den Dekorationstisch.
- Collective: Die Einstellung für die Mob-Drop-Schleife entfällt.

**Resource Packs**
- Hinzugefügt: Bray's Zombie Overhaul 1.5, Drodi's Blazes, Drodi's Illagers 5.3.2, Fresh Weapons and Tools Compat.
- Entfernt: Fresh Animations samt Erweiterungen und Compat-Packs, Beautiful Enchanted Books, die Create-Simple-Storage-Packs, Vocal Villagers und die Fresh-Flower-Pots-Packs.

### Mod-Regal
37 Mods wurden aktualisiert.

- **Amendments:** `2.2.0` → `2.2.4`
- **Better End:** `21.0.38` → `21.0.39`
- **Better Nether:** `21.0.29` → `21.0.30`
- **C2ME:** `0.4.0-alpha.0.123` → `0.4.0-alpha.0.124`
- **Cinematic Respawn:** `1.4.1` → `1.4.3`
- **Collective:** `8.62` → `8.68`
- **Create Encased:** `1.10.0` → `1.10.0-fix1`
- **Create Flight Control:** `0.7.7` → `0.8.3`
- **Create Lazy Tick:** `2.7.31-6.0.10` → `2.7.33-6.0.10`
- **Create Radar:** `0.4.9.4` → `5.0.3`
- **Enhanced Celestials 2:** Default Lunar Events `2.0.1.3` → Core `2.0.3.3`
- **Envelope:** `0.8.0` → `0.8.1`
- **ExtraLib:** `3.2.2` → `3.3.1`
- **Friends & Foes:** `5.0.3` → `5.0.4`
- **Fzzy Config:** `0.7.7` → `0.7.7+fix1`
- **Hexalia:** `1.3.8.1` → `1.3.8.2`
- **Icy's Better Horses:** `2.1.4` → `2.1.7`
- **LDLib2:** `2.2.42` → `2.2.44`
- **ModernFix:** `5.27.26` → `5.27.27`
- **Modonomicon:** `1.120.7` → `1.121.0`
- **Nature's Spirit:** `2.3.1` → `2.3.2`
- **Platform:** `1.4` → `1.4.2`
- **Player Animation Library:** `1.1.6` → `2.0.4`
- **Polytone:** `5.2.0` → `5.3.4`
- **Punchy:** `2.8g` → `3.0`
- **Puzzles Lib:** `21.1.65` → `21.1.66`
- **Random Optimization:** `1.7.5` → `1.7.6`
- **REMI:** `4.7.12` → `4.8.1`
- **Sodium Extra:** `0.9.4` → `0.9.5`
- **Sophisticated Backpacks:** `3.26.14` → `3.26.17`
- **Sophisticated Core:** `1.5.17` → `1.5.19`
- **Sophisticated Inventory Interactions:** `0.1.14` → `0.1.15`
- **Sophisticated Storage:** `1.6.8` → `1.6.10`
- **SuperMartijn642's Core Lib:** `1.1.25` → `1.1.26`
- **The Lead Age:** `1.2.0` → `1.2.1`
- **VanillaBackport:** `1.2` → `1.2.2`
- **WorldWeaver:** `21.0.29` → `21.0.30`

*Guten Wind und sanfte Landungen. Wir sehen uns am Himmel!*
*Tim*