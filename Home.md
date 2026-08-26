# VPX VR Injector — Wiki

> **Current documentation target:** VPX VR Injector 0.96
> VPX VR Injector adds a ready-to-use VR Room to an existing Visual Pinball X (`.vpx`) table, with automatic scaling, customizable cabinet artwork, presets, and special handling for some non-standard DMDs.

---

---

## 🇬🇧 English

### 1. Overview

**VPX VR Injector** automatically adds a **VR Room** to an existing Visual Pinball X table.

The application injects the elements provided by the selected VR pack: cabinet, backbox, rails, legs, walls, floor, roof, DMD and other template-specific objects. It then adapts the Room to the playfield size of the source table.

The goal is to quickly convert a standard VPX table into a VR-ready table without rebuilding the entire cabinet manually in VPX Editor.

#### Version 0.96 highlights

Version **0.96** adds:

- reusable **Generic value presets** with `.vrippreset` import/export;
- extraction and reuse of **images embedded in the source VPX table**;
- suggested artwork filtering and **hover previews**;
- direct **Use as...** assignment to cabinet slots;
- smarter `*_Empty` mask handling in the texture editor;
- **layer duplication**;
- an **Available Images** browser directly inside the texture editor.

---

### 2. Available VR packs

The pack list is automatically loaded from the `packs/` directory.

The current version includes, among others:

- Bally
- Data East
- Old School — mainly designed for older EM tables
- Sega Large Screen
- Showcase
- Stern
- Stern Spike
- WPC95 Bally
- WPC95 Williams
- WPC Williams

Click the **`?`** button next to the VR Room selector to display a preview of the selected template.

---

### 3. Quick start

1. Start **VPX VR Injector**.
2. Select a **VR Room**.
3. Drag your `.vpx` file onto the **TABLE VPX** area, or click it to browse for a file.
4. Optionally customize the cabinet textures.
5. Keep **Auto dimensions** enabled in most cases.
6. Adjust the **Generic** values if necessary.
7. Click **Inject VR**.

The generated file is created next to the original table using the following suffix:

```text
TableName_VR.vpx
```

If **Original backup** is enabled, a safety copy is also created:

```text
TableName_BACKUP.vpx
```

---

### 4. Auto dimensions

The **⚡ Auto dimensions** option automatically adapts the VR Room to the playfield dimensions of the loaded table.

The injector uses the reference dimensions stored in the selected pack and calculates the scaling required for the target table.

Keeping this option enabled is recommended in most situations.

---

### 5. Generic adjustments

The **Generic** controls provide manual corrections on top of the automatic calculation.

#### Size

- **Width (+/-)**: increases or decreases cabinet width.
- **Length (+/-)**: increases or decreases cabinet length.

#### Position

- **X Offset**: moves the VR Room left or right.
- **Y Offset**: adjusts its vertical position in the Room.
- **Z Offset**: adjusts its depth / position toward the player.

Values are expressed in VPX units (`upx`).

The **↺** button resets all adjustments to zero.

#### Generic value presets — new in 0.96

The five Generic values can now be saved as reusable presets.

Built-in presets include:

- **Default**
- **Example values**

You can also:

- create your own preset from the current Width / Length / X / Y / Z values;
- delete user-created presets;
- export a preset for sharing;
- import a preset created by another user.

Shared Generic presets use the `.vrippreset` extension.

> Some packs, such as **Old School**, use pack-specific anchoring rules so independent legs, rails and other parts correctly follow the cabinet when its width or length changes.

---

### 6. Texture customization

The exploded cabinet view lets you replace the artwork used by the selected VR pack.

Depending on the pack, available areas may include:

- Floor
- Roof
- Left Wall
- Right Wall
- Backglass
- Backbox
- Cabinet
- Blades
- Speaker
- Grilles
- Coin Door

Not every slot is necessarily used by every pack.

You can:

- click a slot to choose an image;
- drag and drop an image directly onto a slot;
- click **✏ Edit** when the built-in editor is available.

#### Source table images — new in 0.96

When a VPX table is loaded, VPX VR Injector can extract usable images embedded in the source table.

Because a VPX file may contain a very large number of internal images, the application first shows a curated list of **suggested images** based on their name, dimensions and aspect ratio.

Typical suggestions can include:

- backglass / backdrop / translite;
- cabinet / side art;
- blades / side panels;
- speaker / grill;
- apron / instruction cards;
- backbox artwork;
- other large images that may be useful for a VR cabinet.

Use **Show all** when the desired image is not present in the suggested list.

Hover an image name to display a thumbnail preview.

The **Use as...** action lets you send an extracted image directly to a compatible cabinet slot.

> Extracted images are validated and normalized before use, which improves compatibility with unusual image data stored inside some VPX files.

---

### 7. Built-in texture editor

The editor lets you compose a texture directly before injection.

It supports, among other features:

- multiple layers;
- image positioning;
- resizing;
- independent X and Y zoom;
- rotation;
- horizontal mirroring;
- layer reordering by buttons or drag and drop;
- **duplicating the selected layer**;
- importing the base template;
- importing the default mask when the pack provides a `*_Empty` file;
- resetting a layer;
- opening **Available Images** to browse the images extracted from the source VPX table without leaving the editor.

#### Smart `*_Empty` mask workflow

When an extracted source-table image is assigned to a slot for which the selected pack provides a matching `*_Empty` file:

1. the selected source-table artwork is added as the bottom layer;
2. the `*_Empty` mask/template is added above it;
3. the editor opens automatically;
4. focus is placed on the artwork layer so it can immediately be moved, scaled or rotated under the mask.

For slots without a matching `*_Empty` mask, the current slot artwork is kept as the base layer and the extracted image is added as an additional layer.

Files ending in **`_Empty`** are therefore used as working masks/templates and do not automatically replace the final artwork.

---

### 8. Image presets

**Image Presets** let you save an artwork configuration and reuse it later.

- **＋ New**: creates a new preset.
- **💾**: saves the currently selected images to the preset.
- **🗑**: deletes the selected preset.
- **Default**: returns to the textures supplied with the pack.

Presets are associated with the relevant VR pack.

---

### 9. DigitGrid / Flasher DMD — new in 0.95

Some tables do not use a standard VPinMAME-driven DMD. Instead, their display is built directly in VPX using **Flasher** objects, commonly named:

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector can automatically detect this type of display.

When detected:

1. the injector locates `DigitGrid` and the `digitXXX` flashers;
2. it reads their original layout;
3. it locates the `DMD` object from the selected VR pack;
4. it remaps the digits onto the new DMD while preserving their relative positions;
5. it also adjusts the pack DMD together with the VR Room;
6. `DigitGrid` is hidden so only the actual digits remain visible.

The original table script can continue to reference `digit001`, `digit002`, etc., so the display logic remains functional.

After injection, a popup informs the user that a DigitGrid-type DMD was detected and repositioned automatically.

> Depending on how the original table was built, a small manual position or size adjustment may still be required in VPX Editor.

---

### 10. EM tables, integrated backglass displays and `.directb2s` files

For **EM tables**, and more generally for tables whose score display or DMD is integrated into the backglass, the corresponding **DirectB2S** file must remain in the same folder as the generated VR table.

The `.directb2s` filename must match the generated VR table name exactly, including the **`_VR`** suffix.

Example:

```text
Original table:
MyTable.vpx
MyTable.directb2s

Generated VR table:
MyTable_VR.vpx
MyTable_VR.directb2s
```

In practice, after generating the VR table, make a copy of the original `.directb2s` file and rename that copy so it has exactly the same base filename as the `_VR.vpx` table.

> This is especially important for older **EM tables** and other tables that rely on the backglass for score/display information. Without the correctly named `.directb2s` file, the backglass or integrated display may be missing when the VR table is launched.

---

### 11. Pack previews

The **`?`** button next to the VR Room selector opens the selected pack preview.

Preview images are stored in:

```text
assets/previews/
```

The image filename matches the internal pack name.

---

### 12. Language and interface

The application supports **French and English**.

The language can be changed from the **Language** menu.

The **View** menu also lets you:

- decrease font size;
- increase font size;
- restore the default font size.

---

### 13. Updates

Use **Help → Check for updates** to check the latest release available from the official GitHub repository.

When a newer release is available, the application displays the current version, the new version and a link to the download page.

---

### 14. Recommendations

- Keep **Original backup** enabled while testing.
- Test the generated table in VPX before deleting or replacing your source file.
- Start with **Auto dimensions** enabled and all Generic values set to `0`.
- Only use Width / Length / X / Y / Z corrections when a template needs additional adjustment.
- For a table using a DigitGrid DMD, quickly verify the VR result after the first injection.
- When useful artwork already exists inside the source VPX, try the extracted-image suggestions before searching for external files.
- Use `*_Empty` pack masks through **Use as...** when available: the editor will automatically place the source artwork underneath the mask.
- For EM tables or tables using an integrated backglass display, remember to copy/rename the `.directb2s` file so it exactly matches the generated `_VR.vpx` filename.

---

---

## 🇫🇷 Français

### 1. Présentation

**VPX VR Injector** permet d'ajouter automatiquement une **VR Room** à une table Visual Pinball X existante.

Le logiciel injecte dans la table les éléments du pack VR sélectionné : cabinet, backbox, rails, pieds, murs, sol, plafond, DMD et autres éléments propres au template. Il adapte ensuite la Room à la taille du playfield de la table source.

L'objectif est de pouvoir transformer rapidement une table VPX classique en table VR, sans avoir à reconstruire manuellement toute la cabine dans VPX Editor.

#### Principales nouveautés de la version 0.96

La version **0.96** ajoute :

- des **presets de valeurs Generic** réutilisables avec import/export `.vrippreset` ;
- l'extraction et la réutilisation des **images intégrées à la table VPX source** ;
- une sélection d'artworks suggérés avec **aperçu au survol** ;
- l'affectation directe via **Utiliser comme...** ;
- une meilleure gestion des masques `*_Empty` dans l'éditeur ;
- la **duplication des calques** ;
- un navigateur **Images disponibles** directement dans l'éditeur de textures.

---

### 2. Packs VR disponibles

La liste des packs est chargée automatiquement depuis le dossier `packs/`.

La version actuelle contient notamment :

- Bally
- Data East
- Old School — destiné principalement aux anciennes tables EM
- Sega Large Screen
- Showcase
- Stern
- Stern Spike
- WPC95 Bally
- WPC95 Williams
- WPC Williams

Cliquez sur le bouton **`?`** à côté de la liste des VR Rooms pour afficher un aperçu du template sélectionné.

---

### 3. Utilisation rapide

1. Lancez **VPX VR Injector**.
2. Choisissez une **VR Room**.
3. Glissez votre fichier `.vpx` dans la zone **TABLE VPX**, ou cliquez dessus pour le sélectionner.
4. Personnalisez éventuellement les textures du cabinet.
5. Laissez **Dimensions auto** activé dans la majorité des cas.
6. Ajustez si nécessaire les valeurs **Generic**.
7. Cliquez sur **Injecter VR**.

Le fichier généré est créé à côté de la table originale avec le suffixe :

```text
NomDeLaTable_VR.vpx
```

Si **Sauvegarde originale** est activé, une copie de sécurité est également créée :

```text
NomDeLaTable_BACKUP.vpx
```

---

### 4. Dimensions auto

L'option **⚡ Dimensions auto** adapte automatiquement la VR Room aux dimensions du playfield de la table chargée.

Le logiciel utilise les dimensions de référence du pack sélectionné puis calcule les facteurs nécessaires pour adapter la cabine à la table cible.

Il est recommandé de laisser cette option activée sauf cas particulier.

---

### 5. Réglages Generic

Les réglages **Generic** permettent d'apporter une correction manuelle après le calcul automatique.

#### Taille

- **Largeur (+/-)** : augmente ou réduit la largeur du cabinet.
- **Longueur (+/-)** : augmente ou réduit sa longueur.

#### Position

- **Décalage X** : déplace la VR Room vers la gauche ou la droite.
- **Décalage Y** : ajuste sa position verticale dans la Room.
- **Décalage Z** : ajuste sa profondeur / sa position vers le joueur.

Les valeurs sont exprimées en unités VPX (`upx`).

Le bouton **↺** remet tous les réglages à zéro.

#### Presets de valeurs Generic — nouveauté 0.96

Les cinq valeurs Generic peuvent maintenant être enregistrées sous forme de presets réutilisables.

Les presets intégrés comprennent :

- **Default / Défaut**
- **Example values / Valeurs d'exemple**

Vous pouvez également :

- créer votre propre preset à partir des valeurs Width / Length / X / Y / Z actuelles ;
- supprimer les presets créés par l'utilisateur ;
- exporter un preset pour le partager ;
- importer un preset créé par un autre utilisateur.

Les presets Generic partagés utilisent l'extension `.vrippreset`.

> Certains packs, comme **Old School**, utilisent une logique d'ancrage spécifique afin que les pieds, rails et autres pièces indépendantes suivent correctement le cabinet pendant les changements de largeur ou de longueur.

---

### 6. Personnalisation des textures

La vue éclatée du cabinet permet de remplacer les images utilisées par le pack VR.

Selon le pack, les zones disponibles peuvent inclure :

- Floor / Sol
- Roof / Plafond
- Wall Left / Mur gauche
- Wall Right / Mur droit
- Backglass
- Backbox
- Cabinet
- Blades
- Speaker
- Grilles
- Coin Door

Toutes les zones ne sont pas forcément utilisées par tous les packs.

Vous pouvez :

- cliquer sur une zone pour choisir une image ;
- glisser-déposer une image directement sur une zone ;
- cliquer sur **✏ Éditer** lorsqu'un éditeur est disponible.

#### Images de la table source — nouveauté 0.96

Lorsqu'une table VPX est chargée, VPX VR Injector peut extraire les images utilisables intégrées directement dans la table source.

Comme un fichier VPX peut contenir un très grand nombre d'images internes, le logiciel affiche d'abord une liste d'**images suggérées** en se basant notamment sur leur nom, leurs dimensions et leur ratio.

Les suggestions peuvent par exemple inclure :

- backglass / backdrop / translite ;
- cabinet / side art ;
- blades / panneaux latéraux ;
- speaker / grill ;
- apron / cartes d'instructions ;
- artwork du backbox ;
- autres grandes images susceptibles d'être utiles pour le cabinet VR.

Utilisez **Tout afficher** si l'image recherchée n'apparaît pas dans les suggestions.

Survolez le nom d'une image pour afficher son aperçu.

L'action **Utiliser comme...** permet d'envoyer directement une image extraite vers un slot compatible du cabinet.

> Les images extraites sont validées et normalisées avant leur utilisation, ce qui améliore la compatibilité avec certaines données d'image inhabituelles intégrées aux fichiers VPX.

---

### 7. Éditeur d'images intégré

L'éditeur permet de composer directement une texture avant l'injection.

Il prend notamment en charge :

- plusieurs calques ;
- déplacement des images ;
- redimensionnement ;
- zoom X et Y indépendants ;
- rotation ;
- miroir horizontal ;
- réorganisation des calques avec les boutons ou par glisser-déposer ;
- **duplication du calque sélectionné** ;
- import du template de base ;
- import du masque par défaut lorsqu'un fichier `*_Empty` est fourni par le pack ;
- réinitialisation d'un calque ;
- bouton **Images disponibles** permettant de parcourir les images extraites de la table VPX source sans quitter l'éditeur.

#### Gestion intelligente des masques `*_Empty`

Lorsqu'une image extraite de la table source est affectée à un slot pour lequel le pack sélectionné possède un fichier `*_Empty` correspondant :

1. l'artwork sélectionné est ajouté comme calque inférieur ;
2. le masque/template `*_Empty` est ajouté au-dessus ;
3. l'éditeur s'ouvre automatiquement ;
4. le focus est placé sur le calque de l'artwork afin de pouvoir immédiatement le déplacer, le redimensionner ou le faire pivoter sous le masque.

Pour les slots ne possédant pas de masque `*_Empty`, l'image actuelle du slot reste utilisée comme base et l'image extraite est ajoutée comme calque supplémentaire.

Les fichiers terminant par **`_Empty`** servent donc de masques/templates de travail et ne remplacent pas automatiquement l'artwork final.

---

### 8. Presets d'images

Les **Presets Images** permettent de sauvegarder une configuration d'artwork et de la réutiliser plus tard.

- **＋ Nouveau** : crée un nouveau preset.
- **💾** : enregistre les images actuellement sélectionnées dans le preset.
- **🗑** : supprime le preset sélectionné.
- **Défaut** : revient aux textures fournies avec le pack.

Les presets sont associés au pack concerné.

---

### 9. DMD DigitGrid / Flashers — nouveauté 0.95

Certaines tables n'utilisent pas un DMD classique piloté par VPinMAME. Leur affichage est construit directement dans VPX à partir d'objets **Flasher**, souvent nommés :

```text
DigitGrid
digit001
digit002
digit003
...
```

VPX VR Injector peut détecter automatiquement ce type de DMD.

Lorsqu'il est détecté :

1. le logiciel repère `DigitGrid` et les flashers `digitXXX` ;
2. il récupère leur disposition d'origine ;
3. il repère l'objet `DMD` du pack VR ;
4. il remappe les digits sur ce nouveau DMD tout en conservant leur position relative ;
5. il ajuste également le DMD du pack avec la VR Room ;
6. `DigitGrid` est rendu invisible afin de ne conserver visuellement que les digits.

Le script original continue d'utiliser les noms `digit001`, `digit002`, etc., ce qui permet de conserver le fonctionnement de la table.

Après injection, une popup indique que ce type de DMD a été détecté et repositionné automatiquement.

> Selon la construction de la table, un léger ajustement manuel de la position ou de la taille peut encore être nécessaire dans VPX Editor.

---

### 10. Tables EM, affichage intégré au backglass et fichiers `.directb2s`

Pour les **tables EM**, et plus généralement pour les tables dont le score ou le DMD est intégré au backglass, il faut conserver le fichier **DirectB2S** correspondant dans le même dossier que la table VR générée.

Le nom du fichier `.directb2s` doit correspondre exactement au nom de la table VR générée, y compris le suffixe **`_VR`**.

Exemple :

```text
Table d'origine :
MaTable.vpx
MaTable.directb2s

Table VR générée :
MaTable_VR.vpx
MaTable_VR.directb2s
```

En pratique, après la génération de la table VR, faites une copie du fichier `.directb2s` original et renommez cette copie pour qu'elle porte exactement le même nom de base que la table `_VR.vpx`.

> C'est particulièrement important pour les anciennes **tables EM** et les autres tables qui utilisent le backglass pour afficher le score ou d'autres informations. Sans le fichier `.directb2s` correctement renommé, le backglass ou l'affichage intégré peut être absent au lancement de la table VR.

---

### 11. Aperçu des packs

Le bouton **`?`** situé à côté du choix de la VR Room ouvre l'image d'aperçu du pack.

Les previews sont stockées dans :

```text
assets/previews/
```

Le nom de l'image correspond au nom interne du pack.

---

### 12. Langue et interface

L'application possède une interface **Français / English**.

La langue peut être modifiée depuis le menu **Language / Langue**.

Le menu **Affichage** permet également de :

- réduire la taille de police ;
- augmenter la taille de police ;
- revenir à la taille par défaut.

---

### 13. Mise à jour

Le menu **Aide → Vérifier les mises à jour** vérifie la dernière release disponible sur le dépôt GitHub officiel.

Lorsqu'une nouvelle version est disponible, le logiciel affiche la version actuelle, la nouvelle version et un accès à la page de téléchargement.

---

### 14. Conseils

- Gardez **Sauvegarde originale** activé pendant vos tests.
- Testez la table générée dans VPX avant de supprimer votre fichier source.
- Commencez toujours avec **Dimensions auto** et des valeurs Generic à `0`.
- N'utilisez les corrections Width / Length / X / Y / Z que si le template nécessite un ajustement supplémentaire.
- Pour une table utilisant un DMD DigitGrid, vérifiez rapidement le résultat en VR après la première injection.
- Si un artwork utile est déjà intégré à la table VPX source, consultez d'abord les suggestions d'images extraites avant de chercher un fichier externe.
- Lorsqu'un masque `*_Empty` est disponible, utilisez **Utiliser comme...** : l'éditeur placera automatiquement l'artwork de la table source sous le masque.
- Pour les tables EM ou celles utilisant un affichage intégré au backglass, pensez à copier/renommer le fichier `.directb2s` afin qu'il corresponde exactement au nom du fichier `_VR.vpx` généré.

---

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
