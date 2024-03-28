<!--

Template. Keep at top

## version-number

### 🎉 New features

- Type here...

### 🖌️ Style fixes

- Type here...

### 🐞 Bug fixes

- Type here...

---

-->

## v2.4.0

### 🎉 New features

- `ProgressIndicator` enhancements
  - Display step count in tablet/mobile
  - Remove scrolling behaviour. The progress bar segments now have equal width.
  - **[WARNING]** `fadeColor` and `fadePosition` are deprecated and will be removed in a future release
- Support displaying current selection in `Form.Slider` and `Form.RangeSlider`
- Add mask and unmask features for items in `UneditableSection`. It also comes with the error and loading state like the `MaskedInput`. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-uneditablesection--with-masked-items)
- Add support for custom positioning and custom content in `PopoverV2`. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-popoverv2--appearance)
- Add loading and error displays to `MaskedInput` for asynchronous operations when unmasking
- Introduce CCube theme
- Support styling for html `li` in `Alert`, `FileUpload` and `Popover` text
- Support interactive content in `Toggle` sublabel. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/data-input-toggle--interactive-sublabel)
- Wrap `Timeline` pills to the next line if they exceed the container width
- Incorporate `Pill` into `Timeline` statuses
- **[WARNING]** Deprecate `statuses[*].label` and specific values of `statuses[*].type` to be replaced by `Pill` props, to be removed in the next version
- Add selectors for desktop and mobile containers in `Filter`

### 🖌️ Style fixes

- Remove z-index from `ProgressIndicator`
- Remove stacking context in `Toggle` to fix z-index issues with sublabel content
- Fix `Timeline` item title alignment when using custom JSX
- Update `UneditableSection` title font weight
- Fix `Timeline` item title misalignment
- Fix `BoxContainer` icon and font size in mobile view

### 🐞 Bug fixes

- Fix thumb controls in slider components potentially overlapping other elements

---

## v2.4.0-canary.5

### 🖌️ Style fixes

- Remove z-index from `ProgressIndicator`
- Remove stacking context in `Toggle` to fix z-index issues with sublabel content

---

## v2.4.0-canary.4

### 🎉 New features

- `ProgressIndicator` enhancements
  - Display step count in tablet/mobile
  - Remove scrolling behaviour. The progress bar segments now have equal width.
  - **[WARNING]** `fadeColor` and `fadePosition` are deprecated and will be removed in a future release
- Support displaying current selection in `Form.Slider` and `Form.RangeSlider`

---

## v2.4.0-canary.3

### 🎉 New features

- Add mask and unmask features for items in `UneditableSection`. It also comes with the error and loading state like the `MaskedInput`. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-uneditablesection--with-masked-items)
- Add support for custom positioning and custom content in `PopoverV2`. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-popoverv2--appearance)

### 🖌️ Style fixes

- Fix `Timeline` item title alignment when using custom JSX

---

## v2.4.0-canary.2

### 🎉 New features

- Add loading and error displays to `MaskedInput` for asynchronous operations when unmasking
- Introduce CCube theme
- Support styling for html `li` in `Alert`, `FileUpload` and `Popover` text
- Support interactive content in `Toggle` sublabel. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/data-input-toggle--interactive-sublabel)
- Wrap `Timeline` pills to the next line if they exceed the container width

### 🖌️ Style fixes

- Update `UneditableSection` title font weight
- Fix `Timeline` item title misalignment
- Fix `BoxContainer` icon and font size in mobile view

---

## v2.4.0-canary.1

### 🎉 New features

- Incorporate `Pill` into `Timeline` statuses
- **[WARNING]** Deprecate `statuses[*].label` and specific values of `statuses[*].type` to be replaced by `Pill` props, to be removed in the next version
- Add selectors for desktop and mobile containers in `Filter`

### 🐞 Bug fixes

- Fix thumb controls in slider components potentially overlapping other elements

---

## v2.3.0

### 🎉 New features

- New `PopoverV2` component with improved positioning behaviour. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-popoverv2--docs)
- **[WARNING]** Deprecate `Popover`, to be removed in the next major version
- Add error variant for `Timeline`
- Support JSX elements in `Filter.Checkbox` option labels
- Add tooltip to `Filter.Item` title. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-filter--filter-item-tooltip)
- New `TimeSlotBarWeek` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-timeslotbarweek--docs)
- Add `onChangeEnd` prop that is called when selection ends in `InputSlider`, `InputRangeSlider` and `HistogramSlider`
- Introduce `HistogramSlider` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-histogramslider--docs)
- Introduce `Tabs` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-tab--docs)
- Introduce red style variant for `Button` with the `danger` prop
- Add `Button.Danger` design tokens
- Introduce `Slider` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-slider--docs)
- New `FullscreenImageCarousel` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-fullscreenimagecarousel--fullscreen-image-carousel)
- `TimeSlotBar` enhancements
  - Adjust dimensions
  - New minified variant
- `BoxContainer` enhancements
  - Tweak layout and update mobile breakpoint
  - Reposition call-to-action in mobile viewports

### 🖌️ Style fixes

- Add styling when nesting HTML elements within `Form.Label`
   - At the moment, we only provide styling for `span`, `p` and `a` tags. For other elements, you will have to style them separately
- Update copy and styling for `ErrorDisplay`. Now there are more specific default messages for each display type
- Fix misalignment for `UneditableSection` content with the rest of `Layout.Container` layouts
- Fix display glitch when the dropdown in `Form.DateInput` and `Form.DateRangeInput` is being minimised

### 🐞 Bug fixes

- Fix `TimeSlotBarWeek` height being increased to `maxVisibleCellHeight` when actual height is lower
- Fix lagginess experienced on components with dropdown effects when expanding the dropdown on Edge browsers on Windows devices
   - You may refer to this [issue](https://github.com/LifeSG/react-design-system/issues/394) for more information
- Ensure `Filter.Item` is always expanded on mobile
- Add width and height attributes to `ErrorDisplay` image to fix Lighthouse warnings
- Fix to `Form.MaskedInput` not reflecting the latest value when its value prop is updated
- Fix incorrect `onBlur` behaviour on `Form.Select` and `Form.MultiSelect`
- Update `onBlur` to be optional for `MultiSelect`
- Ensure `NestedSelect` and `NestedMultiSelect` reflect new options immediately
- Fix NaN error in `Form.DateInput` if the year value specified has less than 4 digits

---

## v2.3.0-canary.7

### 🎉 New features

- Add error variant for `Timeline`
- Support JSX elements in `Filter.Checkbox` option labels
- Add tooltip to `Filter.Item` title. [Details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-filter--filter-item-tooltip)
- New `PopoverV2` component with improved positioning behaviour. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-popoverv2--docs)
- **[WARNING]** Deprecate `Popover`, to be removed in the next major version

### 🐞 Bug fixes

- Fix `TimeSlotBarWeek` height being increased to `maxVisibleCellHeight` when actual height is lower

---

## v2.3.0-canary.6

### 🖌️ Style fixes

- Add styling when nesting HTML elements within `Form.Label`
   - At the moment, we only provide styling for `span`, `p` and `a` tags. For other elements, you will have to style them separately

### 🐞 Bug fixes

- Fix lagginess experienced on components with dropdown effects when expanding the dropdown on Edge browsers on Windows devices
   - You may refer to this [issue](https://github.com/LifeSG/react-design-system/issues/394) for more information

---

## v2.3.0-canary.5

### 🎉 New features

- New `TimeSlotBarWeek` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-timeslotbarweek--docs)
- Add `onChangeEnd` prop that is called when selection ends in `InputSlider`, `InputRangeSlider` and `HistogramSlider`

---
 
## v2.3.0-canary.4

### 🎉 New features

- Introduce `HistogramSlider` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-histogramslider--docs)
- Introduce `Tabs` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-tab--docs)
- Introduce red style variant for `Button` with the `danger` prop
- Add `Button.Danger` design tokens

---

## v2.3.0-canary.3

### 🎉 New features

- Introduce `Slider` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-slider--docs)

### 🐞 Bug fixes

- Ensure `Filter.Item` is always expanded on mobile
- Add width and height attributes to `ErrorDisplay` image to fix Lighthouse warnings

---

## v2.3.0-canary.2

### 🎉 New features

- New `FullscreenImageCarousel` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-fullscreenimagecarousel--fullscreen-image-carousel)
- `TimeSlotBar` enhancements
  - Adjust dimensions
  - New minified variant
- `BoxContainer` enhancements
  - Tweak layout and update mobile breakpoint
  - Reposition call-to-action in mobile viewports

### 🐞 Bug fixes

- Update `onBlur` to be optional for `MultiSelect`
- Ensure `NestedSelect` and `NestedMultiSelect` reflect new options immediately

---

## v2.3.0-canary.1

### 🖌️ Style fixes

- Update copy and styling for `ErrorDisplay`. Now there are more specific default messages for each display type
- Fix misalignment for `UneditableSection` content with the rest of `Layout.Container` layouts
- Fix display glitch when the dropdown in `Form.DateInput` and `Form.DateRangeInput` is being minimised

### 🐞 Bug fixes

- Fix to `Form.MaskedInput` not reflecting the latest value when its value prop is updated
- Fix incorrect `onBlur` behaviour on `Form.Select` and `Form.MultiSelect`
- Fix NaN error in `Form.DateInput` if the year value specified has less than 4 digits

---

## v2.2.0

### 🎉 New features

- `Navbar` enhancements
  - Add `hideNavBranding` prop to hide brand logos completely
- Date picker enhancements
  - Update `DateInput` and `DateRangeInput` without button to return to day view after selecting month/year
  - Hide Done and Cancel buttons for `DateInput` without button
  - Add fixed ranged variant for `DateRangeInput`
- Add more `Timeline` variants
- `Alert` enhancements
  - Add small variant
  - Display matching status icon with `showIcon`
  - Support custom icon for hyperlink
- New `DataTable` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-datatable--data-table)
- New `CountdownTimer` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-countdowntimer--countdown-timer)
- Support handling of expanded state in `Filter.Item`
- Support auto transformation of `MaskedInput` value to uppercase or lowercase
- Add prop in `Accordion` to enable it to be expanded by default
- Add prop to enable maxlines display in `Text`. Content that exceeds the max lines will be truncated. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/general-text-introduction--introduction#component-api)
- Support easier styling in grid layouts
  - Add `Layout.ColDiv` component for easier rendering of divs conforming to the grid columns. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/getting-started-layout-column-divs--column-divs)
  - Enhance `Form` components to support `ColDiv` props
- Add BookingSG theme resources for `ErrorDisplay`. This affects the graphics only
- Introduce MyLegacy theme

### 🖌️ Style fixes

- Reduce `Navbar` logo size on smallest screen to cater for wider logos
- Fix incorrect text color on `Alert`
- Fix value overflow in `DateRangeInput` on smaller device widths and grid layout
- Fix mismatched box shadow when using other themes in `CountdownTimer`

### 🐞 Bug fixes

- Fix `Navbar` mobile menu button appearing even if no items or action buttons are specified
- Ensure `Pagination` reflects `pageSize` prop change
- Resolve React unique key prop warning in `Filter.Checkbox`
- Fix invalid DOM nesting when specifying custom title or description in `FileUpload`
- Fix error when `ErrorDisplay` is used without a `ThemeProvider`
- Fix unscrollable page after replacing `Overlay`s in quick succession

---

## v2.2.0-canary.6

> [!CAUTION]
> This release may have caused pages to be unscrollable when using modals or drawers. Update to v2.2.0 to get the fix.

### 🎉 New features

- Add fixed ranged variant for `DateRangeInput`
- Introduce MyLegacy theme. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/general-color-mylegacy-color--docs)
- Hide Done and Cancel buttons for `DateInput` when `withButton` is false. Previously they were always forced to show on mobile viewports

### 🖌️ Style fixes

- Fix value overflow in `DateRangeInput` on smaller device widths and grid layout
- Fix mismatched box shadow when using other themes in `CountdownTimer`

### 🐞 Bug fixes

- Fix error when `ErrorDisplay` is used without a `ThemeProvider`
- Fix unscrollable page after replacing `Overlay`s in quick succession

---

## v2.2.0-canary.5

### 🎉 New features

- Add `BookingSG` theme resources for `ErrorDisplay`. This affects the graphics only
- Enhance `Form` components to support `ColDiv` props to enable easier styling in grid layouts
   - You can now make use of the `mobileCols`, `tabletCols` and `desktopCols` props directly on the `Form` components instead of wrapping it around a div with column-wise styling

### 🐞 Bug fixes

- Fix incorrect text color on `Alert`

---

## v2.2.0-canary.4

### 🎉 New features

- Add prop in `Accordion` to enable it to be expanded by default
- Add prop to enable maxlines display in `Text`. Content that exceeds the max lines will be truncated. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/general-text-introduction--introduction#component-api)
- Add `Layout.ColDiv` component for easier rendering of divs conforming to the grid columns. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/getting-started-layout-column-divs--column-divs)
  - Props to allow easier specification of column widths across different viewports

---

## v2.2.0-canary.3

### 🎉 New features

- New `CountdownTimer` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-countdowntimer--countdown-timer)
- Support handling of expanded state in `Filter.Item`
- Support auto transformation of `MaskedInput` value to uppercase or lowercase

### 🐞 Bug fixes

- Resolve React unique key prop warning in `Filter.Checkbox`
- Fix invalid DOM nesting when specifying custom title or description in `FileUpload` 

---

## v2.2.0-canary.2

### 🎉 New features

- New `DataTable` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-datatable--data-table)

---

## v2.2.0-canary.1

### 🎉 New features

- Introduce `hideNavBranding` prop for `Navbar` to hide brand logos completely
- Update `DateInput` without button to return to day view after selecting month/year
- Introduce more `Timeline` variants
- `Alert` enhancements 
  - Add small variant
  - Display matching status icon with `showIcon`
  - Support custom icon for hyperlink

### 🖌️ Style fixes

- Reduce `Navbar` logo size on smallest screen to cater for wider logos 

### 🐞 Bug fixes

- Fix `Navbar` mobile menu button appearing even if no items or action buttons are specified
- Ensure `Pagination` reflects `pageSize` prop change

---

## v2.1.0

### 🎉 New features

- **[BREAKING]** Make Toast a floating element by default. You may make it inline by passing `sticky={false}`
- New `NestedSelect` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-nestedselect--nested-select)
- New `NestedMultiSelect` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-nestedmultiselect--nested-multi-select)
- New `MaskedInput` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-maskedinput--field)
- New `UneditableSection` component. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-uneditablesection--uneditable-section)
- Add button to clear/select all options in `Filter.Checkbox`
- `Checkbox` enhancements
  - Update look and size to visually match newer components
  - Introduce `indeterminate` state
- Update button label in `MultiSelect` to "Clear all"
- `Navbar` enhancements
  - Resize brand logo
  - Support targeted styling for brand section
  - Support custom nav items
  - Provide option to selectively display action buttons in the header or drawer on tablet/mobile viewports
- Enhance `ErrorDisplay` to have more customisation options such as
   - Introducing `data-id` to the image, title and description components to enable customisation. [Details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-errordisplay--error-display#customisation)
   - Introduce `imageOnly` prop to render just the image without the text content

### 🐞 Bug fixes

- `Navbar`
    - **[BREAKING]** Update sticky style for fixed `Navbar`. This style will mean you will no longer need to add additional padding to your pages to deal with the `Navbar`'s positioning
    - Fix typings
- [WARNING] Lower TypeScript target to `es6` for compatibility with older browsers such as iOS Safari 13
- Handle display of cleared and invalid date values in `DateInput` and `DateRangeInput`
- Add `className`, `id` and `data-testid` props for components that are missing them. All components now have the holy trinity ☘️ of props
- Update `@lifesg/react-icons` peer dependency that caused the `Checkbox` component to not have the updated icon

### 🖌️ Style fixes

- Update `Toast` animation for tablet view
- Adjust input box shadows
- Adjust colour of `Modal` close icon
- Adjust colour of disabled form labels across all form inputs fields

---

## v2.1.0-canary.5

### 🎉 New features

- Add `UneditableSection` component. More [details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-uneditablesection--uneditable-section)
- Enhance `ErrorDisplay` to have more customisation options such as
   - Introducing `data-id` to the image, title and description components to enable customisation. See [details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-errordisplay--error-display#customisation)
   - Introduce `imageOnly` prop to render just the image without the text content

### 🐞 Bug fixes

- Add `className`, `id` and `data-testid` props for components that are missing them. All components now have the holy trinity ☘️ of props
- Update `@lifesg/react-icons` peer dependency that caused the `Checkbox` component to not have the updated icon

---

## v2.1.0-canary.4

### 🎉 New features

- `Navbar` enhancements
  - Resize brand logo
  - Support targeted styling for brand section

### 🐞 Bug fixes

- **[BREAKING]** Update sticky style for fixed `Navbar`. This style will mean you will no longer need to add additional padding to your pages to deal with the `Navbar`'s positioning

---

## v2.1.0-canary.3

### 🎉 New features

- **[BREAKING]** Make Toast a floating element by default. You may make it inline by passing `sticky={false}`
- New `NestedMultiSelect` component. More details [here](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-nestedmultiselect--nested-multi-select)
- New `MaskedInput` component. More details [here](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-maskedinput--field)

### 🖌️ Style fixes

- Update `Toast` animation for tablet view
- Adjust input box shadows
- Adjust colour of `Modal` close icon
- Adjust colour of disabled form labels across all form inputs fields

### 🐞 Bug fixes

- Handle display of cleared and invalid date values in `DateInput` and `DateRangeInput`

---

## v2.1.0-canary.2

### 🎉 New features

- `Checkbox` enhancements
  - Update look and size to visually match newer components
  - Introduce `indeterminate` state

### 🐞 Bug fixes

- Fix `Navbar` typings

---

## v2.1.0-canary.1

### 🎉 New features

- `NestedSelect` component ([more details here](https://designsystem.life.gov.sg/react/index.html?path=/docs/form-nestedselect--nested-select))
- Enhance `Navbar`
  - Support custom nav items
  - Provide option to selectively display action buttons in the header or drawer on tablet/mobile viewports
- Update button label in `MultiSelect` to "Clear all"
- Add button to clear/select all options in `Filter.Checkbox`

### 🐞 Bug fixes

- [WARNING] Lower TypeScript target to `es6` for compatibility with older browsers such as iOS Safari 13

---

## v2.0.0

We have officially released a new major version! 🎉

This comes with new components and enhancements to existing ones.

Refer to this [migration document](https://github.com/LifeSG/react-design-system/wiki/Migrating-to-v2) for the changes that are required to upgrade from v1 to v2.

---

## v2.0.0-canary.8

### 🎉 New features

- Customise auto dismiss time for `Toast`
- Display "All selected" if all options are selected for `MultiSelect`

### 🖌️ Style fixes

- Allow `Popover` to scroll on mobile view when content overflows

### 🐞 Bug fixes

- Update built-in search in `InputSelect`, `InputMultiSelect` and `InputGroup` to be case-insensitive for secondary label

---

## v2.0.0-canary.7

### 🎉 New features

- Allow `RangeSelect` selection to be cleared

### 🐞 Bug fixes

- Export `DesignToken` at the top level
- Trigger `onChange` when input values are padded in `UnitNumberInput`
- `PredictiveTextInput` fixes
  - Handle undefined `selectedOption`
  - Ensure input is cleared even when dropdown list is not shown

---

## v2.0.0-canary.6

### 🎉 New features

- `Tag` component. [More details](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-tag--tag)
- `PredictiveTextInput` component. [More details](https://designsystem.life.gov.sg/react/index.html?path=/story/form-predictivetextinput--predictive-text-input)
- `Accordion.Item` enhancements
  - Support for programmatic expand or collapse
  - Allow overriding of initial display state per item

### 🐞 Bug fixes

- Fix edge case where `Overlay` background is scrollable
- Fix `Popover` remaining positioned above when there is no space available at the top of the screen

### 🖌️ Style fixes

- Remove extra border from `Toggle` and `RadioButton` in Safari 13
- [WARNING] Increase z-index of `Popover`

---

## v2.0.0-canary.5

### 🎉 New features

- `FileUpload` component. [More details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-fileupload--file-upload)
- `Pill` component. [More details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-pill--pill)
- Add week selection for `DateInput` and `DateRangeInput`
- Add `onFocus` callback for `DateInput`, `DateRangeInput`, `TimeInput` and `TimeRangeInput`
- Add `onDismiss` callback for `Toast`

### 🐞 Bug fixes

- Fix caret position for formatted input fields such as `PhoneNumberInput` and `UnitNumberInput`

### 🖌️ Style fixes

- Fix `Drawer` element focus order and cross button color
- Fix `Calendar` styling and the calendar that appears in the date inputs
- Fix `Filter` animation

---

## v2.0.0-canary.4

### 🎉 New features

- `Sidenav` component
- Add ability to collapse or expand all `Accordion` items on initial render

### 🐞 Bug fixes

- Fix SSR error where `document` or `window` is not defined
- Fix button types in remaining components to prevent unintentional form submission

---

## v1.1.2

### 🐞 Bug fixes

- Fix button types in all components
   - This was done to fix a bug whereby clicking on the "Save" button in `DateInput` unintentionally submits a form
   - Take the chance to amend all the internal button types to `button` to prevent similar instances from happening 

---

## v2.0.0-canary.3

### 🎉 New features

- Introduce the `Drawer` component. [More details](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-drawer--drawer)

### 🐞 Bug fixes

- Fix typing issue in `Toast` props

### 🖌️ Style fixes

- Update Accent dark colors for the Base color set
- Update Shadow accent color for RBS color set
- Standardise input heights
- Fix misaligned `InputGroup` children
- Fix `OtpInput` display on small mobile viewports
- Fix width styling on `DateInput` and `DateRangeInput`
- Display mobile mode of `Filter` in tablet viewport

---

## v1.1.1

### 🖌️ Style fixes

- Update Accent dark colours for the Base color set

---

## v2.0.0-canary.2

### 🎉 New features

- Introduce RBS theme. You can view the colour palette [here](https://designsystem.life.gov.sg/react/index.html?path=/story/general-color-rbs-color--page)
- Add `Table` design tokens to manage table cell styling
- [BREAKING] `IconButton` styling has been reworked to match `Button` and props have been updated

### 🐞 Bug fixes

- Fix infinite rendering in calendar and date pickers in scenarios where `onYearMonthDisplayChange` modifies the value
- To be consistent with the calendar, `TimeSlotWeekView.onWeekDisplayChange` now fires on mount as well

---

## v2.0.0-canary.1

Welcome to v2! Refer to this [migration guide](https://github.com/LifeSG/react-design-system/wiki/Migrating-to-v2) on the changes that are required when upgrading from v1.

> **Note**: IconButton will also be reworked with a different design and new props in the near future

### 🎉 New features

- Add sub label to `Toggle`
- Add `TimeSlotWeekView` to display timeslots for a week
- Enhancements to `Calendar` and date pickers
    - [BREAKING] Split ranged date input from `DateInput` to the new `DateRangeInput`
    - [BREAKING] Replace `between` with `minDate` and `maxDate`
    - [BREAKING] `onChangeRaw` and `onBlurRaw` have been removed
    - [BREAKING] `onBlur` no longer returns the date value. Use `onChange` to get value changes instead
    - Allow date inputs to be cleared by deleting the typed characters
    - Introduce `styleType` prop to control the border for the standalone calendar
    - Extend `onYearMonthDisplay` prop to date inputs
    - Allow selection of disabled dates
- [WARNING] Time pickers return `12hr` formatted values in uppercase i.e. am/pm is now AM/PM
- [BREAKING] Updated import paths of `InputMultiSelect` and `InputRangeSelect`
- Add stretch layout to `Navbar` and `Footer` (not confined to the max width settings)
- Add `Pagination` to support paged navigation

### 🖌️ Style fixes

- Amend width of calendar dropdown to match the parent input for date pickers

### 🐞 Bug fixes

- Fix cancel and done button on `DateInput` interfering with a form’s submit button
- Fix `className` property not assigned correctly to the wrapper for `InputSelect`, `InputMultiSelect` and `RangeSelect` 

---

## v1.1.0

v1 is now in maintenance mode. We are gearing up for a v2 release which will include enhancements to existing components and breaking api changes.

### 🖌️ Style fixes

- Set dynamic width on `ImageButton` and add out-of-the-box support for flex parents

---

## v1.1.0-canary.1

### 🎉 New features

- Add range selection for `DateInput` (**Important note**: This is an interim feature and the range selection will be broken out into `DateRangeInput` in v2)
- Add ability to add custom call to action component for `Form.InputSelect` and it's standalone component
- Add `TimeRangePicker`. (**Important note**: Some props are in review and subjected to revision in v2)
- Add `RangeSelect`
- Add `ImageButton`

---

## v1.0.2

### 🐞 Bug fixes

- Fix "crypto is not defined" error when using `Toggle` as earlier fix did not resolve issue completely
- Fix checkbox indicator not appearing for selected items on `Form.MultiSelect` when using non-object arrays as the options

---

## v1.0.1

### 🐞 Bug fixes

- Fix `Calendar` not starting at the correct month if the `value` property is being specified
- Fix "crypto is not defined" error when using `Toggle`

---

## v1.0.0

It's official! We have released our first version! 🎉

We have added new components and improved the existing ones!

### Notable changes
- Introduction of sub directory imports. Refer to our [docs](https://designsystem.life.gov.sg/react/index.html?path=/story/getting-started-installation--page) for more information. 
- Introduction of options to `Theme` to enable granular customisations to theme properties
- Icons have been moved to [@lifesg/react-icons](https://www.npmjs.com/package/@lifesg/react-icons) to reduct the package size

Refer to this [migration document](https://github.com/LifeSG/react-design-system/blob/master/MIGRATION.md) to understand more of the changes that are required when using the new Design System.

---

## v1.0.0-alpha.24

### 🎉 New features

- `Toast` component
- `TimeSlotBar` component
- **[BREAKING]** Update assets for `ErrorDisplay` and add new error types
   -  Default title and description have been replaced with placeholder content. Do remember to update existing usages.
- Implement `resourceScheme` to `Theme` to enable customisation of assets and resources on a theme level

### 🐞 Bug fixes

- Add fallback image for `Navbar` brand and secondary brand in the event image asset is unreachable

---

## v1.0.0-alpha.23

### 🎉 New features

- `Toggle` component to replace `ToggleButton`
- **[WARNING]** `ToggleButton` will be deprecated in the full release
- `Filter` component
- `Filter.Checkbox` widget to select multiple options from a list
- `LoadingDotsSpinner` animation component along with ability to customise color
- `Navbar` enhancements
   - Add sub menu
   - Add secondary logo support

### 🖌️ Style fixes

- Fixes to `Calendar` component

---

## v1.0.0-alpha.22

### 🎉 New features

- Various `OTPInput` enhancements
  - Button props are now optional
  - Better support for `value` prop
  - **[BREAKING]** Return value as `string[]`

### 🐞 Bug fixes

- Missing root-level export for `OTPInput`
- Checkbox in `Overlay` not reflecting its current checked state

---

## v1.0.0-alpha.21

### 🎉 New features

- `Calendar` component
- `OtpInput` component
- Fixed country code feature for `PhoneNumberInput`
- New loading animation

### 🖌️ Style fixes

- General style fixes to input components
- `ErrorDisplay` style on mobile

### 🐞 Bug fixes

- Keypress events (e.g. tab, copying, pasting) not permitted on the `PhoneNumberInput`
- `onBlur` events not being triggered in the `PhoneNumberInput`

---

## v1.0.0-alpha.20

### 🎉 New features

- Introduce design tokens to the theme
- Support box shadow theming for input elements through design tokens
- Update illustrations for unsupported browser and 500 error in `ErrorDisplay`
- [**BREAKING**] `Icon` component removed

### 🐞 Bug fixes

- Fix unnecessary attributes getting passed to input container

---

## v1.0.0-alpha.19

### 🎉 New features

- Migrated icons to use [LifeSG React Icons](https://www.npmjs.com/package/@lifesg/react-icons)
> As such `Icon` component will be deprecated in the next release
- Introduce the `PhoneNumberInput`

### 🐞 Bug fixes

- Improvements to component typings
---

## v1.0.0-alpha.18

### 🎉 New features

- Add aria tags to `FormWrapper` and `Checkbox` component for improved accessibility
- Implement `readOnly` style to `Form.Select` and `InputSelect` (standalone component)
- Add `id` value for `Footer` download app buttons

### 🐞 Bug fixes

- Add missing export for `FeedbackRating` on the index level (does not affect sub-directory import)

---

## v1.0.0-alpha.17

### 🎉 New features

- Update `Layout.Container` max widths for various viewports as part of alignment with SGDS
- Update `Form.Select` to support custom rendering of the selected option display and dropdown list items
- Implement `FeedbackRating` component to get user ratings

### 🐞 Bug fixes

- `UnitNumberInput`
   - Fix unintended padding of single digit values
   - Standardise the return values for onChange and onChangeRaw to be unpadded for single digit values

---

## v1.0.0-alpha.16

### 🐞 Bug fixes

- Fix regression where `SmartAppBanner` would call `onDismiss` when tapping on the banner

---

## v1.0.0-alpha.15

### 🎉 New features

- Return unpadded value from `onChange` and `onBlur` for the current field that's being edited in `UnitNumberInput`

### 🐞 Bug fixes

- Accommodate long text in `SmartAppBanner`

---

## v1.0.0-alpha.14

### 🎉 New features

- Add readonly style for `DateInput`
- `SmartBanner` enhancements
   - [**BREAKING**] Rename props (Refer to [documentation](https://designsystem.life.gov.sg/react/index.html?path=/docs/modules-smartappbanner--smart-app-banner) for more details)
   - Amend animation speed

### 🐞 Bug fixes

- Fix keydown issues on mobile devices for `DateInput` and `UnitNumberInput`

---

## v1.0.0-alpha.13

### 🎉 New features

- Add `UnitNumberInput` for floor and unit input
- Enhance `SmartAppBanner`
  - [**BREAKING**] `onBannerPress` no longer calls `onBannerDismiss`
  - Animate banner when shown with `isAnimated` prop
  - Take in `ref` and additional props to customise the banner

---

## v1.0.0-alpha.12

### 🎉 New features

- Add star rating to `SmartAppBanner`
- Add `Card` for content with rounded corners and box shadow

---

## v1.0.0-alpha.11

### 🎉 New features

- Allow specifying different fade colors on the left and right for `Breadcrumb`
- Add ids to `ProgressIndicator` steps
- Add floating `SmartAppBanner`

---

## v1.0.0-alpha.10

### 🐞 Bug fixes

- Fix `Masthead` type issue that affects `Navbar` as well

---

## v1.0.0-alpha.9

### 🎉 New features

- Amend `Input` subtitle styling

### 🐞 Bug fixes

- Fix `Input` incorrect padding for `readonly` style
- Fix `Modal` height calculation on iOS when the software keyboard is visible or dismissed

---

## v1.0.0-alpha.8

### 🎉 New features

- Add `aria-label` for `Form.Timepicker` and `Timepicker`
- Amend the bottom margin for `Form` components from `1rem` to `2rem` to improve readability

### 🐞 Bug fixes

- Fix incorrect assignment of `testid` in `Form.InputGroup` and `InputGroup`
- Fix incorrect styling in `Form.InputGroup` and `InputGroup` if no addons are specified
- Fix stacking issue on `Modal`

---

## v1.0.0-alpha.7

### 🎉 New features

- [WARNING] Update `Icon` collection. Some icons are no longer available. All icons are also now in svg format rather than font icons
- Add `onChangeRaw` and `onBlurRaw` to `DateInput` and `Form.DateInput` to return the raw value of the input in an object format to enable usage for advanced validations

---

## v1.0.0-alpha.6

### 🎉 New features

-   Add `ErrorDisplay` component. This component now comes with an action button that you can specify. Refer to the [documentation](https://designsystem.life.gov.sg/react/index.html?path=/story/modules-errordisplay--with-action-button) for more info.
- Add `ProgressIndicator` component

---

## v1.0.0-alpha.5

### 🎉 New features

-   Add `Layout`, `Navbar`, `Masthead`, `Footer` and `NotificationBanner` components. Refer to the [Storybook docs](https://designsystem.life.gov.sg/react/index.html?path=/story/getting-started-installation--page) for more information
- Allow specifying a custom counter for `Form.Textarea`
- Introduce subtitle for `Form.Label`
- Introduce readonly display state for `Form.InputGroup`

### 🐞 Bug fixes

- Fix number wheel being visible for number input type for `Form.Input`

---

## v1.0.0-alpha.4

### 🎉 New features

-   Add `MediaWidths` to allow consumption of media breakpoint widths. Refer to our [Storybook docs](https://designsystem.life.gov.sg/react/index.html?path=/story/getting-started-media-query--page) on how to use it 

---

## v1.0.0-alpha.3

### 🎉 New features

-   Add `Form.CustomField` to allow usage of custom form components but still come with the label and error message

---

## v1.0.0-alpha.2

### 🐞 Bug fixes

-   Fix subdirectory module import path to not contain the `dist` folder

---

## v1.0.0-alpha.1

### 🎉 New features

-   Release of the React design system in our Github repo

> **Note**: Not all components have been transferred due to layout changes in SGDS. See our [official Storybook](https://designsystem.life.gov.sg/react/index.html?path=/story/getting-started-installation--page) for details of collection

---
