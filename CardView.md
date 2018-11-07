iOS | Android | UWP
---|---|---
<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/ios_checkbox_native.gif"> |<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/droid_checkbox_native.gif">|<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/uwp_checked.png">

## API Reference
`IntelliAbb.Xamarin.Controls.CardView` extends `Xamarin.Forms.Frame` and has the following additional bindable properties and events,
### Bindable Properties
Property | Description
---|---
Icon | Sets the checkbox design as `Design.Unified` or `Design.Native` view. (shown above)
Title | `Xamarin.Forms.Color` of the check-mark

## Usage
### XAML
Bring in the namespace,

`xmlns:ia="clr-namespace:IntelliAbb.Xamarin.Controls;assembly=IntelliAbb.Xamarin.Controls"`

use the control,
```
<ia:CardView Icon="some.png" Title="Some Card" CornerRadius="8" HasShadow="false">
    <Label Text="This is nice card" />
</ia:CardView>

<ia:CardView Title="Some Card">
    <Label Text="Card with title only" />
</ia:CardView>


<ia:CardView>
    <Label Text="Content only card" />
</ia:CardView>
```
### C#
```
var card = new CardView {
    Icon="some.png",
    Title="Some Card",
    CornerRadius = 8
};
```