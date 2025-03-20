# What's new in V3?

In V3, we have a new design token system, improved font handling, expanded theming capabilities, and more! Core components based on the old design tokens from V3 have been deprecated and will be removed in a future version.

[More info on the V3 design tokens](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-introduction--docs)

# Migrating from V2

If your project uses V2, follow these steps to install V3.

**1. Upgrade to the V3 Design System**

```
npm i @lifesg/react-design-system@latest
```

**2. Add the V3 css stylesheet**

```diff
- https://assets.life.gov.sg/react-design-system/v2/css/main.css
+ https://assets.life.gov.sg/react-design-system/v3/css/main.css
```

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

```
npx lifesg-react-design-system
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

# Summary of changes

* [Theme changes](#theme-changes)
* [`ErrorDisplay` `illustrationScheme`](#errordisplay-illustrationscheme)
* [Deprecated V2 modules](#deprecated-v2-modules)
* [`Color` overhauled](#color-overhauled)
* [`Text` overhauled](#text-and-textlist-overhauled)
* [`TextList` font size](#textlist-font-size)
* [`Markup` font size](#markup-font-size)
* [`TextStyleHelper` deprecated](#textstylehelper-deprecated)
* [Variable fonts and `!important`](#variable-fonts-and-important)
* [`MediaQuery` overhauled](#mediaquery-overhauled)
* [`MediaWidths` overhauled](#mediawidths-overhauled)
* [`Layout` breakpoints updated](#layout-breakpoints-updated)
* [Grid columns updated](#grid-columns-updated)
* [`Layout.ColDiv` columns updated](#layoutcoldiv-columns-updated)

# Changes

## Theme changes

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-themes-introduction--docs)

### `BaseTheme` has been renamed to `LifeSGTheme`

```diff
- import { BaseTheme } from "@lifesg/react-design-system/theme";
+ import { LifeSGTheme } from "@lifesg/react-design-system/theme";
import { ThemeProvider } from "styled-components";

- <ThemeProvider theme={BaseTheme}>{children}</ThemeProvider>
+ <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
```

### New theme definition

If you use a customised theme, it has to be updated to match [`ThemeSpec`](https://github.com/LifeSG/react-design-system/blob/pre-release/v3/src/theme/types.ts#L75)

## ErrorDisplay `illustrationScheme`

`base` has been renamed to `lifesg`.

**V2 usage**

```
<ErrorDisplay illustrationScheme="base" />
```

**V3 usage**

```
<ErrorDisplay illustrationScheme="lifesg" />
```

## Deprecated V2 modules

- Color → V2_Color
- DesignToken → V2_DesignToken
- Layout → V2_Layout
- MediaQuery → V2_MediaQuery
- MediaWidths → V2_MediaWidths
- Text → V2_Text
- TextList → V2_TextList

## `Color` overhauled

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
import { Border, Colour } from "@lifesg/react-design-system/theme";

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

Run the codemod helper and select `migrate-colour`:

```
npx lifesg-react-design-system
```

## `Text` overhauled

**V2 usage**

```
import { Text } from "@lifesg/react-design-system/text";

<Text.H1>Hello world</Text.H1>
<Text.Body>Hello world</Text.Body>
<Text.Hyperlink.Default>Hello world</Text.Hyperlink.Default>
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/core-typography--docs)

Headings are no longer bolded by default. The `weight` prop must be explicitly set.

```
import { Typography } from "@lifesg/react-design-system/theme";

<Typography.HeadingXXL weight="bold">Hello world</Typography.HeadingXXL>
<Typography.BodyBL>Hello world</Typography.BodyBL>
<Typography.LinkBL>Hello world</Text.LinkBL>
```

As a general rule of thumb, V2 can be mapped to V3 as follows:
| V2        | V3        | `weight` |
| --------- | --------- | -------- |
| D1        | HeadingXXL | bold     |
| D2        | HeadingXL  | bold     |
| D3        | HeadingMD  | bold     |
| D4        | HeadingSM  | bold     |
| DBody     | HeadingSM  | light    |
| H1        | HeadingLG  | bold     |
| H2        | HeadingMD  | bold     |
| H3        | HeadingSM  | bold     |
| H4        | HeadingXS  | bold     |
| H5        | BodyMD    | bold     |
| H6        | BodySM    | bold     |
| Body      | BodyBL    | regular  |
| BodySmall | BodyMD    | regular  |
| XSmall    | BodyXS    | regular  |

**Codemod**

A codemod is available to migrate to the equivalent V3 component. However, you still need to set the correct font weight.

Run the codemod command and select `migrate-text`

```
npx lifesg-react-design-system
```

## `TextList` font size

The `size` prop has been updated to match the new font sizes.

```diff
- type TextSizeType = "D1" | "D2" | "D3" | "D4" | "DBody" | "H1" | "H2" | "H3" | "H4" | "H5" | "H6" | "Body" | "BodySmall" | "XSmall";
+ type TypographySizeType = "header-xxl" | "header-xl" | "header-lg" | "header-md" | "header-sm" | "header-xs" | "body-baseline" | "body-md" | "body-sm" | "body-xs";
```

## `Markup` font size

The `baseTextSize` prop has been updated to match the new font sizes.

```diff
- type TextSizeType = "D1" | "D2" | "D3" | "D4" | "DBody" | "H1" | "H2" | "H3" | "H4" | "H5" | "H6" | "Body" | "BodySmall" | "XSmall";
+ type TypographySizeType = "header-xxl" | "header-xl" | "header-lg" | "header-md" | "header-sm" | "header-xs" | "body-baseline" | "body-md" | "body-sm" | "body-xs";
```

## `TextStyleHelper` deprecated

**V2 usage**

```
import { TextStyleHelper } from "@lifesg/react-design-system/text";

export const ExampleComponent = styled.div`
  ${TextStyleHelper.getTextStyle("Body", "semibold")}
`
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-typography-introduction--docs)

You can use the font tokens directly to specify text styling (font family, size, weight, line-height and letter-spacing).

```
import { Font } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
  ${Font["body-baseline-semibold"]}
`
```

## Variable fonts and `!important`

To optimise font loading performance, we've switched to new assets that support variable weights. It is now also easier to inherit font styles when using the typography components.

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

## `MediaQuery` overhauled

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
`;
```

Generally, you can map `MediaQuery` usage as such:

| V2         | V3 max   | V3 min   |
|------------|----------|----------|
| mobileS    | xxs      | xs       |
| mobileM    | xs       | sm       |
| mobileL    | sm       | md       |
| tablet     | lg       | xl       |
| desktopM   | xl       | xxl      |
| desktopL   | xl       | xxl      |
| desktop4k  | xl       | xxl      |

**Codemod**

A codemod is available to migrate to the equivalent V3 token.

Run the codemod helper and select `migrate-media-query`

```
npx lifesg-react-design-system
```

## `MediaWidths` overhauled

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
useMediaQuery({ minWidth: Breakpoint["lg-min"]({ theme }) }); // mobile-first
useMediaQuery({ maxWidth: Breakpoint["md-max"]({ theme }) }); // desktop-first
```

## `Layout` breakpoints updated

The `V2_Layout` components still reference the old breakpoints. When you are ready to switch to V3, simply update the imports.

```diff
- import { V2_Layout } from "@lifesg/react-design-system/v2_layout";
- <V2_Layout.Content />

+ import { Layout } from "@lifesg/react-design-system/layout";
+ <Layout.Content />
```

**Codemod**

Run the codemod helper and select `migrate-layout`

```
npx lifesg-react-design-system
```

## Grid columns updated

The default grid column number has changed.

| V2      | V2 columns | V3     | V3 columns |
| ------- | ---------- | ------ | ---------- |
| mobile  | 4          | xxs-sm | 8          |
| tablet  | 8          | md-lg  | 8          |
| desktop | 12         | xl-xxl | 12         |

## `Layout.ColDiv` columns updated

**V2 usage**

```
import { Layout } from "@lifesg/react-design-system/layout";

<Layout.ColDiv
    mobileCols={[1, 5]}
    tabletCols={[6, 9]}
    desktopCols={[7, 12]}
>
  Lorem ipsum
</Layout.ColDiv>
```

**V3 usage**

```
import { Layout } from "@lifesg/react-design-system/layout";

<Layout.ColDiv
    smCols={[1, 5]}
    lgCols={[6, 9]}
    xlCols={[7, 12]}
>
  Lorem ipsum
</Layout.ColDiv>
```

**Codemod**

Run the codemod helper and select `migrate-layout`

```
npx lifesg-react-design-system
```