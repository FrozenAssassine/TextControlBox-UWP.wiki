# ScrollBarPosition

### Definition:

```cs
public ScrollBarPosition ScrollBarPosition { get; set; }

```
### Return:
A class of type [ScrollBarPosition](https://github.com/FrozenAssassine/TextControlBox-UWP/wiki/ScrollBarPosition) containing the X and Y amount of pixels currently scrolled

### Example:
```cs 
//Scroll to X100 and Y500:
textbox.ScrollBarPosition = new ScrollBarPosition(100, 500);

//Get the amount scrolled horizontal:
double xScrolled = textbox.ScrollBarPosition.XValue;
```