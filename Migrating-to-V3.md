# What's new in V3?

In V3, we have a new design token system, improved font handling, expanded theming capabilities, and more! Core components based on the old design tokens from V2 have been deprecated and will be removed in a future version.

[More info on the V3 design tokens](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-introduction--docs)

# Migrating from V2

If your project uses V2, follow these steps to install V3.

**Recommended step:**

Upgrade to the latest V2 release and ensure your build and unit tests are passing first. This will help us with troubleshooting V3-specific issues.

```
npm i @lifesg/react-design-system@2
```

**1. Upgrade to the V3 Design System**

```
npm i @lifesg/react-design-system@latest
```

**2. Add the V3 css stylesheet**

```diff
https://assets.life.gov.sg/react-design-system/v2/css/main.css
+ https://assets.life.gov.sg/react-design-system/v3/css/main.css
```

> [!IMPORTANT]  
> Don't remove the v2 stylesheet yet as that is still needed for the old fonts to work

**3. Load the corresponding font stylesheet**

If using default LifeSG theme, or Open Sans font

```diff
+ https://assets.life.gov.sg/react-design-system/v3/css/open-sans.css
```

If using default BookingSG theme, or Jakarta Sans font
```diff
+ https://assets.life.gov.sg/react-design-system/v3/css/plus-jakarta-sans.css
```

**4. Run codemod to migrate imports**

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ deprecate-v2-tokens
```

Press \<space\> to select `deprecate-v2-tokens` and press \<enter\> to proceed. Follow the remaining prompts on the command line.

**5. Use the new theme object**

```diff
- import { V2_BaseTheme } from "@lifesg/react-design-system/v2_theme";
+ import { LifeSGTheme } from "@lifesg/react-design-system/theme";
import { ThemeProvider } from "styled-components";

- <ThemeProvider theme={V2_BaseTheme}>{children}</ThemeProvider>
+ <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
```

**6. Declare theme types (optional, recommended)**

If you access the theme object via the `useTheme` hook in a Typescript project, you can type it by adding a custom declaration file. Read more at the [Styled Components api docs](https://styled-components.com/docs/api#create-a-declarations-file).

```ts
// styled.d.ts
import "styled-components";

import { ThemeSpec } from "@lifesg/react-design-system/theme/types";

declare module "styled-components" {
  export interface DefaultTheme extends ThemeSpec {
    maxColumns?: {
      xxs: 8;
      xs: 8;
      sm: 8;
      md: 8;
      lg: 12;
      xl: 12;
      xxl: 12;
    };
  }
}
```

**7. Migrate to V3**

Switch to the new design tokens and remove references to the deprecated V2 tokens. Refer to the next section for more details.

> [!IMPORTANT]  
> Once you've fully switched to V3, you can safely remove the V2 stylesheet

```diff
- https://assets.life.gov.sg/react-design-system/v2/css/main.css
```

# Summary of changes

**General**
* [Deprecated V2 modules](#deprecated-v2-modules)
* [Variable fonts and `!important`](#variable-fonts-and-important)
* [Pixels vs rem for spacing](#pixels-vs-rem-for-spacing)
* [Border and border radius](#border-and-border-radius)
* [Dark mode](#dark-mode)
* [Styled Components v6](#styled-components-v6)
* [Read-only inputs](#read-only-inputs)

**Modules**
* [Accordion](#accordion)
* [Color](#color)
* [ErrorDisplay](#errordisplay)
* [Footer](#footer)
* [Layout](#layout)
* [Markup](#markup)
* [Masthead](#masthead)
* [MediaQuery](#mediaquery)
* [MediaWidths](#mediawidths)
* [Navbar](#navbar)
* [NotificationBanner](#notificationbanner)
* [Text](#text)
* [TextList](#textlist)
* [TextStyleHelper](#textstylehelper)
* [Theme](#theme)
* [Transition](#transition)

# Changes

## Deprecated V2 modules

These modules have been replaced with new equivalents.

| V2          | Renamed in V3  | Replaced by |
|-------------|----------------|-------------|
| Color       | V2_Color       | Colour      |
| DesignToken | V2_DesignToken | -           |
| Layout      | V2_Layout      | Layout      |
| MediaQuery  | V2_MediaQuery  | MediaQuery  |
| MediaWidths | V2_MediaWidths | Breakpoint  |
| Text        | V2_Text        | Typography  |
| TextList    | V2_TextList    | TextList    |

## Variable fonts and `!important`

To optimise font loading performance, we've switched to new woff2 assets that support subsets (Open Sans, Plus Jakarta Sans only) and variable weights.

We've also removed the use of `!important`. It is now easier to inherit font styles when using the font tokens or typography components.

**V2 usage**

```
import { TextStyleHelper } from "@lifesg/react-design-system/text";

export const ExampleComponent = styled.div`
  ${TextStyleHelper.getTextStyle("Body", "regular")}

  strong {
    ${TextStyleHelper.getTextStyle("Body", "semibold")}
  }
`
```

**V3 usage**

```
import { Font } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
  ${Font["body-baseline-regular"]} // apply all font-related styles
  
  strong {
    font-weight: ${Font.Spec["weight-semibold"]}; // only 1 property to override
  }
`
```

## Pixels vs rem for spacing

As a general rule of thumb, use `em`/`rem` only when you want things to scale with font size, and `px` otherwise.

Use the new `px`-based `Spacing` tokens to define the distance between UI elements when setting margin and padding.

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-spacing-introduction--docs)

```
import { Spacing } from "@lifesg/react-design-system/theme";

const SectionContainer = styled.div`
  // use layout to position page-level sections
  margin-bottom: ${Spacing["layout-md"]};
`;

const Row = styled.div`
  // use spacing within elements
  display: flex;
  gap: ${Spacing["spacing-8"]};
`
```

While it is tempting to simply specify `gap: 8px`, we recommend using the tokens for the potential use cases:
1. Switching to `rem` units if you find that this works better for your project (not supported yet - feel feel to raise a PR!)
2. You need to rescale the spacing

## Border and border radius

Use the new `Border` and `Radius` tokens to define your border styles.

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-border-introduction--docs)

```
import { Border, Colour, Radius } from "@lifesg/react-design-system/theme";

const ExampleComponent = styled.div`
  border: ${Border["width-010"]} ${Border.solid} ${Colour["border"]};
  border-radius: ${Radius["sm"]};
`;
```

## Dark mode

_Available in v3.0.0-alpha.13_

Use the new DSThemeProvider to get automatic light/dark mode switching based on the user's current system preference. This is a drop-in replacement to the existing `styled-components` ThemeProvider.

```
import { DSThemeProvider, LifeSGTheme } from "@lifesg/react-design-system/theme";

<DSThemeProvider theme={LifeSGTheme}>
  <Component />
</DSThemeProvider>
```

You can still use the existing ThemeProvider if you do not need dark mode.

## Styled Components v6

_Available in v3.0.0-alpha.20_

Refer to the [official docs](https://styled-components.com/docs/faqs#what-do-i-need-to-do-to-migrate-to-v6) for the breaking changes and migration steps.

Known issues with styled-components v6:

1. If you’re using pseudo-classes or pseudo-elements, make sure they they are prefixed with &. You can search by this regex `\s+:?:[a-zA-Z0-9]` in your codebase. For example:
```
- :hover { }
- ::before { }
+ &:hover { }
+ &::before { }
```

2. If you’re using `jest-dom` `expect().toHaveStyle()`, your tests may now fail due to extra whitespace. Update your assertions accordingly

## Read-only inputs

_Available in v3.0.0-alpha.25_

All read-only `Form` inputs have been standardised to align left.

## Accordion

_Available in v3.0.0-alpha.16_

For improved accessibility, `Accordion.Item` title is now wrapped in a `<h3>` and `<button>`.

If you are using a custom title, ensure that you are rendering it as a `<span>`

```
<Accordion.Item title={<Typography.XL inline>Item title</Typography.XL>}>
<Accordion.Item title={<span>Item title</span>}>
<Accordion.Item title={<h1 as="span">Item title</h1>}>
```

## Color

This module is deprecated and replaced by `Colour`.

**V2 usage**

```
import { Color } from "@lifesg/react-design-system/color";

export const ExampleComponent = styled.div`
  color: ${Color.Neutral[3]};
  :hover {
    color: ${Color.Neutral[2]};
  }

  border-color: ${Color.Neutral[5]};
`
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-colours-introduction--docs)

```
import { Colour } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
  color: ${Color["text"]};
  :hover {
    color: ${Colour["text-hover"]};
  }

  border-color: ${Colour["border"]};
`
```

**Codemod**

A codemod is available to replace the old colours with the V3 primitive colour tokens. However, you are recommended to switch to the semantic tokens where possible.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-colour
```

## ErrorDisplay

- `illustrationScheme` prop value `base` has been renamed to `lifesg`.

  ```diff
  <ErrorDisplay
  -  illustrationScheme="base"
  +  illustrationScheme="lifesg"
  />
  ```

## Footer

- `DisclaimerLinks` props now inherit `TypographyLinkProps`.

## Layout

- The `V2_Layout` components still reference the old breakpoints. When you are ready to switch to V3, simply update the imports.

  ```diff
  - import { V2_Layout } from "@lifesg/react-design-system/v2_layout";
  - <V2_Layout.Content />
  + import { Layout } from "@lifesg/react-design-system/layout";
  + <Layout.Content />
  ```

- The default grid column number has changed.

  | V2      | V2 columns | V3     | V3 columns |
  | ------- | ---------- | ------ | ---------- |
  | mobile  | 4          | xxs-sm | 8          |
  | tablet  | 8          | md     | 8          |
  | tablet  | 8          | lg     | 12         |
  | desktop | 12         | xl-xxl | 12         |

- The `Layout.ColDiv` column props have been updated to match the new breakpoints. Adjust the column counts accordingly.

  ```diff
  import { Layout } from "@lifesg/react-design-system/layout";

  <Layout.ColDiv
  -    mobileCols={4}
  -    tabletCols={8}
  -    desktopCols={12}
  +    xxsCols={8}
  +    xsCols={8}
  +    smCols={8}
  +    mdCols={8}
  +    lgCols={12}
  +    xlCols={12}
  +    xxlCols={12}
  />
  ```

  Generally, you can map the column usage as such:

  | V2          | V3            |
  | ----------- | ------------- |
  | mobileCols  | xxsCols       |
  | tabletCols  | mdCols/lgCols |
  | desktopCols | xlCols        |

  The column values can be roughly mapped based on the following algorithm. Do check that the end result is visually correct.

  | V3      | value                                                                                                              |
  |---------|--------------------------------------------------------------------------------------------------------------------|
  | xxsCols | `mobileCols * 2`                                                                                                   |
  | mdCols  | if `tabletCols` is set, `tabletCols`                                                                               |
  | lgCols  | if `tabletCols` is set, `tabletCols / 2 * 3`; <br/>if both `tabletCols` and `desktopCols` are not set, `mobileCols * 3` |
  | xlCols  | `desktopCols`                                                                                                      |
  
**Codemod**

A codemod is available to migrate to the equivalent V3 import and new column props. However, you'll need to manually update the column count.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-layout
```

## Markup

- The `baseTextSize` prop has been updated to match the new font sizes.

  ```diff
  - type TextSizeType = "D1" | "D2" | "D3" | "D4" | "DBody" | "H1" | "H2" | "H3" | "H4" | "H5" | "H6" | "Body" | "BodySmall" | "XSmall";
  + type TypographySizeType = "heading-xxl" | "heading-xl" | "heading-lg" | "heading-md" | "heading-sm" | "heading-xs" | "body-baseline" | "body-md" | "body-sm" | "body-xs";
  ```

## Masthead

_Available in v3.0.0-alpha.16_

- The masthead is now pinned to SGDS v3. If your site has previously whitelisted the script url in the Content Security Policy headers, update it:
  
  ```diff
  -https://cdn.jsdelivr.net/npm/@govtechsg/sgds-web-component/Masthead/index.js
  +https://cdn.jsdelivr.net/npm/@govtechsg/sgds-web-component@3/components/Masthead/index.umd.js
  ```

## MediaQuery

- This token is now a function instead of a static string to support themed breakpoints. If you are using this in a styled component, make sure it is wrapped in the top-level `styled` or `css`

**V2 usage**

```
import { MediaQuery } from "@lifesg/react-design-system/media";

const ExampleComponent = styled.div`
  background-color: red;

  ${MediaQuery.MinWidth.tablet} {
    background-color: yellow;
  }

  ${MediaQuery.MaxWidth.tablet} {
    background-color: purple;
  }

  ${props => props.$success && `
    ${MediaQuery.MaxWidth.tablet} {
      background-color: green;
    }
  }
  `
`;
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-breakpoint-introduction--docs)

```
import { MediaQuery } from "@lifesg/react-design-system/theme";

const ExampleComponent = styled.div`
  background-color: red;

  ${MediaQuery.MinWidth.lg} {
    background-color: yellow;
  }

  ${MediaQuery.MaxWidth.lg} {
    background-color: purple;
  }

  ${props => props.$success && css`
    ${MediaQuery.MaxWidth.tablet} {
      background-color: green;
    }
  }
`;
```

Generally, you can map `MediaQuery` usage as such:

| V2                 | V3              |
| ------------------ | --------------- |
| MaxWidth.mobileS   | MaxWidth["xxs"] |
| MaxWidth.mobileM   | MaxWidth["xs"]  |
| MaxWidth.mobileL   | MaxWidth["sm"]  |
| MaxWidth.tablet    | MaxWidth["lg"]  |
| MaxWidth.desktopM  | MaxWidth["xl"]  |
| MaxWidth.desktopL  | -               |
| MaxWidth.desktop4k | -               |
| MinWidth.mobileS   | MinWidth["xs"]  |
| MinWidth.mobileM   | MinWidth["sm"]  |
| MinWidth.mobileL   | MinWidth["md"]  |
| MinWidth.tablet    | MinWidth["xl"]  |
| MinWidth.desktopM  | MinWidth["xxl"] |
| MinWidth.desktopL  | MinWidth["xxl"] |
| MinWidth.desktop4k | MinWidth["xxl"] |

**Codemod**

A codemod is available to migrate to the equivalent V3 token.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-media-query
```

## MediaWidths

This module is deprecated and replaced by `Breakpoint`.

**V2 usage**

```
import { MediaWidths } from "@lifesg/react-design-system/media";

useMediaQuery({ maxWidth: MediaWidths.mobileL });
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-breakpoint-introduction--docs)

The viewport widths are now split into min/max values. Pick the correct one based on your desktop-first or mobile-first approach.

```
import { Breakpoint } from "@lifesg/react-design-system/theme";
import { useTheme } from "styled-components";

const theme = useTheme();
useMediaQuery({ minWidth: Breakpoint["sm-min"]({ theme }) }); // mobile-first
useMediaQuery({ maxWidth: Breakpoint["sm-max"]({ theme }) }); // desktop-first
```

Generally, you can map the breakpoints as such:

| V2        | V3     |
| --------- | ------ |
| mobileS   | xxs    |
| mobileM   | xs     |
| mobileL   | sm     |
| tablet    | md-lg  |
| desktopM  | xl-xxl |
| desktopL  | xl-xxl |
| desktop4k | xl-xxl |

## Navbar

- `NavItemLinkProps` now inherits `TypographyLinkProps`.

_Available in v3.0.0-alpha.16_

- The masthead is now pinned to SGDS v3. If your site has previously whitelisted the script url in the Content Security Policy headers (for example, in your next.config.js), update it:
  
  ```diff
  -https://cdn.jsdelivr.net/npm/@govtechsg/sgds-web-component/Masthead/index.js
  +https://cdn.jsdelivr.net/npm/@govtechsg/sgds-web-component@3/components/Masthead/index.umd.js
  ```

## NotificationBanner

- The `NotificationContentAttributes.otherAttributes` prop now inherits `TypographyLinkProps` and `TypographyProps`.
- `ContentLinkAttributes` now inherits `TypographyLinkProps`.
- `ContentTextAttributes` now inherits `TypographyProps`.

## Text

This module is deprecated and replaced by `Typography`.

**V2 usage**

```
import { Text } from "@lifesg/react-design-system/text";

<Text.H1>Hello world</Text.H1>
<Text.Body>Hello world</Text.Body>
<Text.Hyperlink.Default>Hello world</Text.Hyperlink.Default>
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/core-typography--docs)

```
import { Typography } from "@lifesg/react-design-system/typography";

<Typography.HeadingXXL weight="bold">Hello world</Typography.HeadingXXL>
<Typography.BodyBL>Hello world</Typography.BodyBL>
<Typography.LinkBL>Hello world</Text.LinkBL>
```

- Headings are no longer bolded by default. The `weight` prop must be explicitly set.
- Links are underlined by default. This can be removed by setting `underlineStyle="none"`.
- Numeric values are no longer supported for the `weight` prop. Only `regular`, `semibold`, `bold` and `light` are accepted.
  | V2  | V3       |
  | --- | -------- |
  | 300 | light    |
  | 400 | regular  |
  | 600 | semibold |
  | 700 | bold     |
  | 900 | bold     |
- As a general rule of thumb, V2 can be mapped to V3 as follows:

  | V2        | V3         | `weight` |
  | --------- | ---------- | -------- |
  | D1        | HeadingXXL | bold     |
  | D2        | HeadingXL  | bold     |
  | D3        | HeadingMD  | bold     |
  | D4        | HeadingSM  | bold     |
  | DBody     | HeadingSM  | light    |
  | H1        | HeadingLG  | bold     |
  | H2        | HeadingMD  | bold     |
  | H3        | HeadingSM  | bold     |
  | H4        | HeadingXS  | bold     |
  | H5        | BodyMD     | bold     |
  | H6        | BodySM     | bold     |
  | Body      | BodyBL     | regular  |
  | BodySmall | BodyMD     | regular  |
  | XSmall    | BodyXS     | regular  |

**Codemod**

A codemod is available to migrate to the equivalent V3 component. However, you still need to set the correct font weight.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-text
```

## TextList

- The `size` prop has been updated to match the new font sizes.

```diff
- type TextSizeType = "D1" | "D2" | "D3" | "D4" | "DBody" | "H1" | "H2" | "H3" | "H4" | "H5" | "H6" | "Body" | "BodySmall" | "XSmall";
+ type TypographySizeType = "heading-xxl" | "heading-xl" | "heading-lg" | "heading-md" | "heading-sm" | "heading-xs" | "body-baseline" | "body-md" | "body-sm" | "body-xs";
```

**Codemod**

A codemod is available to migrate to the equivalent V3 component.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-text-list
```

## TextStyleHelper

This helper is deprecated.

**V2 usage**

```
import { TextStyleHelper } from "@lifesg/react-design-system/text";

export const ExampleComponent = styled.div`
  ${TextStyleHelper.getTextStyle("Body", "semibold")}
`
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-font-introduction--docs)

You can use the font tokens directly to specify text styling (font family, size, weight, line-height and letter-spacing).

```
import { Font } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
  ${Font["body-baseline-semibold"]}
`
```

If you were using `TextStyleHelper.getDisplayStyle()`:
- Replace `inline`/`paragraph` props with `display: block` or `display: inline`
- Replace `maxLines` with line clamp css
    ```
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 1;
    line-clamp: 1;
    overflow: hidden;
   ```

**Codemod**

_Available in v3.0.0-alpha.6_

A codemod is available to migrate `TextStyleHelper.getTextStyle()` to the equivalent V3 Font token. You'll need to manually update remaining references to `TextStyleHelper`.

```console
$ npx lifesg-react-design-system
Select codemods to run:
❯◉ migrate-text
```

## Theme

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-themes-introduction--docs)

- `BaseTheme` has been renamed to `LifeSGTheme`

  ```diff
  - import { BaseTheme } from "@lifesg/react-design-system/theme";
  + import { LifeSGTheme } from "@lifesg/react-design-system/theme";
  import { ThemeProvider } from "styled-components";

  - <ThemeProvider theme={BaseTheme}>{children}</ThemeProvider>
  + <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
  ```

- If you use a customised theme, it has to be updated to match [`ThemeSpec`](https://github.com/LifeSG/react-design-system/blob/master/src/theme/types.ts#L71)

## Transition

This module is deprecated and replaced with the new Motion tokens to control the duration and easing separately.

**V2 usage**

```tsx
import { Transition } from "@lifesg/react-design-system/transition";

export const ExampleComponent = styled.div`
  transition: ${Transition.Base};
`
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-motion-introduction--docs)

```tsx
import { Motion } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
  transition: all ${Motion["duration-250"]} ${Motion["ease-default"]};
`
```