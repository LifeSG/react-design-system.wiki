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

## v4.0.0-alpha.20

### 🐞 Bug fixes

- Apply default `type="button"` to interactive `Tag`, preventing accidental parent form submission
- Fix CSP style violations in `FullscreenImageCarousel` and `LocalNav`

### 🔧 Miscellaneous

- Upgrade Playwright to v1.66.0 to resolve issues after Node 26 upgrade
- Resolve some eslint warnings

---

## v4.0.0-alpha.19

### 🎉 New features

- Add contact and feedback links to the disclaimer section in `Footer`. The following urls are used for these themes: 

| Link                                          | Theme                                                                                                                                                                                              |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| https://go.gov.sg/bsgcontactus                | `"bookingsg"`                                                                                                                                                                                      |
| https://ask.gov.sg/lifesg/questions/new       | `"a11y-playground"`, `"careercompass"`, `"ccube"`, `"lifesg"`, `"lta"`, `"oneservice"`, `"pa"`, `"rbs"`, `"sgw-digital-lobby"`, `"smgs"`, `"tote-board"`, `"vica"`, `"websg"`, `"wise"`, `"wogaa"` |
| https://supportgowhere.life.gov.sg/contact-us | `"supportgowhere"`                                                                                                                                                                                 |
| -                                             | `"imda"`,`"mylegacy"`,`"spf"`,`"sportsg-orange"`                                                                                                                                                   |

### 🐞 Bug fixes

- Sweep codebase to apply default `type="button"` to buttons, preventing accidental parent form submission

### 🔧 Miscellaneous

- Update `fds-build` skill guidance for typography and card padding
- Document version compatibility table for design library and react package to minimise confusion

---

## v4.0.0-alpha.18

### 🎉 New features

- Add 5 new semantic colour tokens: `icon-subtlest`, `icon-disabled-subtlest`, `icon-success-subtle`, `icon-error-subtle`, `icon-info-subtle`
- Adjust `Timeline` line indicator colours

### 🖌️ Style fixes

- Update error icon spacing in dropdown's "No results found" and "Failed to load" displays for `Select` et al.
- Remove focus outline triggered by click on `Tab` item
- Make `Tab` item cursor consistent across active and inactive state
- Remove redundant spacing around loading spinner in `Button`
- Remove redundant spacing around elements in `UnitNumberInput`
- The `UnitNumberInput` inputs now grow with their content via `field-sizing: content`, so values like MMM-MMMMM are no longer truncated when using large fonts

### 🐞 Bug fixes

- [a11y] Expose only the formatted value `Hash 1 2 Dash 3 4 5` to assistive tech for `UnitNumberInput`'s read-only display

---

## v4.0.0-alpha.17

> [!NOTE]
> The pipeline has been upgraded to use Node 26 (LTS). You're recommended to use Node 26, npm 11 for development.

### 🎉 New features

- Accept optional `nonce` in `ThemeProvider`
- Expose a `FDS_INLINE_SCRIPT_CSP_HASH` that is a computed SHA-256 value of the inline script in `ThemeProvider`
- Reduce layout shift after hydration caused by late `Layout.ColDiv` column calculation
- **[BREAKING]** Reduce layout shift after hydration caused by late breakpoint calculation
    - To avoid hydration warnings, add `suppressHydrationWarning` to the `<body>` element
    - For projects with a strict `script-src` Content-Security-Policy:
      - Provide a `ThemeProvider` nonce, or
      - Use the `FDS_INLINE_SCRIPT_CSP_HASH` in your CSP header
    - For more information, refer to [the docs](https://designsystem.life.gov.sg/react/index.html?path=/docs/getting-started-troubleshooting--docs#content-security-policy-csp)
- [a11y] Migrate `ESignature` to `ModalV2` under the hood; the edit modal now applies focus trapping.
- Add new tag display variant for `InputMultiSelect`
- For `FileUpload` with `editableFileItems={true}`, control whether an image without description opens in display or edit mode
- Support `headerBrandAddon` and `drawerBrandAddon` for `Navbar`

### 🖌️ Style fixes

- Fix `RadioButton` shrinking in a flex layout
- Apply pointer cursor in drawer item's hover state for `Sidenav`

### 🐞 Bug fixes

- [Security] Fix `href` validation bypass via differently-cased keys in `withNotificationBanner`
- `Pagination`: for the mobile variant with page input, also trigger page change when the input is blurred (e.g. when clicked outside or on tab navigation)

---

## v4.0.0-alpha.16

### 🎉 New features

- New `disableScrollRestore` prop in `Overlay`, `Modal` and `ModalV2` to prevent restoring the page scroll position on close (currently only takes effect on iOS)

### 🔧 Miscellaneous

* Bump minor/patch dependencies

## v4.0.0-alpha.15

### 🎉 New features

- Support numeric `fileSize` in `FullscreenImageCarousel`
- Support item description for `FileDownload`
- New LTA theme

### 🖌️ Style fixes

- Update mismatched font size for the secondary label in the small variant dropdown (`Select`, `PredictiveTextInput`)
- Update file size colour and spacing in `FileDownload`

---

## v4.0.0-alpha.14

### 🎉 New features

- Add skills following the Agent Skills standard
  - If you are starting fresh — pull directly from GitHub:

    ```
    npx skills add lifesg/react-design-system
    ```
  - If the FDS is already installed in your project — use the bin command:

    ```
    npx lifesg-react-design-system skills
    ```

### 🖌️ Style fixes

- Change `ModalV2` card shadow to use `lg-strong`

### 🐞 Bug fixes

- [Security] Sanitize `withNotificationBanner` content with dompurify only when DOM is available

### 🔧 Miscellaneous

- Bump dompurify

---

## v4.0.0-alpha.13

### 🎉 New features

- Update `FileUpload` file size position when file item has an error message
- New Radius tokens: `radius-xl`, `radius-xxl`, `radius-xxxl`
- New Colour tokens: `bg-brand-subtler`, `bg-brand-subtlest`, `text-primary-stronger`
- Update semantic colour token mapping
- Support disabling of truncation for `InputSelect`, `MultiSelect`, `InputGroup` and other dropdowns
- New `titleAddon` to render custom elements to the left and right of each title in `LocalNav`
- New `customCallToAction` to render custom elements in the header of `Drawer`
- Support specific `Pagination` layout, independent of the screen size
- Add option to display `Menu.Section` items in a multi-column layout
- Add option to display `Navbar` submenu items in a multi-column layout

### 🐞 Bug fixes

- [Security] Sanitize href in `withNotificationBanner` link attributes (#1468)
- Resolve import error with theme stylesheet when using the library in a NextJS Tailwind setup
- Allow `Navbar` submenu to resize so that it fits within the screen height

### 🔧 Miscellaneous

- Reduce `FileUpload` list rendering complexity
- Refactor `Breadcrumb` to share fade implementation with `Tab`
- [Security] Escape GitHub parameters before usage in workflow (#1468)
- [Security] Prevent command injection via shell metacharacters in target path for codemod command (#1468)
- [Security] Bind Playwright server to loopback (#1475)

---

## v4.0.0-alpha.12

### 🎉 New features

- New SportSG theme
- `FullscreenImageCarousel` enhancements
  - Support custom actions in addition to the default close, zoom and delete buttons
  - Expose the top bar element (containing the file info and buttons) via `topBarRef`
- `FileDownload` enhancements
  - Add default PDF icon thumbnail for PDF files
  - Support custom click action on the card, overriding the default download behaviour

### 🔧 Miscellaneous

- Fix font preset display for WISE themes in Storybook

---

## v4.0.0-alpha.11

### 🎉 New features

- Expose `onExpandChange` for `Accordion` to track the accordion item state. When specified, the component becomes controlled
- Add `fullscreen` prop for `ModalV2`
- **[BREAKING]** Upgraded SGDS masthead to v3.26.0
- **[BREAKING]** Replace SGDS masthead script injection with dynamic import from `@govtechsg/sgds-web-component`
  - The CSP whitelist to `https://cdn.jsdelivr.net/npm/@govtechsg/sgds-web-component@3/components/Masthead/index.umd.js` can be removed from your application
- Add new VICA, WebSG, WISE and WOGAA themes
- Update `Navbar` drawer item spacing and active state for submenu item

### 🐞 Bug fixes

- Fix breakpoint detection on viewports with content overflow

---

## v4.0.0-alpha.10

### 🎉 New features

- [a11y] Improve textarea error state
- Accept JSX for `Accordion` title and `LinkList` title/description
- Expose standalone `Tab.TabList` and `Tab.Panel` to support custom tab composition
- Add `isOptionDisabled` prop to support disabling of options in `Select`, `RangeSelect` and `InputGroup` list variant

### 🖌️ Style fixes

- Update `Button` to use body font family across all sizes

### 🐞 Bug fixes

- Fix persisted hover state on `Sidenav` item

### 🔧 Miscellaneous

- Update component catalog with keywords
- Replace `react-slider` with internal implementation
- Simplify tsconfig in rollup build config

---

## v4.0.0-alpha.9

### 🎉 New features

- Update `Toggle` error selected styling
- Add deprecation notice to `Modal`; upgrade to `ModalV2` instead for improved scroll behaviour and accessibility
- Add `ModalV2.Header` slot to support title display and icon positioning
- Show chevron icon for `Navbar` desktop navitem when it has a submenu
- Reposition `Navbar` desktop submenu for the last navitem
- `Textarea` now supports rendering of a error message next to the character counter. It can be configured through `errorMessage` and `data-error-testid`
- New `"tote-board"` theme

### 🐞 Bug fixes

- Keep `DataTable` select all checkbox enabled if `rows` are non-empty BUT `selectedIds` is undefined

### 🔧 Miscellaneous

- Simplify internal theme stylesheet declaration with mixins
- You can now view the results of lint, unit tests, library build, and Storybook build directly in pull requests

---

## v4.0.0-alpha.8

### 🎉 New features

- Allow `DataTable` action bar to appear even without selection via the `enableActionBarWithoutSelection` prop
- Add new illustrations for CareerCompass theme in `ErrorDisplay`
- **[BREAKING]** Remove fixed height on `Button` to handle text overflow on large font sizes more gracefully

### 🖌️ Style fixes

- Restore use of component tokens in `Button`

### 🔧 Miscellaneous

- Playwright Tests workflow now checks for stale E2E snapshots
- New Component Catalog workflow to check that catalog is up-to-date

---

## v4.0.0-alpha.7

### 🖌️ Style fixes

- Wrap long description text in `FileUpload`
- Update spacing between `Textarea` and its error message/character counter

### 🐞 Bug fixes

- Fix flash of "No results found" in `PredictiveTextInput`

### 🔧 Miscellaneous

- Include a component catalog within the library, listing components and utilities available in the design system. Accessible via the path `node_modules/@lifesg/react-design-system/docs/component-catalog.json`
- Storybook prop tables are now autogenerated from JSDocs

---

## v4.0.0-alpha.6

### 🎉 New features

- Introduce `elementRef` prop to access the underlying HTML element in `Modal.Box` and `ModalV2.Card` when used in their modal parents

### 🖌️ Style fixes

- Update text colour of disabled `Timepicker` and `TimeRangePicker` to match other form inputs

### 🐞 Bug fixes

-  Improve scrolling behaviour of `DataTable` floating action bar

### 🔧 Miscellaneous

- Enhance JSDocs for all components

---

## v4.0.0-alpha.5

### 🎉 New features

- Update fonts
  - Reduce line heights for `lifesg`, `bookingsg`-based themes
  - Update letter spacing for `lifesg`-based themes
  - Fix incorrect letter spacing unit for `sgw-digital-lobby` theme
- Adjust spacing between `Form.Label` label and subtitle
- Adjust alignment of external icon for `Typography.Link`
- Adjust spacing between file name and error message in `FileUpload`
- [a11y] Trap focus in `Navbar` drawer
- Support optional description, allow custom label/subtitle for description field, and make visual enhancements to `FileUpload`
- Expose ref for `UneditableSection`
- **[WARNING]** Apply cascade layer to component styles and theme stylesheets with `@layer fds`
- **[WARNING]** Create new version of normalisation stylesheet with cascade layer `@layer main` at https://assets.life.gov.sg/react-design-system/v4/css/main.css

### 🖌️ Style fixes

- Use `Colour["text"]` for the `ESignature` drawing pen colour

### 🐞 Bug fixes

- Handle the case when some content of the `Calendar` is not accessible when setting the browser font size to large. The fix is to make the `Calendar` horizontally scrollable when content overflows.

### 🔧 Miscellaneous

- Enhance JSDocs across various components

---

## v4.0.0-alpha.4

### 🎉 New features

- **[BREAKING]** Remove deprecated `Popover`. A codemod is available to migrate to `PopoverV2`
- **[BREAKING]** Rename `PopoverV2` to `Popover`. A codemod is available to update the imports
    ```console
    $ npx lifesg-react-design-system
    Select codemods to run:
    ❯◉ migrate-popover
    ```
- **[BREAKING]** Remove default bottom margin from `BoxContainer`
- **[BREAKING]** Remove V3 theme modules and design tokens
- **[BREAKING]** Remove Styled Components peer dependency
- **[BREAKING]** `useTheme` will not throw when `ThemeProvider` is not configured
- **[WARNING]** `useResolvedBreakpointToken` now fallbacks to default breakpoint values based on the LifeSG theme
- **[WARNING]** Remove internal theme utilities from public exports
- **[WARNING]** Limit Markup text size to omit font-label and font-description
- Port `CareerCompass` and `SMGS` themes

### 🖌️ Style fixes

- Fix selected value not being visible in dark mode for `InputSelect`, `MultiSelect`, `InputGroup` and other dropdowns
- Fix `Filter` header and `Filter.Page` content not being visible in dark mode
- Fix hover styling for today's date when unselected in `Calendar`
- Add background for `DataTable` in empty and loading state
- Fix hover behaviour for `Navbar` item link elements
- Remove indentation from readonly `InputSelect` and `MultiSelect` fields
- Fix `LinkList` icon size and text/icon spacing

### 🐞 Bug fixes

- Fix visibility of `ESignature` drawing in dark mode. The image remains exported as a dark-coloured stroke against a transparent background
- `useMediaQuery` resolves to the default breakpoint fallbacks if the breakpoint token is not successfully evaluated

### 🔧 Miscellaneous

- Completed Linaria migration for the following components:
  - Selection and input:  `FileDownload`, `TimeSlotBarWeek`, `Schedule`, `TimeSlotWeekView`
  - Form: `Form.OtpVerification`, `Form.ESignature`

---

## v4.0.0-alpha.3

> [!CAUTION]
> V4 is in early alpha and is not ready for production use

### 🎉 New features

- **[BREAKING]** Remove V2 themes and design tokens
- **[BREAKING]** Remove `Masonry`, `Popover` and `Tooltip`
- **[BREAKING]** Rename `PopoverV2` and its associated typings to `Popover`
- **[BREAKING]** Remove deprecated `fadeColor` and `fadePosition` props from `ProgressIndicator`
- **[BREAKING]** Remove function interpolation support for time slot colour props:
  - `backgroundColor`, `backgroundColor2`, `hoverBackgroundColor`, `hoverBackgroundColor2` in `TimeSlotBar`, `TimeSlotBarWeek` and `TimeSlotWeekView`
  - `backgroundColor`, `altBackgroundColor`, `hoverBackgroundColor`, `altHoverBackgroundColor` in `Timetable`
- Improve breakpoint utilities
  - **[BREAKING]** Remove `useSafeMaxWidthMediaQuery`
  - Introduce `useMediaQuery` hook to detect if the specified breakpoints or other device features are fulfilled
  - Introduce `useMinWidthMediaQuery` and `useMaxWidthMediaQuery` convenience hooks to detect if specified breakpoint is fulfilled

### 🖌️ Style fixes

- Fix `Menu` width on smaller viewports
- Update divider colour for `DateInput` and `DateRangeInput`
- Standardise stripe styling across `TimeslotBar` and `TimeTable`
- Fix loading animation for icon-only `Button`

### 🐞 Bug fixes

- Fix custom `dropdownWidth` not applying as expected in dropdown-based components

### 🔧 Miscellaneous

- Completed Linaria migration for the following components:
  - Selection and input:  `Filter`, `TimeSlotBar`, `TimeTable`, `FeedbackRating`, `OtpInput`, `FileUpload`
  - Content: `DataTable`, `UneditableSection`, `FullscreenImageCarousel`
  - Feedback indicators: `CountdownTimer`, `Toast`, `Timeline`, `ProgressIndicator`, `SmartAppBanner`, `NotificationBanner`
  - Form: `Form.DateInput`, `Form.DateRangeInput`, `Form.TimeRangePicker`, `Form.RangeSelect`, `Form.MaskedInput`, `Form.UnitNumberInput`, `Form.PredictiveTextInput`, `Form.SelectHistogram`
  - Navigation: `LinkList`, `Navbar`, `LanguageSwitcher`, `LocalNav`

---

## v4.0.0-alpha.2

> [!CAUTION]
> V4 is in early alpha and is not ready for production use

### 🎉 New features

- **[BREAKING]** Merge `ButtonWithIcon` and `IconButton` with `Button`
- **[BREAKING]** Deprecate `Button.Default`, `Button.Large` and `Button.Small` in favour of a `sizeType` prop
- **[BREAKING]** Remove Styled Components typing from `Typography`. You will now encounter an error when interpolating the component directly in a Styled Components declaration
- **[WARNING]** Remove unintended `"multi"` variant from `Form.DateRangeInput`
- **[BREAKING]** Update `ErrorDisplay` `illustrationScheme` to mirror theme types
- Expose a list of enumerated theme types via a `THEME_TYPES` constant
- **[BREAKING]** Remove `Accordion` internal props `TitleStyleProps` and `TitleWrapperStyleProps`
- **[BREAKING]** Remove `Breadcrumb` `itemStyle` prop
- **[BREAKING]** Remove function interpolation support for `color` prop from the following components: `Divider`, `Form.Slider`, `Form.RangeSlider`

### 🖌️ Style fixes

- Fix text colour in dark mode for dropdown's fail load state
- Fix issue where colour-based component tokens were not populated
- Fix media query specificity, allowing consumers to override styles specified in media queries
  - For Styled Components users, you will need to upgrade to Styled Components v6+ for this to work
- Fix either light mode or dark mode colours not applying for `Masthead`

### 🐞 Bug fixes

- Fix `Tab` initial scroll offset when it is rendered within an ancestor container with any padding or margin
- Fix broken CSS import paths causing consumer builds to fail

### 🔧 Miscellaneous

- Completed Linaria migration for the following components:
  - Core: `Typography`, `Markup`, `TextList`, `Layout`, `Divider`, `ErrorDisplay`
  - Selection and input:  `Button`, `ImageButton`, `SingpassButton`, `Checkbox`, `RadioButton`, `Toggle`, `DateNavigator`
  - Overlays: `Overlay`, `Modal`, `PopoverV2`, `ModalV2`, `Menu`, `Drawer`
  - Content: `Card`, `Tab`, `BoxContainer`, `Accordion`, `Table`
  - Feedback indicators: `Animations`, `Alert`, `Pill`, `Tag`, `Badge`
  - Form: `Form.Label`, `Form.RangeSlider`, `Form.Slider`, `Form.HistogramSlider`, `Form.Select`, `Form.MultiSelect`, `Form.Input`, `Form.Textarea`, `Form.Timepicker`, `Form.InputGroup`
  - Navigation: `Avatar`, `Breadcrumb`, `Masthead`, `Pagination`, `Sidenav`, `Footer`
- Upgrade Jest to v30
- Resolve unit test console errors
- Set up GitHub action to run functional tests in pipeline

---

## v4.0.0-alpha.1

> [!CAUTION]
> V4 is in early alpha and is not ready for production use

- Move design tokens to theme-specific CSS stylesheets
- Introduce new `ThemeProvider` and various utils to handle general theming, light/dark mode, and breakpoint detection
- Deprecate V3 design tokens
- Configure Linaria for Storybook, Jest and Rollup
- Set up new E2E test suite with Playwright and NextJS 16
- In this release, the only usable modules are `@lifesg/react-design-system/theme` and `@lifesg/react-design-system/dashed-border`