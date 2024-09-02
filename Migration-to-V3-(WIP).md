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
- Font
- Breakpoint

Affected Design-Components:
- Typography and Font
- Typography Component


## Usage of New Design Tokens

### Colour Token

- Now there are two types of Colour Tokens. Primitive and Semantic Tokens.
- Primitive Tokens are used for base colours such as (primary-10) which maps to a hex colour of #001731 for LifeSg.
- Semantic Tokens are then used for more specific use cases which in turn uses the Primitive tokens such as text-hover in semantic token maps to primary-40 in primitive token.
- Consumers can access these tokens in this manner by importing Colour from the react-design-system library and access Primitive and Semantic Colour tokens in such manner:
- Colour.Primitive["primary-10"] -- Primitive
- Colour["text-hover"] -- Semantic

