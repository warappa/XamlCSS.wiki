TL;DR  
**[Getting Started](https://github.com/warappa/XamlCSS/wiki/Getting-started)**

--------

Html/Css vs Xaml-Styling
---
Styling Xaml-applications has always been difficult and verbose compared to styling html-pages with css.

| Feature | Html/Css | Xaml |
|:--------|:-----|:-----|
| Directly setting values | `<button style="color: red"></button>` or `#button-id { color: red; }` | `<Button Foreground="Red">OK</Button>` |
| Apply styles to types of controls | `button { color: red; }` | `<Style TargetType="{x:Type Button}"> <Setter Property="Foreground" Value="Red" /> </Style>` |
| Base styles on one another | - (less or sass required) | `<Style BasedOn="{StaticResource baseStyle}">...</Style>` |
| Apply style to one specific control | `#button-a { color: red; }` applied `<button id="button-a">..</button>` | `<Style x:Key="styleForButtonA">...</Style>` applied `<Button Style="{StaticResource styleForButtonA}">...</Button>` |
| Apply styles to categories ("classes") of controls | `.warning { color: orange; }` applied by `<button class="warning">...</button>` | - |
| Apply styles to categories of specific control-types | `button.warning { color: orange; }` | - |
| Consider nesting of controls | `.message-box .footer button.warning { color: orange; }` | - |
| Combine styles from many categories | `<button class="warning primary flat">...</button>` | - (create style for each used combination) |

Css is far more lightweight, concise and versatile than existing Xaml-styling.
This project brings these features of css to Xaml!

Platforms
---
It's available for the following Xaml platforms:
* **Xamarin.Forms**  
Android, Windows 8/8.1, Windows Phone 8/8.1, Universal Windows Platform, iOS (_untested, as I have no acces to apples_))
* **WPF**
* **Universal Windows Platform**

**[Getting Started](https://github.com/warappa/XamlCSS/wiki/Getting-started)**