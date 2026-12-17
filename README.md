# Counters SW: BLE Controller for Industrial Part Counters

A cross-platform Flutter app that connects over **Bluetooth Low Energy** to a master unit controlling industrial part counters. Operators monitor each counter's operation live and configure counting from their phone or desktop.

## Features

- **Bluetooth connection:** scan, connect and reconnect to the master unit, with clear states for Bluetooth off, missing location permission, no device found and another device already connected
- **Live operation table:** per counter, the operation ID, serial number, name, SKU, LOT, operator, current kit and operation status
- **Settings:** pieces per kit, gate settings and constants
- **Arabic and English** interface
- Runs on Android, iOS, Windows, macOS, Linux and Web

## Architecture

**MVVM**: views stay thin, view models own the state and talk to services.

```
lib/source/
├── core/
│   ├── services/
│   │   ├── bluetooth/   # BLE scanning, connection and data exchange
│   │   └── api/
│   ├── storage/         # Hive / GetStorage persistence
│   ├── translations/
│   ├── themes/ animation/ routes/ utils/
│   └── global_widgets/
├── view_model/          # splash, connect, home, settings
└── views/               # splash, connect, home, settings
```

## Tech stack

Flutter · Dart · GetX · flutter_blue_plus · RxDart · Hive · GetStorage · permission_handler · device_info_plus · easy_localization · Lottie · Dio

## Getting started

```sh
flutter pub get
flutter run
```

Bluetooth and location permissions are required on Android to scan for devices.
