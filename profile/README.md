# XAppTools

[**XAppStudio**](https://github.com/XAppTools/XAppStudio) lets you build, inspect, sign, and install iOS apps on **Windows and Linux**. Use the desktop app or the command line.

[Build XAppStudio from source](https://github.com/XAppTools/XAppStudio#build-from-source) · [Read the guides](https://github.com/XAppTools/XAppStudio#guides)

## Get started

- **[Install an IPA](https://github.com/XAppTools/XAppStudio#install-an-ipa)** — Review the app’s permissions, sign it with your certificate and provisioning profiles, then install it on your iPhone over USB.
- **[Build an iOS app](https://github.com/XAppTools/XAppStudio#build-an-ios-app)** — Check the requirements for your project and build from source.
- **[Use the command line](https://github.com/XAppTools/XAppStudio#command-line)** — Run XAppStudio from a terminal or script.

## Rust components

| Component | Purpose |
| --- | --- |
| [xactool](https://github.com/XAppTools/xactool) | Compile iOS asset catalogs. |
| [xibtool](https://github.com/XAppTools/xibtool) | Compile Interface Builder resources. |
| [xcoreml](https://github.com/XAppTools/xcoreml) | Compile Core ML resources. |
| [xsigner](https://github.com/XAppTools/xsigner) | Handle Apple authentication, provisioning, and app signing. |
| [xdevice](https://github.com/XAppTools/xdevice) | Connect to iOS devices over USB, manage developer images, and mirror the screen. |
| [xstore](https://github.com/XAppTools/xstore) | Store accounts locally and protect secrets. |
| [xlocale](https://github.com/XAppTools/xlocale) | Compile translations and select the interface language at runtime. |
