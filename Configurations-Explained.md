# Introduction

There are 26 total configurations that are available for the USPS Restful Module. This guide will tell you what each of the configuration setting changes as well as any developer side information that might need to be disclosed if any.

## List of Potential Configurations

* *USPSr Version*  
  Config Key: `MODULE_SHIPPING_USPSR_VERSION`  
  (Non-changeable, information only) The current version that you have installed of the module. If you see an old version listed here but you installed the newer version files, be sure that you either ran the upgrade via the Plugin Manager (encapsulated version) or that you uninstalled and reinstalled the module (non-encapsulated version).
* *Enable USPS Shipping*  
  Config Key: `MODULE_SHIPPING_USPSR_STATUS`  
  Enables the module (True) or disables the modules (False).
* *Full Name or Short Name*  
  Config Key: `MODULE_SHIPPING_USPSR_TITLE_SIZE`  
  Will attach the "full" name of the USPS to the display title or use the abbreviations.
* *API Consumer Key and Secret*  
  Config Keys: `MODULE_SHIPPING_USPSR_API_KEY` and `MODULE_SHIPPING_USPSR_API_SECRET`  
  The API Key and Secret that is being used to authenticate the module's access within the USPS system. This is **NOT** the same as the WebTools UserID and Password. You must get credentials from the new USPS Developer Center.
* *Quote Sort Order*  
  Config Keys: `MODULE_SHIPPING_USPSR_QUOTE_SORT`  
  How do you want the quotes to be displayed to the customer?  
  * `Unsorted` - Take the quotes as they are retrieved from the USPS quote system.
  * `Alphabetical` - Return the results alphabetically based on the name of the service.
  * `Price-LowToHigh` - Sort the result based on the final cost of the service, from lowest to highest. (default option)
  * `Price-HighToLow` - Sort the result based on the final cost of the service, from highest to lowest
* *Overall Handling Fee*  
  Config Keys: `MODULE_SHIPPING_USPSR_HANDLING_DOMESTIC` and `MODULE_SHIPPING_USPSR_HANDLING_INTL`  
  Enter the handling fee for using this service. This will be added on top of the quotes retrieved from USPS. There is one setting for Domestic (US only) and another for International shipments. This value is combined with the *Handling Per Order or Per Box*.
* *Handling Per Order or Per Box*  
  Config Keys: `MODULE_SHIPPING_USPSR_HANDLING_METHOD`  
  How do you want the Handling Fee to apply? Either per order (meaning the amount you entered for the Handling Fee) or per box? (ZenCart will calculate roughly how many boxes your order will need (by weight) and will multiple the handling fee by the total number of boxes and add that to the quote.) (If ZenCart divides the order by weight, the quote will be divided by weight and the result quotes will be multiplied by the total number of boxes. See "[[How Quotes Are Calculated]]".)
* *(Sales) Tax Class*  
  Config Key: `MODULE_SHIPPING_USPSR_TAX_CLASS`  
  What is the sales tax class that should be applied to the quote? In some states, the shipping fees are considered taxable. The sales tax is calculated by an order total module. If you choose a sales tax class here, that sales tax class will add the shipping module onto its taxable total and will calculate the tax later. A list of sales tax classes that you provided Zen Cart will be provided here. Simply choose the one that best fits.
* *(Sales) Tax Basis*  
  Config Key: `MODULE_SHIPPING_USPSR_TAX_BASIS`  
  Where should the basis of determining if the sales tax applies be?  
  `Shipping` - Based on the customer's Shipping Address  
  `Billing` - Based on the customer's Billing address  
  `Store` - Based on Store address if Billing/Shipping Zone equals Store zone  
* *Shipping Zone*  
  Config Key: `MODULE_SHIPPING_USPSR_ZONE`  
  To where should this shipping module be offered? For example, if you list United States, only delivery addresses going to the United States will be displayed quotes.
* *Packaging Class - Media Mail*  
  Config Key: ~~`MODULE_SHIPPING_USPSR_PROCESSING_CLASS`~~ (originally),  `MODULE_SHIPPING_USPSR_MEDIA_CLASS` (currently)
  "Machinable" means a mail piece designed and sized to be processed by automated postal equipment. Typically this is rigid mail, that fits a certain shape and is within a certain weight (no more than 25 pounds for Media Mail). If your normal packages are within these guidelines, set this flag to "Machinable". Otherwise, set this to "Nonstandard". (If your customer order's total weight or package size falls outside this limit, regardless of the setting, the module will set the package to "Nonstandard".)
* *Packaging Class - Dimensional Pricing*  
  Config Key: `MODULE_SHIPPING_USPSR_DIMENSIONAL_CLASS`  
  Are your packages typically rectangular?  
  
  "Rectangular" means a mail piece that is a standard four-corner box shape that is not significantly curved or oddly angled. Something like a typical cardboard shipping box would fit this. If you use any kind of bubble mailer or poly mailer instead of a basic box, you should choose Nonrectangular. Typically this would only really apply under extreme quotes like extra heavy or extra big packages.  
* *Display Transit Time*  
  Config Key: `MODULE_SHIPPING_USPSR_DISPLAY_TRANSIT`  
  Do you want to display the estimated delivery time (in whole days, based on USPS estimates), estimated delivery date (based on calculations made by the USPS as part of the quote) or neither. This will work only for domestic orders. International orders will not display anything as the USPS cannot guarantee service outside of the US.
* *Packaging Class - Cubic Pricing*  
  Config Key: `MODULE_SHIPPING_USPSR_CUBIC_CLASS`
  How would you class the packaging of your items?  
  
  "Non-Soft" refers to packaging that is rigid in shape and form, like a box.  
  
  "Soft" refers to packaging that is usually cloth, plastic, or vinyl packaging that is flexible enough to adhere closely to the contents being packaged and strong enough to securely contain the contents.  
  
  Choose the style that best fits how you (on average) ship out your packages. *This selection only applies to Cubic Pricing such as Ground Advantage Cubic, Priority Mail Cubic, Priority Mail Express Cubic.*
* *Squash Alike Methods Together*  
  Config Key: `MODULE_SHIPPING_USPSR_SQUASH_OPTIONS`  
  If you are offering Priority Mail and Priority Mail Cubic or Ground Advantage and Ground Advantage Cubic in the same quote, do you want to "squash" them together and offer the lower of each pair?  
  
  This will only work if the quote returned from USPS has BOTH options (Cubic and Normal) in it, otherwise it will be ignored.
* *Display Transit Time*
  Config Key: `MODULE_SHIPPING_USPSR_DISPLAY_TRANSIT`  
  Would you like to display an estimated delivery date (ex. "est. delivery: 12/25/2025") or estimate delivery time (ex. "est. 2 days") for the service? This is pulled from the service guarantees listed by the USPS. If the service doesn't have a set guideline, no time quote will be displayed. NOTE: Since v1.5.3, any handling time will be added on top of these.

  Only applies to US based deliveries.
* *Handling Time*  
  Config Key: `MODULE_SHIPPING_USPSR_HANDLING_TIME`  
  Enter in whole numbers of days the amount of time it will take you to dispatch packages to the US Postal Service. This will be added on to the dispatch date estimate that is sent apart of the "Standards" request.
* *Typical Package Dimmensions (Domestic and International)*  
  Config Key: `MODULE_SHIPPING_USPSR_DIMMENSIONS` for packages or `MODULE_SHIPPING_USPSR_LTR_DIMMENSIONS` for letters 
  This value holds the length, width, and height measurements of your average packages/letters. This does not have to match the ACTUAL size of your order. You could send out packages of various sizes, that's fine. This is generally the middle size of your packages. You're using this solely to build a quote. There is one set of measurements available for Domestic and International shipments and letters.
  
  *NOTE*: If you EVER change the measurement standard of your site, you MUST come back here and change these values. It will not be done automatically.
* Packaging Class - Letters  
  Config Key: `MODULE_SHIPPING_USPSR_LTR_PROCESSING`
  How would you class the packaging of your letters?

  "Letters" refers to packaging that is rigid in shape and form, like a plain white envelope (#10). A letter is a rectangular piece no more than 6.125" by 11.5" with a thickness no greater than .25" inches. (Anything greater than this or smaller than the minimums will be treated as non-machineable.)  
  
  "Flats" typically refer to large envelopes, newsletters, and magazines. Flats must be no greater than 12 inches by 15 inches with a thickness no greater than .75 inches.  
  
  "Cards" plainly mean simple postcards with specific measurements.  
  
  Choose the style that best fits how you (on average) ship out your packages.  
  _This selection only applies to First Class Mail Letters and First Class Mail International Letters._
* *Shipping Methods*  
  Config Key: `MODULE_SHIPPING_USPSR_TYPES`  
  This is an array of all the shipping methods that you wish to offer to the customer while using USPS. You can also set a minimum and maximum weight that determines whether or not to show the rate to the customer if the shopping cart's total weight (items + tare) is within the given limits. Additionally, you can give each method a separate handling surcharge.  
  
  *NOTE*: If you EVER change the shipping measurements of your cart, you MUST come back here and change these values. It will not be done automatically.
* *Categories to Exclude for Media Mail*  
  Config Key: `MODULE_SHIPPING_USPSR_MEDIA_MAIL_EXCLUDE`  
  This is a comma-separated array of category IDs that should not be allowed to ship under Media Mail. If an item is a part of one of these categories, then Media Mail should NOT be offered.
* *Zip Codes Allowed for USPS Connect Local*  
  Config Key: `MODULE_SHIPPING_USPSR_CONNECT_LOCAL_ZIP`  
  This is a comma-separated array of ZIP Codes to offer USPS Connect Local (primarily a service where you arrange to have the package tendered to the DESTINATION zip code of the item). This allows you to define which Zip Codes to offer the service. Remember, that USPS Connect is only available when buying postage from the US Postal Service directly through their website and ONLY through an activated USPS\.com Business account with USPS Local enabled. (You won't be able to find it on services like Stamps\.com or PirateShip.)
* *Shipping Add-ons (Domestic and International)*  
  Config Key: `MODULE_SHIPPING_USPSR_DMST_SERVICES`, `MODULE_SHIPPING_USPSR_INTL_SERVICES`, `MODULE_SHIPPING_USPSR_DMST_LETTER_SERVICES`
  This is a simple checkbox list of extra services to offer to your customers. Some selections may cause services to be removed due to limitations set by USPS. There is a separate list of available services for domestic, international and letter services.
* _Machineability Flags (First Class Mail Letter)_  
  Config Key: `MODULE_SHIPPING_USPSR_LTR_MACHINEABLE_FLAGS`  
  When sending items via USPS First-Class Mail, check below if any applies to the typical method of how you send your orders.  

  * Polybagged: Is the letter/flat/card polybagged, polywrapped, enclosed in any plastic material, or has an exterior surface made of a material that is not paper. Windows in envelopes made of paper do not make mailpieces nonmachinable. Attachments allowable under applicable eligibility standards do not make mailpieces nonmachinable.
  * ClosureDevices: Does the letter/flat/card have clasps, strings, buttons, or similar closure devices?
  * LooseItems: Does the letter/flat/card contain items such as pens, pencils, keys, or coins that cause the thickness of the mailpiece to be uneven; or loose keys or coins or similar objects not affixed to the contents within the mailpiece. Loose items may cause a letter to be nonmailable when mailed in paper envelopes.
  * Rigid: Is the letter/flat/card too rigid?
  * SelfMailer: Is your item a folded self-mailer?
  * Booklet: Is the letter/flat/card a booklet?
* *Pricing Levels*  
  Config Key: `MODULE_SHIPPING_USPSR_PRICING`  
  What pricing levels should be offered to your customers?  
  `Retail` - This is the price as if you went to the counter at the post office and bought the postage for your package.  
  `Commercial` - This is the price if you're buying label online via an authorized USPS reseller or through Click-N-Ship on a Business account.  
  `Contract` - If you have a negotiated service agreement with the USPS, select Contract. Then be sure to specify what kind of contract and the number of the contract you have in the options below.  
* *NSA Contract Type*  
  Config Key: `MODULE_SHIPPING_USPSR_CONTRACT_TYPE`  
  What kind of payment account do you have with the US Postal Service? This requires set up with the USPS and should ONLY be used if you have valid credentials. You should also enter the account number in the USPS Account Number (`MODULE_SHIPPING_USPSR_ACCT_NUMBER`) field if you're using either of these three options.  
  `EPS` - Enterprise Payment System. You can find out more about the EPS on the [USPS Postal Pro site](https://postalpro.usps.com/EPS).  
  `Permit` - If you have a Mailing Permit whcih would entitle you a special discount on postage pricing, choose this option.   
  `Meter` - If you have a licensed postage meter that grants you a special discount with the USPS, choose this option.  
* *Send cart total as part of quote?*
  Config Key: `MODULE_SHIPPING_USPSR_DISPATCH_CART_TOTAL`
  As part of the quoting process, you can send the customer's order total to the USPS API for it to calculate Insurance and eligibility for international shipping. (The USPS puts a limit on how much merchandise can be sent to certain countries and by certain methods.) If you choose "No", the module will send a cart value of $5 to be processed.

  CAUTION: If you don't send the total, your customer will not receive inaccurate price details from the USPS and you may end up paying more for the actual postage.
* *Debug Mode*  
  Config Key: `MODULE_SHIPPING_USPSR_DEBUG_MODE`  
  This enables logging by log file to be turned on and off. This should be used to report problems with the module to the repository. Be sure to turn it off as a file will be generated with each and EVERY request made to the USPS.  
* *Sort Order (Module)*  
  Config Key: `MODULE_SHIPPING_USPSR_SORT_ORDER`  
  This will determine which order should the module as a whole be sorted when providing quotes to the customer. If two items share the same sort order, the modules will be sorted by using their name.  
