# Acceptance Criteria - jupyterlab_galaxalabs_steel_dark_theme

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Menu popup rendering across the theme

- log: 2026-12-03T16:18:12Z @kj category created

- [x] `ACC-MENU-1-DIVIDER` **Menu group dividers use the theme rule** - MEDIUM; group dividers in a menu render a 1px rgb(64, 75, 84) rule, the theme border colour, not a black line
  - evidence: screenshot /home/lab/workspace/private/jupyterlab/tmp/workflows/theme-dividers/screens/steel-dark.png: 9/9 separator rows sampled rgb(64, 75, 84) on menu background rgb(37, 43, 50), no near-black row
  - test: visual screenshot check: open a menu with group dividers, screenshot it, assert each divider is 1px rgb(64, 75, 84) with no black line
  - test-tags: MANUAL
  - mechanism: 2026-12-03T16:18:12Z @kj separator ::after border-top uses var(--jp-border-width) and var(--jp-border-color2) with mix-blend-mode normal
  - log: 2026-12-03T16:18:12Z @kj added
  - log: 2026-12-03T16:41:15Z @kj closed: closed on the steel dark screenshot
