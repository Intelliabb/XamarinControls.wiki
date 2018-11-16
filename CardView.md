iOS | Android | UWP
---|---|---
<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/card_ios.png" width="500"> |<img src="https://github.com/Intelliabb/XamarinControls/blob/master/media/card_android.png" width="500">| Coming soon

## API Reference
`IntelliAbb.Xamarin.Controls.CardView` extends [Xamarin.Forms.Frame](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.frame?view=xamarin-forms) and has the following additional bindable properties and events,
### Bindable Properties
Property | Description
---|---
Icon | Sets the icon for the card. _Optional_
Title | Sets the title of the card. _Optional_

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