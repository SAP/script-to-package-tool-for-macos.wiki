## Creating signed packages

To create a signed payload-free package using this app, you will need these things:
 
* The app
* [The app configured for signing](https://github.com/SAP/script-to-package-tool-for-macos/wiki/Configuring-package-signing)
* A script

Once you have all items available, please use the procedure to create a signed payload-free package:

 

1. Launch the app.

![mainwindow_noselection](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_noselection.png)



2. Select the `Sign packages` option.

![mainwindow_signing.png](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_signing.png)


3. Click the `Select scripts`button.

4. In the window which appears, select the script(s) you want to use and click the  `Build` button.

![mainwindow_choosescript](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/mainwindow_choosescript.png)

5. Installer package(s) will be created and stored in the same location as the script(s) which were selected. Each installer package will have the same name as the source script.

![finder_package](https://github.com/SAP/script-to-package-tool-for-macos/blob/main/readme_images/finder_package.png)