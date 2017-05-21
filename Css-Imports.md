# Importing External Stylesheets
Import a **file** or **embedded resource** by using the `@import "<source>";` statement. You can use this statement in every css file to **share variables, mixins or style-declarations**.

#### Files
Write the relative path with **forward-slashes** or **double backward slashes**, i.e.  
`a/relative/path.scss` or  
`a\\relative\\path.scss`

#### Embedded Resource
Include the "path" of the embedded resource. If the file `embedded-style.scss` was placed in the folder `my/resource/path`, then the correct path is  
`custom/resource/path/embedded-style.scss` or  
`custom\\resource\\path\\embedded-style.scss`.

# Sample
```css
@import "My/Relative/path.scss";
@import "My/Resource/Path/EmbeddedStyle.scss";
```