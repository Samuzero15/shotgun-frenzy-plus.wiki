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

- [Terminal](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Terminal)
- [Variables](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Variables)
- [Layouts](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Layouts)
- [Components](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Components)
- [Input](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Input)
- [Display](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Display)
- [Execution](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Execution)
- [Example Executes](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)--Example-Executes)

## Component Files

- [Component: Cursor](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Cursor)
- [Component: Image Buttons](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Image-Buttons)
- [Component: String Buttons](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-String-Buttons)
- [Component: Labels](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Labels)
- [Component: Images](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Images)
- [Component: Panels](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Panels)
- [Component: Numeric Input](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Numeric-Input)
- [Component: Prompt](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Prompt)
- [Component: Toast](/Samuzero15/shotgun-frenzy-plus/wiki/(SamuTerm)-Comp-Toast)

## How To Read The Split Docs

Recommended reading order:
1. `samut_vars.acs` for constants and runtime storage.
2. `samut_layouts.acs` for layout generation.
3. `samut_comps.acs` plus component files for widget creation.
4. `samut_input.acs`, `samut_update.acs`, and `samut_disp.acs` for frame flow.
5. `samut_exes.acs` and `stexec_funs.acs` for action dispatch and built-in handlers.
