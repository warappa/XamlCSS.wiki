### Troubleshooting
If you have any problems or questions please see the [Troubleshooting page](https://github.com/warappa/XamlCSS/wiki/Troubleshooting) or chat at [Gitter](https://gitter.im/XamlCSS/Lobby).

## Install
Go to NuGet and install the appropriate flavor of XamlCSS:

* Xamarin.Forms: [XamlCSS.XamarinForms](https://www.nuget.org/packages/XamlCSS.XamarinForms/)
* WPF: [XamlCSS.WPF](https://www.nuget.org/packages/XamlCSS.WPF/)
* UWP: [XamlCSS.UWP](https://www.nuget.org/packages/XamlCSS.UWP/)

**Caution**  
Ensure that the **version of AngleSharp** is the **_exact_ version** stated on [nuget](https://www.nuget.org/packages/XamlCSS)!

## Initialize
Call `Css.Initialize(...)` in your startup code, _before_ the first usage of stylesheets.  
If you use the `ResourceDictionary` in `App.xaml`, you must place the `Initialize(...)` call _before_ the `InitializeComponent()` call.

Depending on the platform `Css` can be
* `XamlCSS.XamarinForms.Css`
* `XamlCSS.WPF.Css`
* `XamlCSS.UWP.Css`

### XamarinForms
You have to specify the **root element** like the `App` or `MainPage`.
If you want to use embedded (s)css files files, you must specify the assemblies containing the embedded resources.

Example without support for embedded (s)css files:  
`App.xaml.cs`
```csharp
public App()
{
    XamlCSS.XamarinForms.Css.Initialize(this);
    ...
}
```

Example with support for embedded (s)css files:  
`App.xaml.cs`
```csharp
public App()
{
    XamlCSS.XamarinForms.Css.Initialize(this, new[]{ typeof(TypeOfAssemblyContainingEmbeddedCssFiles).Assembly});
    ...
}
```

### WPF
Requires no extra parameters to get embedded (s)css files.

Example with support for embedded (s)css files:  
`App.xaml.cs`
```csharp
public App()
{
    XamlCSS.WPF.Css.Initialize();
    ...
}
```

### UWP
If you want to use embedded style files, you must specify the assemblies containing the embedded resources.

Example with support for embedded (s)css files:  
`App.xaml.cs`
```csharp
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    XamlCSS.UWP.Css.Initialize(new[]{ typeof(TypeOfAssemblyContainingEmbeddedCssFiles).Assembly});
    ...
}
```

## Create and Apply Stylesheet

### Per XAML (Preferred for Development)
This method allows you to use a **_live_-updating UI-designer** like the **WPF/UWP Designer** or [LiveXAML](http://www.livexaml.com/) for **Xamarin-Forms** apps.

I.e in App.xaml (here Xamarin-Forms):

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
### Page Xaml (i.e. Xamarin-Forms)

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

# See It In Action
## Xamarin.Forms
1. Ensure you have [LiveXAML](https://www.livexaml.com) Visual Studio addin installed
2. Ensure you have the LiveXAML nuget-package installed folling the steps from the official site
3. Hit F5 and run the application.
4. Edit the xaml and/or css and see it updating in your live app.

## WPF/UWP
The Xaml-samples were written in the Xamarin.Forms Xaml-dialect. Seeing the styles in WPF or UWP just needs the built-in designer. Otherwise the same steps as for Xamarin.Forms are required.