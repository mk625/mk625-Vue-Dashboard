# CSS Audit Workflow (mk-dashboard)

Static CSS/SCSS and component styling audit for **mk-dashboard**. Follow [html-css-standards.md](../rules/html-css-standards.md) and Stylelint (`.stylelintrc.json`).

## Scope
1. `.scss` / `.css` under `src/assets/css/`
2. `<style>` blocks in `src/**/*.vue`
3. Inline `style=""` attributes in templates
4. Class usage in `class=""` / `:class` bindings

## Exclude
- `node_modules`, `dist/`, `.git/`
- Third-party / vendor assets (e.g. `src/assets/icons/**`, minified CSS)

## Validation Checklist
- SCSS/CSS syntax, invalid properties, undefined `var(--*)` (tokens should exist in `utils/sources/` or be defined before use)
- Class used in markup but not defined (utilities in `styleBits` / `flex` / `grid` count as defined)
- Duplicate/conflicting selectors, cascade issues across global + scoped
- Global selector risks (`*`, tag, `body`, `#id`) outside `global-reset.scss`
- `!important` usage (flag; autofill exceptions in reset are known)
- Hardcoded colors that should be tokens (`--c-*`, layout vars)
- Page/component styles incorrectly added to `main.scss` instead of the owning SFC
