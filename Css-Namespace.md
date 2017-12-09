# @namespace Keyword
The @namespace keyword enables you to use style custom elements.
Namespaces can then be used in selectors. 

## Syntax
### Import Namespace
```css
@namespace <custom-namespace-name> "<full-qualified-namespace>";
```

### Usage In Selectors
```css
<custom-namespace-name>|<control-name> {
   ...
}
```

### Usage In Property-Names
```css
<custom-namespace-name>|<control-name> {
    <custom-namespace-name>|<property-name>: <value>;
}
```

### Example
```css
@namespace custom "App.UI.XamarinForms.Controls, App.UI.XamarinForms, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null";

custom|MyLabel {
    TextColor: Black;
    custom|MyLabel.PlaceholderTextColor: #333;
}
```