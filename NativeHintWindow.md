# Background

Back to Windows XP time, you might probably not notice the visual difference of tooltip between a Delphi application and a MSVC made application . The Delphi styled tooltip has a gray border, but it should be actually black. There is no shadow under a tooltip either. This issue was not a real issue at all, until you upgrade to Windows Vista or 7. A native tooltip in Vista has rounded corners. Its background is gradient filled.

No matter there is a manifest or not, you cannot change a tooltip to its native style. We found out that a standard tooltip should be `TOOLTIPS_CLASS` not `WS_EX_TOOLWINDOW`. I did some changes in the implementation of `THintWindow` class.

## Details

We introduce a new class `THintWindowsOverride`, which is a `TOOLTIPS_CLASS` not a `WS_EX_TOOLWINDOW`. The usage is simple, just include `NativeHintWindow.pas` into your project file and compile your project again. Yeah, nice tooltip comes back.

Another visual bugfix is that long tooltip will be broken into multiple lines, so that user will not miss any content.

If you want to show a tooltip on the screen directly, the method `TNativeHintWindow.ShowTooltipOnScreen(tooltip_text, expected_position)` will be very helpful.

## Known Issues

The border width of native tooltip is incorrect. In Windows 7, the border width is 7px, but the current code will get 11px instead.