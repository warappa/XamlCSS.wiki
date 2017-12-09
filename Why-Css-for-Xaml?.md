TL;DR  
**[Getting Started](https://github.com/warappa/XamlCSS/wiki/Getting-started)**

--------

XamlCSS (S)Css vs Xaml-Styling
---

# Concise
Styling with (s)css gives a **more concise declaration of your styles**. XamlCSS even supports a **subset of SCSS** features like [selector nesting](https://github.com/warappa/XamlCSS/wiki/Nested-Css-Selectors), [css-variables](https://github.com/warappa/XamlCSS/wiki/Css-Variables) and [mixins](https://github.com/warappa/XamlCSS/wiki/Mixins). This enables you to make your declarations **even _more_ concise**.

# Freely Combine Styles
Other than vanilla Xaml-styles, css allows you to **feely combine styles** - _no_ `BasedOn` restriction.

# Semantic Meaning
**Semantic meanings** can be conveyed, i.e. is it `important`, a `warning`, a `header` or a `sub-header`?

# Based On View-Hierarchy
Css takes into account **where inside your view-hierarchy** your element gets added. No need to manually assigning a style.  
It also **detects that an element was added or removed**.  
In combination with semantic selectors you can i.e. style a button differently just because it is in a `warning` dialog. And if you want to create a `dark`, a `light` and a `custom` **theme**, just **switch the css-class-name** on your root view-element and all elements **update themselves automatically**.


| Feature | Html/Css | Xaml |
|:--------|:-----|:-----|
| **Directly** setting values | `<button style="color: red"></button>` or `#button-id { color: red; }` | `<Button Foreground="Red">OK</Button>` |
| Apply styles to **types** of controls | `button { color: red; }` | `<Style TargetType="{x:Type Button}"> <Setter Property="Foreground" Value="Red" /> </Style>` |
| **Base styles on one another** | - (less or sass required) | `<Style BasedOn="{StaticResource baseStyle}">...</Style>` |
| Apply style to one **specific control** | `#button-a { color: red; }` applied `<button id="button-a">..</button>` | `<Style x:Key="styleForButtonA">...</Style>` applied `<Button Style="{StaticResource styleForButtonA}">...</Button>` |
| Apply styles to **categories** ("classes") of controls | `.warning { color: orange; }` applied by `<button class="warning">...</button>` | - |
| Apply styles to **categories of specific control-types** | `button.warning { color: orange; }` | - |
| Consider **nesting** of controls | `.message-box .footer button.warning { color: orange; }` | - |
| **Combine styles** from many categories | `<button class="warning primary flat">...</button>` | - (create style for each used combination) |

Css is far more **lightweight**, **concise** and **versatile** than existing Xaml-styling.
This project aims to bring these features of Css to Xaml!

*) Personal view

**[Getting Started](https://github.com/warappa/XamlCSS/wiki/Getting-started)**