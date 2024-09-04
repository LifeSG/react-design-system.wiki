## Summary of changes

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
- Layout Component
- Typography Component


## Usage of New Design Tokens

### Colour Token

- Now there are two types of Colour Tokens. Primitive and Semantic Tokens.
- Primitive Tokens are used for base colours such as (primary-10) which maps to a hex colour of #001731 for LifeSg.
- Semantic Tokens are then used for more specific use cases which in turn uses the Primitive tokens such as text-hover in semantic token maps to primary-40 in primitive token.
- Consumers can access these tokens in this manner by importing Colour from the react-design-system/theme library and access Primitive and Semantic Colour tokens in such manner:
- Colour.Primitive["primary-10"] -- Primitive
- Colour["text-hover"] -- Semantic

### Font and Typography Token

- There are two types of Text Tokens, Font and Typography Tokens.
- Font Tokens consist of various base font styling such as Font size and Font weight in such manner eg: (header-size-xxl, weight-light) which then maps to its corresponding sizing and weight. Font Token consists of header sizing, body sizing, Font label and Font weight.
- Typography Tokens consist of a mix of Font tokens CSS stylings allowing consumers to use a mixture of them at once in such a manner eg: ( header-xxl-light) which would allow them to use it to have a built in CSS styling.
- Consumers can access these tokens in this manner by importing Font and Typography from the react-design-system/theme library and access the tokens in such manner:
- Font["header-size-xxl"], Font["weight-semibold"], Font["body-size-lg"] -- Font
- Typography["header-xxl-regular"], Typography["body-lg-light"] -- Typography

### Breakpoint and MediaQuery Token

- Breakpoint tokens now follow a newer naming convention and as well as have theming capabilities as well. Consumers now are able to access the column size, gutter and margin of the breakpoint tokens as well.
- Breakpoint tokens now use keys as such xxl, xl, xs etc and their breakpoints are separated into min and max values as well. So Breakpoint token now consists of such specifications eg: (sm-max, sm-min, xxs-column, xs-gutter, sm-margin) which are then mapped to their respective css styling values.
- MediaQuery helper function now incorporates the theming capability and also allows direct usage of the Min and Max arguments to return the respective min or max media query css property.
- Consumers can access these tokens in this manner by importing Breakpoint and Mediaquery from the react-design-system/theme library and access the tokens in such manner:
- Breakpoint["xxs-max"], Breakpoint["xl-column"] -- Breakpoint
- MediaQuery.MaxWidth.xxs, MediaQuery.MinWidth.xl -- MediaQuery

## Usage of New Design Components