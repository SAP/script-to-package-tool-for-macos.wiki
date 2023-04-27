## Configuring package notarization

Notarization is an additional safeguard against signed installer packages being modified by a malicious third party. The Apple notary service is an automated system that scans an installer package for malicious content and checks for code-signing issues, so notarization ensures that Apple has verified that the signed code is free of malicious content. For more information on notarization, please see the [FAQ](https://LINK/) 

To use notarization with this app, an app-specific password for the Apple ID of an Apple Developer account. This may be the same account which generated your Developer ID Installer certificate, but this is not required. For more information on this, please see the following link: [Customizing the notarization workflow](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow)

For more information on creating app-specific passwords, please see the following link:  [Sign in to apps with your Apple ID using app-specific passwords](https://support.apple.com/HT204397) 

To configure notarization, you will first need to configure package signing:  [Configuring package signing](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Configuring-package-signing) 

Once package signing has been configured and an app-specific password for the relevant Apple Developer account is available, use the following procedure to enable the app’s notarization options:

1. Launch the app.

![mainwindow_noselection](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_noselection.png)

2. Enable the `Sign packages` option.

![mainwindow_signing](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_signing.png)

3. Enable the `Notarize packages` option. You will be prompted for the Apple ID of the Apple Developer account, as well as the app-specific password created for that account.

![mainwindow_notarizing_credentials](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_notarizing_credentials.png)

4. The `Notarize packages` option will be enabled once the credentials have been entered.

![mainwindow_notarizing](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_notarizing.png)

**Reverting to Default Settings**

To change back to the default setting, please use the procedure available via the link: [Removing notarization credentials](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Removing-notarization-credentials) 