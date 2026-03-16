# Hero Demo App

A small Flutter app that shows how the Hero widget works, tap a colored square on the first screen and it animates over to the detail screen.

## How to run

Make sure you have Flutter installed. Then:

```
flutter pub get
flutter run
```

Pick your device or emulator when prompted.

## Three Hero attributes

**tag** – Each Hero needs a unique tag string. The same tag must be used on both screens (the one you leave and the one you navigate to). Flutter uses this to know which Hero on the first screen matches which Hero on the second, so the animation works. If the tags don’t match, you won’t get the fly-over effect.

**child** – This is the widget that actually animates. In this app it’s the colored Container. Whatever you put inside `child` is what flies from one screen to the other.

**flightShuttleBuilder** – Lets you change what appears during the animation. By default Flutter shows the child as it moves. With `flightShuttleBuilder` you can swap in a different widget for the flight (e.g. a smaller version or a different shape). We didn’t use it here so you get the default behavior.

## Screenshot

![Hero Demo](screenshot.png)
