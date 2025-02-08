# Getting started

The module is released in two forms.

_Encapsulated_ or _EPS_ refers to the version of the module that will be dropped in and installed to the ZenCart `zc_plugins` directory. As this is a "catalog-side" module, this will only work with ZenCart's 1.5.8, 2.x, and all newer versions.

_Non-encapsulated_ or _noEPS_ refers to the version of the module that operates in the main directory of the cart installation. (Meaning you extract the contents of the Zip file into the root directory directly.) This version has the most backwards compatibility but cannot guarantee accuracy past ZC version 1.5.8 and PHP 7.x.

## Requirements

In order to start using this module you will need the following:

- ZenCart 1.5.8, ZenCart 2.0.x, ZenCart 2.1.x installed
- A USPS\.com Online Account (Business Account preferred)

## Overview

If you are using the Encapsulated module, meaning you downloaded the zip file and unzipped it to the `zc_plugins` directory, you must activate it in the **Plugin Manager**. To do this, simply visit the **Plugin Manager**, find the row for the USPS Restful module, and install it.

If you are using the non-encapsulated module, proceed with the rest of the directions.

## Installing

After installing the files, you are ready to begin setting up the module. To start you need to obtain API credentials.

### Obtaining credentials from USPS

1. Visit the [USPS Developers Center](https://developers.usps.com/) and log in. (Make a **Business Account** if you have not already done so.)
2. Once logged in, visit the "Apps" tab at the top of the screen.
3. Create an app by click on the "Add App" button.
   - The name of the app can be whatever you'd like, but it's recommended that you name it after your site to keep track. (If you're installing this on behalf of someone else, put the client's storefront name.)
   - You do not need a callback URL.
   - Be sure to request "Public Access I"
4. On the next screen, find the "App" you just created credentials for and click its name.
5. Here you will see the Consumer Key and Secrets, obfubiscated. You will need each of these for the module. Click on the clipboard icon to copy that value to your clipboard or click the eye icon to display the unobfubiscated value.
6. Copy your Consumer Key and visit the [Business Customer Onboarding Portal](https://cop.usps.com/navigator?wf=apisonboarding&callback=https:%2F%2Fdevelopers.usps.com) and paste the Consumer Key from the App you just made or the app that you will be using and paste it there. (This will activate that API Credential with any kind of special discounted rates that are to be applied.)

### Activating the module to ZenCart

With your app created in the developers dashboard of USPS\.com, you are now ready to begin setting up the module. You can find the module in the ZenCart Admin area under **Modules > Shipping**. Find the line that reads "United States Postal Service (RESTful)" and then "Install Module".

At this point you can begin configuring the USPS Module to your neededs. **Be sure to insert your API Credentials where prompted on the next screen.**

Additionally, make sure that your ZenCart Configuration under Configuration > Shipping/Packaging. Namely, the "Postal Code" configuration where your packages are being shipped from. This must be a United States postal code (either five digit or nine digit form).

Be sure to select the services that you wish to offer during the quote. For a more comprehensive guide, be sure to read "[[Configurations Explained]]".

## Updating

From time to time an update is released to the public that aims to resolve issues found within the code of the module. While releases will always be posted to the ZenCart Plugins Database, they will also be published on the GitHub repository Releases page. Updating the module is relatively straightforward.

### Encapsulated Version

To update the encapsulated version for the module, simply extract the new version into the `zc_plugins` directory. After you're done, log in to the Admin area and visit the Plugin Manager. Click the row for USPSRestful and you will be notified there is an Upgrade available. Simply click that button and you're all done. (You don't have to do anything to your existing plugin settings, it will be retained.)

### Non-Encapsulated Version

The process is a bit more involved.

0. **BACKUP YOUR CONFIGURATION!!** You will need to write down your all of your settings. (You can copy the text on the module info page. You will need recopy the API credentials.)
1. Remove the old module by clicking the "Remove Module" button on the module line.
2. When you're done, if you haven't already installed the new version, do so now by copying the files according to the instructions above.
3. When done with the copying, reinstall the module and reset the configuration to your liking.

_This process will be changed in a future updaate._
