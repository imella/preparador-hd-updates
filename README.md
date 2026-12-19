# Preparador HD — downloads

Public signed update packages for the Preparador HD desktop application. Source code is maintained separately in a private repository.

Download the installer for your operating system from [Releases](https://github.com/imella/preparador-hd-updates/releases/latest). macOS builds are provided for Apple Silicon and Intel; Windows builds target x64.

## Privacy

Public packages do not contain employee lists or payroll records. Choose your private HD template in the application; it is remembered only on your computer. Excel workbooks are processed locally and are never uploaded. Update checks are optional and user-initiated.

## Installation and updates

Install version 0.2.0 or later manually once to enable the in-app **Buscar actualizaciones** feature. Updates require explicit confirmation before installation and restart. Back up any work before updating.

Packages carry Tauri updater signatures. These signatures are separate from operating-system publisher certificates. Windows SmartScreen and macOS Gatekeeper may still warn because publisher signing/notarization is not configured. Do not disable system-wide security protections.
