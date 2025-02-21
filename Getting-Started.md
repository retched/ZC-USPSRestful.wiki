The module is released in two forms.

_Encapsulated_ or _EPS_ refers to the module version that will be dropped in and installed in the ZenCart `zc_plugins` directory. As this is a "catalog-side" module, this will only work with ZenCart's 1.5.8, 2.x, and all newer versions.

_Non-encapsulated_ or _noEPS_ refers to the version of the module that operates in the main directory of the cart installation. (This means you extract the contents of the Zip file into the root directory directly.) This version has the most backward compatibility but cannot guarantee accuracy past ZC version 1.5.8 and PHP 7.x.

## Requirements

To start using this module you will need a USPS\.com Online Account (Business Account preferred) and a ZenCart installation running at least ZenCart 1.5 or ZenCart 2.x.

## Overview

If you are using the Encapsulated module, meaning you downloaded the zip file and unzipped it to the `zc_plugins` directory, you must activate it in the **Plugin Manager**. To do this, simply visit the **Plugin Manager**, find the row for the USPS Restful module, and install it.

If you are using the non-encapsulated module, upload the contents of the `catalog` directory to the root directory of your ZenCart installation. **NOTE**: Make sure to rename the `admin` folder to match the admin folder of your ZenCart installation.

### Note for ZenCart 1.5.8 and older users

If your site measures everything in inches and pounds (aka "imperial" units), you are good to go as is. However, if your site measures in either centimeters or kilograms, you **MUST** make a file change on the main uspsr.php file around lines 48 and 55. Be sure to read the instructions in the file before making the change. This is to ensure that your site dispatches the correct units to the USPS API system. (The module will convert everything to pounds and inches as necessary.)

## Installing

Before you begin configuring the module, you will need USPS API credentials. (**NOTE:** You **CANNOT** use the WebTools API nor your USPS\.com Account username and password.  You MUST obtain API credentials before proceeding.)

### Obtaining credentials from USPS

1. Visit the [USPS Developers Center](https://developers.usps.com/) and log in. (Make a **Business Account** if you have not already done so.)
2. Once logged in, visit the "Apps" tab at the top of the screen.
3. Create an app by clicking on the "Add App" button.  
    * The name of the app can be whatever you'd like, but it's recommended that you name it after your site to keep track. (If you're installing this on behalf of someone else, put the client's storefront name.)
    * You do not need a callback URL.
    * Be sure to request "Public Access I"

4. On the next screen, find the "App" you just created credentials for and click its name.
5. Here you will see the Consumer Key and Secrets, obfuscated. You will need each of these for the module. Click on the clipboard icon to copy that value to your clipboard or click the eye icon to display the unobfuscated value.
6. Copy your Consumer Key and visit the [Business Customer Onboarding Portal](https://cop.usps.com/navigator?wf=apisonboarding&callback=https:%2F%2Fdevelopers.usps.com) and paste the Consumer Key from the App you just made or the app that you will be using and paste it there. (This will activate that API Credential with any kind of special discounted rates that are to be applied.)

### Activating the module to ZenCart

With your app created in the developer's dashboard of USPS\.com, you are now ready to begin setting up the module. You can find the module in the ZenCart Admin area under **Modules > Shipping**. Find the line that reads "United States Postal Service (RESTful)" and then "Install Module".

At this point, you can configure the USPS Module to your needs. **Be sure to insert your API Credentials where prompted on the next screen.**

Make sure that your ZenCart Configuration has a valid configuration under **Configuration > Shipping/Packaging**. Namely, the "Postal Code" configuration where your packages are being shipped from as well as your measurement standard. (If you're running a ZenCart older than 2.0.0, be sure to read the point above about editing the module file.

After that, be sure to select the services that you wish to offer during the quote. For a more comprehensive guide, be sure to read "[[Configurations Explained]]".

## Updating

From time to time an update is released to the public that aims to resolve issues found within the code of the module. While releases will always be posted to the ZenCart Plugins Database, they will also be published on the GitHub repository Releases page. Updating the module is relatively straightforward.

### Encapsulated Version

To update the encapsulated version for the module, simply extract the new version into the `zc_plugins` directory. After you're done, log in to the Admin area and visit the Plugin Manager. Click the row for USPSRestful and you will be notified there is an Upgrade available. Simply click that button and you're all done. (You don't have to do anything to your existing plugin settings, it will be retained.)

### Non-Encapsulated Version (v1.0.0 and before)

0. **BACK UP YOUR CONFIGURATION!!** You will need to write down all of your settings. (You can copy the text on the module info page. You will need recopy the API credentials.)
1. Remove the old module by clicking the "Remove Module" button on the module line.
2. When you're done, if you haven't already installed the new version, do so now by copying the files according to the instructions above.
3. When done with the copying, you can go ahead and reinstall the module and reset the configuration to your liking.

### Non-Encapsulated Version (v1.1.0+)

You can drop the new files into the appropriate directories and the module will handle the rest.

