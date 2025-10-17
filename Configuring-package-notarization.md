<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/script2pkg_banner_github.png" width="879"><br/>

<br/>

Notarization is an additional safeguard against signed installer packages being modified by a malicious third party. The Apple notary service is an automated system that scans an installer package for malicious content and checks for code-signing issues, so notarization ensures that Apple has verified that the signed code is free of malicious content. For more information on notarization, please see the [FAQ](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Frequently-Asked-Questions) 

To use notarization with this app, you will need an app-specific password for the Apple ID of an Apple Developer account. This may be the same account which generated your Developer ID Installer certificate, but this is not required. For more information on this, please see the following link: [Customizing the notarization workflow](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow)

For more information on creating app-specific passwords, please see the following link:  [Sign in to apps with your Apple ID using app-specific passwords](https://support.apple.com/HT204397) 

To configure notarization, you will to do the following:

* Configure package signing:  [Configuring package signing](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Configuring-package-signing)
* If Xcode or the Xcode command line tools are not already installed, [install the necessary support tools](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Installing-support-tools).

Once the needed support tools have been installed, package signing has been configured and an app-specific password for the relevant Apple Developer account is available, use the following procedure to enable the app’s notarization options:

1. Launch the app.

<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_noselection.png" width="619">

2. Enable the `Sign packages` option.

<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_signing.png" width="619">

3. Enable the `Notarize packages` option. You will be prompted for the Apple ID of the Apple Developer account, as well as the app-specific password created for that account.

<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_notarizing_credentials.png" width="619">

4. The `Notarize packages` option will be enabled once the credentials have been entered.

<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_notarizing.png" width="619">

**Reverting to Default Settings**

To change back to the default setting, please use the procedure available via the link: [Removing notarization credentials](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Removing-notarization-credentials) 