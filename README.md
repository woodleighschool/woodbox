# woodbox

[![Release](https://img.shields.io/github/v/release/woodleighschool/WoodBox?display_name=tag&sort=semver)](https://github.com/woodleighschool/WoodBox/releases/latest)
[![CI](https://github.com/woodleighschool/WoodBox/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/woodleighschool/WoodBox/actions/workflows/ci.yaml)
![macOS and iOS 26+](https://img.shields.io/badge/macOS%20%7C%20iOS-26%2B-000000?logo=apple&logoColor=white)
[![License](https://img.shields.io/github/license/woodleighschool/WoodBox)](https://github.com/woodleighschool/WoodBox/blob/main/LICENSE)

WoodBox is a macOS and iOS app for device repair intake, restocking and sale preparation. It looks up assets in Snipe-IT and manages device records in Microsoft Intune and Jamf Pro.

## 🚀 Usage

The macOS app is attached to the [latest release](https://github.com/woodleighschool/woodbox/releases/latest) as a ZIP, and the iOS app comes through TestFlight. Extract the ZIP, open WoodBox, then choose a workflow and scan or search for a device. Restock and Sale accept one device or a working queue, using the camera on iOS and typed or USB scanner input on macOS. Enrollment builds the same kind of queue, or takes every device on an Intune enrollment policy, shows each device's current policy, and assigns another. Service connections and workflow defaults live in Settings.

Snipe-IT assets are cached for search and device details. Dedupe loads current Jamf and Intune records when opened; Enrollment loads current Intune enrollment devices and policies. Both include devices without a matching asset and work without a Snipe-IT connection. Refresh updates the current tool. Restock and Sale verify the asset in Snipe-IT before removing current MDM records and applying the selected status.

## 🧑‍💻 Development

The `WoodBox` scheme builds both apps. The mise tasks target macOS. For shared changes, also build for iOS Simulator in Xcode.

```bash
mise install
mise run fmt-check
mise run lint
mise run test
mise run build
```
