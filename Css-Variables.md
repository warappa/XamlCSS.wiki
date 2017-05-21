You can define **custom variables in css**.  
Use the **`$<variable-name>`** <variable-value> statement to declare values.  
Use the **`$<variable-name>`** statement to refer to it.

```css
$backgroundColor: Red;

Grid {
    BackgroundColor: $backgroundColor;
}
```

Tip:
These variables can be shared by importing them with [@import](https://github.com/warappa/XamlCSS/wiki/Css-Imports) in another css-file.