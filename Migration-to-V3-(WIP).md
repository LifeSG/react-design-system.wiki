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
- Typography Component
- Layout Component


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

### Typography Component

- The new and updated Typography component follows a similar usage as the previous deprecated Text component with change in Naming convention, styling and theming capabilities. It uses specifications and styling from Font allowing override and more flexibility for consumers during its usage.
- Typography component has 3 different types of styling Header, Body and Link each with capabilities of props for further styling to cater to consumers needs.
- Consumers now access Header in such a manner eg: ( <Typography.HeaderXXl> Hello </Typography.HeaderXXL> ) allowing consumers to choose the styling they prefer to wrap their content within the component with each subcomponent having its own sizing styles such as line height etc from the Font specification.
- This applies for Body and Link as well and for Header, Body and Link they have access to these props for furthur styling which are weight and inline/paragraph where weight is used to determine the font weight of the content in the component and inline/paragraph to determine their display styling. 
- Link has an addition prop, External which would allow the Consumer to render an external icon at the end of the content wrapped in the component.
- Consumers can access this component in this manner by importing Typography from the react-design-system library and use the component in such manner:
- <Typography.HeaderXXl weight="bold" inline> Header </Typography.HeaderXXL>
- <Typography.BodyMD weight={700} paragraph> Body </Typography.BodyMD>
- <Typography.LinkSM external > Link </Typography.LinkSM>

### Layout Component

- The new and updated Layout component follows a similar usage as the previous deprecated Layout component with changes to the usage of the new Breakpoint and MediaQuery tokens as well as having theming capabilities now.
- Container, Section and Content components in the layout component now use the new MediaQuery breakpoint values and its implementation. The props and styling used are still similar to before with the layout type being flex, flex-column and grid.
- Col-Div component now uses the new MediaQuery theming specification for column and breakpoint values and in addition also includes the margin and gutter values which are now derived from the specifications of the intended theme. To use it it has to be wrapped in the Content component of type Grid.
- Col-Div component can take in props in such manner defining the column type which would determine the size of the intended content in the DOM such as eg: ( xlCols = {4} ) where the number entered would be the span of the content within the component. Col-Div also takes in props that define the start and the span in the form of a array which determines the starting point of the content in the grid and the span of the content.
- Consumers can access this component in this manner by importing Layout from the react-design-system library and use the component in such manner:

- <Content type="flex-column"> <h1>Header Test</h1> </Content>
- <Content type="grid"> <ColDiv xxlCols={3} > Mobile: Span 3 columns </ColDiv> </Content>
- <Content type="grid"> <ColDiv xxlCols={[1, 5]} > Mobile: Takes up span 4 columns starting from 1 </ColDiv> </Content>