iOS | Android | UWP
---|---|---
<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/ios_checkbox_native.gif"> |<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/droid_checkbox_native.gif">|<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/uwp_checked.png">

## API Reference
`IntelliAbb.Xamarin.Controls.Checkbox` extends [Xamarin.Forms.ContentView](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.contentview?view=xamarin-forms) and has the following additional bindable properties and events,
### Bindable Properties
Property | Description
---|---
Design | Sets the checkbox design as `Design.Unified` or `Design.Native` view. (shown above)
CheckColor | `Xamarin.Forms.Color` of the check-mark
FillColor | Fill `Xamarin.Forms.Color` when checked
IsChecked | Checked state of the check-mark as `bool`
OutlineColor | Outline `Xamarin.Forms.Color` of the check-mark
OutlineWidth | Outline and check-mark width as `float`
Shape | Shape of the check-mark. `Shape.Circle` or `Shape.Rectangle`
Style  | `Xamarin.Forms.Style` that can be set via resource

### Events
Event | Description
---|---
IsCheckedChanged | Raised when IsChecked is changed with `TappedEventArgs` args.

## Usage
### XAML
Bring in the namespace,

`xmlns:ia="clr-namespace:IntelliAbb.Xamarin.Controls;assembly=IntelliAbb.Xamarin.Controls"`

use the control,
```
<!-- Unified Design -->
<ia:Checkbox x:Name="AwesomeCheckbox"
    OutlineColor="Blue"
    FillColor="Blue"
    CheckColor="White"
    Shape="Rectangle"
    IsCheckedChanged="Handle_IsCheckedChanged" />

<!-- Native Design -->
<ia:Checkbox x:Name="NativeCheckbox"
    Design="Native"
    IsCheckedChanged="Handle_IsCheckedChanged" />
```
### C#
```
// Unified design
var checkbox = new Checkbox {
    OutlineColor=Color.Purple,
    FillColor=Color.Purple,
    CheckColor=Color.White,
    Shape=Shape.Rectangle //default is Circle
};

// Native design
var checkbox = new Checkbox {
    OutlineColor=Color.Purple,
    FillColor=Color.Purple,
    CheckColor=Color.White,
    Design=Design.Native
};
```