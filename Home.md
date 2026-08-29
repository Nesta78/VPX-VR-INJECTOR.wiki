# VPX VR Injector — Wiki

> **Current documentation target:** VPX VR Injector 1.5
> VPX VR Injector adds a ready-to-use VR Room to an existing Visual Pinball X (`.vpx`) table, with automatic scaling, customizable cabinet artwork, presets, and special handling for some non-standard DMDs.

---

---

## 🇬🇧 English

### 1. Overview

**VPX VR Injector** automatically adds a **VR Room** to an existing Visual Pinball X table.

The application injects the elements provided by the selected VR pack: cabinet, backbox, rails, legs, walls, floor, roof, DMD and other template-specific objects. It then adapts the Room to the playfield size of the source table.

The goal is to quickly convert a standard VPX table into a VR-ready table without rebuilding the entire cabinet manually in VPX Editor.

#### Version 1.2 → 1.5 highlights

Version **1.2** improves the general workflow:

- choose the output filename and location with a **Save As** dialog;
- automatic **180° handling for Left / Right Wall textures** between the GUI/editor and VPX injection;
- smoother source-image extraction thanks to a **background worker thread**;
- native maximize / restore controls in the Gemini preparation window;
- a reminder that AI is useful, but original artwork from graphic artists remains preferable whenever available;
- special thanks to **Speedygonzales** for testing and feedback.

Version **1.3** adds two major tools:

- an integrated **3D VR Room Preview** using the selected pack's real VPX meshes, transforms, UV mapping and current GUI textures;
- **🧹 VR Cleanup**, which lists source-table objects, prioritizes names containing `Rail` / `Rails`, and lets selected objects be made invisible only in the generated VR table;
- **Original backup is now disabled by default**, while remaining available as an option.

Version **1.4** adds the automatic portable updater:

- automatic update checks at startup;
- GitHub Release download and validation;
- separate updater executable;
- safe portable replacement with rollback and relaunch.

Version **1.5** expands the artwork and VR workflow:

- **Gemini Artwork Studio** for multiple artwork slots in one session;
- same-conversation Gemini workflow with manual prompt paste and prepared image bundles;
- direct import of downloaded HD Gemini results;
- automatic `*_Empty` mask placement after Gemini import;
- context-aware target selection when Gemini is launched from the editor;
- **inline crop directly inside the texture editor**, preserving the visible size and position of the cropped area;
- **progressive VR plunger animation** for `PinCab_Shooter`.

All previous Gemini, Mixed Reality, source-image extraction, Generic preset, `*_Empty` mask, DigitGrid and material-reliability features remain included.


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
4. Optionally customize the cabinet textures, reuse extracted source-table images, crop layers directly in the editor, or use **Generate artwork with Gemini / Gemini Artwork Studio** to prepare new artwork.
5. Keep **Auto dimensions** enabled in most cases.
6. Adjust the **Generic** values if necessary.
7. Optionally open **🧹 VR Cleanup** and select source-table objects that should be hidden in VR.
8. Optionally open the **3D VR Room Preview** to inspect the current pack, geometry and textures.
9. Click **Inject VR**.
10. Choose the destination folder and filename in the **Save As** dialog.

A suggested filename uses the usual suffix:

```text
TableName_VR.vpx
```

If **Original backup** is enabled, a safety copy can also be created:

```text
TableName_BACKUP.vpx
```

> Since version 1.3, **Original backup is disabled by default**. Enable it manually when you want an additional safety copy.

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

> **Wall orientation (1.2):** Left / Right Wall textures are shown in their natural orientation in the GUI and editor. VPX VR Injector automatically applies the required 180° rotation to the copy used for injection, so the user does not need to rotate wall artwork manually.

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
>
> Since version 1.2, image decoding and thumbnail generation run in a **background worker thread**, keeping the GUI and loading animation responsive even on image-heavy tables.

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
- opening the same **Generate artwork with Gemini** assistant available from the main window;
- **inline Crop** mode directly on the editor canvas, with a movable/resizable crop rectangle, Apply / Cancel / Reset controls, `Enter` to validate and `Esc` to cancel. Applying the crop preserves the cropped area's visible size and position instead of scaling it back to the previous layer bounds.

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
>
> Since version 1.2, the Gemini preparation window supports native **minimize / maximize / restore** controls. The interface also reminds users that AI is useful for quick artwork creation, while original work from **graphic artists remains the preferred choice whenever available**.

#### Returning the generated image to the editor

For the classic single-slot workflow, clipboard paste with **Paste Image** / `Ctrl+V` remains available. For the 1.5 Artwork Studio workflow, downloading the Gemini result in HD and using **Import generated HD image** is recommended so the full-resolution file is applied directly to the correct slot.



#### Gemini Artwork Studio — new in 1.5

The Gemini preparation window now includes **Generate multiple artworks with Gemini**, which opens the multi-slot Artwork Studio without adding another button to the application's main window.

The Studio lets you:

1. select the reference images once;
2. choose several target slots;
3. prepare a queue of slot-specific prompts and templates;
4. keep working in the **same Gemini conversation** so the reference context is reused;
5. import each downloaded HD result directly into its matching VPX VR Injector slot.

By default, the Studio selects:

- Cabinet;
- Backbox;
- Backglass.

The following remain unchecked by default and can be enabled when needed:

- Left VR Wall;
- Right VR Wall;
- Floor;
- Roof.

For the current slot, the main action:

**Copy prompt and open Gemini image bundle**

copies the prompt to the Windows clipboard and opens the prepared image folder. On the first slot Gemini Web is opened; for following slots, VPX VR Injector keeps the workflow centered on the same conversation instead of intentionally starting a new one.

> **Important:** stay in the same Gemini conversation for the complete Studio session. Paste the prompt manually, then drag and drop the images from the prepared folder. Automatic prompt pasting is intentionally disabled because manual paste is more reliable.

After generation, download the image from Gemini at full resolution and use **Import generated HD image**. The Studio assigns it to the current slot and marks that slot as imported.

When the selected slot has a matching `*_Empty` mask, importing the Gemini result automatically opens/prepares the texture editor with:

1. the generated image as the lower artwork layer;
2. the `*_Empty` mask above it;
3. focus on the generated artwork layer for immediate positioning or scaling.

When Gemini is launched from the texture editor, the slot currently being edited is automatically selected in the Gemini dialog.


### 9. Integrated 3D VR Room Preview — new in 1.3

Version 1.3 adds an interactive **3D preview directly inside VPX VR Injector**, without launching Visual Pinball X.

Unlike a generic cabinet mockup, the viewer reads the **actual VPX geometry stored in the selected VR pack**:

- real primitive meshes;
- object positions, scales and rotations;
- VPX UV mapping;
- the textures currently selected in the GUI.

Depending on the selected pack, the preview can include:

- Cabinet;
- Backbox;
- Backglass;
- Left / Right Walls;
- Floor;
- Roof;
- legs, rails, buttons, coin door and other pack hardware.

#### Controls

The viewer supports:

- mouse drag to orbit around the Room;
- mouse wheel to zoom;
- preset **Front / Left / Right / Rear / Top / 3/4** views;
- focus on the full VR Room, Cabinet or Backbox;
- show / hide the Room or Cabinet;
- Reset View.

The default camera opens in a closer **left-side 3/4 view**.

The renderer uses OpenGL with a real **depth buffer**, so surfaces correctly hide each other while the camera rotates. Texture mapping uses the VPX UV data from the pack. Small preview-only corrections are applied where necessary to reproduce the visible VPX result and avoid texture-atlas edge bleeding.

The playfield placeholder surface is displayed in **black** in the preview for better readability. This does not modify the source texture or the injected table.

> The 3D preview is intended to validate geometry, orientation and artwork placement. Lighting and materials are simplified and are not intended to reproduce VPX rendering pixel-for-pixel.

---

### 10. 🧹 VR Cleanup — new in 1.3

**VR Cleanup** lets you inspect the objects already present in the source table before injection and choose objects that should become invisible in the generated VR version.

This is especially useful for desktop / cabinet elements such as rails that can visually conflict with the injected VR cabinet.

The dialog provides:

- object name;
- VPX object type;
- current visibility state;
- a **Hide in VR** checkbox;
- search by object name or type.

Objects whose names contain **`Rail` or `Rails`** are displayed first as suggestions. Use **Select suggestions** to select these likely cleanup candidates quickly.

VR Cleanup does **not delete objects**. For selected compatible objects, VPX VR Injector changes their visibility to `False` in the generated VR table only.

This preserves:

- object names;
- script references;
- collections;
- physics and other object data;
- the original source table.

VPX stores visibility using different fields depending on object type. VR Cleanup therefore handles the appropriate visibility field for supported types such as:

- Ramp / Rubber;
- Primitive / HitTarget;
- Flasher;
- Flipper / Trigger;
- Gate;
- Spinner;
- and other supported GameItems.

Objects for which visibility cannot safely be modified can still be listed but are marked as non-editable.

---


### 11. Progressive VR plunger animation — new in 1.5

VPX VR Injector now adds a progressive animation to the injected **`PinCab_Shooter`**.

The animation is relative to the shooter's final injected position, so it remains compatible with the selected pack and the VR Room's calculated / customized position.

The feature is injected automatically and does not require a checkbox.


### 12. Image presets

**Image Presets** let you save an artwork configuration and reuse it later.

- **＋ New**: creates a new preset.
- **💾**: saves the currently selected images to the preset.
- **🗑**: deletes the selected preset.
- **Default**: returns to the textures supplied with the pack.

Presets are associated with the relevant VR pack.

---


### 13. Mixed Reality 360° sphere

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

### 14. Material injection reliability

The material injector was updated to better match current VPX material storage.

This fixes cases where:

- original materials appeared twice in VPX Editor;
- VPX displayed a Dear ImGui warning about conflicting IDs when opening a material list;
- an injected VR object referenced a material that was not actually present and therefore rendered pink / magenta.

Legacy and modern VPX material structures are now kept synchronized during injection, and only materials that really exist after injection are considered valid for VR objects.

The Bally pack was also refreshed from a new reference VR Room. Its updated template materials are preserved, and the Bally backglass no longer receives the automatic length-axis scaling that could visually shift it on shorter or longer source tables.

---

### 15. DigitGrid / Flasher DMD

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

### 16. EM tables, integrated backglass displays and `.directb2s` files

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

### 17. Pack previews

The **`?`** button next to the VR Room selector opens the selected pack preview.

Preview images are stored in:

```text
assets/previews/
```

The image filename matches the internal pack name.

---

### 18. Language and interface

The application supports **French and English**.

The language can be changed from the **Language** menu.

The **View** menu also lets you:

- decrease font size;
- increase font size;
- restore the default font size.

In the current version, the right-side settings area is scrollable, the **Inject VR** button remains fixed and visible at the bottom, and the **LOG** panel uses a more compact height.

---

### 19. Updates

Since version 1.4, VPX VR Injector includes a **portable automatic updater**.

The application can check GitHub Releases automatically at startup. The manual **Help → Check for updates** command remains available.

When an update is accepted:

1. the ZIP is downloaded to a temporary update directory;
2. the archive is validated before replacing the current installation;
3. the separate updater waits for VPX VR Injector to close;
4. the portable files are replaced while user data is preserved;
5. if replacement fails, the previous installation can be restored;
6. VPX VR Injector is relaunched automatically.

---

### 20. Recommendations

- **Original backup is disabled by default in 1.3.** Enable it when you want VPX VR Injector to create an additional safety copy.
- Test the generated table in VPX before deleting or replacing your source file.
- Start with **Auto dimensions** enabled and all Generic values set to `0`.
- Only use Width / Length / X / Y / Z corrections when a template needs additional adjustment.
- For a table using a DigitGrid DMD, quickly verify the VR result after the first injection.
- When useful artwork already exists inside the source VPX, try the extracted-image suggestions before searching for external files.
- Use `*_Empty` pack masks through **Use as...** when available: the editor will automatically place the source artwork underneath the mask.
- For EM tables or tables using an integrated backglass display, remember to copy/rename the `.directb2s` file so it exactly matches the generated `_VR.vpx` filename.
- For Mixed Reality, start with the **Black** sphere on setups that support black-background removal; Green, Magenta and White remain available for other chroma-key workflows.
- Use the generated table's **F12 → VR Environment** option to switch between the normal VR Room and Mixed Reality.
- Use the **3D VR Room Preview** to check artwork orientation and placement before injection.
- Open **🧹 VR Cleanup** when source-table rails or other desktop/cabinet objects conflict visually with the injected VR Room.
- In Gemini Artwork Studio, keep all selected slots in the **same Gemini conversation**, paste the copied prompt manually and drag/drop the prepared images.
- Prefer **Import generated HD image** over clipboard copy when using Gemini Studio so the full-resolution result is preserved.
- Use the editor's **Crop** tool when only part of a source image is needed; the cropped region keeps its visible position and scale.

---

---

## 🇫🇷 Français

### 1. Présentation

**VPX VR Injector** permet d'ajouter automatiquement une **VR Room** à une table Visual Pinball X existante.

Le logiciel injecte dans la table les éléments du pack VR sélectionné : cabinet, backbox, rails, pieds, murs, sol, plafond, DMD et autres éléments propres au template. Il adapte ensuite la Room à la taille du playfield de la table source.

L'objectif est de pouvoir transformer rapidement une table VPX classique en table VR, sans avoir à reconstruire manuellement toute la cabine dans VPX Editor.

#### Principales nouveautés des versions 1.2 → 1.5

La version **1.2** améliore le workflow général :

- choix du nom et de l'emplacement du fichier généré via une boîte **Enregistrer sous** ;
- gestion automatique de la rotation **180° des murs gauche / droit** entre le GUI/éditeur et l'injection VPX ;
- extraction des images plus fluide grâce à un **worker en arrière-plan** ;
- contrôles natifs agrandir / restaurer dans la fenêtre de préparation Gemini ;
- rappel indiquant que l'IA est pratique, mais que le travail original des graphistes reste préférable lorsqu'il est disponible ;
- remerciements spéciaux à **Speedygonzales** pour ses tests et retours.

La version **1.3** ajoute deux outils majeurs :

- un **Aperçu 3D intégré de la VR Room** utilisant les vrais meshes, transformations, UV VPX et textures actuelles du pack sélectionné ;
- **🧹 VR Cleanup**, qui liste les objets de la table source, met en priorité les noms contenant `Rail` / `Rails` et permet de rendre certains objets invisibles uniquement dans la table VR générée ;
- **Sauvegarde originale est désormais désactivée par défaut**, tout en restant disponible en option.

La version **1.4** ajoute le système de mise à jour automatique portable :

- vérification automatique au démarrage ;
- téléchargement et validation depuis les Releases GitHub ;
- updater séparé ;
- remplacement sécurisé de l'installation portable avec rollback et relance.

La version **1.5** enrichit le workflow artwork et VR :

- **Gemini Artwork Studio** pour plusieurs slots dans une seule session ;
- utilisation de la même conversation Gemini, avec collage manuel du prompt et dossiers d'images préparés ;
- import direct des résultats Gemini HD téléchargés ;
- ajout automatique du masque `*_Empty` après import Gemini lorsqu'il existe ;
- présélection automatique du slot lorsque Gemini est lancé depuis l'éditeur ;
- **rognage directement dans l'éditeur**, en conservant la taille et la position visuelles de la zone croppée ;
- **animation progressive du plunger VR** pour `PinCab_Shooter`.

Toutes les fonctions précédentes Gemini, Mixed Reality, extraction d'images, presets Generic, masques `*_Empty`, DigitGrid et fiabilité des matériaux restent incluses.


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
4. Personnalisez éventuellement les textures du cabinet, réutilisez les images extraites de la table source, rognez les calques directement dans l'éditeur ou utilisez **Générer un artwork avec Gemini / Gemini Artwork Studio** pour préparer de nouveaux artworks.
5. Laissez **Dimensions auto** activé dans la majorité des cas.
6. Ajustez si nécessaire les valeurs **Generic**.
7. Ouvrez éventuellement **🧹 VR Cleanup** et sélectionnez les objets de la table source à masquer en VR.
8. Ouvrez éventuellement l'**Aperçu 3D de la VR Room** pour vérifier le pack, la géométrie et les textures actuelles.
9. Cliquez sur **Injecter VR**.
10. Choisissez le dossier et le nom du fichier dans la boîte **Enregistrer sous**.

Un nom suggéré utilise le suffixe habituel :

```text
NomDeLaTable_VR.vpx
```

Si **Sauvegarde originale** est activé, une copie de sécurité peut également être créée :

```text
NomDeLaTable_BACKUP.vpx
```

> Depuis la version 1.3, **Sauvegarde originale est désactivée par défaut**. Activez-la manuellement lorsque vous souhaitez une copie de sécurité supplémentaire.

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

> **Orientation des murs (1.2) :** les textures Mur gauche / Mur droit sont affichées dans leur sens naturel dans le GUI et l'éditeur. VPX VR Injector applique automatiquement la rotation 180° nécessaire à la copie utilisée pour l'injection, sans demander à l'utilisateur de retourner manuellement son artwork.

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
>
> Depuis la version 1.2, le décodage des images et la création des miniatures sont exécutés dans un **worker en arrière-plan**, ce qui permet de conserver une interface et une animation de chargement fluides même sur les tables contenant beaucoup d'images.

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
- accès au même assistant **Générer un artwork avec Gemini** que celui de la fenêtre principale ;
- mode **Rogner** directement sur le canvas de l'éditeur, avec rectangle déplaçable/redimensionnable, commandes Appliquer / Annuler / Reset, `Entrée` pour valider et `Échap` pour annuler. Après validation, la zone croppée conserve sa taille et sa position visuelles au lieu d'être réagrandie dans les anciennes limites du calque.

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
>
> Depuis la version 1.2, la fenêtre de préparation Gemini possède les contrôles natifs **réduire / agrandir / restaurer**. L'interface rappelle également que l'IA est utile pour créer rapidement un artwork, mais que le travail original des **graphistes reste le choix privilégié lorsqu'il est disponible**.

#### Réimporter l'image générée dans l'éditeur

Dans le workflow classique mono-slot, **Coller une image** / `Ctrl+V` reste disponible. Pour le Gemini Artwork Studio de la 1.5, il est recommandé de télécharger le résultat Gemini en HD puis d'utiliser **Importer l'image HD générée**, afin d'appliquer directement le fichier pleine résolution au bon slot.



#### Gemini Artwork Studio — nouveauté 1.5

La fenêtre de préparation Gemini contient désormais **Générer plusieurs artworks avec Gemini**, qui ouvre le Studio multi-slots sans ajouter de nouveau bouton dans la fenêtre principale de VPX VR Injector.

Le Studio permet de :

1. sélectionner les images de référence une seule fois ;
2. choisir plusieurs slots cibles ;
3. préparer une file de prompts et templates adaptés à chaque slot ;
4. rester dans **la même conversation Gemini** afin de conserver le contexte des références ;
5. importer chaque résultat HD téléchargé directement dans le bon slot de VPX VR Injector.

Par défaut, le Studio sélectionne :

- Cabinet ;
- Backbox ;
- Backglass.

Les éléments suivants sont décochés par défaut et peuvent être activés si nécessaire :

- Mur VR gauche ;
- Mur VR droit ;
- Sol ;
- Plafond.

Pour le slot courant, l'action principale :

**Copier le prompt et ouvrir les images pour Gemini**

copie le prompt dans le presse-papiers Windows et ouvre le dossier d'images préparé. Au premier slot, Gemini Web est ouvert ; pour les suivants, VPX VR Injector conserve le workflow dans la même conversation au lieu d'en démarrer volontairement une nouvelle.

> **Important :** restez dans la même conversation Gemini pendant toute la session Studio. Collez manuellement le prompt, puis glissez-déposez les images du dossier préparé. Le collage automatique du prompt est volontairement désactivé car le collage manuel est plus fiable.

Après génération, téléchargez l'image depuis Gemini en pleine résolution puis utilisez **Importer l'image HD générée**. Le Studio l'affecte au slot courant et marque ce slot comme importé.

Lorsqu'un masque `*_Empty` correspondant existe, l'import du résultat Gemini prépare automatiquement l'éditeur de textures avec :

1. l'image générée comme calque artwork inférieur ;
2. le masque `*_Empty` au-dessus ;
3. le focus sur l'artwork généré afin de pouvoir immédiatement le déplacer ou le redimensionner.

Lorsque Gemini est lancé depuis l'éditeur de textures, le slot actuellement édité est automatiquement sélectionné dans la fenêtre Gemini.


### 9. Aperçu 3D intégré de la VR Room — nouveauté 1.3

La version 1.3 ajoute un **aperçu 3D interactif directement dans VPX VR Injector**, sans avoir besoin de lancer Visual Pinball X.

Contrairement à une représentation générique du pincab, le viewer lit la **géométrie VPX réelle stockée dans le pack VR sélectionné** :

- vrais meshes des primitives ;
- positions, dimensions et rotations des objets ;
- coordonnées UV VPX ;
- textures actuellement sélectionnées dans le GUI.

Selon le pack choisi, l'aperçu peut afficher :

- Cabinet ;
- Backbox ;
- Backglass ;
- murs gauche / droit ;
- sol ;
- plafond ;
- pieds, rails, boutons, coindoor et autres éléments matériels du pack.

#### Contrôles

Le viewer permet :

- rotation libre de la caméra à la souris ;
- zoom avec la molette ;
- vues prédéfinies **Avant / Gauche / Droite / Arrière / Dessus / 3/4** ;
- focus sur la VR Room complète, le Cabinet ou le Backbox ;
- affichage / masquage de la Room ou du Cabinet ;
- réinitialisation de la vue.

La caméra s'ouvre par défaut sur une vue **3/4 gauche rapprochée**.

Le rendu utilise OpenGL avec un véritable **depth buffer**, ce qui gère correctement les occultations entre les différentes surfaces pendant les rotations. Les textures utilisent les coordonnées UV VPX du pack. De petites corrections propres à l'aperçu peuvent être appliquées lorsque nécessaire afin de reproduire la zone réellement visible dans VPX et d'éviter les débordements de bord d'atlas.

La surface de remplacement du playfield est affichée **en noir** dans l'aperçu afin d'améliorer la lisibilité. Cela ne modifie ni la texture source ni la table injectée.

> L'aperçu 3D sert principalement à valider la géométrie, l'orientation et le placement des artworks. L'éclairage et les matériaux sont simplifiés et ne cherchent pas à reproduire le rendu VPX au pixel près.

---

### 10. 🧹 VR Cleanup — nouveauté 1.3

**VR Cleanup** permet d'inspecter les objets déjà présents dans la table source avant injection et de choisir ceux qui doivent devenir invisibles dans la version VR générée.

Cette fonction est particulièrement utile pour certains éléments desktop / cabinet, notamment les rails, qui peuvent entrer visuellement en conflit avec le cabinet VR injecté.

La fenêtre affiche :

- le nom de l'objet ;
- son type VPX ;
- son état de visibilité actuel ;
- une case **Masquer en VR** ;
- une recherche par nom ou type.

Les objets dont le nom contient **`Rail` ou `Rails`** sont affichés en priorité comme suggestions. Le bouton **Sélectionner les suggestions** permet de les cocher rapidement.

VR Cleanup ne **supprime jamais les objets**. Pour les objets compatibles sélectionnés, VPX VR Injector passe simplement leur visibilité à `False` dans la table VR générée uniquement.

Cela conserve :

- le nom des objets ;
- les références du script ;
- les collections ;
- la physique et les autres données de l'objet ;
- la table source originale.

VPX stocke la visibilité dans différents champs selon le type d'objet. VR Cleanup utilise donc le champ approprié pour les types pris en charge, notamment :

- Ramp / Rubber ;
- Primitive / HitTarget ;
- Flasher ;
- Flipper / Trigger ;
- Gate ;
- Spinner ;
- et d'autres GameItems compatibles.

Les objets dont la visibilité ne peut pas être modifiée de façon sûre peuvent malgré tout apparaître dans la liste, mais sont indiqués comme non modifiables.

---


### 11. Animation progressive du plunger VR — nouveauté 1.5

VPX VR Injector ajoute désormais une animation progressive au **`PinCab_Shooter`** injecté.


L'animation est relative à la position finale du shooter injecté, afin de rester compatible avec le pack choisi et la position calculée / personnalisée de la VR Room.

La fonction est injectée automatiquement et ne nécessite aucune case à cocher.


### 12. Presets d'images

Les **Presets Images** permettent de sauvegarder une configuration d'artwork et de la réutiliser plus tard.

- **＋ Nouveau** : crée un nouveau preset.
- **💾** : enregistre les images actuellement sélectionnées dans le preset.
- **🗑** : supprime le preset sélectionné.
- **Défaut** : revient aux textures fournies avec le pack.

Les presets sont associés au pack concerné.

---


### 13. Sphère 360° Mixed Reality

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

### 14. Fiabilité de l'injection des matériaux

Le système d'injection des matériaux a été adapté pour mieux correspondre au stockage actuel des matériaux dans VPX.

Cela corrige notamment les cas où :

- les matériaux d'origine apparaissaient en double dans VPX Editor ;
- VPX affichait un warning Dear ImGui concernant des IDs en conflit lors de l'ouverture d'une liste de matériaux ;
- un objet VR injecté pointait vers un matériau qui n'existait finalement pas dans la table et apparaissait donc rose / magenta.

Les structures de matériaux legacy et modernes de VPX sont désormais maintenues synchronisées pendant l'injection, et seuls les matériaux réellement présents après injection sont considérés comme valides pour les objets VR.

Le pack Bally a également été reconstruit depuis une nouvelle VR Room de référence. Ses matériaux de template mis à jour sont conservés, et le backglass Bally ne subit plus le scaling automatique sur l'axe de longueur qui pouvait le décaler visuellement sur certaines tables.

---

### 15. DMD DigitGrid / Flashers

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

### 16. Tables EM, affichage intégré au backglass et fichiers `.directb2s`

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

### 17. Aperçu des packs

Le bouton **`?`** situé à côté du choix de la VR Room ouvre l'image d'aperçu du pack.

Les previews sont stockées dans :

```text
assets/previews/
```

Le nom de l'image correspond au nom interne du pack.

---

### 18. Langue et interface

L'application possède une interface **Français / English**.

La langue peut être modifiée depuis le menu **Language / Langue**.

Le menu **Affichage** permet également de :

- réduire la taille de police ;
- augmenter la taille de police ;
- revenir à la taille par défaut.

Dans la version actuelle, la zone de réglages à droite est scrollable, le bouton **Injecter VR** reste fixe et toujours visible en bas, et le panneau **LOG** est plus compact.

---

### 19. Mise à jour

Depuis la version 1.4, VPX VR Injector intègre un **système de mise à jour automatique portable**.

Le logiciel peut vérifier automatiquement les Releases GitHub au démarrage. La commande manuelle **Aide → Vérifier les mises à jour** reste disponible.

Lorsqu'une mise à jour est acceptée :

1. le ZIP est téléchargé dans un dossier temporaire ;
2. l'archive est validée avant toute modification de l'installation actuelle ;
3. l'updater séparé attend la fermeture de VPX VR Injector ;
4. les fichiers portables sont remplacés tout en conservant les données utilisateur ;
5. si le remplacement échoue, l'installation précédente peut être restaurée ;
6. VPX VR Injector est relancé automatiquement.

---

### 20. Conseils

- **Sauvegarde originale est désactivée par défaut en 1.3.** Activez-la lorsque vous souhaitez que VPX VR Injector crée une copie de sécurité supplémentaire.
- Testez la table générée dans VPX avant de supprimer votre fichier source.
- Commencez toujours avec **Dimensions auto** et des valeurs Generic à `0`.
- N'utilisez les corrections Width / Length / X / Y / Z que si le template nécessite un ajustement supplémentaire.
- Pour une table utilisant un DMD DigitGrid, vérifiez rapidement le résultat en VR après la première injection.
- Si un artwork utile est déjà intégré à la table VPX source, consultez d'abord les suggestions d'images extraites avant de chercher un fichier externe.
- Lorsqu'un masque `*_Empty` est disponible, utilisez **Utiliser comme...** : l'éditeur placera automatiquement l'artwork de la table source sous le masque.
- Pour les tables EM ou celles utilisant un affichage intégré au backglass, pensez à copier/renommer le fichier `.directb2s` afin qu'il corresponde exactement au nom du fichier `_VR.vpx` généré.
- Pour la Mixed Reality, commencez par la sphère **Noire** sur les configurations permettant de supprimer le fond noir ; Vert, Magenta et Blanc restent disponibles pour les autres workflows de chroma-key.
- Utilisez **F12 → VR Environment** dans la table générée pour basculer entre la VR Room normale et la Mixed Reality.
- Utilisez l'**Aperçu 3D de la VR Room** pour vérifier l'orientation et le placement des artworks avant l'injection.
- Ouvrez **🧹 VR Cleanup** lorsque des rails ou autres objets desktop/cabinet de la table source entrent visuellement en conflit avec la VR Room injectée.
- Dans Gemini Artwork Studio, conservez tous les slots sélectionnés dans **la même conversation Gemini**, collez manuellement le prompt copié puis glissez-déposez les images préparées.
- Préférez **Importer l'image HD générée** à la copie via presse-papiers dans Gemini Studio afin de conserver le résultat en pleine résolution.
- Utilisez l'outil **Rogner** de l'éditeur lorsqu'une seule partie d'une image source est nécessaire ; la zone croppée conserve sa position et son échelle visuelles.

---

---

## Credits

VR Room templates: **Sixtoe & Dardog**  
Testing & feedback: **Speedygonzales**  
Project repository: **Nesta78 / VPX-VR-INJECTOR**
