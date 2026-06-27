# ElyraIcons Agent Rules

ElyraIcons is the official icon pack companion repository for ElyraLauncher.

## Project Goal

Create a clean, professional icon pack for ElyraLauncher and ElyraOS.

## Scope

This repository is only for icon assets, icon metadata, icon mapping, and icon-pack related tooling.

## Rules

- Do not add ElyraLauncher source code here.
- Do not add SystemUI library source code here.
- Do not add ElyraFeed source code here.
- Do not add website source code here.
- Do not copy Lawnicons branding.
- Do not copy copyrighted icons blindly.
- Prefer original vector icons.
- Prefer monochrome and adaptive icon support.
- Keep names consistent and easy to map.

## Directory Meaning

- icons/source/ — editable source icons
- icons/monochrome/ — monochrome icon assets
- icons/adaptive/ — adaptive icon assets
- app/src/main/res/drawable/ — Android drawable resources
- app/src/main/res/xml/ — icon pack metadata and mapping
- docs/ — documentation
- tools/ — helper scripts

## Commit Style

Use clean commits:

- build: create initial ElyraIcons structure
- docs: document ElyraIcons icon guidelines
- feat(icons): add initial ElyraOS app icons
- feat(mapping): add initial icon pack mapping
- ci: add ElyraIcons validation workflow
