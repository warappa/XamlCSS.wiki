By Type
---
I.e. `Button`, `StackPanel`, `Image`,...
```css
Button
{
    Foreground: Red;
}
```

```xaml
<Button>OK</Button>
```

By Name
---
Selects controls by the `x:Name` attribute.
```css
#ButtonNameInXaml
{
    Foreground: Red;
}
```
```xaml
<Button x:Name="ButtonNameInXaml">OK</Button>
```

By Category ("Class")
---
A freely choosable name with a meaning (hopefully), i.e. `important`, `warning`, `success`,...
```css
.warning
{
    Foreground: Red;
}
```
```xaml
<Button cssWPF:Css.Class="warning">OK</Button>
```

Nesting
---
Taking the hierarchy of your layout in account.

Spaces mean **"anywhere below"** the **left-hand expression**, i.e. `StackPanel Button` means **"All buttons in all StackPanels"**
```css
.message-box .footer Button
{
    Foreground: Red;
}
```

```xaml
<StackPanel cssWPF:Css.Class="message-box">
    <TextBlock>Message</TextBlock>

    <StackPanel cssWPF:Css.Class="footer">
        <Button>OK</Button>
    </StackPanel>
</StackPanel>
```

Combine multiple Selectors
---
Multiple selectors can be combined by separating them with commas.  
A control satisfying one or more of these selectors gets this style applied - the commas can be read as **"OR"**.
```css
#ButtonNameInXaml,
.warning,
.message-box .footer Button
{
    Foreground: Red;
}
```

```xaml
<Button x:Name="ButtonNameInXaml">OK</Button>
<TextBox cssWPF:Css.Class="warning"></TextBox>
<StackPanel cssWPF:Css.Class="message-box">
    <TextBlock>Message</TextBlock>

    <StackPanel cssWPF:Css.Class="footer">
        <Button>OK</Button>
    </StackPanel>
</StackPanel>
```