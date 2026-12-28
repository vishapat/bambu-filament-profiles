# Repository instructions

- Preserve known working settings and the user's recorded test results. Distinguish reported print success, static validation and experimental adaptations.
- Keep filament presets inherited from installed Bambu parents. Include explicit overrides needed to preserve behavior. Resolve parent chains and includes before removing an override.
- Preserve hotend variant array ordering and lengths. Standard, high-flow and E3D high-flow are hotend variants, independent of nozzle diameter. Do not invent calibration values or extend arrays without evidence.
- Keep each preset name, filament_settings_id and filename consistent. Use distinct names for a behavioral migration that needs side-by-side testing.
- Filament presets carry material settings. Initial-layer speeds belong in process presets. Preserve the 25/30 mm/s Kingroon first-layer settings when reproducing its successful setup.
- For changes, parse all JSON, confirm installed parent names and printer compatibility, compare effective values with the previous version, and update verification and README test status. GUI import and print validation require separate evidence.
- Pin and record the BBL vendor profile version used for comparisons. Inherited defaults may change with upstream updates.
- Preserve Apache-2.0 LICENSE, NOTICE attribution and source provenance. Scope licensing to contributions the project can license. Investigate third-party terms before adding manufacturer bundles or copied upstream material.
- Record meaningful changes in CHANGELOG.md. Avoid unrelated profile changes and unsupported claims of manufacturer approval or print validation.
- Keep credentials, machine identifiers, account IDs, private chat exports and private source bundles out of the repository.
