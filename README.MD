# Ecosystem - Flora — public configuration

Configuration reference and templates for the [Ecosystem - Flora](https://mods.vintagestory.at/ecosystemflora) mod (Vintage Story 1.22+).

## Quick start

1. **Global tuning** — edit `ModConfig/ecosystemflora.json` on the **server** (created on first launch). Start from [`ecosystemflora.example.json`](ecosystemflora.example.json).
2. **Per-species tuning** — edit `ModConfig/ecosystemflora/species/ecology.csv` and `season.csv`. See [`SPECIES_ECOLOGY_CSV.md`](SPECIES_ECOLOGY_CSV.md).
3. **Reload CSV** — after edits on a running server: **`/ecospeciesreload`** (requires admin / `controlserver`).

Missing JSON keys are added automatically on load with C# defaults.

## Documentation

| File | Contents |
|------|----------|
| [`CONFIGURATION.md`](CONFIGURATION.md) | All JSON keys, balance presets, server quick recipes |
| [`SPECIES_ECOLOGY_CSV.md`](SPECIES_ECOLOGY_CSV.md) | CSV columns, merge layers, client vs server |
| [`ecosystemflora.example.json`](ecosystemflora.example.json) | Full default JSON template |
| [`species/ecology.override.example.csv`](species/ecology.override.example.csv) | Example partial ecology overrides |
| [`species/season.override.example.csv`](species/season.override.example.csv) | Example partial season overrides |

## Balance presets

Set `"BalancePreset"` in JSON to `natural` (default), `lush`, `sparse`, or `vanilla-minimal`. Use `"custom"` to keep manual spread values across restarts.

## Mod source

Mod repository: [vs-wildfarming](https://github.com/dann1kid/vs-wildfarming)

This folder is synced from the mod repo when maintainers run `python tools/generate_configuration_doc.py`.
