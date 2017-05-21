## Install
Go to NuGet and install the appropriate flavor of XamlCSS:
https://www.nuget.org/packages/XamlCSS.XamarinForms/
https://www.nuget.org/packages/XamlCSS.WPF/  
https://www.nuget.org/packages/XamlCSS.UWP/

## Initialize
Call `Css.Initialize()` somewhere in your startup code, i.e. in the MainPage-constructor 
Depending on the platform `Css` can be
* `XamlCSS.XamarinForms.Css`
* `XamlCSS.WPF.Css`
* `XamlCSS.UWP.Css`

### XamarinForms
You have to specify the root element like the App or MainPage.
If you want to use embedded style files, you must specify the assemblies containing the embedded resources.

### WPF
Requires no extra parameters.

### UWP
If you want to use embedded style files, you must specify the assemblies containing the embedded resources.


## Define Style with Css
Next define a css as a string. This string could be a string in your application class:
```csharp
this.CssStyle = @"
.important
{
    BackgroundColor: Red;
    FontSize: 25;
    WidthRequest: 200;
}
Label
{
    TextColor: Red;
    FontSize: 25;
}
Button
{
    TextColor: Blue;
    BackgroundColor: Black;
}
";
```

## Create and Apply Stylesheet
### Per Code
Then parse the style into a stylesheet and apply it to a root element:
```csharp
var stylesheet = XamlCSS.CssParsing.CssParser.Parse(this.CssStyle);

Css.SetStyleSheet(this, stylesheet);
```

### Per XAML
I.e in App.xaml:

```xaml
<?xml version="1.0" encoding="utf-8" ?>
<Application xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:css="clr-namespace:XamlCSS;assembly=XamlCSS"
             x:Class="App.App">
  <Application.Resources>
    <ResourceDictionary>
    <css:StyleSheet x:Key="inlineStyle">
        <css:StyleSheet.Content>
          .important
          {
              BackgroundColor: Red;
              FontSize: 25;
              WidthRequest: 200;
          }
          Label
          {
              TextColor: Red;
              FontSize: 25;
          }
          Button
          {
              TextColor: Blue;
              BackgroundColor: Black;
          }
        </css:StyleSheet.Content>
      </css:StyleSheet>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

### Per Xaml with Embedded Style File

App.xaml
```xaml
<?xml version="1.0" encoding="utf-8" ?>
<Application xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:css="clr-namespace:XamlCSS;assembly=XamlCSS"
             x:Class="App.App">
  <Application.Resources>
    <ResourceDictionary>
    <css:StyleSheet x:Key="inlineStyle">
        <css:StyleSheet.Content>
          @import "resources/embedded-style.scss";
        </css:StyleSheet.Content>
      </css:StyleSheet>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

resources/embedded-style.scss
```css
.important {
    BackgroundColor: Red;
    FontSize: 25;
    WidthRequest: 200;
}
Label {
    TextColor: Red;
    FontSize: 25;
}
Button {
    TextColor: Blue;
    BackgroundColor: Black;
}
```

### Page Xaml (i.e. Xamarin.Forms)

```xaml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:css="clr-namespace:XamlCSS;assembly=XamlCSS"
             xmlns:cssXF="clr-namespace:XamlCSS.XamarinForms;assembly=XamlCSS.XamarinForms"
             xmlns:local="clr-namespace:App2"
             x:Class="App.MainPage">
    <StackLayout cssXF:Css.StyleSheet="{StaticResource inlineStyle}">
        <Button Text="OK"></Button>
        <Button cssXF:Css.Class="important" Text="Important"></Button>
    </StackLayout>
</ContentPage>
```

## Example App-Class
The whole class looks like this
```csharp
using Xamarin.Forms;
using XamlCSS.XamarinForms;

namespace CssApp
{
    public partial class App : Application
    {
        public App()
        {
            InitializeComponent();

            Css.Initialize(this);

            var stylesheet = XamlCSS.CssParsing.CssParser.Parse(currentStyle);

            Css.SetStyleSheet(this, stylesheet);
        }

        public string currentStyle = @"
.important
{
    BackgroundColor: Red;
    FontSize: 25;
    WidthRequest: 200;
}
Label
{
    TextColor: Red;
    FontSize: 25;
}
Button
{
    TextColor: Blue;
    BackgroundColor: Black;
}
";
    }
}
```