# Samu-Terminal: ACS Framework Functions

This page is now the index for the framework-side documentation of `core/Source/Samu-Terminal`.

Scope:
- Focuses only on the reusable ACS framework layer.
- Excludes `Pages/*.acs`, `samut_pages.acs`, and `Execute/stexec_sfptermfuns.acs` because they depend on Shotgun Frenzy specific gameplay logic.

## Quick Links
- [Framework Boundaries](#framework-boundaries)
- [Core Runtime Files](#core-runtime-files)
- [Component Files](#component-files)
- [How To Read The Split Docs](#how-to-read-the-split-docs)

## Framework Boundaries

Documented as framework files:
- `samuterm.acs`
- `samut_vars.acs`
- `samut_layouts.acs`
- `samut_comps.acs`
- `samut_input.acs`
- `samut_update.acs`
- `samut_disp.acs`
- `samut_exes.acs`
- `Execute/stexec_funs.acs`
- `Components/*.acs`

Excluded as integration/gameplay files:
- `samut_pages.acs`
- `Pages/*.acs`
- `Execute/stexec_sfptermfuns.acs`

## Core Runtime Files

- [Samu-Terminal-samuterm.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samuterm)
- [Samu-Terminal-samut_vars.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_vars)
- [Samu-Terminal-samut_layouts.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_layouts)
- [Samu-Terminal-samut_comps.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps)
- [Samu-Terminal-samut_input.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_input)
- [Samu-Terminal-samut_update.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_update)
- [Samu-Terminal-samut_disp.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_disp)
- [Samu-Terminal-samut_exes.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_exes)
- [Samu-Terminal-stexec_funs.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-stexec_funs)

## Component Files

- [Samu-Terminal-samut_comps_cursor.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_cursor)
- [Samu-Terminal-samut_comps_ibtns.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_ibtns)
- [Samu-Terminal-samut_comps_sbtns.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_sbtns)
- [Samu-Terminal-samut_comps_lbls.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_lbls)
- [Samu-Terminal-samut_comps_imgs.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_imgs)
- [Samu-Terminal-samut_comps_panels.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_panels)
- [Samu-Terminal-samut_comps_numinput.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_numinput)
- [Samu-Terminal-samut_comps_prompt.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_prompt)
- [Samu-Terminal-samut_comps_toast.md](/Samuzero15/shotgun-frenzy-plus/wiki/Samu-Terminal-samut_comps_toast)

## How To Read The Split Docs

Recommended reading order:
1. `samut_vars.acs` for constants and runtime storage.
2. `samut_layouts.acs` for layout generation.
3. `samut_comps.acs` plus component files for widget creation.
4. `samut_input.acs`, `samut_update.acs`, and `samut_disp.acs` for frame flow.
5. `samut_exes.acs` and `stexec_funs.acs` for action dispatch and built-in handlers.
