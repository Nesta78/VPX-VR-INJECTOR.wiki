# VPX VR Injector — Wiki

> **Current documentation target:** VPX VR Injector v1.1
> VPX VR Injector adds a ready-to-use VR Room to an existing Visual Pinball X (`.vpx`) table, with automatic scaling, customizable cabinet artwork, presets, and special handling for some non-standard DMDs.

---

---

## 🇬🇧 English

### 1. Overview

**VPX VR Injector** automatically adds a **VR Room** to an existing Visual Pinball X table.

The application injects the elements provided by the selected VR pack: cabinet, backbox, rails, legs, walls, floor, roof, DMD and other template-specific objects. It then adapts the Room to the playfield size of the source table.

The goal is to quickly convert a standard VPX table into a VR-ready table without rebuilding the entire cabinet manually in VPX Editor.

#### Version 1.1 highlights

Version **1.1** adds a complete artwork-generation workflow around Gemini Web and improves Generic positioning and the texture editor:

- **Generate artwork with Gemini** from the main window;
- select **multiple images extracted from the source VPX** as visual references;
- choose a target slot and automatically use the matching **green-mask template** for the selected VR pack;
- slot-specific prompts for **Cabinet, Backbox, Backglass, VR Walls, Floor and Roof**;
- strict cabinet prompt rules for mirrored sides, **90° side-art orientation**, protected cutouts/hardware and full green-mask coverage;
- automatic temporary Gemini folder with references, template and `gemini_prompt.txt`;
- the prompt is copied to the clipboard and Gemini Web plus the temporary folder are opened for drag-and-drop;
- **Paste Image / `Ctrl+V`** in the texture editor to add clipboard artwork as a new layer;
- the texture editor exposes the **same Gemini artwork assistant** as the main window;
- centered Generic X coordinates: **`X = 0` keeps the cabinet horizontally centered** when Width changes;
- contextual **Old School Width / Length warning** because these dimensions are proportional.

All previous Mixed Reality, source-image extraction, Generic preset, `*_Empty` mask, DigitGrid and material-reliability features remain included.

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
4. Optionally customize the cabinet textures, reuse extracted source-table images, or use **Generate artwork with Gemini** to prepare new artwork.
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

- **X Offset**: moves the VR Room left or right. In the current centered coordinate system, **`X = 0` represents the horizontal center**; Width changes are compensated so the cabinet remains centered unless you deliberately change X.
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

> Some packs, such as **Old School**, use pack-specific anchoring rules so independent legs, rails and other parts correctly follow the cabinet when its width or length changes. Old School Width / Length values are **proportional adjustments**: for example `+10 ≈ 110%`, `+50 ≈ 150%`, `+100 ≈ 200%`. Very large values can therefore create very large geometry changes.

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
- precise keyboard nudging with **Arrow = 1 px** and **Shift + Arrow = 10 px**;
- resizing with corrected corner-drag direction;
- independent X and Y zoom;
- rotation;
- horizontal mirroring;
- layer reordering by buttons or drag and drop;
- **duplicating the selected layer**;
- **Paste Image** / `Ctrl+V` to add an image from the Windows clipboard as a new layer;
- **Duplicate to opposite side** to automatically create/update a horizontally mirrored copy at the symmetric position;
- native Windows minimize / maximize / restore controls for the editor window;
- importing the base template;
- importing the default mask when the pack provides a `*_Empty` file;
- resetting a layer;
- opening **Available Images** to browse the images extracted from the source VPX table without leaving the editor;
- opening the same **Generate artwork with Gemini** assistant available from the main window.

#### Smart `*_Empty` mask workflow

When an extracted source-table image is assigned to a slot for which the selected pack provides a matching `*_Empty` file:

1. the selected source-table artwork is added as the bottom layer;
2. the `*_Empty` mask/template is added above it;
3. the editor opens automatically;
4. focus is placed on the artwork layer so it can immediately be moved, scaled or rotated under the mask.

For slots without a matching `*_Empty` mask, the current slot artwork is kept as the base layer and the extracted image is added as an additional layer.

Files ending in **`_Empty`** are therefore used as working masks/templates and do not automatically replace the final artwork.

---

### 8. Generate artwork with Gemini — new in 1.1

Version 1.1 adds a guided workflow for preparing artwork with **Gemini Web** without requiring a Gemini API integration inside VPX VR Injector.

#### From the main window

After loading a VPX table, click **Generate artwork with Gemini**.

The assistant lets you:

1. select one or several images extracted from the source table;
2. preview the available reference images;
3. choose the target artwork slot;
4. optionally add your own extra instructions;
5. review or edit the complete generated Gemini prompt.

Available Gemini targets depend on the selected VR pack and on the mask templates provided for that pack. They can include:

- Cabinet;
- Backbox;
- Backglass;
- Left VR Wall;
- Right VR Wall;
- Floor;
- Roof.

#### Green-mask templates

VPX VR Injector automatically associates the selected pack / slot with the matching **green-mask template**.

The generated prompt tells Gemini that:

- **only green pixels are editable**;
- every green pixel must be replaced by finished artwork;
- all non-green pixels, including protected internal cutouts and hardware, must remain unchanged;
- generated artwork must stay strictly inside the green mask.

The Cabinet prompt adds additional rules for:

- mirrored left / right side artwork;
- **90° rotated side-art orientation** in the flat texture template;
- preservation of protected elements such as the red Start button and internal cutouts when present in the template;
- complete coverage of disconnected green regions, corners and narrow mask areas.

#### Temporary Gemini folder

When you continue, VPX VR Injector creates a temporary folder containing:

```text
1_reference_....png
2_reference_....png
...
N_TEMPLATE_<slot>.jpg
gemini_prompt.txt
```

The exact number of reference images depends on your selection.

The application then:

1. copies the generated prompt to the clipboard;
2. opens the temporary folder;
3. opens Gemini Web;
4. attempts to bring Gemini to the foreground on Windows.

**Drag all prepared reference images plus the template from the temporary folder into Gemini, then paste the generated prompt.**

> This workflow uses Gemini Web. VPX VR Injector does not send the images through a paid Gemini API and does not require its own AI server. Availability and usage limits are therefore determined by the user's Gemini account / web service.

> AI image generation is not pixel-deterministic. The prompt strongly requests strict mask preservation and complete green coverage, but always visually verify the generated texture before importing it into VPX VR Injector.

#### Returning the generated image to the editor

Copy the generated image, return to the built-in texture editor and use **Paste Image** or press **`Ctrl+V`**. The clipboard image is imported as a new layer, making the Gemini → editor workflow much faster.


### 9. Image presets

**Image Presets** let you save an artwork configuration and reuse it later.

- **＋ New**: creates a new preset.
- **💾**: saves the currently selected images to the preset.
- **🗑**: deletes the selected preset.
- **Default**: returns to the textures supplied with the pack.

Presets are associated with the relevant VR pack.

---


### 10. Mixed Reality 360° sphere

Version 0.97 can optionally inject a **360° sphere for Mixed Reality** together with the selected VR Room.

Enable **360° Mixed Reality Sphere** before injection, then choose the chroma-key / background color:

- **Green** — `RGB(0, 255, 0)`
- **Magenta** — `RGB(255, 0, 255)`
- **White** — `RGB(255, 255, 255)`
- **Black** — `RGB(0, 0, 0)`

When this option is enabled, VPX VR Injector also adds a **VR Environment** option to the table's **F12 menu**.

Available in-game modes:

- **VR Room** — normal room, walls/floor/roof visible, MR sphere hidden.
- **Mixed Reality** — room environment hidden, 360° MR sphere visible.

The standard **VR Room is the default mode when the table starts**.

The cabinet, backbox, DMD, rails, legs and other pinball hardware remain visible when switching to Mixed Reality.

> Version 0.97 uses the sphere/chroma-key workflow only. Native passthrough-depth integration is not part of this release.

---

### 11. Material injection reliability

The material injector was updated to better match current VPX material storage.

This fixes cases where:

- original materials appeared twice in VPX Editor;
- VPX displayed a Dear ImGui warning about conflicting IDs when opening a material list;
- an injected VR object referenced a material that was not actually present and therefore rendered pink / magenta.

Legacy and modern VPX material structures are now kept synchronized during injection, and only materials that really exist after injection are considered valid for VR objects.

The Bally pack was also refreshed from a new reference VR Room. Its updated template materials are preserved, and the Bally backglass no longer receives the automatic length-axis scaling that could visually shift it on shorter or longer source tables.

---

### 12. DigitGrid / Flasher DMD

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

### 13. EM tables, integrated backglass displays and `.directb2s` files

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

### 14. Pack previews

The **`?`** button next to the VR Room selector opens the selected pack preview.

Preview images are stored in:

```text
assets/previews/
```

The image filename matches the internal pack name.

---

### 15. Language and interface

The application supports **French and English**.

The language can be changed from the **Language** menu.

The **View** menu also lets you:

- decrease font size;
- increase font size;
- restore the default font size.

In the current version, the right-side settings area is scrollable, the **Inject VR** button remains fixed and visible at the bottom, and the **LOG** panel uses a more compact height.

---

### 16. Updates

Use **Help → Check for updates** to check the latest release available from the official GitHub repository.

When a newer release is available, the application displays the current version, the new version and a link to the download page.

---

### 17. Recommendations

- Keep **Original backup** enabled while testing.
- Test the generated table in VPX before deleting or replacing your source file.
- Start with **Auto dimensions** enabled and all Generic values set to `0`.
- Only use Width / Length / X / Y / Z corrections when a template needs additional adjustment.
- For a table using a DigitGrid DMD, quickly verify the VR result after the first injection.
- When useful artwork already exists inside the source VPX, try the extracted-image suggestions before searching for external files.
- Use `*_Empty` pack masks through **Use as...** when available: the editor will automatically place the source artwork underneath the mask.
- For EM tables or tables using an integrated backglass display, remember to copy/rename the `.directb2s` file so it exactly matches the generated `_VR.vpx` filename.
- For Mixed Reality, start with the **Black** sphere on setups that support black-background removal; Green, Magenta and White remain available for other chroma-key workflows.
- Use the generated table's **F12 → VR Environment** option to switch between the normal VR Room and Mixed Reality.

---

---

## 🇫🇷 Français

### 1. Présentation

**VPX VR Injector** permet d'ajouter automatiquement une **VR Room** à une table Visual Pinball X existante.

Le logiciel injecte dans la table les éléments du pack VR sélectionné : cabinet, backbox, rails, pieds, murs, sol, plafond, DMD et autres éléments propres au template. Il adapte ensuite la Room à la taille du playfield de la table source.

L'objectif est de pouvoir transformer rapidement une table VPX classique en table VR, sans avoir à reconstruire manuellement toute la cabine dans VPX Editor.

#### Principales nouveautés de la version 1.1

La version **1.1** ajoute un workflow complet de création d'artworks autour de Gemini Web et améliore les réglages Generic ainsi que l'éditeur de textures :

- **Générer un artwork avec Gemini** depuis la fenêtre principale ;
- sélection de **plusieurs images extraites de la table VPX source** comme références visuelles ;
- choix du slot cible avec utilisation automatique du **template à masque vert** correspondant au pack VR sélectionné ;
- prompts adaptés pour **Cabinet, Backbox, Backglass, murs VR, sol et plafond** ;
- règles spécifiques au Cabinet pour les sides miroir, leur **orientation à 90°**, la protection des découpes/hardware et le remplissage complet du masque vert ;
- création automatique d'un dossier temporaire Gemini contenant les références, le template et `gemini_prompt.txt` ;
- copie du prompt dans le presse-papiers et ouverture de Gemini Web + du dossier temporaire pour le glisser-déposer ;
- **Coller une image / `Ctrl+V`** dans l'éditeur pour ajouter une image du presse-papiers comme nouveau calque ;
- accès au **même assistant Gemini** depuis l'éditeur que depuis la fenêtre principale ;
- coordonnées Generic X centrées : **`X = 0` conserve le cabinet centré horizontalement** lorsque Width change ;
- avertissement contextuel **Old School Width / Length**, car ces dimensions sont proportionnelles.

Toutes les fonctions précédentes concernant la Mixed Reality, l'extraction d'images, les presets Generic, les masques `*_Empty`, DigitGrid et la fiabilité des matériaux restent incluses.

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
4. Personnalisez éventuellement les textures du cabinet, réutilisez les images extraites de la table source ou utilisez **Générer un artwork avec Gemini** pour préparer un nouvel artwork.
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

- **Décalage X** : déplace la VR Room vers la gauche ou la droite. Avec le repère centré actuel, **`X = 0` correspond au centre horizontal** ; les changements de Width sont compensés afin que le cabinet reste centré tant que vous ne modifiez pas volontairement X.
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

> Certains packs, comme **Old School**, utilisent une logique d'ancrage spécifique afin que les pieds, rails et autres pièces indépendantes suivent correctement le cabinet pendant les changements de largeur ou de longueur. Les valeurs Width / Length de Old School sont des **ajustements proportionnels** : par exemple `+10 ≈ 110 %`, `+50 ≈ 150 %`, `+100 ≈ 200 %`. Des valeurs très élevées peuvent donc provoquer de très grands changements de géométrie.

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
- ajustement précis au clavier avec **Flèche = 1 px** et **Shift + Flèche = 10 px** ;
- redimensionnement avec sens de déplacement des coins corrigé ;
- zoom X et Y indépendants ;
- rotation ;
- miroir horizontal ;
- réorganisation des calques avec les boutons ou par glisser-déposer ;
- **duplication du calque sélectionné** ;
- **Coller une image** / `Ctrl+V` pour ajouter une image du presse-papiers Windows comme nouveau calque ;
- **Dupliquer à l'opposé** pour créer/mettre à jour automatiquement une copie miroir placée symétriquement ;
- boutons Windows natifs réduire / agrandir / restaurer dans la fenêtre d'édition ;
- import du template de base ;
- import du masque par défaut lorsqu'un fichier `*_Empty` est fourni par le pack ;
- réinitialisation d'un calque ;
- bouton **Images disponibles** permettant de parcourir les images extraites de la table VPX source sans quitter l'éditeur ;
- accès au même assistant **Générer un artwork avec Gemini** que celui de la fenêtre principale.

#### Gestion intelligente des masques `*_Empty`

Lorsqu'une image extraite de la table source est affectée à un slot pour lequel le pack sélectionné possède un fichier `*_Empty` correspondant :

1. l'artwork sélectionné est ajouté comme calque inférieur ;
2. le masque/template `*_Empty` est ajouté au-dessus ;
3. l'éditeur s'ouvre automatiquement ;
4. le focus est placé sur le calque de l'artwork afin de pouvoir immédiatement le déplacer, le redimensionner ou le faire pivoter sous le masque.

Pour les slots ne possédant pas de masque `*_Empty`, l'image actuelle du slot reste utilisée comme base et l'image extraite est ajoutée comme calque supplémentaire.

Les fichiers terminant par **`_Empty`** servent donc de masques/templates de travail et ne remplacent pas automatiquement l'artwork final.

---

### 8. Générer un artwork avec Gemini — nouveauté 1.1

La version 1.1 ajoute un assistant permettant de préparer des artworks avec **Gemini Web**, sans intégrer directement une API Gemini payante dans VPX VR Injector.

#### Depuis la fenêtre principale

Après avoir chargé une table VPX, cliquez sur **Générer un artwork avec Gemini**.

L'assistant permet de :

1. sélectionner une ou plusieurs images extraites de la table source ;
2. prévisualiser les images de référence disponibles ;
3. choisir le slot d'artwork à générer ;
4. ajouter éventuellement des instructions supplémentaires ;
5. relire ou modifier le prompt Gemini complet généré automatiquement.

Les cibles Gemini disponibles dépendent du pack VR sélectionné et des templates de masque présents. Elles peuvent inclure :

- Cabinet ;
- Backbox ;
- Backglass ;
- Mur VR gauche ;
- Mur VR droit ;
- Sol ;
- Plafond.

#### Templates à masque vert

VPX VR Injector associe automatiquement le pack / slot choisi au **template à masque vert** correspondant.

Le prompt généré indique à Gemini que :

- **seuls les pixels verts sont modifiables** ;
- tous les pixels verts doivent être remplacés par un artwork final ;
- tous les pixels non verts, y compris les découpes internes et éléments matériels protégés, doivent rester inchangés ;
- aucun artwork généré ne doit dépasser hors du masque vert.

Le prompt Cabinet ajoute des règles particulières concernant :

- le miroir exact entre les side arts gauche / droit ;
- leur **orientation tournée à 90°** dans le template à plat ;
- la conservation des éléments protégés comme le bouton Start rouge et les découpes internes lorsqu'ils sont présents dans le template ;
- le remplissage complet des zones vertes séparées, coins et petites bandes du masque.

#### Dossier temporaire Gemini

Lorsque vous continuez, VPX VR Injector crée un dossier temporaire contenant :

```text
1_reference_....png
2_reference_....png
...
N_TEMPLATE_<slot>.jpg
gemini_prompt.txt
```

Le nombre exact d'images de référence dépend de votre sélection.

Le logiciel :

1. copie le prompt généré dans le presse-papiers ;
2. ouvre le dossier temporaire ;
3. ouvre Gemini Web ;
4. tente de remettre Gemini au premier plan sous Windows.

**Glissez dans Gemini toutes les images de référence préparées ainsi que le template présent dans le dossier temporaire, puis collez le prompt généré.**

> Ce workflow utilise Gemini Web. VPX VR Injector n'envoie pas les images via une API Gemini payante et ne nécessite pas son propre serveur IA. La disponibilité et les limites d'utilisation dépendent donc du compte Gemini / service Web de l'utilisateur.

> La génération d'image par IA n'est pas déterministe au pixel près. Le prompt demande très fortement le respect du masque et le remplissage complet du vert, mais vérifiez toujours visuellement la texture générée avant de l'utiliser dans VPX VR Injector.

#### Réimporter l'image générée dans l'éditeur

Copiez l'image générée, revenez dans l'éditeur intégré puis utilisez **Coller une image** ou appuyez sur **`Ctrl+V`**. L'image du presse-papiers est ajoutée comme nouveau calque, ce qui accélère fortement le workflow Gemini → éditeur.


### 9. Presets d'images

Les **Presets Images** permettent de sauvegarder une configuration d'artwork et de la réutiliser plus tard.

- **＋ Nouveau** : crée un nouveau preset.
- **💾** : enregistre les images actuellement sélectionnées dans le preset.
- **🗑** : supprime le preset sélectionné.
- **Défaut** : revient aux textures fournies avec le pack.

Les presets sont associés au pack concerné.

---


### 10. Sphère 360° Mixed Reality

La version 0.97 permet d'injecter en option une **sphère 360° pour la Mixed Reality** en même temps que la VR Room sélectionnée.

Activez **Sphère 360° Mixed Reality** avant l'injection, puis choisissez la couleur de chroma-key / fond :

- **Vert** — `RGB(0, 255, 0)`
- **Magenta** — `RGB(255, 0, 255)`
- **Blanc** — `RGB(255, 255, 255)`
- **Noir** — `RGB(0, 0, 0)`

Lorsque cette option est activée, VPX VR Injector ajoute aussi une option **VR Environment** dans le **menu F12** de la table.

Modes disponibles en jeu :

- **VR Room** — salle normale, murs/sol/plafond visibles, sphère MR masquée.
- **Mixed Reality** — environnement de la Room masqué, sphère MR 360° visible.

La **VR Room standard est le mode par défaut au lancement de la table**.

Le cabinet, le backbox, le DMD, les rails, les pieds et les autres éléments du pincab restent visibles lors du passage en Mixed Reality.

> La version 0.97 utilise uniquement le workflow sphère/chroma-key. L'intégration native du passthrough depth n'est pas incluse dans cette release.

---

### 11. Fiabilité de l'injection des matériaux

Le système d'injection des matériaux a été adapté pour mieux correspondre au stockage actuel des matériaux dans VPX.

Cela corrige notamment les cas où :

- les matériaux d'origine apparaissaient en double dans VPX Editor ;
- VPX affichait un warning Dear ImGui concernant des IDs en conflit lors de l'ouverture d'une liste de matériaux ;
- un objet VR injecté pointait vers un matériau qui n'existait finalement pas dans la table et apparaissait donc rose / magenta.

Les structures de matériaux legacy et modernes de VPX sont désormais maintenues synchronisées pendant l'injection, et seuls les matériaux réellement présents après injection sont considérés comme valides pour les objets VR.

Le pack Bally a également été reconstruit depuis une nouvelle VR Room de référence. Ses matériaux de template mis à jour sont conservés, et le backglass Bally ne subit plus le scaling automatique sur l'axe de longueur qui pouvait le décaler visuellement sur certaines tables.

---

### 12. DMD DigitGrid / Flashers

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

### 13. Tables EM, affichage intégré au backglass et fichiers `.directb2s`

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

### 14. Aperçu des packs

Le bouton **`?`** situé à côté du choix de la VR Room ouvre l'image d'aperçu du pack.

Les previews sont stockées dans :

```text
assets/previews/
```

Le nom de l'image correspond au nom interne du pack.

---

### 15. Langue et interface

L'application possède une interface **Français / English**.

La langue peut être modifiée depuis le menu **Language / Langue**.

Le menu **Affichage** permet également de :

- réduire la taille de police ;
- augmenter la taille de police ;
- revenir à la taille par défaut.

Dans la version actuelle, la zone de réglages à droite est scrollable, le bouton **Injecter VR** reste fixe et toujours visible en bas, et le panneau **LOG** est plus compact.

---

### 16. Mise à jour

Le menu **Aide → Vérifier les mises à jour** vérifie la dernière release disponible sur le dépôt GitHub officiel.

Lorsqu'une nouvelle version est disponible, le logiciel affiche la version actuelle, la nouvelle version et un accès à la page de téléchargement.

---

### 17. Conseils

- Gardez **Sauvegarde originale** activé pendant vos tests.
- Testez la table générée dans VPX avant de supprimer votre fichier source.
- Commencez toujours avec **Dimensions auto** et des valeurs Generic à `0`.
- N'utilisez les corrections Width / Length / X / Y / Z que si le template nécessite un ajustement supplémentaire.
- Pour une table utilisant un DMD DigitGrid, vérifiez rapidement le résultat en VR après la première injection.
- Si un artwork utile est déjà intégré à la table VPX source, consultez d'abord les suggestions d'images extraites avant de chercher un fichier externe.
- Lorsqu'un masque `*_Empty` est disponible, utilisez **Utiliser comme...** : l'éditeur placera automatiquement l'artwork de la table source sous le masque.
- Pour les tables EM ou celles utilisant un affichage intégré au backglass, pensez à copier/renommer le fichier `.directb2s` afin qu'il corresponde exactement au nom du fichier `_VR.vpx` généré.
- Pour la Mixed Reality, commencez par la sphère **Noire** sur les configurations permettant de supprimer le fond noir ; Vert, Magenta et Blanc restent disponibles pour les autres workflows de chroma-key.
- Utilisez **F12 → VR Environment** dans la table générée pour basculer entre la VR Room normale et la Mixed Reality.

---

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
