## Testing DevTools embedded in an IDE

First, create a release build. In the DevTools repro root, run:

```console
./tool/update_flutter_sdk.sh
./tool/build_release.sh
```

This will install the version of Flutter specified in `flutter-version.txt` to the `flutter-sdk` directory, and do a release build of DevTools.

Then run:

```console
dart pub global activate --source path ./packages/devtools
```

This will make IDEs use your build of DevTools.

## Differences to running in a browser

There are several differences when DevTools is embedded within IDEs. These are important to know about, as they significantly change the UI.

### Navigation

DevTools pages can be shown individually, without the main DevTools tab navigation.

In VSCode, users can open these individual pages via the "Dart: Open DevTools" command:

<img width="218" alt="Screenshot 2021-08-05 at 15 53 44" src="https://user-images.githubusercontent.com/756862/128353181-b9ac527f-2b7e-45bc-bcfc-5fbbe51e3274.png">

Pages can be opened in different tabs, and can be arranged using VSCode's UI:

<img width="600" alt="Screenshot 2021-08-05 at 16 32 33" src="https://user-images.githubusercontent.com/756862/128358667-4256f571-57a9-47b2-9263-5c4cc7ff19e6.png">

### Dense mode

When embedded in an IDE, the UI defaults to _dense mode_, with smaller paddings and sizings. Dense mode can be enabled in settings when running in a browser.

### Colors

DevTools has three elements of the IDE's theme passed to it: foreground color, background color and font size.

If the IDE's background color is sufficiently dark or light (based on luminance), DevTools uses it as its own background color, and uses the appropriate light or dark mode. The background color of DevTools will probably be different when embedded in an IDE than when running in a web browser.

### Restrictions

In VSCode, the iframe hosting DevTools is sandboxed, placing restrictions on what it can do. For example `allow-popups` is not enabled, so DevTools cannot directly open other URLs.

The allowed restrictions are `allow-scripts allow-forms allow-same-origin allow-pointer-lock allow-downloads`, anything else in [the full list of restrictions](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox) is not permitted.