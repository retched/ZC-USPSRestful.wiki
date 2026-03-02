The module is released in two forms.

_Encapsulated_ or _EPS_ refers to the module version that will be dropped in and installed in the ZenCart `zc_plugins` directory. ZenCart's Plugin manager will then manage this module's versioning going forward. As this module is a "catalog-side" module, and not an "admin-side" one, this will only work with ZenCart versions 2.x and newer. (For ZenCart 2.0.0 and ZenCart 2.0.1, you need to [make some file changes](https://gist.github.com/lat9/9deb64d3325081d18bb0db5534bcf142) for it to work right. If these are too much or too technical for you, use "Traditional".)

_Traditional_ or _noEPS_ refers to the version of the module that operates in the main directory of the cart installation. (This means you extract the contents of the Zip file and upload the `admin` and `includes` directories to your ZenCart. **DO NOT upload `zc_upload`.**) This version has the most backward compatibility, but cannot guarantee compatibility past ZenCart version 1.5.7 and PHP 7.x.

## Requirements

To start using this module, you will need a USPS\.com Online Account (Business Account preferred) and a ZenCart installation running at least ZenCart 1.5 or ZenCart 2.x. (There is a module being developed to work with older versions of ZenCart, but the main repo's main goal is to handle newer versions of ZenCart.)

## Overview

If you want to use the module as an **Encapsulated** module, meaning you want to handle upgrades and versioning via the admin area's "Plugins Manager", download the zip file, extract, and upload only the contents of the `zc_plugins` directory. You must then activate the module in the **Plugin Manager** by visiting the **Plugin Manager** in the admin area, then find the row for the USPSRestful module, and install it by following the prompts.

If you want to use the module as a **Non-Encapsulated** module, upload the contents of the `admin` and `includes` directories to the matching directories of your ZenCart installation. **NOTE**: Make sure to rename the `admin` folder to match the admin folder of your ZenCart installation. Going forward, to upgrade the module, unzip future editions into the same directories and overwrite all contents there. (If you made any changes to the files, you must manually make adjustments.)

### Take caution when copying folders!

**_Please take caution and do NOT unzip the entire folder into your ZenCart installation directory!_** Doing this will confuse your ZenCart installation! You must either install the module in its encapsulated form or its unencapsulated form.

### Note for ZenCart 1.5.8 and older users

If your site measures everything in inches and pounds (aka "imperial" units), you are good to go as is. However, if your site measures in either centimeters or kilograms, you **MUST** make a file change on the main uspsr.php file around lines 48 and 55. Be sure to read the instructions in the file before making the change. This is to ensure that your site dispatches the correct units to the USPS API system. (The module will convert everything to pounds and inches as necessary.) If you're on 2.0.0 and higher, do not make this change.

## Installing

Before you begin configuring the module, you will need USPS API credentials. (**NOTE:** You **CANNOT** use the WebTools API nor your USPS\.com Account username and password.  You must obtain API credentials before proceeding.)

### NEW! Obtaining credentials from USPS

(This process has changed since this document was created. If you already have your working API credentials, continue using those. **Do not delete your already existing API credentials!** If you do, you will have recreate the credentials and request another grant of elevated rates if you had them.)

1. Visit the [USPS Customer Onboarding Portal (COP)](https://cop.usps.com/cop-navigator?wf=API&showCC=false) and log in. (Make a **Business Account** if you have not already done so. **Personal Accounts DO NOT WORK**.)
   - This process is relatively straightforward. If you are making an account for the first time, be sure to note your **CRID or Company Record Identifier** and **Mailer ID (MID)** on the confirmation screen after your account's creation. (It will also be sent to you via email as confirmation. DO NOT DELETE THAT EMAIL.) You will need these numbers later in case you need to contact the USPS API Support Team. *(Yes, you DO need to enroll in a Payment Account but it will not be used in this module.)*
2. Once logged in, find the "*Enroll in SHIP/USPS API*" button on the following screen.
3. Then click the "Ship with APIs" button on the "Let's Get Started!".
4. Create an app by clicking on the "Developer Apps" tab on the next "USPS Developer Portal" page then finally click the "Add App" button.  
    - The name of the app can be whatever you'd like, but it's recommended that you name it after your site to keep track. (If you're installing this on behalf of someone else, put the client's storefront name.)
    - You do not need a callback URL for this module; it's not in use.
    - Be sure to request "`Public Access`" or "`Public Access I`". **NOTE:** This API has a SMALL quota of requests, 60 per hour, and may be too small for some. If you end up getting error messages like `429 - Too many requests`, this is why. All this means is that you must [[request to have a higher quota rate|Requesting a higher quota threshold]].
5. If all went well, you will see that a set of API credentials have been created for you. On this page, take down your Consumer Key and Secret. (Be careful with these and treat them like a password.) Copy these somewhere by clicking the clipboard and pasting it into a separate file or keep this tab open in your browser. (You will need these later.)
6. At this point, begin activating your module per the instructions below.

### Activating the module for ZenCart

With your app credentials created in the developer's dashboard of USPS\.com COP, you are now ready to begin setting up the module. You can find the module in the ZenCart Admin area under **Modules > Shipping**. (If you're using a Encasulated Install, active the module in **Modules > Plugin Manager** first.) Find the line that reads "United States Postal Service (RESTful)" and then "Install Module".

At this point, you can configure the USPS Module to your needs. **Be sure to insert your API credentials where prompted on the next screen.**

Make sure that your ZenCart Configuration has a valid configuration under **Configuration > Shipping/Packaging**. Namely, the "Postal Code" configuration, where your packages are being shipped from, as well as your measurement standard. (If you're running a ZenCart release before 2.0.0, be sure to read the point above about editing the module file.)

After that, be sure to select the services that you wish to offer during the quote. For a more comprehensive guide, be sure to read "[[Configurations Explained]]".

## Updating

From time to time, an update is released to the public that aims to resolve issues found within the code of the module. While releases will always be posted to the ZenCart Plugins Database, they will also be published on the GitHub repository Releases page. Updating the module is relatively straightforward.

### Updating the Encapsulated Version

To update the encapsulated version for the module, simply extract the new version into the `zc_plugins` directory. After you're done, log in to the Admin area and visit the Plugin Manager. Click the row for USPSRestful, and you will be notified that there is an Upgrade available. Simply click that button, and you're all done. (You don't have to do anything to your existing plugin settings; it will be retained.)

### Updating the Non-Encapsulated/Traditional Version (v1.5.8 and before)

**BACK UP YOUR CONFIGURATION FIRST!!** To update the non-encapsulated version, copy the same files you would as if you were installing it for the first time and overwrite all the files. If you made the change about which system of measurements you'll be using, you'll have to redo that same change.
