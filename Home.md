# VPX VR Injector 3.8 — User Guide / Guide utilisateur

> Complete user documentation for the redesigned VPX VR Injector interface.  
> Documentation complète de la nouvelle interface VPX VR Injector.

⚠️ Note regarding antivirus software: some antivirus programs may flag VPX VR Injector in error. These detections are related to the application's packaging and specific functions, such as the update system. No malicious code has been intentionally included in the software. A digital signature for the application is planned to help reduce these false positives.
If Windows Defender has quarantined VPX VR Injector: open Windows Security > Virus & threat protection > Protection history, select the detection corresponding to VPX VR Injector, and then choose "Restore" or "Allow on device"—but only if you downloaded the software from the official source. You can then relaunch the application.
---

# 🇬🇧 English

## 1. Overview

VPX VR Injector transforms an existing Visual Pinball X (`.vpx`) table into a new VR-ready table.

The application keeps the source file intact and creates a separate generated `.vpx`.

Version 2.9 reorganizes the application around a modern workspace:

1. **Table**
2. **Cabinet**
3. **Room**
4. **Artwork**
5. **Extracted Images**
6. **Preview 3D**
7. **VR Cleanup**
8. **VPS**
9. **Activity**
10. **Settings**

The sidebar mirrors the normal workflow, so you can move from source-table selection to final injection without opening a collection of unrelated windows.

---

## 2. Installation and first launch

1. Download the latest release archive.
2. Extract it to a normal writable folder.
3. Run `VpxVRInjector.exe`.

The standalone Windows release does not require Python.

Supported systems:

- Windows 10
- Windows 11

On first launch, VPX VR Injector can offer:

- **Quick Tour**
- **Complete Tutorial**
- Continue without tutorial

Both tutorials can be replayed later from:

**Settings → Help & onboarding**

The first-launch tutorial state can also be reset from the same area for testing or demonstration purposes.

---

## 3. Recommended workflow

A typical workflow is:

1. Load the source table from **Table**.
2. Review VPS detection if available.
3. Choose a **Cabinet Pack**.
4. Apply the VPS recommendation if it makes sense.
5. Choose **VR only** or **Hybrid** mode.
6. Select the Room Style(s).
7. Keep **Automatic dimensions** enabled.
8. Review Generic adjustments only if necessary.
9. Review **DMD Custom** only for unusual layouts.
10. Set the cabinet button color if desired.
11. Customize artwork.
12. Inspect extracted source-table images.
13. Check the result in **Preview 3D**.
14. Review **VR Cleanup** suggestions.
15. Optionally enable **Mixed Reality**.
16. Click **Inject VR**.
17. Choose the output filename.
18. Optionally launch the generated table automatically.

---

# 4. Table page

The **Table** page is the starting point.

Use **Browse...** or drag/drop a `.vpx` file.

After loading a table, VPX VR Injector can analyze:

- playfield dimensions
- embedded images
- DMD-related objects
- source GameItems
- possible pre-existing VR elements
- Rail/Rails / Lockbar candidates
- likely side-rail candidates
- VPS metadata

The status area reports the current operation and detected table.

### Original backup

The source table is already preserved because injection writes to a separate output file.

**Original backup** creates an additional safety copy before injection.

It is disabled by default.

### Automatic dimensions

Keep **Automatic dimensions** enabled for most tables.

VPX VR Injector uses the source playfield dimensions to adapt the selected cabinet pack automatically.

Manual Generic corrections are applied afterward.

---

# 5. Cabinet page

## Cabinet Pack

The Cabinet Pack defines:

- cabinet geometry
- backbox geometry
- DMD positioning logic
- cabinet materials
- artwork slots
- button / plunger placement
- scaling rules

Current packs include:

- Bally
- Data East
- Old School
- Sega Large Screen
- Showcase
- Stern
- Stern Spike
- WPC95 Bally
- WPC95 Williams
- WPC Williams

### VPS recommendation

When VPS identifies the table confidently enough, the Cabinet page displays a recommended Cabinet Pack.

Use **Use recommendation** to apply it.

The recommendation is never forced. You can select another pack manually and return to the recommendation later.

### Cabinet preview

The Cabinet page displays a preview of the selected pack whenever a compatible preview is available.

---

## 5.1 Generic dimensions and position

Generic controls provide a correction layer on top of automatic dimensions.

### Size

- **Width**
- **Length**

### Position

- **X Offset**
- **Y Offset**
- **Z Offset**

Use **Reset** to return Generic values to zero.

### Bally native centering

The Bally Cabinet Pack includes its own internal centering correction. This pack-specific correction is applied automatically and does not alter the visible user X Offset value.

---

## 5.2 DMD Custom

The DMD normally follows the final backbox transformation automatically.

Leave DMD Custom values at `0` unless the table needs fine adjustment.

Available controls:

- **X**
- **Y**
- **Depth**
- **Width**
- **Height**

These values are stored with dimension presets.

---

## 5.3 Dimension presets

Presets can store:

- Width
- Length
- X
- Y
- Z
- DMD X
- DMD Y
- DMD Depth
- DMD Width
- DMD Height

Presets can be created, loaded, deleted, imported and exported.

Shared extension:

```text
.vrippreset
```

Older presets remain compatible; missing DMD values are treated as zero.

---

## 5.4 Cabinet button color

The cabinet button area controls the color applied to the injected flipper-button assemblies.

One color is used consistently for left and right buttons.

The chosen color is also reflected in Preview 3D.

The reset action restores the default red.

### Button animation

In the generated table:

- left flipper input moves the left button center inward
- right flipper input moves the right button center inward
- outer rings stay fixed
- both sides can animate independently

---

# 6. Room page

The Room page controls the VR environment independently from the cabinet.

## 6.1 VR-only mode

Choose one Room Style:

### Standard

Includes:

- Left Wall
- Right Wall
- Floor
- Roof

All four can use custom textures.

### Deluxe

Detailed apartment environment using complex UV-mapped assets.

Protected assets are injected automatically and are intentionally not exposed for normal editing.

Customizable Deluxe elements include:

- cabinet artwork
- Backbox / Backglass
- Poster 1
- Poster 2

### Ultra Minimal

Injects only cabinet-related geometry:

- cabinet
- backbox
- backglass / DMD
- cabinet artwork
- buttons
- plunger

No surrounding wall, floor or roof geometry is injected.

---

## 6.2 Experimental Hybrid mode

Hybrid produces one generated table designed to keep:

- the original 2D/Desktop/Cabinet experience
- one or more VRI VR environments

When VPX reports VR rendering mode, the injected VR layer becomes active.

Possible Hybrid environments:

- Standard
- Deluxe
- Ultra Minimal
- Mixed Reality

Where supported, use **F12** to switch between injected environments.

### Hybrid 2D behavior

Outside VR:

- source appearance is preserved
- source Desktop / Backdrop remains available
- source objects keep normal source visibility
- injected VRI geometry remains hidden

### Hybrid VR behavior

In VR:

- VRI cabinet becomes visible
- selected Room becomes visible
- VR Cleanup rules are applied only in VR
- compatible DigitGrid displays use the VR-positioned layer

> Hybrid is experimental. Always test the generated table in both 2D/Desktop and VR.

---

# 7. Mixed Reality Sphere

Enable **360° Mixed Reality Sphere** to inject the optional chroma-key sphere.

Available colors:

- Green
- Magenta
- White
- Black

Mixed Reality is treated as an environment and can participate in the F12 environment switching logic.

The cabinet remains available while the normal Room geometry is hidden according to the active environment.

---

# 8. Artwork page

The Artwork page shows only slots compatible with the active Cabinet Pack and Room configuration.

Typical cabinet slots include:

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

Standard Room slots:

- Left Wall
- Right Wall
- Floor
- Roof

Deluxe Room slots:

- Poster 1
- Poster 2

Artwork can come from:

- defaults
- built-in libraries
- extracted source-table images
- external files
- clipboard
- AI-generated artwork

---

## 8.1 Artwork presets

Artwork presets store the current assignment state.

Hybrid mode can preserve separate artwork contexts for:

- Cabinet
- Standard
- Deluxe

Disabling a Hybrid Room does not erase its artwork state.

---

## 8.2 Standard Room texture library

Compatible Standard slots provide built-in alternatives for:

- Floor
- Roof
- Left Wall
- Right Wall

Selected textures remain editable.

Orientation adjustments needed by VPX are handled internally.

---

## 8.3 Deluxe poster library

Poster 1 and Poster 2 can use the integrated poster library.

Selected posters can still be edited afterward.

---

# 9. Extracted Images page

When the source `.vpx` is loaded, embedded images become available on the **Extracted Images** page.

The application can prioritize likely useful artwork based on:

- name
- dimensions
- aspect ratio

Available actions include:

- **Show all**
- select one or more images
- **Use selected as...**
- **Export selected**
- clear selection

Only compatible artwork targets are offered.

---

# 10. Texture Editor

The built-in editor provides a multi-layer workflow.

Supported operations include:

- multiple layers
- move
- resize
- independent width / height scaling
- rotation
- horizontal mirror
- layer ordering
- layer duplication
- visibility toggle
- reset
- drag/drop reordering
- clipboard paste
- inline crop
- Available Images
- AI Artwork Assistant

### Keyboard movement

- Arrow = 1 px
- Shift + Arrow = 10 px

### Duplicate to opposite side

Creates a mirrored duplicate at the symmetric position.

This is useful for cabinet-side artwork.

---

## 10.1 Crop tool

Select a layer and choose **Crop**.

The crop area is manipulated directly on the canvas.

- Enter = apply
- Esc = cancel

The visible size and position are preserved after cropping.

---

## 10.2 `*_Empty` masks

Some artwork slots include a matching `*_Empty` mask.

When available, the editor prepares:

1. artwork underneath
2. mask above
3. artwork layer active

The mask protects cabinet cutouts, hardware and other non-artwork areas while positioning the image.

---

# 11. AI Artwork Assistant / Studio

The integrated AI workflow supports:

- Gemini
- ChatGPT

No paid API is required.

VPX VR Injector prepares the prompt and reference images, then opens the selected web provider.

## Reference images

References can come from:

- images extracted from the source table
- external files
- tutorial/demo assets when the Complete Tutorial is running

A row is visually highlighted only when its checkbox is enabled.

## Artwork slots

Choose one or more target slots.

For multi-slot generation, keep the same AI conversation to preserve a consistent visual style.

## Generic artwork formats

The Studio can also prepare generic artwork:

- Landscape 16:9
- Portrait 9:16
- Square 1:1

Protected Deluxe UV textures are excluded as normal AI targets.

---

# 12. Preview 3D

Preview 3D uses the current configuration to display the injected setup before writing the table.

It reflects:

- active Cabinet Pack
- active Room
- artwork
- cabinet dimensions
- button color

Controls include:

- mouse drag = orbit
- wheel = zoom
- Front
- Left
- Right
- Rear
- Top
- 3/4
- focus Full VR Room
- focus Cabinet
- focus Backbox
- show/hide Room
- show/hide Cabinet
- Reset

Lighting is intentionally simpler than VPX itself.

---

# 13. VR Cleanup

VR Cleanup lists source-table objects that can be reviewed before injection.

Use the object name and type to decide what to hide.

## Suggestions

Suggestions can include strong name matches:

- Rail
- Rails
- SideRail
- Lockbar
- Lock Bar
- Lockdownbar
- Lockdown Bar

Compatible Primitive, Ramp and Flasher objects can also be flagged as likely side rails when conservative heuristics indicate a long, thin object near a playfield edge.

### Important

A suggestion is never hidden automatically.

Use:

- **Select suggestions**
- **Select all**
- **Clear**
- search field

Then check only the objects you really want hidden.

Read-only objects cannot be modified safely.

## Hybrid behavior

In Hybrid mode, selected cleanup objects are forced hidden only while VPX is running in VR.

Outside VR, the original source visibility is preserved.

---

# 14. VPS page

The VPS page summarizes information retrieved from the public Virtual Pinball Spreadsheet database.

Two independent features are available.

## 14.1 Existing VR releases

When a confident match is found, VRI can display existing dedicated VR releases.

Each release can show:

- thumbnail
- title
- release version
- authors
- VPS feature tags
- match confidence
- **Open release** button

Opening a release never downloads or replaces the current table automatically.

## 14.2 Recommended Cabinet Pack

VRI can recommend the closest available Cabinet Pack using VPS metadata such as manufacturer and year.

The recommendation is also surfaced on the Cabinet page for faster use.

Some eras do not have an exact dedicated pack, so the closest available equivalent may be proposed.

## 14.3 VPS Settings

Open:

**Settings → VPS integration**

to control:

- check VPS for existing VR versions
- suggest a Cabinet Pack from VPS metadata

Both can be enabled independently.

## Cache and performance

VRI uses local caching and an indexed VPS dataset to avoid rescanning the full online data every time a table is loaded.

If VPS or Internet access is unavailable, normal injection remains usable.

---

# 15. Activity page

The Activity page displays the current session log and important actions.

Use it to confirm:

- source-table loading
- VPS matching
- VR Cleanup scans
- injection progress
- errors and warnings
- pack-specific corrections

---

# 16. Settings

The Settings page centralizes application preferences.

## 16.1 VPS integration

Controls the two VPS features independently.

## 16.2 Automatic launch after injection

Choose the VPX executable used to launch a generated table after a successful injection.

Custom arguments can use:

```text
{table}
```

## 16.3 Language

Supported:

- English
- French

## 16.4 Appearance

Supported:

- Light
- Dark

## 16.5 Text size

The global text-size control applies across the modern interface and integrated tools.

Current range:

- 85%
- up to 160%

Use this to improve readability on high-DPI or distant displays.

Layouts are designed to grow with the selected text size.

## 16.6 Help & onboarding

From here you can:

- replay Quick Tour
- replay Complete Tutorial
- reset first-launch onboarding

## 16.7 Window geometry

The application remembers:

- main window size
- main window position
- monitor position in multi-screen Windows setups
- maximized state

---

# 17. Quick Tour and Complete Tutorial

## Quick Tour

Explains the essential path from source table to injection.

## Complete Tutorial

Provides a longer walkthrough and can use demonstration data when no suitable source table is loaded.

It covers:

- Table loading
- VPS
- Cabinet recommendation
- Room selection
- Automatic dimensions
- Generic adjustments
- DMD Custom
- button color
- Artwork
- editor workflow
- `*_Empty` masks
- rotation / opposite-side duplication
- Preview 3D
- VR Cleanup suggestions
- AI Studio
- Settings
- final Inject VR action

The tutorial highlights the precise area being discussed and follows integrated tools rather than relying on obsolete legacy dialogs.

---

# 18. DigitGrid / Flasher DMD support

Some tables use VPX Flashers rather than a normal VPinMAME DMD.

Typical names:

```text
DigitGrid
digit001
digit002
digit003
...
```

VRI can detect and reposition this arrangement onto the Cabinet Pack DMD area.

In Hybrid mode, the original 2D layout is preserved and a VR-positioned display layer is used while VPX is in VR.

---

# 19. Progressive plunger

`PinCab_Shooter` uses a progressive pull/release animation.

Its placement follows the selected Cabinet Pack and final cabinet transformation.

---

# 20. EM tables and DirectB2S

For EM tables or tables whose display is integrated into the backglass, keep a matching DirectB2S file next to the generated table.

Example:

```text
Original:
MyTable.vpx
MyTable.directb2s

Generated:
MyTable_VR.vpx
MyTable_VR.directb2s
```

The `.directb2s` base filename must match the generated `.vpx` base filename exactly.

---

# 21. Automatic updater

The portable updater can:

- check GitHub Releases
- download an update
- validate it
- replace application-managed files
- preserve unrelated files and user data
- roll back if replacement fails
- relaunch VPX VR Injector

---

# 22. Troubleshooting

## Existing VR objects overlap the injected cabinet

Open **VR Cleanup** and review suggested Rail/Lockbar candidates.

## DMD is slightly misplaced

Use **DMD Custom** rather than moving unrelated cabinet geometry.

## Cabinet size looks wrong

First confirm:

- correct Cabinet Pack
- Automatic dimensions enabled
- Generic preset reset to zero

Then apply small Generic corrections.

## AI artwork does not match the cabinet cutouts

Use the slot's `*_Empty` mask when available.

## EM score/backglass does not appear

Make sure the generated `.vpx` has a matching `.directb2s` beside it.

## VPS is unavailable

VPS access is optional. Normal table loading and injection continue without it.

---

# 🇫🇷 Français

## 1. Présentation

VPX VR Injector transforme une table Visual Pinball X (`.vpx`) existante en une nouvelle table compatible VR.

Le fichier source reste intact et l'application crée un `.vpx` généré séparément.

La version 2.9 organise l'application autour d'un espace de travail moderne :

1. **Table**
2. **Cabinet**
3. **Room**
4. **Artwork**
5. **Images extraites**
6. **Aperçu 3D**
7. **VR Cleanup**
8. **VPS**
9. **Activité**
10. **Paramètres**

La barre latérale suit le workflow naturel, du chargement de la table jusqu'à l'injection finale.

---

## 2. Installation et premier lancement

1. Téléchargez la dernière release.
2. Extrayez l'archive dans un dossier normal disposant des droits d'écriture.
3. Lancez `VpxVRInjector.exe`.

La version Windows autonome ne nécessite pas Python.

Systèmes pris en charge :

- Windows 10
- Windows 11

Au premier lancement, VPX VR Injector peut proposer :

- **Tour rapide**
- **Tutoriel complet**
- Continuer sans tutoriel

Les deux guides peuvent être relancés depuis :

**Paramètres → Aide et tutoriels**

Le premier lancement peut également être réinitialisé depuis cette zone pour les tests ou les démonstrations.

---

## 3. Workflow recommandé

1. Chargez la table depuis **Table**.
2. Consultez la détection VPS si elle est disponible.
3. Choisissez un **Cabinet Pack**.
4. Appliquez éventuellement la recommandation VPS.
5. Choisissez le mode **VR uniquement** ou **Hybride**.
6. Sélectionnez la ou les Rooms.
7. Gardez **Dimensions automatiques** activé.
8. N'utilisez les réglages Generic qu'en cas de besoin.
9. N'utilisez **DMD Custom** que pour les layouts atypiques.
10. Choisissez éventuellement la couleur des boutons.
11. Personnalisez les artworks.
12. Consultez les images extraites de la table.
13. Vérifiez le résultat dans **Aperçu 3D**.
14. Contrôlez les suggestions **VR Cleanup**.
15. Activez éventuellement la **Mixed Reality**.
16. Cliquez sur **Injecter VR**.
17. Choisissez le nom de sortie.
18. Lancez éventuellement automatiquement la table générée.

---

# 4. Onglet Table

L'onglet **Table** est le point de départ.

Utilisez **Parcourir...** ou glissez-déposez un fichier `.vpx`.

Après chargement, VPX VR Injector peut analyser :

- dimensions du playfield
- images intégrées
- objets DMD
- GameItems source
- éléments VR existants
- candidats Rail/Rails / Lockbar
- rails latéraux probables
- métadonnées VPS

### Sauvegarde originale

La table source est déjà préservée puisque l'injection écrit dans un nouveau fichier.

**Sauvegarde originale** crée une copie supplémentaire avant injection.

Elle est désactivée par défaut.

### Dimensions automatiques

Gardez **Dimensions automatiques** activé pour la majorité des tables.

VPX VR Injector adapte automatiquement le Cabinet Pack aux dimensions du playfield source.

Les corrections Generic sont appliquées ensuite.

---

# 5. Onglet Cabinet

## Cabinet Pack

Le Cabinet Pack définit :

- géométrie du cabinet
- géométrie du backbox
- logique de positionnement DMD
- matériaux du cabinet
- slots d'artwork
- placement des boutons / du plunger
- règles de redimensionnement

Packs actuels :

- Bally
- Data East
- Old School
- Sega Large Screen
- Showcase
- Stern
- Stern Spike
- WPC95 Bally
- WPC95 Williams
- WPC Williams

### Recommandation VPS

Lorsque VPS identifie suffisamment bien la table, l'onglet Cabinet affiche un Cabinet Pack recommandé.

Utilisez **Utiliser la recommandation** pour l'appliquer.

La recommandation n'est jamais imposée. Vous pouvez choisir un autre pack manuellement puis réutiliser la recommandation ensuite.

### Aperçu du cabinet

L'onglet affiche un aperçu du pack sélectionné lorsqu'une vignette compatible est disponible.

---

## 5.1 Dimensions et position Generic

Les réglages Generic ajoutent une couche de correction après les dimensions automatiques.

### Taille

- **Width**
- **Length**

### Position

- **X Offset**
- **Y Offset**
- **Z Offset**

Utilisez **Réinitialiser** pour remettre les valeurs Generic à zéro.

### Centrage natif Bally

Le Cabinet Pack Bally possède une correction interne de centrage. Elle est appliquée automatiquement sans modifier la valeur X Offset visible par l'utilisateur.

---

## 5.2 DMD Custom

Le DMD suit normalement automatiquement la transformation finale du backbox.

Laissez les valeurs DMD Custom à `0` sauf si un ajustement précis est nécessaire.

Réglages disponibles :

- **X**
- **Y**
- **Depth**
- **Width**
- **Height**

Ces valeurs sont enregistrées dans les presets de dimensions.

---

## 5.3 Presets de dimensions

Les presets peuvent enregistrer :

- Width
- Length
- X
- Y
- Z
- DMD X
- DMD Y
- DMD Depth
- DMD Width
- DMD Height

Ils peuvent être créés, chargés, supprimés, importés et exportés.

Extension :

```text
.vrippreset
```

Les anciens presets restent compatibles ; les valeurs DMD manquantes sont traitées comme `0`.

---

## 5.4 Couleur des boutons

La zone dédiée définit la couleur des ensembles de boutons injectés.

La même couleur est appliquée aux côtés gauche et droit.

La couleur est également visible dans l'Aperçu 3D.

La réinitialisation remet le rouge par défaut.

### Animation des boutons

Dans la table générée :

- la touche de flipper gauche enfonce le poussoir gauche
- la touche de flipper droite enfonce le poussoir droit
- les bagues restent fixes
- les deux côtés fonctionnent indépendamment

---

# 6. Onglet Room

La Room est gérée indépendamment du cabinet.

## 6.1 Mode VR uniquement

Choisissez une Room Style.

### Standard

Contient :

- Mur gauche
- Mur droit
- Sol
- Plafond

Les quatre textures sont personnalisables.

### Deluxe

Appartement détaillé utilisant des assets UV complexes.

Les textures protégées sont injectées automatiquement et ne sont pas proposées à l'édition normale.

Éléments personnalisables :

- artworks cabinet
- Backbox / Backglass
- Poster 1
- Poster 2

### Ultra Minimal

Injecte uniquement :

- cabinet
- backbox
- backglass / DMD
- artworks cabinet
- boutons
- plunger

Aucune géométrie de Room environnante n'est injectée.

---

## 6.2 Mode Hybride expérimental

Le mode Hybrid crée une table destinée à conserver :

- l'expérience 2D/Desktop/Cabinet d'origine
- un ou plusieurs environnements VR VRI

Lorsque VPX passe en mode de rendu VR, la couche injectée s'active.

Environnements possibles :

- Standard
- Deluxe
- Ultra Minimal
- Mixed Reality

Utilisez **F12** pour changer d'environnement lorsque le script injecté le permet.

### Comportement 2D

Hors VR :

- l'apparence source est conservée
- le Desktop / Backdrop reste disponible
- les objets source gardent leur visibilité normale
- les géométries VRI restent masquées

### Comportement VR

En VR :

- le cabinet VRI devient visible
- la Room choisie devient visible
- VR Cleanup s'applique uniquement en VR
- les DMD DigitGrid compatibles utilisent la couche repositionnée pour la VR

> Le mode Hybrid est expérimental. Testez toujours le résultat en 2D/Desktop et en VR.

---

# 7. Sphère Mixed Reality

Activez **Sphère 360° Mixed Reality** pour injecter la sphère chroma-key optionnelle.

Couleurs disponibles :

- Vert
- Magenta
- Blanc
- Noir

La Mixed Reality est traitée comme un environnement et peut participer au changement d'environnement via F12.

---

# 8. Onglet Artwork

L'onglet Artwork affiche uniquement les slots compatibles avec le Cabinet Pack et la Room actifs.

Slots cabinet possibles :

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

Slots Standard :

- Mur gauche
- Mur droit
- Sol
- Plafond

Slots Deluxe :

- Poster 1
- Poster 2

Sources d'artwork possibles :

- valeurs par défaut
- bibliothèques intégrées
- images extraites
- fichiers externes
- presse-papiers
- IA

---

## 8.1 Presets Artwork

Les presets Artwork enregistrent les affectations courantes.

En mode Hybrid, les contextes peuvent rester séparés :

- Cabinet
- Standard
- Deluxe

Désactiver une Room Hybrid n'efface pas son artwork.

---

## 8.2 Bibliothèque de textures Standard

Les slots compatibles proposent des alternatives intégrées pour :

- Sol
- Plafond
- Mur gauche
- Mur droit

Les textures restent éditables.

---

## 8.3 Bibliothèque de posters Deluxe

Poster 1 et Poster 2 disposent d'une bibliothèque intégrée.

Ils restent modifiables après sélection.

---

# 9. Onglet Images extraites

Les images intégrées au `.vpx` deviennent disponibles après chargement de la table.

Le logiciel peut mettre en avant les images probablement utiles selon :

- leur nom
- leurs dimensions
- leur ratio

Actions disponibles :

- **Tout afficher**
- sélectionner une ou plusieurs images
- **Utiliser la sélection comme...**
- **Exporter la sélection**
- vider la sélection

Seuls les slots compatibles sont proposés comme cibles.

---

# 10. Éditeur de textures

L'éditeur intégré gère plusieurs calques.

Fonctions :

- déplacement
- redimensionnement
- largeur / hauteur indépendantes
- rotation
- miroir horizontal
- ordre des calques
- duplication
- affichage / masquage
- reset
- réorganisation par glisser-déposer
- collage presse-papiers
- crop inline
- Images disponibles
- AI Artwork Assistant

### Déplacement clavier

- Flèche = 1 px
- Shift + Flèche = 10 px

### Dupliquer à l'opposé

Crée une copie miroir à la position symétrique.

---

## 10.1 Crop

Sélectionnez un calque puis **Rogner**.

- Entrée = appliquer
- Échap = annuler

La taille et la position visibles sont conservées.

---

## 10.2 Masques `*_Empty`

Certains slots possèdent un masque `*_Empty`.

L'éditeur prépare automatiquement :

1. artwork dessous
2. masque dessus
3. artwork actif

Le masque protège les découpes et éléments physiques du cabinet.

---

# 11. AI Artwork Assistant / Studio

Le workflow IA intégré prend en charge :

- Gemini
- ChatGPT

Aucune API payante n'est nécessaire.

VPX VR Injector prépare le prompt et les références, puis ouvre le fournisseur Web choisi.

## Images de référence

Les références peuvent provenir :

- des images extraites
- de fichiers externes
- des assets de démonstration pendant le Tutoriel complet

Une ligne est surlignée uniquement lorsque sa case est cochée.

## Slots Artwork

Sélectionnez un ou plusieurs slots.

Pour plusieurs slots, gardez la même conversation IA afin de conserver un style cohérent.

## Formats Artwork génériques

- Paysage 16:9
- Portrait 9:16
- Carré 1:1

Les textures Deluxe UV protégées ne sont pas proposées comme cibles IA normales.

---

# 12. Aperçu 3D

L'Aperçu 3D affiche la configuration courante avant injection.

Il reflète :

- Cabinet Pack
- Room
- artworks
- dimensions du cabinet
- couleur des boutons

Contrôles :

- glisser souris = rotation
- molette = zoom
- Avant
- Gauche
- Droite
- Arrière
- Dessus
- 3/4
- focus Room complète
- focus Cabinet
- focus Backbox
- afficher/masquer Room
- afficher/masquer Cabinet
- Réinitialiser

L'éclairage est volontairement plus simple que dans VPX.

---

# 13. VR Cleanup

VR Cleanup liste les objets source pouvant être vérifiés avant injection.

Utilisez le nom et le type des objets pour décider quoi masquer.

## Suggestions

Correspondances fortes possibles :

- Rail
- Rails
- SideRail
- Lockbar
- Lock Bar
- Lockdownbar
- Lockdown Bar

Certains Primitive, Ramp et Flasher peuvent aussi être signalés comme rails latéraux probables via des heuristiques prudentes.

### Important

Une suggestion n'est jamais masquée automatiquement.

Utilisez :

- **Sélectionner les suggestions**
- **Tout sélectionner**
- **Effacer**
- champ de recherche

Puis cochez uniquement les objets que vous voulez réellement masquer.

Les objets en lecture seule ne peuvent pas être modifiés en toute sécurité.

## Mode Hybrid

En Hybrid, les objets sélectionnés sont forcés invisibles uniquement lorsque VPX fonctionne en VR.

Hors VR, leur visibilité source est conservée.

---

# 14. Onglet VPS

L'onglet VPS regroupe les informations provenant de la base publique Virtual Pinball Spreadsheet.

Deux fonctions indépendantes sont disponibles.

## 14.1 Releases VR existantes

Lorsqu'une correspondance fiable est trouvée, VRI peut afficher les releases VR dédiées existantes.

Chaque résultat peut présenter :

- miniature
- titre
- version
- auteurs
- tags VPS
- niveau de correspondance
- bouton **Ouvrir la release**

L'ouverture d'une release ne télécharge ni ne remplace automatiquement votre table.

## 14.2 Cabinet Pack recommandé

VRI peut recommander le pack disponible le plus proche selon les métadonnées VPS.

Cette recommandation apparaît aussi dans l'onglet Cabinet.

Certaines générations n'ont pas de pack exact ; l'équivalent disponible le plus proche peut alors être proposé.

## 14.3 Paramètres VPS

Ouvrez :

**Paramètres → Intégration VPS**

pour gérer indépendamment :

- vérification des versions VR existantes
- suggestion de Cabinet Pack

## Cache et performances

VRI utilise un cache local et un index VPS afin de ne pas rescanner toute la base à chaque chargement.

Si VPS ou Internet est indisponible, l'injection normale reste fonctionnelle.

---

# 15. Onglet Activité

L'onglet Activité affiche le journal de la session.

Il permet de suivre :

- chargement de la table
- correspondance VPS
- analyses VR Cleanup
- progression de l'injection
- avertissements
- erreurs
- corrections spécifiques à certains packs

---

# 16. Paramètres

## 16.1 Intégration VPS

Active ou désactive séparément les deux fonctions VPS.

## 16.2 Lancement automatique après injection

Choisissez l'exécutable VPX utilisé pour lancer la table générée après une injection réussie.

Les arguments personnalisés peuvent utiliser :

```text
{table}
```

## 16.3 Langue

- Français
- Anglais

## 16.4 Apparence

- Clair
- Sombre

## 16.5 Taille du texte

La taille du texte est globale et s'applique à la nouvelle interface ainsi qu'aux outils intégrés.

Plage actuelle :

- 85 %
- jusqu'à 160 %

## 16.6 Aide et tutoriels

Vous pouvez :

- relancer le Tour rapide
- relancer le Tutoriel complet
- réinitialiser le premier lancement

## 16.7 Taille et position de la fenêtre

L'application mémorise :

- taille de la fenêtre principale
- position
- écran utilisé dans une configuration multi-écrans Windows
- état maximisé

---

# 17. Tour rapide et Tutoriel complet

## Tour rapide

Présente le workflow essentiel.

## Tutoriel complet

Passe en revue de façon plus détaillée :

- chargement de table
- VPS
- recommandation Cabinet Pack
- Room
- dimensions automatiques
- réglages Generic
- DMD Custom
- couleur des boutons
- Artwork
- éditeur
- masques `*_Empty`
- rotation / duplication à l'opposé
- Aperçu 3D
- suggestions VR Cleanup
- AI Studio
- Paramètres
- bouton Injecter VR final

Le tutoriel utilise des données fictives ou de démonstration lorsque nécessaire et cible les zones réelles de la nouvelle interface.

---

# 18. DMD DigitGrid / Flashers

Certaines tables utilisent des Flashers VPX au lieu d'un DMD VPinMAME classique.

Noms typiques :

```text
DigitGrid
digit001
digit002
digit003
...
```

VRI peut détecter cet ensemble et le repositionner dans la zone DMD du Cabinet Pack.

En mode Hybrid, le layout 2D d'origine est préservé et une couche repositionnée est utilisée pour la VR.

---

# 19. Plunger progressif

`PinCab_Shooter` utilise une animation progressive de tirage et de relâchement.

Son placement suit le Cabinet Pack et la transformation finale du cabinet.

---

# 20. Tables EM et DirectB2S

Pour les tables EM ou celles dont l'affichage est intégré au backglass, conservez un fichier DirectB2S correspondant à côté de la table générée.

Exemple :

```text
Source :
MaTable.vpx
MaTable.directb2s

Généré :
MaTable_VR.vpx
MaTable_VR.directb2s
```

Le nom de base du `.directb2s` doit correspondre exactement à celui du `.vpx` généré.

---

# 21. Mise à jour automatique

L'updater portable peut :

- vérifier les releases GitHub
- télécharger une mise à jour
- la valider
- remplacer les fichiers gérés par l'application
- préserver les données utilisateur et fichiers externes
- restaurer la version précédente en cas d'échec
- relancer VPX VR Injector

---

# 22. Dépannage

## Des objets VR existants se superposent au cabinet

Ouvrez **VR Cleanup** et vérifiez les candidats Rail / Lockbar.

## Le DMD est légèrement mal placé

Utilisez **DMD Custom** plutôt que de déplacer toute la géométrie du cabinet.

## Le cabinet semble mal dimensionné

Vérifiez d'abord :

- le bon Cabinet Pack
- Dimensions automatiques activé
- preset Generic remis à zéro

Puis appliquez de petites corrections Generic si nécessaire.

## L'artwork IA dépasse sur les découpes du cabinet

Utilisez le masque `*_Empty` du slot lorsqu'il existe.

## Le score/backglass EM ne s'affiche pas

Vérifiez qu'un `.directb2s` portant exactement le même nom de base que le `.vpx` généré se trouve à côté.

## VPS ne répond pas

VPS est optionnel. Le fonctionnement normal de VPX VR Injector continue sans lui.

---

## Credits

VR Room resources: **Sixtoe & Dardog**  
Rawd Poster: **JoePicasso**  
VPS: **all VPS Database contributors**  
Testing & feedback: **Speedygonzales and the VPX community**  
Repository: **Nesta78 / VPX-VR-INJECTOR**
