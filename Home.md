![ZC-USPSRestful](https://socialify.git.ci/retched/ZC-USPSRestful/image?custom_description=This+module+provides+sellers+the+ability+to+offer+US+Postal+Service+shipping+rates+to+their+customers+during+checkout.&description=1&font=Inter&forks=1&issues=1&language=1&name=1&owner=0&pattern=Signal&pulls=1&stargazers=1&theme=Auto)

Welcome to the USPS RESTful API for ZenCart module Wiki!

This wiki is dedicated to the ZenCart Module, USPS RESTful (USPSr). USPSr is a shipping module for ZenCart that allows ZenCart storeowners to offer USPS services and shipping rates based on their customers' shopping carts during checkout. The module retrieves the prices by creating an OAuth based connection to the USPS RESTful servers and then retrieving them in a way to be used by ZenCart.

This module is different from the original USPS module in that in order to authenticate in, you must have a [USPS.com account](https://reg.usps.com/entreg/RegistrationAction_input) to sign up for the OAuth API. While a personal account will work, it's strongly recommended that you make a separate account for your business. (Your WebTools Username and Password will **NOT** work with this module.)

This module is provided since the WebTools API from USPS will eventually be [deprecated](https://github.com/lat9/usps/issues/49).  At the current time, you can continue to use the WebTools module if that still works for you.

## Downloads

- ZenCart Plugin Database: [Plugin Listing](https://www.zen-cart.com/downloads.php?do=file&id=2395)
- GitHub Repository: [Release Pages](https://github.com/retched/ZC-USPSRestful/releases)

## Getting started

If you are using the Encapsulated module, meaning you downloaded the zip file and unzipped it to the `zc_plugins` directory, you must activate it in the **Plugin Manager**. To do this, simply visit the Plugin Manager, find the row for the USPS Restful module, and install it.

If you are using the non-encapsulated version, simply unzip the zip folder into your installation directory as directed in the readme.
