<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>



<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]



<!-- PROJECT HEADER -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/ShortcutsNoConfirm">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">ShortcutsNoConfirm</h3>

  <p align="center">
    Rootless iOS 16.5.1 (Dopamine) tweak that lets Shortcuts automations run without confirmation prompts.
    <br />
    <a href="BUILDING.md"><strong>Explore the build docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/ShortcutsNoConfirm/releases/tag/v0.1.0-beta.2">Download Beta</a>
    &middot;
    <a href="https://github.com/skfallin/ShortcutsNoConfirm/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/skfallin/ShortcutsNoConfirm/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#compatibility-and-validation">Compatibility and Validation</a></li>
        <li><a href="#what-it-skips">What It Skips</a></li>
        <li><a href="#how-it-works">How It Works</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#example-scheduled-shutdown">Example: Scheduled Shutdown</a></li>
        <li><a href="#remove-or-recover">Remove or Recover</a></li>
        <li><a href="#limits-and-bug-reports">Limits and Bug Reports</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

ShortcutsNoConfirm is a rootless jailbreak tweak for **iOS 16.5.1** (Dopamine) that lets Shortcuts automations run without the confirmation prompts iOS still shows when **Ask Before Running** is off. The typical case is an automation ending in **Shut Down**: the trigger fires, but the device waits on *Continue?* instead of turning off.

> **Warning**
> With the switch on, the tweak accepts these prompts on your behalf. Destructive actions (shutting down, deleting data, opening a secure Home accessory) run with no chance to cancel, and for Shut Down and secure accessories the unlock request shown while the phone is locked is skipped too. Check your automation conditions before enabling it.

### Compatibility and Validation

| Configuration | Status |
| --- | --- |
| iOS 16.5.1 (20F75), arm64e | Every hooked class, selector, block signature and response code checked against the dyld shared cache of this build |
| Dopamine, rootless, ElleKit | Target configuration; package built and contents checked locally |
| Shut Down from a personal automation, without prompt | `0.1.0~beta1` failed on device (the action uses its own alert); `0.1.0~beta2` fixes that path, not device-tested yet |
| Settings switch read by the shortcut runner | Not device-tested |
| Other iOS versions, rootful or roothide | Not supported; the package depends on `firmware (= 16.5.1)` |

Reports from a real iOS 16.5.1 setup are welcome. See [Limits and Bug Reports](#limits-and-bug-reports).

### What It Skips

| Prompt | Without the tweak | With the switch on |
| --- | --- | --- |
| Shut Down / Restart | *Are you sure you want to shut down this device?* | Runs immediately |
| Secure Home accessories (locks, gates, garage doors) | Confirmation and unlock request | Runs immediately |
| App Intents confirmations | *Yes / No* | Answered *Yes* |
| SiriKit intent confirmations | *Confirm / Cancel* | Confirmed |
| Deleting photos, files and other items | Confirmation | Allowed |
| Deleting or sharing large amounts of data | Confirmation | Allowed |

It does not touch:

* **Ask Before Running**, the notification shown when an automation starts. Turn it off in the automation itself.
* Privacy prompts such as *Allow "..." to access ...?*. Tap **Always Allow** once.
* Prompts your shortcut asks on purpose: **Show Alert**, **Ask for Input**, **Choose from Menu**.

The hooks act on the process that runs automations. Shortcuts started by hand from the Shortcuts app may still show some confirmations.

### How It Works

All hooks live in [Tweak.x](Tweak.x) and load into processes using `com.apple.WorkflowKit` (filtered via [ShortcutsNoConfirm.plist](ShortcutsNoConfirm.plist)). During an automation, alerts pass through `WFDialogTransformer`, the runner's user interface host.

| Hook | What it does |
| --- | --- |
| `-[WFAction userInterface]` on `WFShutDownDeviceAction` | Returns a proxy (`SNCAutoConfirmUserInterface`) of the real host whose `presentAlert:` runs the Shut Down / Restart button handler (the last button added by the action) |
| `-[WFDialogTransformer presentAlert:]` | If the alert is a `WFSecureConfirmationAlert` built by `-[WFAction(RequestUnlock) requestUnlock:]`, calls its `successHandler` instead of presenting it |
| `-[WFDialogTransformer showLinkActionConfirmationWithActionMetadata:...completionHandler:]` | Replies `1`, the response code of the Yes button in `WFLinkConfirmationDialogViewController` |
| `-[WFDialogTransformer showConfirmInteraction:prompt:requireAuthentication:completionHandler:]` | Replies `1`, the confirmed code in `WFInteractionDialogViewController` |
| `+[WFShortcutsSecuritySettings allowsDeletingWithoutConfirmation]`, `allowsDeletingLargeAmountsOfData`, `allowsSharingLargeAmountsOfData` | Return `YES`, matching the switches in Settings -> Shortcuts -> Advanced |

The Settings toggle is stored in the `com.skfallin.shortcutsnoconfirm` preferences domain and reloaded via the `com.skfallin.shortcutsnoconfirm/preferences.changed` Darwin notification whenever it changes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![Objective-C][Objective-C-badge]][Objective-C-url]
* [![Theos][Theos-badge]][Theos-url]
* [![iOS 16.5.1][iOS-badge]][iOS-url]
* [![GNU Make][Make-badge]][Make-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

You can install the prebuilt rootless `.deb` package on a jailbroken iOS 16.5.1 device, or compile it from source on macOS with Theos.

### Prerequisites

#### On iPhone (prebuilt package)
* iPhone running **iOS 16.5.1** (`arm64` / `arm64e`) jailbroken with **Dopamine** (rootless)
* **ElleKit** (`mobilesubstrate (>= 0.9.5000)`) and **PreferenceLoader** (`preferenceloader (>= 2.2.3)`), both included in a standard Dopamine setup

#### On macOS (building from source)
* macOS with Xcode, GNU Make, `dpkg`, and `ldid`
* [Theos](https://theos.dev/docs/installation) configured with `$THEOS` and rootless packaging support
* Patched `iPhoneOS16.5.sdk` from [theos/sdks](https://github.com/theos/sdks) installed at `$THEOS/sdks/iPhoneOS16.5.sdk`

### Installation

#### Install the prebuilt package (on iPhone)

1. Download `com.skfallin.shortcutsnoconfirm_0.1.0~beta2_iphoneos-arm64.deb` from the [beta release](https://github.com/skfallin/ShortcutsNoConfirm/releases/tag/v0.1.0-beta.2) and verify it against `SHA256SUMS`.
2. Install the package using Sileo, Filza, or another local Debian package installer. Alternatively, upload the `.deb` to the device and run over SSH **on the iPhone**:
   ```sh
   sudo dpkg -i ./com.skfallin.shortcutsnoconfirm_0.1.0~beta2_iphoneos-arm64.deb
   ```
3. Respring once to make sure the shortcut runner loads the tweak.

Alternatively, add the source `https://repo.torinz.it/` in Sileo or Zebra and install **ShortcutsNoConfirm** from there (the APT repo may lag behind the latest GitHub release).

#### Build from source (on macOS)

1. Clone the repository:
   ```sh
   git clone https://github.com/skfallin/ShortcutsNoConfirm.git
   cd ShortcutsNoConfirm
   ```
2. Build the rootless Debian package (with `THEOS` set to your installation):
   ```sh
   export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
   make clean package FINALPACKAGE=1
   ```
   The package is written to `packages/com.skfallin.shortcutsnoconfirm_0.1.0~beta2_iphoneos-arm64.deb`.

For package verification commands and instructions on checking hooks against a firmware dyld shared cache, see [BUILDING.md](BUILDING.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

1. Open **Settings -> ShortcutsNoConfirm**.
2. The switch is **on** by default and changes apply immediately.
3. Test with an automation you can trigger right away before relying on a scheduled one.

### Example: Scheduled Shutdown

1. Create a personal automation *At 11:00 PM* with a single **Shut Down** action and turn **Ask Before Running** off.
2. At 11:00 PM Shortcuts runs the action, which builds its *Are you sure you want to shut down this device?* alert.
3. The tweak intercepts the alert and calls the same handler as the **Shut Down** button.
4. The phone shuts down with no alert and no notification, even while locked.

With the switch turned off in Settings, the alert appears as on stock iOS.

### Remove or Recover

Turn the switch off in **Settings -> ShortcutsNoConfirm** to restore stock behavior without uninstalling. To remove the tweak completely, uninstall **ShortcutsNoConfirm** in Sileo.

If an automation keeps shutting the phone down at the wrong time, disable or delete that automation in Shortcuts first. Over SSH, run **on the iPhone**:

```sh
sudo dpkg --remove com.skfallin.shortcutsnoconfirm
sudo killall -9 BackgroundShortcutRunner
```

Tweak injection is inactive in Safe Mode and while the jailbreak is hidden or not running: in those states every stock confirmation prompt returns.

### Limits and Bug Reports

The response codes and handlers were read from the iOS 16.5.1 binaries, not from public API. A different iOS build can change them, which is why the package enforces `firmware (= 16.5.1)` in [control](control).

If you encounter a problem, open an [issue](https://github.com/skfallin/ShortcutsNoConfirm/issues) with:

* Device model and iOS version
* Jailbreak name and version
* Package version
* Automation trigger and actions
* What appeared on screen

Redact device identifiers from any logs; do not post serial numbers, ECID, or UDID.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

- [x] Verify hooked classes, selectors, block signatures and response codes against the iOS 16.5.1 (20F75) arm64e dyld shared cache
- [x] Intercept `WFShutDownDeviceAction` confirmation alert via `userInterface` proxy (`0.1.0~beta2`)
- [ ] Device-test `0.1.0~beta2` Shut Down automation without confirmation prompt on iOS 16.5.1 (Dopamine)
- [ ] Device-test Settings switch reload in `BackgroundShortcutRunner`

See the [open issues](https://github.com/skfallin/ShortcutsNoConfirm/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. If you have a fix, device test report, or improvement, fork the repository and open a pull request, or open an issue with the `enhancement` tag.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/skfallin/ShortcutsNoConfirm/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/ShortcutsNoConfirm" alt="contrib.rocks image" />
</a>



<!-- LICENSE -->
## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

Theos and the iOS SDK are separate build dependencies and are not included in this repository or release.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

* GitHub: [skfallin](https://github.com/skfallin)
* Website: [https://torinz.it](https://torinz.it)
* Project Link: [https://github.com/skfallin/ShortcutsNoConfirm](https://github.com/skfallin/ShortcutsNoConfirm)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Theos](https://github.com/theos/theos)
* [theos/sdks](https://github.com/theos/sdks)
* [ipsw](https://github.com/blacktop/ipsw)
* Dopamine, ElleKit, and PreferenceLoader

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/ShortcutsNoConfirm.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/ShortcutsNoConfirm/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/ShortcutsNoConfirm.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/ShortcutsNoConfirm/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/ShortcutsNoConfirm.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/ShortcutsNoConfirm/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/ShortcutsNoConfirm.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/ShortcutsNoConfirm/issues
[license-shield]: https://img.shields.io/github/license/skfallin/ShortcutsNoConfirm.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/ShortcutsNoConfirm/blob/main/LICENSE
[Objective-C-badge]: https://img.shields.io/badge/Objective--C-3A95E3?style=for-the-badge&logo=apple&logoColor=white
[Objective-C-url]: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html
[Theos-badge]: https://img.shields.io/badge/Theos-2E3440?style=for-the-badge&logo=apple&logoColor=white
[Theos-url]: https://theos.dev/
[iOS-badge]: https://img.shields.io/badge/iOS_16.5.1-000000?style=for-the-badge&logo=ios&logoColor=white
[iOS-url]: https://www.apple.com/ios/
[Make-badge]: https://img.shields.io/badge/GNU_Make-A42E2B?style=for-the-badge&logo=gnu&logoColor=white
[Make-url]: https://www.gnu.org/software/make/
