Instructions on how to run the frontend of CPM.

## Flutter

- Flutter SDK (stable):
  - [Download the ZIP file](https://docs.flutter.dev/get-started/install) for your OS
  - Decompress the files somewhere
  - Add the path to `flutter\bin` to your `Path` environment variable

## Platform build tools

### Windows

- Visual Studio Build Tools:
  - [Download the Visual Studio installer](https://visualstudio.microsoft.com/fr/downloads)
  - Install the "Desktop development with C++" workload
  - Check "C++ ATL for latest version build tools" under Optional

### Android

- Android Studio:
  - [Download](https://developer.android.com/studio) and install it

### Web

- Use the already installed Microsoft Edge, [Google Chrome](https://www.google.com/intl/fr_fr/chrome/) or any other Chromium navigator

## Configure

### Android

- Signing configuration to build for release:
  - Place your `.jks` keystore file in the `android` directory (example: `android/my_keystore.jks`)
  - Place your `key.properties` file in the `android` directory with the following values:

  ```properties
  storePassword=<password>
  keyPassword=<password>
  keyAlias=<alias>
  storeFile=../my_keystore.jks
  ```

## Run

- Rename the config file `config.yaml.sample`, situated in `assets/config`, to `config.yaml`
- Replace the URL and the anon key to your Supabase instance
- Get the dependencies: `flutter pub get`

### On a device

- Run the app: `flutter run`

### As a server

- Check your IP address with `ipconfig`
- Run the server: `flutter run -d web-server --web-port 8080 --web-hostname <ip>`
- Open the app in a browser on any device in the same network at the address `<ip>:8080`