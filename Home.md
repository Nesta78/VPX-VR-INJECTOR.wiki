# VPX VR Injector — User Guide / Wiki

> **Documentation target: VPX VR Injector 1.6**

This Wiki is a practical guide to using VPX VR Injector. It focuses on **how the application works and how to use every major feature**, rather than listing version-by-version changes.

---

# 🇬🇧 English

## 1. What VPX VR Injector does

VPX VR Injector takes an existing Visual Pinball X (`.vpx`) table and injects a complete VR Room around it.

Depending on the selected pack, the injected Room can contain:

- cabinet
- backbox
- backglass
- legs
- rails
- buttons and cabinet hardware
- DMD support objects
- floor
- walls
- roof
- other pack-specific objects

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

1. Choose a **VR Room pack**.
2. Load the source `.vpx` table.
3. Keep **Auto dimensions** enabled.
4. Customize the artwork if desired.
5. Optionally use **VR Cleanup**.
6. Optionally inspect the result in the **3D Preview**.
7. Click **Inject VR**.
8. Choose the destination with **Save As**.
9. Open the generated table in VPX VR mode.

The default suggested filename is usually:

```text
TableName_VR.vpx
```

---

## 4. Choosing a VR Pack

The VR Room list is loaded from the `packs/` directory.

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

Use the **`?`** button near the pack selector to view the pack preview.

Different packs can have different artwork slots, cabinet geometry and scaling rules.

---

## 5. Loading a source VPX table

Drag a `.vpx` file onto the **TABLE VPX** area, or click the area to browse for a file.

After loading, VPX VR Injector scans the table and can:

- read the playfield dimensions
- extract embedded images
- suggest useful artwork
- detect some non-standard DMD setups
- make the source GameItems available to VR Cleanup

Image extraction and thumbnail creation run in the background so the interface stays responsive.

---

## 6. Auto dimensions

**⚡ Auto dimensions** automatically scales the selected VR pack to the source playfield size.

This should normally stay enabled.

The injector uses the reference dimensions of the selected pack and adjusts the Room to fit the loaded table.

Use manual Generic adjustments only when the automatic result needs a correction.

---

## 7. Generic adjustments

The Generic controls apply manual corrections on top of Auto dimensions.

### Size

- **Width (+/-)** — changes cabinet width
- **Length (+/-)** — changes cabinet length

### Position

- **X Offset** — left/right
- **Y Offset** — forward/back according to the VPX coordinate system used by the pack
- **Z Offset** — height/depth adjustment according to the current template logic

`X = 0` uses the centered coordinate behavior: changing Width does not intentionally push the cabinet to one side.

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

Generic presets save the current:

- Width
- Length
- X
- Y
- Z

You can:

- create a preset
- load a preset
- delete a user preset
- import a preset
- export a preset

Shared presets use the `.vrippreset` extension.

Presets are useful when several tables need similar cabinet corrections.

---

## 9. Artwork slots

The main window shows the artwork slots available for the selected pack.

Depending on the pack, these can include:

- Cabinet
- Backbox
- Backglass
- Left Wall
- Right Wall
- Floor
- Roof
- Blades
- Speaker
- Grilles
- Coin Door

Not every pack uses every slot.

You can assign an image by:

- clicking the slot
- dragging an image onto the slot
- using an extracted source-table image
- using the built-in editor
- importing an AI-generated result

### VR Wall orientation

Left and Right Wall images are shown in a natural orientation in the GUI/editor.

VPX VR Injector automatically applies the orientation correction required by VPX during injection. You do not need to rotate the wall image manually.

---

## 10. Images extracted from the source table

When a table is loaded, embedded VPX images can be reused as VR artwork.

VPX VR Injector first shows likely useful images based on their:

- name
- dimensions
- aspect ratio

Typical suggestions include:

- backglass
- backdrop
- translite
- cabinet art
- side art
- blades
- apron
- speaker / grill
- large background textures

Use **Show all** if the wanted image is not in the suggested list.

Hover/select an entry to preview it.

Use **Use as...** to send an extracted image directly to a target slot.

---

## 11. Built-in texture editor

The texture editor lets you build artwork without leaving VPX VR Injector.

### Layers

The editor supports multiple layers with:

- move
- resize
- independent X/Y zoom
- rotation
- horizontal mirror
- layer ordering
- duplicate layer
- reset
- drag-and-drop reordering

### Keyboard movement

- **Arrow** = move by 1 px
- **Shift + Arrow** = move by 10 px

### Paste image

Use:

- **Paste Image**
- or `Ctrl+V`

to add an image from the Windows clipboard as a new layer.

### Duplicate to opposite side

This creates a mirrored copy at the symmetric position.

It is especially useful when building left/right cabinet artwork.

### Available Images

The editor can open the list of images extracted from the source VPX table and add one as a new layer.

---

## 12. Crop tool

Select a layer and use **✂ Crop / Rogner**.

The crop tool works directly on the editor canvas.

You can:

- move the crop area
- resize it with the handles
- reset it
- cancel
- apply the crop

Keyboard:

- **Enter** = apply
- **Esc** = cancel

The important behavior is that the cropped content keeps its **visible size and position** in the composition. Cropping does not automatically enlarge the remaining pixels to fill the old layer bounds.

---

## 13. `*_Empty` masks

Some packs provide a matching `*_Empty` image for an artwork slot.

When a source or generated image is assigned to such a slot, VPX VR Injector can prepare the editor as:

1. artwork image on the bottom
2. `*_Empty` mask on top
3. artwork layer selected for immediate positioning

This makes it easy to fit the artwork underneath cabinet hardware, cutouts and protected areas.

---

## 14. AI Artwork Assistant

VPX VR Injector 1.6 supports two web-based AI providers:

- **Gemini**
- **ChatGPT**

The assistant does **not** use a paid API.

It prepares the workflow and opens the selected provider website.

### Provider selection

Choose Gemini or ChatGPT at the top of the AI window.

The selected provider changes:

- the generated prompt
- the website that opens
- the prompt text filename

Prompt files are named:

```text
gemini_prompt.txt
chatgpt_prompt.txt
```

### Reference images

References can come from:

- images extracted from the source VPX table
- external image files from your computer

Use **Add reference images** to import external files.

### Slot generation

Choose a target such as:

- Cabinet
- Backbox
- Backglass
- Left Wall
- Right Wall
- Floor
- Roof

For a masked slot, VPX VR Injector adds the matching green template to the prepared image folder.

The generated prompt explains which parts should be replaced and which parts must remain protected.

> AI image generation is not pixel-perfect. Always inspect the result before using it.

---

## 15. Generic Artwork

**Generic Artwork** is the first target in the AI target list.

It creates a free-form image that is not tied to a VPX mask or slot.

Choose the desired format:

- **Landscape — 16:9**
- **Portrait — 9:16**
- **Square — 1:1**

Landscape 16:9 is the default.

The AI prompt asks for:

- high-definition artwork
- edge-to-edge composition
- no mockup
- no surrounding cabinet/frame
- no slot mask

The resulting image can later be imported into any compatible texture slot or used as a layer in the editor.

---

## 16. AI Artwork Studio — multiple slots

Open **Generate multiple artworks with AI** from the AI Artwork Assistant.

The Studio lets you:

1. choose Gemini or ChatGPT
2. select reference images once
3. optionally add external references
4. select several artwork slots
5. prepare each slot one after another
6. download each generated result in full resolution
7. import the result into the matching VPX VR Injector slot

By default:

- Cabinet = selected
- Backbox = selected
- Backglass = selected
- Left Wall = not selected
- Right Wall = not selected
- Floor = not selected
- Roof = not selected

### Important: stay in the same AI conversation

For a multi-slot session, keep the **same Gemini or ChatGPT conversation**.

VPX VR Injector:

- copies the current prompt to the clipboard
- opens the prepared image folder
- opens/focuses the selected AI provider

You then:

1. paste the prompt manually
2. drag/drop the prepared images
3. generate the artwork
4. download the HD result
5. import it into the Studio

Automatic prompt pasting is intentionally disabled because manual paste is more reliable.

### Import generated HD image

Use **Import generated HD image** after downloading the result.

The Studio assigns it to the current slot.

If a matching `*_Empty` mask exists, the editor automatically opens/prepares the generated artwork underneath that mask.

### Opening AI from the texture editor

If the AI Assistant is opened while editing a specific slot, that slot is automatically selected as the target.

---

## 17. 3D VR Room Preview

The integrated 3D Preview displays the actual geometry from the selected VR pack.

It uses:

- real VPX primitive meshes
- object transformations
- VPX UV mapping
- currently selected textures

The preview can show:

- cabinet
- backbox
- backglass
- walls
- floor
- roof
- legs
- rails
- cabinet hardware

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

The preview is intended to validate geometry and artwork placement. Lighting/materials are simplified compared with VPX itself.

---

## 18. VR Cleanup

Use **🧹 VR Cleanup** before injection when objects already present in the source table may conflict with the injected cabinet.

The dialog lists source GameItems with:

- name
- type
- visibility
- Hide in VR checkbox

You can search by name/type.

Objects containing **Rail** or **Rails** are highlighted as likely cleanup candidates.

Use **Select suggestions** to select them quickly.

VR Cleanup does not delete the objects. It only makes supported selected objects invisible in the generated VR table.

The source table remains unchanged.

---

## 19. Progressive VR plunger

The injected `PinCab_Shooter` uses a progressive pull/release animation.

The animation is relative to the shooter's final injected position, so it works with pack scaling and Generic position adjustments.

There is no checkbox: the feature is added automatically when applicable.

---

## 20. Mixed Reality sphere

Enable **360° Mixed Reality Sphere** before injection to add the optional MR background sphere.

Available colors:

- Green — `RGB(0,255,0)`
- Magenta — `RGB(255,0,255)`
- White — `RGB(255,255,255)`
- Black — `RGB(0,0,0)`

The generated table receives an F12 **VR Environment** switch:

- **VR Room** — normal Room visible
- **Mixed Reality** — Room environment hidden, sphere visible

The normal VR Room is the default at table launch.

---

## 21. DigitGrid / Flasher DMD support

Some tables use VPX Flashers instead of a standard VPinMAME DMD.

Typical names are:

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector can detect this layout and reposition the digits onto the DMD area of the selected VR pack while keeping the table's original digit objects and script references.

A small manual adjustment in VPX Editor can still be necessary on unusual tables.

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

The optional **Original backup** setting can create an additional safety copy.

It is **disabled by default**.

The generated VR table itself is already saved as a separate file through **Save As**.

---

## 24. Injection and Save As

When ready:

1. click **Inject VR**
2. choose the output filename and folder
3. wait for injection to finish
4. open the generated table in VPX VR mode

Before injection, it is useful to check:

- dimensions
- Generic values
- artwork slots
- VR Cleanup selections
- Mixed Reality option
- 3D Preview

---

## 25. Automatic updates

VPX VR Injector includes a portable updater.

It can:

- check GitHub Releases automatically at startup
- check manually from **Help → Check for updates**
- download the update
- validate the archive
- close the main application
- replace the portable files
- preserve user data
- roll back if replacement fails
- relaunch VPX VR Injector

No installer is required.

---

## 26. Language and interface

The application supports:

- English
- French

The language can be changed from the Language menu.

The View menu also provides font-size controls.

---

## 27. Recommended workflow

For a first injection:

1. choose the correct VR pack
2. load the table
3. leave Auto dimensions enabled
4. keep Generic values at `0`
5. reuse source artwork or create new artwork
6. check the result in 3D Preview
7. use VR Cleanup if rails or other cabinet parts conflict
8. inject
9. test the generated table in VPX

Only then add manual Generic corrections if needed.

---

# 🇫🇷 Français

## 1. À quoi sert VPX VR Injector ?

VPX VR Injector prend une table Visual Pinball X (`.vpx`) existante et injecte une VR Room complète autour de celle-ci.

Selon le pack choisi, la Room peut contenir :

- cabinet
- backbox
- backglass
- pieds
- rails
- boutons et éléments du cabinet
- objets nécessaires au DMD
- sol
- murs
- plafond
- autres éléments spécifiques au pack

La table VR générée est enregistrée dans un nouveau fichier `.vpx`. La table source n'est pas remplacée.

---

## 2. Installation

1. Téléchargez la dernière release `VpxVRInjector.zip`.
2. Extrayez le ZIP où vous le souhaitez.
3. Lancez :

```text
VpxVRInjector.exe
```

Aucune installation Python n'est nécessaire avec la build autonome.

**Systèmes pris en charge :** Windows 10 / 11.

---

## 3. Workflow de base

Pour la majorité des tables :

1. Choisissez un **pack VR**.
2. Chargez la table `.vpx` source.
3. Laissez **Dimensions auto** activé.
4. Personnalisez éventuellement les artworks.
5. Utilisez éventuellement **VR Cleanup**.
6. Vérifiez éventuellement le résultat avec l'**Aperçu 3D**.
7. Cliquez sur **Injecter VR**.
8. Choisissez la destination avec **Enregistrer sous**.
9. Ouvrez la table générée dans VPX en mode VR.

Le nom proposé est généralement :

```text
NomDeLaTable_VR.vpx
```

---

## 4. Choisir un pack VR

La liste des VR Rooms est chargée depuis le dossier `packs/`.

Elle contient notamment :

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

Utilisez le bouton **`?`** à côté du sélecteur pour afficher l'aperçu du pack.

Chaque pack peut avoir ses propres slots d'artwork, sa propre géométrie et ses propres règles de scaling.

---

## 5. Charger une table VPX source

Glissez un fichier `.vpx` sur la zone **TABLE VPX**, ou cliquez sur la zone pour parcourir vos fichiers.

Après chargement, VPX VR Injector peut :

- lire les dimensions du playfield
- extraire les images intégrées
- proposer les artworks utiles
- détecter certains DMD non standards
- rendre les GameItems accessibles à VR Cleanup

L'extraction et les miniatures sont générées en arrière-plan afin de conserver une interface fluide.

---

## 6. Dimensions auto

**⚡ Dimensions auto** adapte automatiquement le pack VR à la taille du playfield source.

Il est recommandé de conserver cette option activée.

Le logiciel utilise les dimensions de référence du pack sélectionné et adapte la Room à la table chargée.

Les réglages Generic servent ensuite uniquement à corriger le résultat si nécessaire.

---

## 7. Réglages Generic

Les réglages Generic appliquent des corrections manuelles après les Dimensions auto.

### Taille

- **Width / Largeur (+/-)** — largeur du cabinet
- **Length / Longueur (+/-)** — longueur du cabinet

### Position

- **X Offset** — gauche/droite
- **Y Offset** — déplacement selon l'axe Y VPX utilisé par le pack
- **Z Offset** — hauteur/profondeur selon la logique du template

Avec le repère centré, `X = 0` correspond au centre horizontal.

Le bouton **↺ Reset** remet toutes les valeurs à `0`.

### Pack Old School

Old School utilise des ajustements proportionnels.

Exemples :

```text
+10  ≈ 110 %
+50  ≈ 150 %
+100 ≈ 200 %
```

Des valeurs élevées provoquent donc de grandes modifications de géométrie.

---

## 8. Presets Generic

Un preset sauvegarde :

- Width
- Length
- X
- Y
- Z

Vous pouvez :

- créer un preset
- charger un preset
- supprimer un preset utilisateur
- importer
- exporter

Les presets partagés utilisent l'extension `.vrippreset`.

---

## 9. Slots d'artwork

La fenêtre principale affiche les slots disponibles pour le pack sélectionné.

Selon le pack :

- Cabinet
- Backbox
- Backglass
- Mur gauche
- Mur droit
- Sol
- Plafond
- Blades
- Speaker
- Grilles
- Coin Door

Tous les packs n'utilisent pas tous les slots.

Vous pouvez affecter une image en :

- cliquant sur le slot
- glissant une image dessus
- utilisant une image extraite de la table
- passant par l'éditeur intégré
- important un résultat IA

### Orientation des murs VR

Les murs gauche/droit sont affichés dans leur sens naturel dans le GUI et dans l'éditeur.

VPX VR Injector applique automatiquement la correction d'orientation nécessaire lors de l'injection. Il ne faut donc pas retourner manuellement l'image.

---

## 10. Images extraites de la table source

Lorsqu'une table est chargée, les images internes du VPX peuvent être réutilisées.

Le logiciel propose d'abord les images probablement intéressantes selon :

- leur nom
- leurs dimensions
- leur ratio

Exemples :

- backglass
- backdrop
- translite
- cabinet
- side art
- blades
- apron
- speaker / grill
- grandes textures de fond

Utilisez **Tout afficher** pour voir la liste complète.

Survolez/sélectionnez une image pour afficher son aperçu.

Utilisez **Utiliser comme...** pour l'envoyer directement vers un slot.

---

## 11. Éditeur de textures intégré

L'éditeur permet de créer une texture directement dans VPX VR Injector.

### Calques

Fonctions principales :

- déplacement
- redimensionnement
- zoom X/Y indépendant
- rotation
- miroir horizontal
- réorganisation
- duplication
- reset
- glisser-déposer des calques

### Déplacement au clavier

- **Flèche** = 1 px
- **Shift + Flèche** = 10 px

### Coller une image

Utilisez :

- **Coller une image**
- ou `Ctrl+V`

pour ajouter une image du presse-papiers Windows comme nouveau calque.

### Dupliquer à l'opposé

Crée une copie miroir placée symétriquement.

Pratique pour les side arts gauche/droit.

### Images disponibles

Le bouton **Images disponibles** permet d'ajouter directement dans l'éditeur une image extraite de la table source.

---

## 12. Outil Rogner

Sélectionnez un calque puis utilisez **✂ Rogner**.

Le rognage se fait directement sur le canvas.

Vous pouvez :

- déplacer la zone
- redimensionner avec les poignées
- Reset
- Annuler
- Appliquer

Clavier :

- **Entrée** = appliquer
- **Échap** = annuler

La partie conservée garde sa **taille et sa position visuelles** dans la composition. Elle n'est pas réagrandie automatiquement après le crop.

---

## 13. Masques `*_Empty`

Certains packs fournissent un fichier `*_Empty` correspondant à un slot.

Lorsqu'une image est affectée à ce slot, l'éditeur peut préparer :

1. l'artwork en dessous
2. le masque `*_Empty` au-dessus
3. le calque artwork sélectionné

Cela permet d'ajuster facilement l'image sous les découpes et éléments matériels du cabinet.

---

## 14. AI Artwork Assistant

La version 1.6 prend en charge deux services IA Web :

- **Gemini**
- **ChatGPT**

L'assistant n'utilise **aucune API payante**.

Il prépare les fichiers et ouvre le site du provider choisi.

### Choix du provider

Choisissez Gemini ou ChatGPT en haut de la fenêtre.

Le provider détermine :

- le prompt
- le site ouvert
- le nom du fichier texte

Les prompts sont enregistrés sous :

```text
gemini_prompt.txt
chatgpt_prompt.txt
```

### Images de référence

Les références peuvent provenir :

- des images extraites de la table VPX
- de fichiers externes présents sur votre PC

Utilisez **Ajouter des images de référence** pour importer des fichiers externes.

### Génération pour un slot

Choisissez une cible :

- Cabinet
- Backbox
- Backglass
- Mur gauche
- Mur droit
- Sol
- Plafond

Pour un slot utilisant un masque, VPX VR Injector ajoute automatiquement le bon template vert au dossier préparé.

Le prompt explique les zones à remplacer et les éléments à protéger.

> La génération IA n'est pas fiable au pixel près. Vérifiez toujours visuellement le résultat.

---

## 15. Artwork générique

**Artwork générique** est le premier choix dans la liste des cibles IA.

Il permet de créer une image libre qui n'est liée à aucun masque VPX.

Formats disponibles :

- **Paysage — 16:9**
- **Portrait — 9:16**
- **Carré — 1:1**

Le format Paysage 16:9 est sélectionné par défaut.

Le prompt demande :

- une image HD
- un artwork plein cadre
- aucun mockup
- aucun cabinet/cadre autour
- aucun masque de slot

L'image générée peut ensuite être importée dans n'importe quel slot compatible ou ajoutée comme calque dans l'éditeur.

---

## 16. AI Artwork Studio — plusieurs slots

Depuis l'AI Artwork Assistant, ouvrez **Générer plusieurs artworks avec l'IA**.

Le Studio permet de :

1. choisir Gemini ou ChatGPT
2. sélectionner les références une seule fois
3. ajouter éventuellement des références externes
4. choisir plusieurs slots
5. préparer les slots les uns après les autres
6. télécharger chaque résultat en pleine résolution
7. importer chaque image dans le bon slot

Par défaut :

- Cabinet = coché
- Backbox = coché
- Backglass = coché
- Mur gauche = décoché
- Mur droit = décoché
- Sol = décoché
- Plafond = décoché

### Important : conserver la même conversation IA

Pour une session multi-slot, restez dans **la même conversation Gemini ou ChatGPT**.

VPX VR Injector :

- copie le prompt du slot courant
- ouvre le dossier d'images
- ouvre/remet au premier plan le provider choisi

Vous devez ensuite :

1. coller manuellement le prompt
2. glisser-déposer les images
3. générer l'artwork
4. télécharger le résultat HD
5. l'importer dans le Studio

Le collage automatique du prompt est volontairement désactivé.

### Importer l'image HD générée

Le bouton **Importer l'image HD générée** affecte automatiquement le fichier au slot courant.

Si un masque `*_Empty` existe, l'éditeur prépare automatiquement l'artwork sous ce masque.

### Depuis l'éditeur

Si vous lancez l'assistant IA alors qu'un slot est en cours d'édition, ce slot est automatiquement présélectionné.

---

## 17. Aperçu 3D de la VR Room

L'Aperçu 3D utilise directement les éléments du pack VR :

- vrais meshes VPX
- transformations des objets
- UV VPX
- textures sélectionnées

Il peut afficher :

- Cabinet
- Backbox
- Backglass
- murs
- sol
- plafond
- pieds
- rails
- hardware

### Contrôles

- glisser souris = rotation
- molette = zoom
- Avant
- Gauche
- Droite
- Arrière
- Dessus
- 3/4
- focus VR Room
- focus Cabinet
- focus Backbox
- afficher/masquer Room
- afficher/masquer Cabinet
- Reset

L'objectif est de vérifier la géométrie et les artworks. Le rendu des lumières/matériaux reste simplifié par rapport à VPX.

---

## 18. VR Cleanup

Utilisez **🧹 VR Cleanup** lorsqu'un objet existant dans la table source risque d'entrer en conflit avec le cabinet injecté.

La fenêtre affiche les GameItems avec :

- nom
- type
- visibilité
- case **Masquer en VR**

Une recherche permet de filtrer les objets.

Les noms contenant **Rail** ou **Rails** sont mis en avant comme suggestions.

Le bouton **Sélectionner les suggestions** permet de les cocher rapidement.

VR Cleanup ne supprime rien. Il rend simplement les objets compatibles sélectionnés invisibles dans la table VR générée.

La table source n'est pas modifiée.

---

## 19. Animation progressive du plunger

Le `PinCab_Shooter` injecté utilise une animation progressive au tirage et au relâchement.

L'animation se base sur la position finale du shooter après scaling et réglages Generic.

Aucune case n'est nécessaire : la fonction est ajoutée automatiquement lorsqu'elle s'applique.

---

## 20. Sphère Mixed Reality

Activez **Sphère 360° Mixed Reality** avant l'injection.

Couleurs disponibles :

- Vert — `RGB(0,255,0)`
- Magenta — `RGB(255,0,255)`
- Blanc — `RGB(255,255,255)`
- Noir — `RGB(0,0,0)`

La table générée possède ensuite un choix **VR Environment** dans F12 :

- **VR Room**
- **Mixed Reality**

La VR Room normale reste le mode de démarrage par défaut.

---

## 21. DMD DigitGrid / Flashers

Certaines tables construisent leur DMD avec des Flashers VPX :

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector peut détecter cette configuration et repositionner les digits sur le DMD du pack tout en conservant les objets et références du script original.

Selon la table, une petite correction manuelle dans VPX Editor peut encore être nécessaire.

---

## 22. Tables EM et `.directb2s`

Pour les tables EM ou les tables dont l'affichage est intégré au backglass, conservez un fichier DirectB2S correspondant au nom de la table VR générée.

Exemple :

```text
Source :
MaTable.vpx
MaTable.directb2s

VR :
MaTable_VR.vpx
MaTable_VR.directb2s
```

Le nom de base doit correspondre exactement.

---

## 23. Sauvegarde originale

L'option **Sauvegarde originale** peut créer une copie de sécurité supplémentaire.

Elle est **désactivée par défaut**.

La table VR générée est de toute façon enregistrée séparément via **Enregistrer sous**.

---

## 24. Injection et Enregistrer sous

Lorsque tout est prêt :

1. cliquez sur **Injecter VR**
2. choisissez le nom et le dossier du fichier
3. attendez la fin de l'injection
4. ouvrez la table générée dans VPX en mode VR

Avant l'injection, pensez à vérifier :

- dimensions
- valeurs Generic
- textures
- sélection VR Cleanup
- option Mixed Reality
- Aperçu 3D

---

## 25. Mise à jour automatique

VPX VR Injector possède un updater portable.

Il peut :

- vérifier automatiquement les Releases GitHub au démarrage
- vérifier manuellement via **Aide → Vérifier les mises à jour**
- télécharger et valider l'archive
- fermer l'application principale
- remplacer les fichiers
- conserver les données utilisateur
- restaurer la version précédente si nécessaire
- relancer VPX VR Injector

Aucun installateur n'est nécessaire.

---

## 26. Langue et interface

L'interface est disponible en :

- Français
- Anglais

La langue se change depuis le menu Langue.

Le menu Affichage permet également de modifier la taille des polices.

---

## 27. Workflow recommandé

Pour une première injection :

1. choisissez le bon pack
2. chargez la table
3. gardez Dimensions auto activé
4. laissez les Generic à `0`
5. ajoutez ou créez les artworks
6. vérifiez avec l'Aperçu 3D
7. utilisez VR Cleanup si nécessaire
8. injectez
9. testez dans VPX

N'ajoutez des corrections Generic qu'après avoir observé le premier résultat.

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Testing & feedback: **Speedygonzales**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
