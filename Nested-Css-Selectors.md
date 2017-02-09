Supported Version: **2.0.0-pre1 or higher**

What are Nested Selectors?
---
Nested selectors allow you to **reflect the hierarchal structure of your controls** in css.

Instead of writing

```css
.header {
    BackgroundColor: Red;
}

.header Button {
    BackgroundColor: Green;
}
```

you can write

```css
.header {
    BackgroundColor: Red;
    
    Button {
        BackgroundColor: Green;
}
```
Ampersand-Selector
---
The ampersand-selector **prefixes** the following selector with the **previous parent-selectors**.
I.e. if you want to achive a selector `.header Button.active` just use the `&.active` under the `Button` selector.

The following sample defines that a `Button` with a class `active` contained in a `.header` should have a bold text:
```css
.header {
    BackgroundColor: Red;
    
    Button {
        BackgroundColor: Green;
        
        &.active {
            FontAttributes: Bold;
        }
}
```
compiles to
```css
.header {
    BackgroundColor: Red;
}

.header Button {
    BackgroundColor: Green;
}

.header Button.active {
    FontAttributes: Bold;
}
```