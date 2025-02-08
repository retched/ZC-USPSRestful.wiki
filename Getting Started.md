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

### Activating the module to ZenCart

With your app created in the developers dashboard of USPS\.com, you are now ready to begin setting up the module. You can find the module in the ZenCart Admin area under **Modules > Shipping**. Find the line that reads "United States Postal Service (RESTful)" and then "Install Module".

At this point you can begin configuring the USPS Module to your neededs. **Be sure to insert your API Credentials where prompted on the next screen.**

Additionally, make sure that your ZenCart Configuration under Configuration > Shipping/Packaging. Namely, the "Postal Code" configuration where your packages are being shipped from. This must be a United States postal code (either five digit or nine digit form).

Be sure to select the services that you wish to offer during the quote. For a more comprehensive guide, be sure to read "[[Configurations Explained]]".

