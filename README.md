# Bambu filament profiles

Community Bambu Studio presets for the Bambu Lab P2S, with source attribution and recorded testing status. Filament presets inherit installed Bambu parents and override selected settings. Install Bambu Studio's BBL profiles before importing.

## Included presets

| Filament | Nozzles | Parent | Status |
| --- | --- | --- | --- |
| KINGROON PETG Basic Tuned V2 Inherited | Separate 0.4 and 0.6 mm files | Generic PETG @BBL P2S | Original 0.4 mm V2 reported successful with slower first-layer speeds. Inheritance migration checked against saved V2. 0.6 mm printing unconfirmed. |
| VIOXY Matte PLA | 0.4, 0.6, 0.8 mm compatibility | Generic PLA @BBL P2S | Previously created inherited preset. Print results unconfirmed in reviewed records. |
| YOOPAI Matte PLA Plus | 0.4, 0.6, 0.8 mm compatibility | Generic PLA @BBL P2S | Previously created inherited preset. Print results unconfirmed in reviewed records. |

Nozzle compatibility means the preset can be selected for that printer configuration. Each nozzle still needs its own print validation.

## Import and use

1. Select your installed P2S nozzle size in Bambu Studio.
2. Use **File → Import → Import Configs** and choose the desired JSON files under `profiles/`.
3. Select the imported filament under User presets. Kingroon's new names contain **V2 Inherited**, allowing comparison with the earlier full V2 presets.
4. Select **Textured PEI Plate** for the settings documented here.
5. Select a matching nozzle process preset and set **Initial layer = 25 mm/s** and **Initial layer infill = 30 mm/s** for the Kingroon setup.
6. Re-slice and inspect the first layers. Save the project to preserve both filament and process selections.

Optional presets in `process/` save those two speeds. The 0.4 mm process inherits **0.20mm Standard @BBL P2S**. The 0.6 mm process inherits **0.24mm Balanced Quality @BBL P2S 0.6 nozzle**. These are chosen starting parents, since the exact process used for the successful print was not exported. Other process values follow those installed parents.

## Kingroon V2 settings preserved

| Setting | Value |
| --- | --- |
| Nozzle, initial and other layers | 245°C |
| Nozzle guidance range | 230–250°C |
| Textured PEI, initial / other layers | 75 / 70°C |
| Part fan, first three layers | 0% |
| Regular part fan | 20–40% |
| Auxiliary fan | 0% |
| Flow ratio, standard / high-flow | 0.95 / 0.95 |
| Max volumetric speed, standard / high-flow | 21 / 30 mm³/s |
| Retraction length | 0.4 mm |

All explicit behavior settings from the saved V2 files were compared, including cooling timing, retraction overrides, flush settings and flow limits. Settings equal to the installed Generic PETG parent can be inherited. Differing settings remain explicit overrides. This preservation includes the original two-entry standard/high-flow arrays. E3D high-flow behavior is unvalidated.

VIOXY retains 210°C nozzle on all layers, 60°C Textured PEI, 0.98 flow ratio and 12 mm³/s maximum flow. YOOPAI retains 225°C nozzle on all layers, 0.98 flow ratio and 12 mm³/s maximum flow. YOOPAI bed temperatures and both PLA presets' cooling follow their installed Generic PLA parent.

## Verification and versioning

The initial comparison used installed BBL vendor profiles **02.09.00.74**. `verification.json` records original-file SHA-256 hashes and comparison results. Each Kingroon file matched 105 explicit source behavior fields with zero differences after resolving parent inheritance and includes. The VIOXY and YOOPAI files are byte-for-byte copies of the earlier inherited presets.

This is a static settings comparison. Bambu Studio import, slicing and new print tests remain pending. Parent settings that were absent from the original standalone files are inherited and can change when Bambu updates its profiles. Preserve the successful original V2 presets until the migrated presets have been checked in the slicer and printed.

For future changes, record the nozzle, hotend variant, Bambu Studio version, plate, filament, process settings and observed print result. Treat altered values as experimental until confirmed. Use Git history and release tags to track revisions.

## Sources and attribution

Kingroon's downloadable PETG Basic preset supplied the original setting baseline. Community tuning changed the first-layer nozzle temperature, Textured PEI first-layer bed temperature, early fan setting and nozzle range ceiling. The 0.6 mm adaptation changes printer compatibility. These inherited versions retain the saved V2 behavior values while referencing an installed Generic PETG parent. [Kingroon preset source](https://kingroon.com/blogs/3d-print-101/presets-for-kingroon-filaments)

Bambu Lab provides the installed Generic PLA/PETG and process parent presets. Those external profiles remain subject to their upstream terms. The Bambu Studio repository carries AGPL-3.0 licensing. [Bambu Studio](https://github.com/bambulab/BambuStudio)

VIOXY settings originated from the user's package specifications and the earlier profile-creation chat. YOOPAI settings originated from that chat's saved custom preset. Their exact settings are retained here, and source verification can be expanded with manufacturer links or package photographs.

Additional inventory found during setup includes two Elegoo P2S imports, plus discussions of JAYO ABS and Polymaker PETG. Those are candidates for a later review. No additional finished custom JSON presets were found in the searched Codex output folders.

## License and use

Original contributions to this repository are licensed under **Apache-2.0**, to the extent the contributors hold the applicable rights. See `LICENSE` and retain `NOTICE` when sharing. Attribution and modification notices follow the license's redistribution terms. External upstream material retains its applicable rights and terms.

Kingroon's downloaded files had no explicit license notice, and redistribution permission was not established. The repository credits that source, references installed parent profiles and records the selected numerical settings. This structure does not itself establish rights in upstream material or resolve whether particular settings are copyrightable.

Presets are provided **AS IS**, without warranty, subject to applicable law. Use at your own risk and determine suitability for your printer and material. The warranty and liability provisions are in sections 7–8 of `LICENSE` and apply to the extent permitted by law.

This community project has no claimed affiliation with or endorsement by Bambu Lab, KINGROON, VIOXY or YOOPAI. Brand names identify compatible printers and materials.
