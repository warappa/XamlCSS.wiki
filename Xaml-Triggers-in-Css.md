Supported versions: **2.0.0-pre1 or higher**
Supported platforms: WPF, Xamarin.Forms

What are Triggers?
---
Triggers come from Xaml. Trigger apply values or invoke actions depending on conditions. There are 3 types
- PropertyTrigger
- DataTrigger
- EventTrigger

### PropertyTrigger
Property-triggers apply values if a dependency-property of a control matches a given value.

I.e. if you want to gray a button out if it is not enabled, you can define a property-trigger as followed:
```css
Button {
    @Property IsEnabled false {
        BackgroundColor: #dddddd;
    }
}
```

### DataTrigger
Data-Triggers apply values if a value of a property on the binding-context (aka. data-context) matches a given value.

I.e. if you want to want to make the background of a Entry red if the validation fails define a data-trigger as followed:
```css
Entry {
    @Data IsValid false {
        BackgroundColor: Red;
    }
}
```

### EventTrigger
Event-Triggers invoke trigger-actions if an event is raised.

In **Xamarin.Forms**, trigger-actions can be defined by subclassing **`TriggerAction<>`**.  
In **WPF** only predefined trigger-actions are available, like **`BeginStoryboard`**.

Parameters are separated by comma and follow the pattern `<property-name> <property-value>`.

```css
Button {
    @Event Clicked {
        ToColorTriggerAction: To Red, Duration 5000;
    }
}
```
PS: ToColorTriggerAction is a custom TriggerAction not available in XamlCSS