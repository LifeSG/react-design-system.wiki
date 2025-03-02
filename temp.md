## Migrating from V2


### 1. Upgrade to the V3 Design System

```
npm i @lifesg/react-design-system@latest
```

### 2. Add the V3 css stylesheet

```diff
+ https://assets.life.gov.sg/react-design-system/v3/css/main.css
```

Depending on the theme that your product uses, load the corresponding font stylesheet

```
// if using default LifeSG theme, or Open Sans font
https://assets.life.gov.sg/react-design-system/v3/css/open-sans.css

// if using default BookingSG theme, or Jakarta Sans font
https://assets.life.gov.sg/react-design-system/v3/css/plus-jakarta-sans.css
```

### 3. Run codemod to migrate imports

```
npx lifesg-react-design-system
```

Press \<space\> to select `deprecate-v2-tokens` and press \<enter\> to proceed. Follow the remaining prompts on the command line.

### 4. Use the new theme object

```diff
- import { V2_BaseTheme } from "@lifesg/react-design-system/v2_theme";
+ import { LifeSGTheme } from "@lifesg/react-design-system/theme";
import { ThemeProvider } from "styled-components";

- <ThemeProvider theme={V2_BaseTheme}>{children}</ThemeProvider>
+ <ThemeProvider theme={LifeSGTheme}>{children}</ThemeProvider>
```

### 5. Declare theme types (recommended)

If you access the theme object via the `useTheme` hook in a Typescript project, you can type it by adding a custom declaration file. Read more at the [Styled Components api docs](https://styled-components.com/docs/api#create-a-declarations-file).

```
// styled.d.ts
import "styled-components";

import { ThemeSpec } from "@lifesg/react-design-system/theme/types";

declare module "styled-components" {
    export interface DefaultTheme extends ThemeSpec {}
}
```


## Outline

- New design tokens
- Migrating theme
- Deprecated modules
- Color deprecated
- Text deprecated
- TextStyleHelper deprecated
- MediaQuery deprecated
- MediaWidths deprecated

## New design tokens

https://dev.designsystem.lifesg.io/react/index.html?path=/docs/foundations-introduction--docs

(info on new design tokens, link to storybook)

## Migrating themes

BaseTheme => LifeSGTheme
https://dev.designsystem.lifesg.io/react/index.html?path=/docs/foundations-themes-introduction--docs

(info on new scheme keys)

(info on new overrides)

**Typescript support for custom columns**

```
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

## Deprecated modules
- Color
- DesignToken
- Layout
- MediaQuery
- Text

```
<codemod command>
```

## Color deprecated

**V2 usage**

**V3 usage**

https://dev.designsystem.lifesg.io/react/index.html?path=/docs/foundations-colours-introduction--docs

**Automated migration**

```
<codemod command>
```

## Text deprecated

**V2 usage**

**V3 usage**

**Automated migration**

```
<codemod command>
```

## TextStyleHelper deprecated

**V2 usage**

**V3 usage**

https://dev.designsystem.lifesg.io/react/index.html?path=/docs/foundations-typography-introduction--docs

**Automated migration**

## MediaQuery deprecated

**V2 usage**

**V3 usage**

**Automated migration**

```
<codemod command>
```

## Removed `!important` from font styles

(more info to be added)

## Migrating Layout

**V2 usage**

**V3 usage**

## Migrating Layout.ColDiv

**V2 usage**

**V3 usage**

