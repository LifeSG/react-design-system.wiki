<!--

Template. Keep at top

## version-number

### 🎉 New features

- Type here...

### 🖌️ Style fixes

- Type here...

### 🐞 Bug fixes

- Type here...

### 🔧 Miscellaneous

- Type here...

---

-->

## v4.0.0-alpha.2

### 🖌️ Style fixes

- Fix text colour in dark mode for dropdown's fail load state

### 🐞 Bug fixes

- Fix `Tab` initial scroll offset when it is rendered within an ancestor container with any padding or margin

---

## v4.0.0-alpha.1

> [!CAUTION]
> V4 is in early alpha and is not ready for production use

- Move design tokens to theme-specific CSS stylesheets
- Introduce new `ThemeProvider` and various utils to handle general theming, light/dark mode, and breakpoint detection
- Deprecate V3 design tokens
- In this release, the only usable modules are `@lifesg/react-design-system/theme` and `@lifesg/react-design-system/dashed-border`