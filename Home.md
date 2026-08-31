# VPX VR Injector — User Guide / Wiki

> **Documentation target: VPX VR Injector 2.0**

This Wiki is a practical guide to using VPX VR Injector. It focuses on **how the application works and how to use the main options and features**, rather than listing version-by-version changes.

---

# 🇬🇧 English

## 1. What VPX VR Injector does

VPX VR Injector takes an existing Visual Pinball X (`.vpx`) table and injects a complete VR setup around it.

Starting with **v2.0**, two independent choices define the result:

- **Cabinet Pack** — the cabinet geometry and cabinet-specific artwork slots.
- **Room Style** — the VR environment surrounding the cabinet.

The generated VR table is saved as a separate `.vpx` file. The source table is not replaced.

---

## 2. Installation

1. Download the latest `VpxVRInjector.zip` release.
2. Extract the ZIP to any folder.
3. Run:

```text
VpxVRInjector.exe
```

No Python installation is required for the standalone build.

**Supported OS:** Windows 10 / 11.

---

## 3. Basic workflow

For most tables:

1. Choose a **Cabinet Pack**.
2. Choose a **Room Style**.
3. Load the source `.vpx` table.
4. Keep **Auto dimensions** enabled.
5. Customize the available artwork slots.
6. Optionally use **VR Cleanup**.
7. Check the result in the **3D Preview**.
8. Optionally enable the **Mixed Reality sphere**.
9. Click **Inject VR**.
10. Choose the destination with **Save As**.
11. Open the generated table in VPX VR mode.

The default suggested filename is usually:

```text
TableName_VR.vpx
```

---

## 4. Cabinet Pack and Room Style

### Cabinet Pack

The **Cabinet Pack** defines the cabinet itself.

Current packs include, among others:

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

Use the **`?`** button near the Cabinet Pack selector to view the pack preview.

Different Cabinet Packs can contain different:

- cabinet geometry
- backbox geometry
- DMD objects
- artwork slots
- scaling rules

### Room Style

The **Room Style** is independent from the Cabinet Pack.

#### Standard

The Standard Room is the classic VPX VR Injector environment.

It can include:

- Left Wall
- Right Wall
- Floor
- Roof

These Room textures can be customized.

#### Deluxe

The Deluxe Room uses a detailed apartment environment made from several UV-mapped 3D meshes.

The following complex Room textures are deliberately protected:

- Apartment Walls
- Furniture 1
- Furniture 2

They are injected automatically and cannot be edited from VPX VR Injector.

The Deluxe Room still allows customization of:

- Cabinet artwork
- Backbox / Backglass artwork
- **Poster 1**
- **Poster 2**
- other compatible cabinet slots from the selected Cabinet Pack

This separation allows the same Cabinet Pack to be used with either Standard or Deluxe without creating duplicate packs.

---

## 5. Loading a source VPX table

Drag a `.vpx` file onto the **TABLE VPX** area, or click the area to browse for a file.

After loading, VPX VR Injector scans the table and can:

- read playfield dimensions
- extract embedded images
- suggest useful artwork
- detect some non-standard DMD setups
- expose source GameItems to VR Cleanup
- detect whether the source table already appears to contain VR objects

### Existing VR-object warning

If the loaded table appears to already contain a VR Room, VPX VR Injector displays a warning.

This does not block the workflow, but injecting another VR setup into an existing VR table can create:

- duplicated cabinet parts
- overlapping Room geometry
- unexpected visual conflicts

Using a non-VR source table is recommended whenever possible.

---

## 6. Auto dimensions

**⚡ Auto dimensions** automatically scales the selected Cabinet Pack to the source playfield size.

This should normally stay enabled.

Manual Generic adjustments can then be used only when the automatic result needs correction.

The selected Room Style is handled separately so Deluxe Room geometry is not incorrectly stretched like cabinet geometry.

---

## 7. Generic adjustments

The Generic controls apply manual corrections to the cabinet.

### Size

- **Width (+/-)** — changes cabinet width
- **Length (+/-)** — changes cabinet length

### Position

- **X Offset** — left/right
- **Y Offset** — forward/back according to the VPX coordinate system used by the pack
- **Z Offset** — height/depth adjustment according to the current template logic

`X = 0` uses centered behavior.

Use **↺ Reset** to return all Generic values to `0`.

### Old School pack

Old School uses proportional dimension adjustments.

Examples:

```text
+10  ≈ 110%
+50  ≈ 150%
+100 ≈ 200%
```

Large values therefore create large geometry changes.

---

## 8. Generic presets

Generic presets save:

- Width
- Length
- X
- Y
- Z

You can create, load, delete, import and export presets.

Shared presets use the `.vrippreset` extension.

---

## 9. Artwork slots

The main window shows the artwork slots currently available.

The visible slots depend on both:

- the selected Cabinet Pack
- the selected Room Style

Typical cabinet slots include:

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

### Standard Room slots

Standard can additionally expose:

- Left Wall
- Right Wall
- Floor
- Roof

### Deluxe Room slots

Deluxe hides the protected Apartment UV maps and exposes:

- Poster 1
- Poster 2

The posters use the normal VPX VR Injector image editor and can be customized like other artwork slots.

You can assign an image by:

- clicking the slot
- dragging an image onto the slot
- using an extracted source-table image
- using the built-in editor
- importing an AI-generated result

---

## 10. Built-in Texture Library

Introduced in v1.9, the **Built-in Texture Library** provides ready-to-use textures for compatible Standard Room slots.

It is available for:

- Floor
- Roof
- Left Wall
- Right Wall

Choose a built-in texture, preview it, then use it as the current slot artwork.

The selected texture remains fully editable in the normal texture editor.

### Wall orientation

Built-in wall textures are displayed in the same logical orientation everywhere:

- Built-in Library
- texture editor
- main slot preview
- 3D Preview
- final VR Room

VPX VR Injector applies any technical VPX transformation internally.

The user should not manually mirror or rotate the wall texture to compensate for VPX.

---

## 11. Images extracted from the source table

When a table is loaded, embedded VPX images can be reused as artwork.

VPX VR Injector first shows likely useful images based on:

- name
- dimensions
- aspect ratio

Use **Show all** if the wanted image is not in the suggested list.

Hover/select an entry to preview it.

Use **Use as...** to send an extracted image directly to a compatible target slot.

Only slots valid for the current Cabinet Pack / Room Style are offered.

---

## 12. Built-in texture editor

The texture editor supports:

- multiple layers
- move
- resize
- independent X/Y zoom
- rotation
- horizontal mirror
- layer ordering
- duplicate layer
- reset
- drag-and-drop reordering
- clipboard paste
- inline crop
- source-table Available Images
- AI Artwork Assistant

### Keyboard movement

- **Arrow** = move by 1 px
- **Shift + Arrow** = move by 10 px

### Duplicate to opposite side

Creates a mirrored copy at the symmetric position.

This is particularly useful for cabinet side artwork.

---

## 13. Crop tool

Select a layer and use **✂ Crop**.

The crop tool works directly on the editor canvas.

You can:

- move the crop area
- resize it
- reset it
- cancel
- apply the crop

Keyboard:

- **Enter** = apply
- **Esc** = cancel

The cropped content keeps its visible size and position in the composition.

---

## 14. `*_Empty` masks

Some Cabinet Packs provide a matching `*_Empty` image for an artwork slot.

The editor can automatically prepare:

1. artwork image underneath
2. `*_Empty` mask above
3. artwork layer selected

This makes it easier to place artwork behind hardware, cutouts and protected areas.

---

## 15. AI Artwork Assistant

VPX VR Injector supports:

- **Gemini**
- **ChatGPT**

No paid API is required.

The application prepares the prompt and reference images, then opens the selected provider website.

References can come from:

- source-table images
- external files

Available AI targets automatically match the active Cabinet Pack and Room Style.

Protected Deluxe Apartment UV maps are never exposed as normal editable targets.

Poster 1 and Poster 2 are valid Deluxe artwork targets.

---

## 16. AI Artwork Studio — multiple slots

The Studio allows several compatible artwork slots to be generated in sequence while keeping the same AI conversation.

Typical workflow:

1. choose Gemini or ChatGPT
2. choose reference images
3. select compatible slots
4. prepare a slot
5. paste the prompt manually
6. drag/drop prepared images
7. generate and download the HD result
8. import the result
9. continue to the next slot

Automatic prompt pasting remains intentionally disabled.

---

## 17. 3D Preview

The integrated 3D Preview displays the actual selected combination of:

- Cabinet Pack
- Room Style
- current textures

It uses:

- real VPX primitive meshes
- object transformations
- VPX UV mapping

The viewer keeps the real spatial convention:

- Left Wall is physically on the left
- Right Wall is physically on the right

### Standard Room

Shows the cabinet plus Standard:

- floor
- roof
- left/right walls

### Deluxe Room

Shows the cabinet inside the detailed Apartment Room, including:

- Apartment Walls
- Furniture
- Poster 1
- Poster 2

The Deluxe Room uses its own closer default camera framing because the environment is larger than the Standard Room.

### Controls

- mouse drag = orbit
- mouse wheel = zoom
- Front
- Left
- Right
- Rear
- Top
- 3/4
- Full VR Room focus
- Cabinet focus
- Backbox focus
- show/hide Room
- show/hide Cabinet
- Reset

Lighting and materials are simplified compared with VPX itself.

---

## 18. VR Cleanup

Use **🧹 VR Cleanup** when source-table objects may conflict with the injected cabinet.

The dialog lists GameItems with:

- name
- type
- visibility
- Hide in VR checkbox

Names containing **Rail** or **Rails** are highlighted as likely cleanup candidates.

VR Cleanup does not delete source objects. It only makes supported selected objects invisible in the generated VR table.

---

## 19. Progressive VR plunger

The injected `PinCab_Shooter` uses a progressive pull/release animation.

The animation follows the shooter's final injected position and works with pack scaling and Generic adjustments.

---

## 20. Mixed Reality sphere

Enable **360° Mixed Reality Sphere** before injection to add the optional MR background sphere.

Available colors:

- Green
- Magenta
- White
- Black

The generated table receives an F12 **VR Environment** switch:

- **VR Room**
- **Mixed Reality**

In Mixed Reality mode, the environment belonging to the selected Room Style is hidden:

- Standard Room objects are hidden in Standard mode
- Deluxe Apartment objects and posters are hidden in Deluxe mode

The cabinet stays available as intended.

The normal VR Room is the default at table launch.

---

## 21. DigitGrid / Flasher DMD support

Some tables use VPX Flashers instead of a standard VPinMAME DMD.

Typical names:

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector can detect this layout and reposition it onto the DMD area of the selected Cabinet Pack.

---

## 22. EM tables and `.directb2s`

For EM tables, and other tables whose score/display is integrated into the backglass, keep a matching DirectB2S file next to the generated VR table.

Example:

```text
Original:
MyTable.vpx
MyTable.directb2s

Generated:
MyTable_VR.vpx
MyTable_VR.directb2s
```

The `.directb2s` base filename must exactly match the generated `.vpx` filename.

---

## 23. Original backup

The optional **Original backup** setting creates an additional safety copy.

It is **disabled by default**.

The generated VR table is already saved separately through **Save As**.

---

## 24. Automatic updates

VPX VR Injector includes a portable updater.

It can:

- check GitHub Releases
- download and validate an update
- replace only application-managed files
- preserve unrelated files and user data
- roll back if replacement fails
- relaunch the application

No installer is required.

---

## 25. Language, themes and tutorials

The application supports:

- English
- French
- Dark theme
- Light theme

The selected theme is remembered.

The application also includes:

- **Quick Tour**
- **Detailed Tutorial**

The v2.0 onboarding explains the Cabinet Pack / Room Style workflow, Standard vs Deluxe, Built-in Texture Library, editable Deluxe posters, Preview 3D, VR Cleanup and Mixed Reality behavior.

---

## 26. Recommended workflow

1. choose the correct Cabinet Pack
2. choose Standard or Deluxe Room
3. load the source table
4. keep Auto dimensions enabled
5. leave Generic values at `0` for the first test
6. customize available artwork
7. inspect the 3D Preview
8. use VR Cleanup if necessary
9. enable Mixed Reality sphere if wanted
10. inject
11. test the generated table in VPX

Only add manual Generic corrections after checking the first result.

---

# 🇫🇷 Français

## 1. À quoi sert VPX VR Injector ?

VPX VR Injector prend une table Visual Pinball X (`.vpx`) existante et injecte un environnement VR complet autour de celle-ci.

À partir de la **v2.0**, le résultat dépend de deux choix indépendants :

- **Cabinet Pack** — la géométrie du cabinet et ses slots d'artwork.
- **Room Style** — l'environnement VR autour du cabinet.

La table VR générée est enregistrée dans un nouveau fichier `.vpx`. La table source n'est pas remplacée.

---

## 2. Installation

1. Téléchargez la dernière release `VpxVRInjector.zip`.
2. Extrayez le ZIP.
3. Lancez :

```text
VpxVRInjector.exe
```

Aucune installation Python n'est nécessaire avec la build autonome.

**Systèmes pris en charge :** Windows 10 / 11.

---

## 3. Workflow de base

1. Choisissez un **Cabinet Pack**.
2. Choisissez une **Room Style**.
3. Chargez la table `.vpx` source.
4. Laissez **Dimensions auto** activé.
5. Personnalisez les slots disponibles.
6. Utilisez éventuellement **VR Cleanup**.
7. Vérifiez le résultat dans l'**Aperçu 3D**.
8. Activez éventuellement la **sphère Mixed Reality**.
9. Cliquez sur **Injecter VR**.
10. Choisissez la destination avec **Enregistrer sous**.
11. Ouvrez la table générée dans VPX en mode VR.

Le nom proposé est généralement :

```text
NomDeLaTable_VR.vpx
```

---

## 4. Cabinet Pack et Room Style

### Cabinet Pack

Le **Cabinet Pack** définit le pincab.

Les packs comprennent notamment :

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

Chaque Cabinet Pack peut avoir sa propre :

- géométrie
- backbox
- configuration DMD
- liste de slots
- logique de redimensionnement

### Room Style

La **Room Style** est indépendante du Cabinet Pack.

#### Standard

La Room Standard correspond à la Room classique de VPX VR Injector :

- Mur gauche
- Mur droit
- Sol
- Plafond

Ces textures sont personnalisables.

#### Deluxe

La Room Deluxe utilise un appartement détaillé composé d'objets 3D aux UV complexes.

Les textures suivantes sont volontairement protégées :

- Apartment Walls
- Furniture 1
- Furniture 2

Elles sont injectées automatiquement et ne sont pas modifiables.

En Deluxe, vous pouvez toujours personnaliser :

- les artworks du cabinet
- Backbox / Backglass
- **Poster 1**
- **Poster 2**
- les autres slots compatibles du Cabinet Pack

Ainsi, le même Cabinet Pack peut fonctionner avec Standard ou Deluxe sans dupliquer le pack complet.

---

## 5. Charger une table VPX source

Glissez un fichier `.vpx` sur **TABLE VPX** ou cliquez sur la zone.

Après chargement, le logiciel peut :

- lire les dimensions du playfield
- extraire les images
- proposer les artworks intéressants
- détecter certains DMD non standards
- lister les GameItems pour VR Cleanup
- détecter si la table semble déjà contenir une VR Room

### Alerte VR existante

Si des objets typiques d'une VR Room sont détectés, une alerte est affichée.

Elle ne bloque pas l'utilisation, mais injecter une nouvelle Room dans une table déjà VR peut provoquer :

- des doublons de cabinet
- des géométries superposées
- des conflits visuels

Il est recommandé d'utiliser une table source non VR lorsque c'est possible.

---

## 6. Dimensions auto

**⚡ Dimensions auto** adapte automatiquement le Cabinet Pack aux dimensions du playfield source.

Il est recommandé de conserver cette option activée.

Les réglages Generic servent ensuite uniquement à corriger le cabinet si nécessaire.

La Room Style est gérée séparément afin d'éviter de déformer incorrectement les objets complexes de la Room Deluxe.

---

## 7. Réglages Generic

### Taille

- **Width / Largeur (+/-)**
- **Length / Longueur (+/-)**

### Position

- **X Offset**
- **Y Offset**
- **Z Offset**

Avec `X = 0`, le redimensionnement horizontal reste centré.

Le bouton **↺ Reset** remet toutes les valeurs à `0`.

### Old School

Old School utilise des ajustements proportionnels :

```text
+10  ≈ 110 %
+50  ≈ 150 %
+100 ≈ 200 %
```

---

## 8. Presets Generic

Un preset sauvegarde :

- Width
- Length
- X
- Y
- Z

Vous pouvez créer, charger, supprimer, importer et exporter des presets.

Extension : `.vrippreset`.

---

## 9. Slots d'artwork

Les slots visibles dépendent désormais de :

- votre Cabinet Pack
- votre Room Style

Slots cabinet possibles :

- Cabinet
- Backbox
- Backglass
- Blades
- Speaker
- Grilles
- Coin Door

### Room Standard

Peut également afficher :

- Mur gauche
- Mur droit
- Sol
- Plafond

### Room Deluxe

Les UV complexes de l'appartement sont masqués de l'éditeur.

Seuls les éléments de Room prévus pour être personnalisés sont affichés :

- **Poster 1**
- **Poster 2**

Les posters utilisent l'éditeur d'images complet.

---

## 10. Bibliothèque de textures intégrée

Introduite en v1.9, la **Bibliothèque de textures intégrée** est disponible pour les slots compatibles de la Room Standard :

- Sol
- Plafond
- Mur gauche
- Mur droit

Sélectionnez une texture, prévisualisez-la puis appliquez-la au slot.

Elle reste ensuite modifiable dans l'éditeur.

### Orientation des murs

Les murs sont affichés dans le même sens logique dans :

- la bibliothèque
- l'éditeur
- la vignette du slot
- l'Aperçu 3D
- la Room injectée

Les transformations techniques nécessaires à VPX sont réalisées automatiquement.

---

## 11. Images extraites de la table

Les images internes au VPX peuvent être réutilisées comme artwork.

Le logiciel propose les images probablement intéressantes selon :

- le nom
- les dimensions
- le ratio

Utilisez **Tout afficher** pour voir la liste complète.

**Utiliser comme...** n'affiche que les slots compatibles avec la configuration Cabinet Pack / Room Style courante.

---

## 12. Éditeur de textures intégré

Fonctions principales :

- calques multiples
- déplacement
- redimensionnement
- zoom X/Y
- rotation
- miroir horizontal
- ordre des calques
- duplication
- reset
- Coller une image
- Rogner
- Images disponibles
- AI Artwork Assistant

### Clavier

- **Flèche** = 1 px
- **Shift + Flèche** = 10 px

### Dupliquer à l'opposé

Crée une copie miroir placée symétriquement, utile notamment pour les sides du cabinet.

---

## 13. Outil Rogner

Le rognage se fait directement sur le canvas.

Vous pouvez déplacer/redimensionner la zone puis appliquer.

- **Entrée** = appliquer
- **Échap** = annuler

Le contenu garde sa taille et sa position visuelles après le crop.

---

## 14. Masques `*_Empty`

Certains slots utilisent un masque `*_Empty`.

L'éditeur prépare alors :

1. artwork dessous
2. masque dessus
3. artwork sélectionné

Cela simplifie le placement sous les éléments matériels du cabinet.

---

## 15. AI Artwork Assistant

Services Web pris en charge :

- **Gemini**
- **ChatGPT**

Aucune API payante n'est nécessaire.

Les images de référence peuvent provenir :

- de la table source
- de fichiers externes

Les cibles proposées suivent la configuration Cabinet Pack / Room Style.

Les UV protégés de la Room Deluxe ne sont jamais proposés comme slots classiques.

**Poster 1** et **Poster 2** peuvent être personnalisés comme les autres artworks.

---

## 16. AI Artwork Studio — plusieurs slots

Le Studio permet d'enchaîner plusieurs slots compatibles en conservant la même conversation IA.

Workflow :

1. choisir Gemini ou ChatGPT
2. choisir les références
3. sélectionner les slots
4. préparer un slot
5. coller le prompt
6. déposer les images
7. générer
8. télécharger le résultat HD
9. importer
10. passer au slot suivant

Le collage automatique du prompt reste volontairement désactivé.

---

## 17. Aperçu 3D

L'Aperçu 3D affiche la combinaison réelle :

- Cabinet Pack
- Room Style
- textures courantes

Il utilise les vrais meshes et UV VPX.

Le repère est logique :

- Mur gauche réellement à gauche
- Mur droit réellement à droite

### Standard

Affiche notamment :

- cabinet
- sol
- plafond
- murs

### Deluxe

Affiche le cabinet dans l'appartement complet :

- Apartment Walls
- Furniture
- Poster 1
- Poster 2

La caméra de démarrage Deluxe utilise un cadrage plus rapproché adapté à la taille de la Room.

### Contrôles

- glisser souris = rotation
- molette = zoom
- Avant
- Gauche
- Droite
- Arrière
- Dessus
- 3/4
- focus Room
- focus Cabinet
- focus Backbox
- afficher/masquer Room
- afficher/masquer Cabinet
- Reset

---

## 18. VR Cleanup

**🧹 VR Cleanup** permet de masquer dans la table VR générée certains objets déjà présents dans la table source.

La fenêtre affiche :

- nom
- type
- visibilité
- case Masquer en VR

Les objets contenant **Rail** ou **Rails** sont proposés en priorité.

Les objets ne sont pas supprimés de la table source.

---

## 19. Animation progressive du plunger

Le `PinCab_Shooter` utilise une animation progressive.

Elle suit la position finale du shooter après scaling et réglages Generic.

---

## 20. Sphère Mixed Reality

Activez **Sphère 360° Mixed Reality** avant injection.

Couleurs :

- Vert
- Magenta
- Blanc
- Noir

La table possède ensuite un choix F12 :

- **VR Room**
- **Mixed Reality**

La logique suit automatiquement la Room Style :

- en Standard, les objets de la Room Standard sont masqués
- en Deluxe, l'appartement et les posters sont masqués

Le cabinet reste géré indépendamment.

---

## 21. DMD DigitGrid / Flashers

Certaines tables utilisent :

```text
DigitGrid
digit001
digit002
...
```

VPX VR Injector peut détecter cette configuration et replacer les digits sur la zone DMD du Cabinet Pack.

---

## 22. Tables EM et `.directb2s`

Pour les tables EM ou dont l'affichage est intégré au backglass :

```text
Source :
MaTable.vpx
MaTable.directb2s

VR :
MaTable_VR.vpx
MaTable_VR.directb2s
```

Le nom de base du `.directb2s` doit correspondre exactement au `.vpx` généré.

---

## 23. Sauvegarde originale

**Sauvegarde originale** crée éventuellement une copie de sécurité supplémentaire.

Elle est **désactivée par défaut**.

La table VR est déjà enregistrée séparément via **Enregistrer sous**.

---

## 24. Mise à jour automatique

L'updater portable peut :

- vérifier GitHub Releases
- télécharger et valider l'archive
- remplacer uniquement les fichiers gérés par l'application
- préserver les fichiers externes et les données utilisateur
- restaurer la version précédente si nécessaire
- relancer VPX VR Injector

---

## 25. Langue, thèmes et tutoriels

L'application prend en charge :

- Français
- Anglais
- thème sombre
- thème clair

Le thème sélectionné est mémorisé.

Deux parcours d'aide sont disponibles :

- **Tour rapide**
- **Tutoriel complet**

Le tutoriel v2.0 présente notamment Cabinet Pack / Room Style, Standard / Deluxe, la Bibliothèque de textures, les posters Deluxe, l'Aperçu 3D, VR Cleanup et la Mixed Reality.

---

## 26. Workflow recommandé

1. choisissez le Cabinet Pack
2. choisissez Standard ou Deluxe
3. chargez la table
4. gardez Dimensions auto activé
5. laissez les Generic à `0` pour le premier test
6. personnalisez les slots disponibles
7. vérifiez avec l'Aperçu 3D
8. utilisez VR Cleanup si nécessaire
9. activez éventuellement la Mixed Reality
10. injectez
11. testez dans VPX

N'ajoutez des corrections Generic qu'après avoir vérifié le premier résultat.

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Testing & feedback: **Speedygonzales**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
