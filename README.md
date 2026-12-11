# E-Range

E-Range is an Android companion app for electric motorcycles with a JK BMS.
Monitor your battery, record trips, explore maps, and estimate your remaining
range.

## Features

- **Battery monitoring:** Connect directly to a supported JK BMS over
  Bluetooth, or receive telemetry through MQTT. View state of charge, pack
  voltage and current, cell data, temperatures, and BMS status.
- **Trips and range:** Record GPS trips and see consumption statistics and
  on-device range estimates based on your riding history.
- **Maps:** View trips and download map regions for offline use. A compatible
  self-hosted map server must be configured before downloading regions.
- **Alerts:** Configure battery thresholds and view BMS protection alerts.
- **More:** A home-screen widget, Quick Settings tile, multiple batteries and
  riders, and FIT/GPX trip export.

## Download and install

E-Range requires **Android 8.0 or later**.

1. Open **Releases** on this repository's GitHub page and select the latest
   release.
2. Under **Assets**, download the `E-Range-<version>.apk` file to your phone.
3. Open the downloaded APK. If Android asks, allow your browser or file
   manager to install apps from this source, then confirm the installation.
4. Open E-Range and grant permissions when needed for the features you use.

Download updates from this repository's releases and install the new APK
over the existing app. Consider disabling permission to install unknown apps
again after installation.

## Getting started

1. Open **Settings > BMS connection** and select **BLE direct** or **MQTT**.
2. For Bluetooth, grant the requested permissions, scan for your BMS, and
   select it. For MQTT, configure the broker and data source.
3. Use the dashboard and battery screens to view telemetry. Grant location
   permission when you want to record GPS trips.
4. To use offline maps, configure a compatible map server in
   **Settings > Offline maps** and download the desired regions.

Bluetooth compatibility depends on your JK BMS model and configuration.
Internet access is needed for downloads and online services; downloaded map
regions can be used offline. Background battery monitoring runs while a trip
is recording or the Navigation HUD is enabled.

## Important

Range estimates and alerts are informational and depend on available data;
they are not guarantees of remaining range or a replacement for the BMS's
own protections. Use the app safely and do not interact with it while riding.

## Privacy

Battery and trip data can be stored on your device. E-Range also uses Google
AdMob for advertising. See the [privacy policy](privacy-policy.html) for
details about data, permissions, and advertising.

## Support

Report problems or request features using this repository's **Issues** tab.
Please include your Android version, app version, BMS model, and steps to
reproduce the problem. Avoid posting private trip data or credentials.
