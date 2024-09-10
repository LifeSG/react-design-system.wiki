## Summary of changes

* [Migrate deprecated imports](#migrate-deprecated-imports)
* [`Text` has been deprecated](#text-has-been-deprecated)
* [`TextStyleHelper` has been deprecated](#textstylehelper-has-been-deprecated)

## Changes

### Migrate deprecated imports

The old design tokens have been deprecated and renamed to make way for the new tokens. They will be removed in a future version. However, you may continue to use them in V3 until your project is ready to switch over.

Affected components:
- Color
- DesignToken
- Layout
- MediaQuery
- Text

```
<codemod command>
```

## New Design Tokens and Components

The Design Tokens and Design Components stated below follow a different type of implementation as compared to V2. These tokens follow theming with themes such as LifeSg, BookingSg and etc where the specifications for each design token might differ for the respective themes. Consumers are also given the ability to override the default values provided in these specifications with their own custom styling whenever they prefer.

Affected Design-Tokens:
- Color
- Font and Typography
- Breakpoint

Affected Design-Components:
- Typography Component
- Layout Component


## Usage of New Design Tokens

- Usage: Consumers can access these tokens by importing them from @lifesg/react-design-system/theme.

### Colour Token

- Types of Tokens: The system includes two types of colour tokens: Primitive and Semantic
- Primitive Tokens: Serve as the base colours, for example, primary-10 maps to the hex colour #001731 in the LifeSg theme.
- Semantic Tokens: Used for specific styling needs, leveraging Primitive tokens, such as text-hover which uses the primary-40 Primitive token

### `Color` has been deprecated

**V2 usage**
```
import { Color } from "@lifesg/react-design-system/color";

export const ExampleComponent = styled.div`
color: ${Color.Brand[1]};
box-shadow: 0px 0px 1px 1px ${Color.Neutral[5]};
`
```

**V3 usage**

Use the `Colour` token that has both Primitive (base colours) and Semantic (specified styling) with the equivalent specifications.
```
import { Colour } from "@lifesg/react-design-system/theme";

export const ExampleComponent = styled.div`
color: ${Color.Primitive["primary-50"]}; -- Primitive
box-shadow: 0px 0px 1px 1px ${Color.Primitive["neutral-40"]};
:hover{
	color: ${Colour["text-hover"]}; -- Semantic
}
`
```
**V3 Override usage**

Use to integrate custom colour by overriding theme specifications.
```
const overrideTheme: ThemeSpec = {
            colourScheme: "lifesg",
            fontScheme: "lifesg",
            overrides: {
                primitiveColour: {
                    "primary-10": "#fefefe",
                },
                semanticColour: {
                    "border-primary": "#fefefe",
                },
            },
        };

```
### Font and Typography Token

- Types of Tokens: Introduces two types of text tokens: Font and Typography Tokens.
- Font Tokens: Include base styling elements like font size and weight, with specifications such as header-size-xxl for size and weight-light for weight. These tokens cover header and body sizes, as well as font labels and weights
- Typography Tokens: Combine various Font token stylings into one, enabling built-in CSS styling like header-xxl-light for comprehensive typography management.

**V3 usage**

Use the `Font` token to retrieve individual styling such as font size, font weight and line height which all returns sizing in rem.
```
import { Font } from "@lifesg/react-design-system/theme";

const StyledFontSet = styled.div`
    font-size: ${Font["header-size-xs"]};
    font-weight: ${Font["weight-light"]};
    line-height: ${Font["header-lh-sm"]};
`;
```

Use the `Typography` token which applies the combination of the basic font styles: font family, size, weight, line-height and letter-spacing.
```
import { Typography } from "@lifesg/react-design-system/theme";

const Title = styled.div`
  ${Typography["header-xxl-semibold"]}
`
```
**V3 Override usage**

Use to integrate custom Font or Typography by overriding theme specifications.
```
const overrideTheme: ThemeSpec = {
            colourScheme: "lifesg",
            fontScheme: "lifesg",
            overrides: {
                typography: {
                    "header-xxl-bold": {
                        "font-size": "4rem",
                        "font-weight": "800",
                        "line-height": "4.5rem",
                        "letter-spacing": "-0.1rem",
                    },
                },
                font: {
                    "header-lh-md": "3.5rem",
                }
            },
        };

```

### Breakpoint and MediaQuery Token

- Token Updates: Breakpoint tokens now follow a new naming convention and include theming capabilities. They provide access to properties like column size, gutter, and margin.
- Breakpoint Specifications: Tokens are defined with keys like xxl, xl, xs, etc., and specify min and max values alongside attributes like column count, gutter size, and margin (e.g., sm-max, sm-min, xxs-column).
- MediaQuery Function: The MediaQuery helper function now supports theming and enables the direct use of Min and Max arguments to generate corresponding media query CSS properties.

**V3 usage**

Use the `Breakpoint` token to retrieve their respective breakpoint values based on Theme Specification.
```
import { Breakpoint } from "@lifesg/react-design-system/theme";

const StyledComponentTest = styled.div`
    background-color: red;

    @media (min-width: ${Breakpoint["xs-min"]}px) {
        background-color: blue;
    }

    @media (min-width: ${Breakpoint["xs-max"]}px) {
        background-color: green;
    }
`;
```

Use the `MediaQuery` token which can be directly used by incorporating Max and Min width within its usage.
```
import { MediaQuery } from "@lifesg/react-design-system/theme";

const StyledComponentTest = styled.div`
    background-color: red;

    ${MediaQuery.MinWidth.xs} {
        background-color: yellow;
    }

    ${MediaQuery.MaxWidth.xs} {
        background-color: purple;
    }
`;
```

MediaQuery usage from V2 to V3 can be followed as such for reference:

| V2         | V3 Max   | V3 Min   |
|------------|----------|----------|
| mobileS    | xxs      | xs       |
| mobileM    | xs       | sm       |
| mobileL    | sm       | md       |
| tablet     | lg       | xl       |
| desktopM   | xl       | xxl      |
| desktopL   | xl       | xxl      |
| desktop4k  | xl       | xxl      |

**V3 Override usage**

Use to integrate custom Breakpoint by overriding theme specifications.
```
const overrideTheme: ThemeSpec = {
            colourScheme: "lifesg",
            fontScheme: "lifesg",
            breakpointScheme: "lifesg",
            overrides: {
                breakpoint: {
                    "lg-min" : 900
                }
            },
        };

```

## Usage of New Design Components

### Typography Component

- Updated Features: The new Typography component updates the deprecated Text component with a new naming convention, enhanced styling, and expanded theming capabilities. It allows greater flexibility with the ability to override styles.
- Styles & Types: The component offers three styling types: Header, Body, and Link, each tailored to different content needs and incorporating Font specifications such as line-height, font-size, letter-spacing.

### `Text` has been deprecated

**V2 usage**
```
import { Text } from "@lifesg/react-design-system/text";

<Text.H1 weight="semibold">
  Hello world
</Text.H1>

<Text.Body weight="semibold">
  Hello world
</Text.Body>
```

**V3 usage**

Use the `Typography` component with the equivalent font size and weight.
```
import { Typography } from "@lifesg/react-design-system/typography";

<Typography.HeaderXXL weight="semibold">
  Hello world
</Typography.HeaderXXL>

<Typography.Body weight="semibold">
  Hello world
</Typography.Body>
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

For accessibility, you should override the rendered HTML element by specifying the `as` prop. The actual element to use depends on your page structure. For more information on building accessible headers, refer to [this article](https://www.a11yproject.com/posts/how-to-accessible-heading-structure/).

```
import { Typography } from "@lifesg/react-design-system/typography";

<Typography.BodyMD weight="semibold" as="h5">
  Hello world
</Typography.BodyMD>
```

### `TextStyleHelper` has been deprecated

**V2 usage**
```
import { TextStyleHelper } from "@lifesg/react-design-system/text";

const Title = styled.div`
  ${TextStyleHelper.getTextStyle("H1", "semibold")}
`
```

**V3 usage**

Use the `Typography` token which applies the basic font styles: font family, size, weight, line-height and letter-spacing.
```
import { Typography } from "@lifesg/react-design-system/theme";

const Title = styled.div`
  ${Typography["header-xxl-semibold"]}
`
```

### Removed `!important` from font styles

(more info to be added)

### Layout Component

- Updated Features: The revised Layout component replaces the deprecated version, integrating new Breakpoint and MediaQuery tokens along with enhanced theming capabilities.
- Component Integration:
  -- Container, Section, and Content: 
   ---Utilize updated MediaQuery breakpoint values for layouts such as flex, flex-column, and grid.
   ---Col-Div: Adopts the new MediaQuery theming for column and breakpoint values, adding margin and gutter specifications from the intended theme. It must be used within the Content component set to a grid type.
- Props to specify the span will be updated with the new Breakpoint token use.

New props usage mapping for reference:

| V2 Prop      | V3 Prop |
|---------------|----------|
| desktopCols   | xlCols   |
| tabletCols    | lgCols   |
| mobileCols    | smCols   |


### V2 `Layout` has been deprecated

**V2 usage**
```
import { Layout } from "@lifesg/react-design-system/layout";

<Layout.ColDiv
    mobileCols={[1, 5]}
    tabletCols={[6, 9]}
    desktopCols={[7, 12]}
    style={{
        background: "#FDDDD7",
        textAlign: "center",
        padding: "0.5rem 0",
    }}
>
    One
</Layout.ColDiv>

```

**V3 usage**

Use the V3 `Layout` component with its updated and equivalent new specifications.
```
<Layout.ColDiv
    smCols={[1, 5]}
    lgCols={[6, 9]}
    xlCols={[7, 12]}
    style={{
        background: "#FDDDD7",
        textAlign: "center",
        padding: "0.5rem 0",
    }}
>
    <Typography.BodySmall>One</Typography.BodySmall>
</Layout.ColDiv>
```
**Custom column specification**

In version 3, consumers can customize column spans across various breakpoints in their applications by utilizing Declaration Merging. This feature enhances flexibility while ensuring robust typing security.

In their `styled.d.ts` file they can declare it as such:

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