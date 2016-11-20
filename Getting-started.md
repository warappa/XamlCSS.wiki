Welcome to the XamlCSS wiki!

# Steps to get started
Call `Css.Initialize()` somewhere in your startup code, i.e. in the MainPage-constructor 
Depending on the platform `Css` can be
* `XamlCSS.XamarinForms.Css`
* `XamlCSS.WPF.Css`
* `XamlCSS.UWP.Css`

Next define a css as a string, like
```csharp
this.CssStyle = @"
Button
{
    FontSize: 50;
}
";
```

Then parse the style and apply it to a root element:
```csharp
var sheet = XamlCSS.CssParsing.CssParser.Parse(this.CssStyle);

Css.SetStyleSheet(this, sheet);
```

The whole class looks like this
```csharp
using Xamarin.Forms;
using XamlCSS.XamarinForms;

namespace App
{
    public partial class MainPage : ContentPage
    {
        public MainPage()
        {
            InitializeComponent();

            Css.Initialize();

            var sheet = XamlCSS.CssParsing.CssParser.Parse(currentStyle);

            Css.SetStyleSheet(this, sheet);
        }

        public string currentStyle = @"
Button
{
    FontSize: 50;
}
";
    }
}
```

Now drop a Button in the xaml-file and see the button having a font-size of 50.