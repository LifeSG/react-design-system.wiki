## What's new in V3?

In V3, we have a new design token system, improved font handling, expanded theming capabilities, and more! Core components based on the old design tokens have been deprecated and will be removed in a future version.

## Migrating from V2

If your project uses V2, follow these steps to install V3.

### 1. Upgrade to the V3 Design System

```
npm i @lifesg/react-design-system@latest
```

### 2. Add the V3 css stylesheet

```diff
- https://assets.life.gov.sg/react-design-system/v2/css/main.css
+ https://assets.life.gov.sg/react-design-system/v3/css/main.css
```

### 3. Load the corresponding font stylesheet

If using default LifeSG theme, or Open Sans font

```diff
+ https://assets.life.gov.sg/react-design-system/v3/css/open-sans.css
```

If using default BookingSG theme, or Jakarta Sans font
```diff
+ https://assets.life.gov.sg/react-design-system/v3/css/plus-jakarta-sans.css
```

### 4. Run codemod to migrate imports

```
npx lifesg-react-design-system
```

Press \<space\> to select `deprecate-v2-tokens` and press \<enter\> to proceed. Follow the remaining prompts on the command line.

### 5. Use the new theme object

```diff
- import { V2_BaseTheme } from "@lifesg/react-design-system/v2_theme";
+ import { LifeSGTheme } from "@lifesg/react-design-system/theme";
import { ThemeProvider } from "styled-components";

- <ThemeProvider theme={V2_BaseTheme}>{children}</ThemeProvider>
+ <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
```

### 6. Declare theme types (recommended)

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

## List of V3 changes

- New design tokens
- Migrating theme
- Deprecated modules
- Color deprecated
- Text deprecated
- TextStyleHelper deprecated
- MediaQuery deprecated
- MediaWidths deprecated

## New design tokens

[More info](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-introduction--docs)

The design system offers the following types of tokens:

- Colour
- Typography
- Breakpoint
- Spacing
- Motion
- Border
- Border radius

## Migrating themes

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/foundations-themes-introduction--docs)

`BaseTheme` has been renamed to `LifeSGTheme`

```diff
- import { BaseTheme } from "@lifesg/react-design-system/theme";
+ import { LifeSGTheme } from "@lifesg/react-design-system/theme";
import { ThemeProvider } from "styled-components";

- <ThemeProvider theme={BaseTheme}>{children}</ThemeProvider>
+ <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
```

If you use a customised theme, it has to be updated to match `ThemeSpec`

### Change to `ResourceScheme`

`base` has been renamed to `lifesg`.

**V2 usage**

```
<ErrorDisplay illustrationScheme="base" />
<TimeTable illustrationScheme="base" />
```

**V3 usage**

```
<ErrorDisplay illustrationScheme="lifesg" />
<TimeTable illustrationScheme="lifesg" />
```

## Deprecated modules

- Color → V2_Color
- DesignToken → V2_DesignToken
- Layout → V2_Layout
- MediaQuery → V2_MediaQuery
- MediaWidths → V2_MediaWidths
- Text → V2_Text
- TextList → V2_TextList

## `Color` deprecated

**V2 usage**

```
import { Color } from "@lifesg/react-design-system/color";

export const ExampleComponent = styled.div`
  color: ${Color.Neutral[3]};
  :hover {
    color: ${Color.Neutral[2]};
  }

  border: 1px solid ${Color.Neutral[5]};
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

  border: ${Border["width-010"]} ${Border["solid"]} ${Colour["border"]};
`
```

**Codemod**

Run the codemod helper and select `migrate-colour`

```
npx lifesg-react-design-system
```

## `Text` deprecated

**V2 usage**

```
import { Text } from "@lifesg/react-design-system/text";

<Text.H1 weight="semibold">Hello world</Text.H1>
<Text.Body>Hello world</Text.Body>
<Text.Hyperlink.Default>Hello world</Text.Hyperlink.Default>
```

**V3 usage**

[Documentation](https://designsystem.life.gov.sg/react/v3/index.html?path=/docs/v2-text-introduction--docs)

```
import { Typography } from "@lifesg/react-design-system/theme";

<Typography.HeaderXXL weight="semibold">Hello world</Typography.HeaderXXL>
<Typography.BodyBL>Hello world</Typography.BodyBL>
<Typography.LinkBL>Hello world</Text.LinkBL>
```

As a general rule of thumb, V2 can be mapped to V3 as follows:
| V2         | V3                   | `weight` |
|------------|----------------------|----------|
| Text.D1    | Typography.HeaderXXL | bold     |
| Text.D2    | Typography.HeaderXL  | bold     |
| Text.D3    | Typography.HeaderMD  | bold     |
| Text.D4    | Typography.HeaderSM  | bold     |
| Text.DBody | Typography.HeaderSM  | light    |
| Text.H1    | Typography.HeaderLG  | bold     |
| Text.H2    | Typography.HeaderMD  | bold     |
| Text.H3    | Typography.HeaderSM  | bold     |
| Text.H4    | Typography.HeaderXS  | bold     |
| Text.H5    | Typography.BodyMD    | bold     |
| Text.H6    | Typography.BodySM    | bold     |

**Codemod**

Run the codemod command and select `migrate-text`

```
npx lifesg-react-design-system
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

**Codemod**

Run the codemod command and select `migrate-text`

## Variable fonts and `!important`

To optimise font loading performance, we've switched to new assets that support variable weights and come in smaller character sets. It is now also easier to inherit font styles when using the typography components.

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

## `MediaQuery` deprecated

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

Run the codemod helper and select `migrate-media-query`

```
npx lifesg-react-design-system
```

### `MediaWidths` deprecated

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

## Migrating Layout

**V2 usage**

**V3 usage**

## Migrating Layout.ColDiv

**V2 usage**

**V3 usage**

