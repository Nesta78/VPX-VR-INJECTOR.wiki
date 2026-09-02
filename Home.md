# VPX VR Injector — User Guide / Wiki

> **Documentation for VPX VR Injector 2.4**

This Wiki explains **how VPX VR Injector works and how to use its options**. It is organized as a user guide, not as a version history.

---

# 🇬🇧 English

## 1. What VPX VR Injector does

VPX VR Injector takes an existing Visual Pinball X (`.vpx`) table and injects a complete VR setup around it.

Two independent choices define the result:

- **Cabinet Pack** — cabinet geometry, backbox/DMD layout and cabinet artwork slots.
- **Room Style** — the VR environment around the cabinet.

The generated table is saved as a separate `.vpx` file. The source table is not replaced.

## 2. Installation

1. Download the latest release archive.
2. Extract it to any folder.
3. Run `VpxVRInjector.exe`.

No Python installation is required for the standalone build.

**Supported OS:** Windows 10 / 11.

## 3. Recommended workflow

1. Choose a **Cabinet Pack**.
2. Choose **Standard** or **Deluxe** Room Style.
3. Load the source `.vpx` table.
4. Review any source-table warning and open **VR Cleanup** if useful.
5. Keep **Auto dimensions** enabled for the first test.
6. Adjust Generic values only if necessary.
7. Adjust **DMD Custom** only for unusual layouts.
8. Choose the cabinet **button color** if desired.
9. Customize artwork slots.
10. Inspect everything in the **3D Preview**.
11. Optionally enable the **Mixed Reality sphere**.
12. Click **Inject VR**.
13. Choose the output filename and folder.
14. Optionally launch the generated table automatically.

Suggested filename:

```text
TableName_VR.vpx
```

## 4. Cabinet Pack

The **Cabinet Pack** defines the cabinet itself. Available packs include:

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

Use the **`?`** button near the selector to display the pack preview.

A Cabinet Pack can define its own:

- cabinet geometry
- backbox geometry
- DMD objects
- cabinet materials
- artwork slots
- scaling and positioning rules

## 5. Room Style

The **Room Style** is independent from the Cabinet Pack.

### Standard

The Standard Room provides:

- Left Wall
- Right Wall
- Floor
- Roof

These textures can be customized.

### Deluxe

The Deluxe Room uses a detailed apartment built from complex UV-mapped meshes.

The following textures are intentionally protected and injected automatically:

- Apartment Walls
- Furniture 1
- Furniture 2

You can still customize:

- cabinet artwork
- backbox / backglass artwork
- **Poster 1**
- **Poster 2**
- other compatible Cabinet Pack slots

## 6. Loading a source VPX table

Click the **TABLE VPX** area or drag/drop a `.vpx` file onto it.

The application analyzes the table and can:

- read playfield dimensions
- extract embedded images
- suggest useful artwork
- detect DigitGrid / Flasher DMD layouts
- expose GameItems to VR Cleanup
- detect existing VR-related objects
- detect possible cabinet conflicts whose names contain `Rail` or `Rails`

### Combined VR / Rail warning

If existing VR objects and/or Rail/Rails candidates are detected, VPX VR Injector shows **one combined warning**.

The message indicates which categories were detected and offers to open **VR Cleanup** immediately.

The warning is not blocking. If you continue without opening VR Cleanup, normal injection remains available.

## 7. Auto dimensions

**⚡ Auto dimensions** adapts the Cabinet Pack to the source playfield dimensions.

Keep it enabled in most cases. Manual Generic adjustments are intended for corrections after checking the automatic result.

Room geometry is handled independently from cabinet scaling.

## 8. Generic adjustments

### Size

- **Width (+/-)** — cabinet width
- **Length (+/-)** — cabinet length

### Position

- **X Offset** — horizontal correction
- **Y Offset** — forward/back correction according to the pack's VPX axes
- **Z Offset** — vertical/depth correction according to the template logic

Use **↺ Reset** to return Generic values to `0`.

### Old School

Old School uses proportional adjustments. Large values therefore produce larger geometric changes than on some other packs.

The animated button assemblies follow the same cabinet transformation rules, including Custom/Generic adjustments.

## 9. DMD Custom

The DMD is automatically anchored to the final backbox transformation and follows cabinet dimension changes.

Most tables should keep all DMD Custom values at `0`.

For a table that needs fine adjustment:

- **X** — horizontal offset
- **Y** — vertical/planar offset according to the pack
- **Depth** — front/back plane adjustment
- **Width** — final width correction
- **Height** — final height correction

These values are included in Generic dimension presets.

## 10. Generic presets

Generic presets store:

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

You can create, load, delete, import and export presets.

Shared preset extension:

```text
.vrippreset
```

Older presets remain compatible; missing DMD values are treated as `0`.

## 11. BUTTONS CUSTOM

The **BUTTONS CUSTOM** area lets you choose the color of the cabinet flipper buttons before injection.

One color is applied to:

- left fixed ring
- left moving center
- right fixed ring
- right moving center

The selected color is remembered and is displayed in the **3D Preview**.

The reset button restores the default red color.

### Dedicated button material

VPX VR Injector uses its own button material. It does not rely on the source table having a particular material name, and changing button color does not recolor unrelated source-table objects.

### Button animation

In the generated table:

- left flipper key → left center moves inward
- right flipper key → right center moves inward
- the outer rings remain fixed to the cabinet
- both buttons can be pressed at the same time

The button assemblies follow Cabinet Pack scaling and Generic/Custom position changes.

## 12. Artwork slots

The main screen displays only slots compatible with the selected Cabinet Pack and Room Style.

Typical cabinet slots include:

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

### Standard Room slots

- Left Wall
- Right Wall
- Floor
- Roof

### Deluxe Room slots

Protected apartment UV textures are hidden from normal editing. Custom Room slots include:

- Poster 1
- Poster 2

Images can be assigned by clicking a slot, drag/drop, source-table extraction, the editor, a built-in library or an imported AI result.

## 13. Built-in texture and poster libraries

### Standard Room texture library

Compatible Standard Room slots provide built-in textures for:

- Floor
- Roof
- Left Wall
- Right Wall

Choose a texture and it becomes the current slot artwork. It can then be edited normally.

Wall orientation is kept consistent between the library, editor, slot preview, 3D Preview and final VR Room. VPX-specific orientation changes are handled internally.

### Deluxe poster library

Poster 1 and Poster 2 provide a built-in poster library. Selected posters remain editable in the normal texture editor.

## 14. Source-table images

When a `.vpx` is loaded, embedded images can be reused as artwork.

VPX VR Injector suggests likely useful images according to names, dimensions and aspect ratios.

- **Export** — save the selected extracted image
- **Use as...** — assign it to a compatible slot
- **Show all** — display all extracted images

Available target slots always follow the active Cabinet Pack / Room Style.

## 15. Texture editor

The built-in editor supports:

- multiple layers
- move
- resize
- independent X/Y zoom
- rotation
- horizontal mirror
- layer ordering
- layer duplication
- reset
- drag/drop reordering
- clipboard paste
- inline crop
- source-table Available Images
- AI Artwork Assistant

### Keyboard movement

- **Arrow** = 1 px
- **Shift + Arrow** = 10 px

### Duplicate to opposite side

Creates a mirrored copy at the symmetric position, useful for cabinet side artwork.

## 16. Crop tool

Select a layer and use **✂ Crop**.

The crop area can be moved and resized directly on the editor canvas.

- **Enter** = apply
- **Esc** = cancel

The visible size and position of the cropped content are preserved in the composition.

## 17. `*_Empty` masks

Some slots provide a matching `*_Empty` mask.

The editor prepares:

1. artwork underneath
2. mask above
3. artwork layer selected

This helps position artwork behind cabinet hardware and protected cutouts.

## 18. AI Artwork Assistant / Studio

Supported web providers:

- Gemini
- ChatGPT

No paid API is required. VPX VR Injector prepares prompts and image bundles, then opens the provider website for manual paste/upload.

Reference images can come from:

- the source table
- external files

The Studio can prepare several compatible slots while keeping the same AI conversation.

It also supports Generic Artwork formats:

- Landscape 16:9
- Portrait 9:16
- Square 1:1

Protected Deluxe UV textures are excluded from AI targets. Poster 1 and Poster 2 remain valid targets.

## 19. 3D Preview

The integrated 3D Preview uses the real VPX primitive meshes and UV mapping from the selected configuration.

It displays:

- active Cabinet Pack
- active Room Style
- current artwork
- current button color
- current cabinet proportions

### Controls

- mouse drag = orbit
- mouse wheel = zoom
- Front / Left / Right / Rear / Top / 3/4
- focus Full VR Room / Cabinet / Backbox
- show/hide Room
- show/hide Cabinet
- Reset

Lighting is simplified compared with VPX itself.

## 20. VR Cleanup

**🧹 VR Cleanup** lists source-table GameItems with their name, type and visibility state.

Objects containing **Rail** or **Rails** are prioritized as likely cleanup candidates.

Select **Hide in VR** only for objects you want invisible in the generated table.

VR Cleanup does **not** delete objects from the source `.vpx`.

## 21. Progressive VR plunger

`PinCab_Shooter` follows a progressive pull/release animation.

Its animation follows the final injected position and remains compatible with pack scaling and Generic adjustments.

## 22. Mixed Reality sphere

Enable **360° Mixed Reality Sphere** before injection to add the optional chroma-key sphere.

Available colors:

- Green
- Magenta
- White
- Black

The generated table receives an **F12 VR Environment** switch:

- VR Room
- Mixed Reality

The selected Room Style is hidden when MR mode is active, while the cabinet remains available as intended.

## 23. DigitGrid / Flasher DMD support

Some tables use VPX Flashers instead of a normal VPinMAME DMD.

Typical object names include:

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector can detect this arrangement and reposition it onto the Cabinet Pack DMD area.

## 24. EM tables and `.directb2s`

For EM tables or tables whose display is integrated into the backglass, keep a matching DirectB2S file beside the generated VR table.

Example:

```text
Original:
MyTable.vpx
MyTable.directb2s

Generated:
MyTable_VR.vpx
MyTable_VR.directb2s
```

The `.directb2s` base filename must exactly match the generated `.vpx` base filename.

## 25. Original backup

**Original backup** creates an additional safety copy of the source table.

It is disabled by default because the generated VR table is already saved separately through **Save As**.

## 26. Automatic launch after injection

In **Settings > Automatic launch after injection**, you can configure the executable used to test a generated table after a successful injection.

Custom arguments can use:

```text
{table}
```

When a VPinballX executable is selected and arguments are left empty, VPX VR Injector can use the normal play command automatically.

The table is launched only after injection succeeds.

## 27. Automatic updates

The portable updater can:

- check GitHub Releases
- download and validate an update
- replace application-managed files
- preserve unrelated files and user data
- roll back if replacement fails
- relaunch VPX VR Injector

## 28. Language, themes and tutorials

The interface supports:

- English
- French
- Dark theme
- Light theme

The application includes:

- **Quick Tour** — essential workflow
- **Complete Tutorial** — detailed walkthrough of the main controls and features

Both can be replayed from the **Help** menu.

---

# 🇫🇷 Français

## 1. À quoi sert VPX VR Injector ?

VPX VR Injector prend une table Visual Pinball X (`.vpx`) existante et injecte un environnement VR complet autour de celle-ci.

Deux choix indépendants définissent le résultat :

- **Cabinet Pack** — géométrie du pincab, configuration backbox/DMD et slots d'artwork.
- **Room Style** — environnement VR autour du cabinet.

La table générée est enregistrée dans un nouveau fichier `.vpx`. La table source n'est pas remplacée.

## 2. Installation

1. Téléchargez la dernière release.
2. Extrayez l'archive.
3. Lancez `VpxVRInjector.exe`.

Aucune installation Python n'est nécessaire pour la build autonome.

**Systèmes pris en charge :** Windows 10 / 11.

## 3. Workflow recommandé

1. Choisissez un **Cabinet Pack**.
2. Choisissez la Room **Standard** ou **Deluxe**.
3. Chargez la table `.vpx` source.
4. Consultez l'éventuelle alerte et ouvrez **VR Cleanup** si nécessaire.
5. Gardez **Dimensions auto** activé pour le premier essai.
6. Ajustez les valeurs Generic uniquement si nécessaire.
7. Ajustez **DMD Custom** uniquement pour les cas atypiques.
8. Choisissez éventuellement la **couleur des boutons**.
9. Personnalisez les artworks.
10. Contrôlez le résultat dans l'**Aperçu 3D**.
11. Activez éventuellement la **sphère Mixed Reality**.
12. Cliquez sur **Injecter VR**.
13. Choisissez le nom et le dossier de destination.
14. Lancez éventuellement automatiquement la table générée.

Nom suggéré :

```text
NomDeLaTable_VR.vpx
```

## 4. Cabinet Pack

Le **Cabinet Pack** définit le pincab lui-même. Les packs disponibles comprennent :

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

Le bouton **`?`** affiche l'aperçu du pack.

Chaque Cabinet Pack peut définir sa propre :

- géométrie de cabinet
- géométrie de backbox
- configuration DMD
- liste de matériaux
- liste de slots d'artwork
- logique de redimensionnement et de positionnement

## 5. Room Style

La **Room Style** est indépendante du Cabinet Pack.

### Standard

La Room Standard propose :

- Mur gauche
- Mur droit
- Sol
- Plafond

Ces textures sont personnalisables.

### Deluxe

La Room Deluxe utilise un appartement détaillé composé de meshes aux UV complexes.

Les textures suivantes sont volontairement protégées et injectées automatiquement :

- Apartment Walls
- Furniture 1
- Furniture 2

Vous pouvez toujours personnaliser :

- les artworks du cabinet
- backbox / backglass
- **Poster 1**
- **Poster 2**
- les autres slots compatibles du Cabinet Pack

## 6. Charger une table VPX source

Cliquez sur la zone **TABLE VPX** ou glissez-déposez un `.vpx`.

L'application analyse alors la table et peut :

- lire les dimensions du playfield
- extraire les images intégrées
- suggérer des artworks utiles
- détecter certains DMD DigitGrid / Flashers
- exposer les GameItems à VR Cleanup
- détecter des objets liés à une ancienne VR
- détecter des conflits potentiels dont le nom contient `Rail` ou `Rails`

### Alerte combinée VR / Rails

Si des objets VR existants et/ou des candidats Rail/Rails sont détectés, VPX VR Injector affiche **une seule alerte combinée**.

Elle indique les catégories détectées et propose d'ouvrir immédiatement **VR Cleanup**.

L'alerte n'est pas bloquante : vous pouvez continuer normalement si vous ne souhaitez pas ouvrir VR Cleanup.

## 7. Dimensions automatiques

**⚡ Dimensions auto** adapte le Cabinet Pack aux dimensions du playfield source.

Conservez cette option activée dans la majorité des cas. Les réglages Generic servent à corriger le résultat si nécessaire après vérification.

La géométrie de la Room est gérée séparément du redimensionnement du cabinet.

## 8. Réglages Generic

### Taille

- **Width (+/-)** — largeur du cabinet
- **Length (+/-)** — longueur du cabinet

### Position

- **X Offset** — correction horizontale
- **Y Offset** — correction avant/arrière selon les axes du pack
- **Z Offset** — correction verticale/profondeur selon la logique du template

Le bouton **↺ Reset** remet les valeurs Generic à `0`.

### Old School

Old School utilise des ajustements proportionnels. Les valeurs élevées produisent donc des changements géométriques importants.

Les ensembles de boutons animés suivent les mêmes règles de transformation du cabinet, y compris avec les réglages Custom/Generic.

## 9. DMD Custom

Le DMD est automatiquement ancré à la transformation finale du backbox et suit les changements de dimensions du cabinet.

Dans la majorité des cas, gardez toutes les valeurs DMD Custom à `0`.

Pour une table nécessitant un micro-ajustement :

- **X** — décalage horizontal
- **Y** — décalage selon le plan du pack
- **Depth** — correction avant/arrière
- **Width** — correction finale de largeur
- **Height** — correction finale de hauteur

Ces valeurs sont enregistrées dans les presets Generic.

## 10. Presets Generic

Les presets Generic enregistrent :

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

Vous pouvez créer, charger, supprimer, importer et exporter des presets.

Extension partagée :

```text
.vrippreset
```

Les anciens presets restent compatibles ; les valeurs DMD manquantes sont chargées à `0`.

## 11. BUTTONS CUSTOM

La zone **BUTTONS CUSTOM** permet de choisir la couleur des boutons de flipper du cabinet avant l'injection.

Une seule couleur est appliquée à :

- bague fixe gauche
- poussoir mobile gauche
- bague fixe droite
- poussoir mobile droit

La couleur choisie est mémorisée et visible dans l'**Aperçu 3D**.

Le bouton de reset remet la couleur rouge par défaut.

### Matériau dédié

VPX VR Injector utilise son propre matériau de bouton. Il ne dépend pas du nom des matériaux présents dans la table source et la couleur choisie ne recolore pas les autres objets de la table.

### Animation des boutons

Dans la table générée :

- touche flipper gauche → le poussoir gauche rentre
- touche flipper droite → le poussoir droit rentre
- les bagues extérieures restent fixes sur le cabinet
- les deux boutons peuvent être actionnés simultanément

Les boutons suivent les redimensionnements du Cabinet Pack et les réglages Generic/Custom.

## 12. Slots d'artwork

L'écran principal affiche uniquement les slots compatibles avec le Cabinet Pack et la Room Style sélectionnés.

Slots cabinet possibles :

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

### Room Standard

- Mur gauche
- Mur droit
- Sol
- Plafond

### Room Deluxe

Les UV complexes de l'appartement ne sont pas proposées à l'édition normale. Les slots de Room personnalisables comprennent :

- Poster 1
- Poster 2

Les images peuvent être affectées par clic, glisser-déposer, extraction de la table source, éditeur, bibliothèque intégrée ou import d'un résultat IA.

## 13. Bibliothèques intégrées

### Bibliothèque de textures Standard

Les slots compatibles proposent des textures intégrées pour :

- Sol
- Plafond
- Mur gauche
- Mur droit

Une texture sélectionnée devient l'artwork du slot et reste modifiable dans l'éditeur.

L'orientation des murs reste cohérente entre bibliothèque, éditeur, vignette, Aperçu 3D et Room finale. Les transformations VPX nécessaires sont gérées automatiquement.

### Bibliothèque de posters Deluxe

Poster 1 et Poster 2 disposent d'une bibliothèque intégrée. Les posters sélectionnés restent modifiables dans l'éditeur normal.

## 14. Images extraites de la table

Les images intégrées au `.vpx` peuvent être réutilisées comme artworks.

VPX VR Injector propose d'abord les images probablement utiles selon leur nom, leurs dimensions et leur ratio.

- **Export** — enregistre l'image sélectionnée
- **Utiliser comme...** — l'affecte à un slot compatible
- **Tout afficher** — affiche toutes les images extraites

Les cibles proposées suivent toujours le Cabinet Pack et la Room Style actifs.

## 15. Éditeur de textures

L'éditeur intégré prend en charge :

- plusieurs calques
- déplacement
- redimensionnement
- zoom X/Y indépendant
- rotation
- miroir horizontal
- ordre des calques
- duplication
- reset
- réorganisation par glisser-déposer
- collage depuis le presse-papiers
- rognage inline
- Available Images
- AI Artwork Assistant

### Déplacement clavier

- **Flèche** = 1 px
- **Shift + Flèche** = 10 px

### Dupliquer à l'opposé

Crée une copie miroir à la position symétrique, particulièrement utile pour les côtés du cabinet.

## 16. Outil Rogner

Sélectionnez un calque puis utilisez **✂ Rogner**.

La zone de crop se déplace et se redimensionne directement dans le canvas.

- **Entrée** = appliquer
- **Échap** = annuler

Le contenu rogné conserve sa taille et sa position visibles dans la composition.

## 17. Masques `*_Empty`

Certains slots possèdent un masque `*_Empty` associé.

L'éditeur prépare automatiquement :

1. l'artwork dessous
2. le masque dessus
3. l'artwork sélectionné

Cela facilite le placement derrière les éléments matériels et découpes protégées du cabinet.

## 18. AI Artwork Assistant / Studio

Services Web pris en charge :

- Gemini
- ChatGPT

Aucune API payante n'est nécessaire. VPX VR Injector prépare les prompts et images puis ouvre le site du fournisseur pour le collage/dépôt manuel.

Les références peuvent provenir :

- de la table source
- de fichiers externes

Le Studio permet de préparer plusieurs slots compatibles tout en conservant la même conversation IA.

Formats Artwork générique :

- Paysage 16:9
- Portrait 9:16
- Carré 1:1

Les UV protégés de la Room Deluxe sont exclus des cibles IA. Poster 1 et Poster 2 restent disponibles.

## 19. Aperçu 3D

L'Aperçu 3D utilise les vrais meshes primitives et UV VPX de la configuration sélectionnée.

Il affiche :

- Cabinet Pack actif
- Room Style active
- artworks courants
- couleur courante des boutons
- proportions courantes du cabinet

### Contrôles

- glisser souris = rotation
- molette = zoom
- Avant / Gauche / Droite / Arrière / Dessus / 3/4
- focus Room complète / Cabinet / Backbox
- afficher/masquer Room
- afficher/masquer Cabinet
- Reset

L'éclairage reste simplifié par rapport à VPX.

## 20. VR Cleanup

**🧹 VR Cleanup** liste les GameItems de la table source avec leur nom, type et état de visibilité.

Les objets contenant **Rail** ou **Rails** sont remontés en priorité comme candidats probables au nettoyage.

Cochez **Masquer en VR** uniquement pour les objets que vous souhaitez rendre invisibles dans la table générée.

VR Cleanup ne supprime rien de la table `.vpx` source.

## 21. Animation progressive du plunger

`PinCab_Shooter` utilise une animation progressive de tirage/relâchement.

L'animation suit la position finale injectée et reste compatible avec le scaling du pack et les réglages Generic.

## 22. Sphère Mixed Reality

Activez **Sphère 360° Mixed Reality** avant l'injection pour ajouter la sphère chroma key optionnelle.

Couleurs disponibles :

- Vert
- Magenta
- Blanc
- Noir

La table générée reçoit un choix **F12 VR Environment** :

- VR Room
- Mixed Reality

La Room Style active est masquée lorsque le mode MR est activé, tandis que le cabinet reste disponible comme prévu.

## 23. DMD DigitGrid / Flashers

Certaines tables utilisent des Flashers VPX au lieu d'un DMD VPinMAME classique.

Noms typiques :

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector peut détecter cet ensemble et le repositionner sur la zone DMD du Cabinet Pack.

## 24. Tables EM et `.directb2s`

Pour les tables EM ou celles dont l'affichage est intégré au backglass, conservez un fichier DirectB2S correspondant à côté de la table VR générée.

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

## 25. Sauvegarde originale

**Sauvegarde originale** crée une copie de sécurité supplémentaire de la table source.

Elle est désactivée par défaut, puisque la table VR générée est déjà enregistrée séparément via **Enregistrer sous**.

## 26. Lancement automatique après injection

Dans **Paramètres > Lancement automatique après injection**, vous pouvez choisir l'exécutable utilisé pour tester automatiquement une table après une injection réussie.

Les arguments personnalisés peuvent utiliser :

```text
{table}
```

Avec un exécutable VPinballX et des arguments laissés vides, VPX VR Injector peut utiliser automatiquement la commande de lecture habituelle.

La table n'est lancée qu'après la réussite de l'injection.

## 27. Mise à jour automatique

L'updater portable peut :

- vérifier les releases GitHub
- télécharger et valider la mise à jour
- remplacer les fichiers gérés par l'application
- préserver les fichiers externes et données utilisateur
- restaurer la version précédente si nécessaire
- relancer VPX VR Injector

## 28. Langue, thèmes et tutoriels

L'interface prend en charge :

- Français
- Anglais
- thème sombre
- thème clair

Deux guides sont intégrés :

- **Tour rapide** — workflow essentiel
- **Tutoriel complet** — passage détaillé des principaux contrôles et fonctionnalités

Les deux peuvent être relancés depuis le menu **Aide**.

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Testing & feedback: **Speedygonzales**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
