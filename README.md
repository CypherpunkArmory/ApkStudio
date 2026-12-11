<p align="center">
  <img src="images/icon.png" width="120" alt="ApkStudio's icon">
</p>

<h1 align="center">ApkStudio</h1>

<p align="center">
  <b>Runs Android Studio on Android.</b><br>
  Write, build, run and debug Android apps on your phone or tablet, with no computer needed.
</p>

<p align="center">
  <a href="https://youtu.be/428e7ydOsws"><img src="images/video.jpg" width="720" alt="ApkStudio's video, on YouTube"></a><br>
  <a href="https://youtu.be/428e7ydOsws">Watch the video</a>
</p>

ApkStudio runs Android Studio on your Android phone or tablet, so you can make Android apps
without a computer. Write the code, build it, and run it on the same phone, then debug it right
there.

Get ApkStudio on [Google Play](https://play.google.com/store/apps/details?id=tech.ula.apkstudio).
This repository is where to
[report issues and ask questions](https://github.com/CypherpunkArmory/ApkStudio/issues).

## What you can do

- Start projects from Android Studio's templates, in Kotlin or Java
- Edit code and layouts with completion, inspections and quick fixes
- Build with Gradle on the phone itself
- Run your app on the same phone, installed over wireless debugging
- Debug it there: breakpoints, variables and stepping through code
- Use Git and a Linux terminal alongside

<img src="images/screenshot-run.jpg" alt="Editing a layout in Android Studio, and the app running on the same phone">

<img src="images/screenshot-debug.jpg" alt="Stopped at a breakpoint, showing a variable's value">

## How it works

ApkStudio sets up a Linux desktop with Android Studio and the Android SDK. They are downloaded
from Google during setup, once you accept Google's terms for them. Pair ApkStudio with your
phone once, over wireless debugging in Developer options, and Android Studio can install, run
and debug apps on it.

There are two ways to run it:

- **Standard:** works on every device, and is light on memory and battery.
- **Virtual Machine:** a full Linux with its own kernel, on devices that support Android
  virtualization, such as the Pixel 8.

<img src="images/screenshot-phone.jpg" alt="Android Studio on a phone held sideways">

## What to expect

- A big screen helps: a tablet, a foldable, or a phone with a keyboard and mouse.
- Setup downloads about 1.7 GB for Android Studio and the SDK. Plan on about 8 GB of free
  storage, including Gradle's downloads for your first build.
- The visual layout editor and Compose previews don't render here: edit layouts in XML and see
  them on your phone.
- Wireless debugging needs Wi-Fi.

## Reporting an issue

[Open an issue](https://github.com/CypherpunkArmory/ApkStudio/issues) with:

- your device and its Android version;
- ApkStudio's version (Settings > Apps > ApkStudio shows it);
- whether you run it the Standard way or in a Virtual Machine;
- what you did, what you expected, and what happened instead. A screenshot helps.

## About

ApkStudio is made by [UserLAnd Technologies](https://userland.tech), the makers of
[UserLAnd](https://github.com/CypherpunkArmory/UserLAnd).

ApkStudio is not made by or affiliated with Google. Android and Android Studio are trademarks of
Google LLC.
