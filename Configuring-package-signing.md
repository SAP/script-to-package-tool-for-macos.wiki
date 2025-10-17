<img src="https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/script2pkg_banner_github.png" width="879"><br/>

<br/>

To sign an installer package using a code signing certificate, you will need a  Developer ID Installer  certificate installed in a keychain on your Mac. 

Apple has provided documentation on how to obtain and install  Developer ID  certificates: [Create Developer ID certificates](https://developer.apple.com/help/account/create-certificates/create-developer-id-certificates)

If you have Xcode installed, you may use it for creating and managing code signing certificates.  Apple has provided documentation on how to obtain and install  Developer ID  certificates using Xcode: [Manage signing certificates](https://help.apple.com/xcode/mac/current/#/dev154b28f09)

 

Once the  Developer ID Installer  certificate is installed in a keychain on your Mac, it should be listed next to  Development team:  in the main app window.

![mainwindow_noselection](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_noselection.png)


**Reverting to Default Settings**

To change back to the default setting, remove the  Developer ID Installer  certificate from the keychain on your Mac.