There are several issues people have created which use OpenBoard on Wayland. Problems range from crashes to the inability to create snapshots. Here I want to collect some problematic topics related to the way how Wayland operates, mainly for screenshots, screen mirroring and screen recording.

## Screenshots

To put the content of a screen area in a `QPixmap` Qt provides two completely different ways:

- If the screen area is part of a widget of the application, then this widget can be rendered in a `QPixmap` by using a `QPainter`.
- For other cases, it is however also possible to retrieve the `QScreen` object representing a screen and call the `grab()` function on the screen.

The first method is independent of the windowing system and works in all cases. The second method however may not work, especially when 