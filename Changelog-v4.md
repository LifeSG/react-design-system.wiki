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