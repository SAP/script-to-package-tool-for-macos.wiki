<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/script2pkg_banner_github.png" width="879"><br/>

<br/>

### What are installer packages?

[Please see the Glossary](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Glossary#installer-package).

### What is notarization?

[Please see the Glossary](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Glossary#notarization).

### What are payload-free installer packages?

[Please see the Glossary](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Glossary#payload-free-installer-package).

### What are installer package receipts?

[Please see the Glossary](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Glossary#installer-package-receipt).

### What if signing cannot be enabled?

If the **Sign packages** checkbox is grayed-out, please check if you have at least one valid Developer ID Installer certificate in your login Keychain.

### What if notarizing cannot be enabled? 

The **Notarize packages** checkbox is enabled if the **Sign packages** checkbox has been checked and if either a supported version of Xcode or the Command Line Tools for Xcode is installed on your Mac. If you have multiple versions of the Command Line Tools for Xcode installed, please make sure you have activated a supported version running the [xcode-select](https://www.manpagez.com/man/1/xcode-select/) command from Terminal.

### Why did notarization fail when I had additional installer packages or binaries included with my installer package?

If you want to create a notarized package that contains other packages or binaries, please make sure the packages or binaries are signed. Otherwise Apple will refuse to notarize your package.

### What if I'm not seeing notifications? 

Open System Settings or System Preferences, depending on your macOS version, and then select **Notifications**. Find _**Script2Pkg**_ in the list of applications and change the notification style to **Alerts**.

**Note:** If a large number of packages are built at once, a notification is not displayed for each generated package.