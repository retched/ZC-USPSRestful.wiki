As mentioned, the USPS defaults you to making no more than 60 requests per hour using the basic API credentials that you have created. If you noticed that you are getting `429 - Too many requests` errors, you must request a higher threshold to overcome this.

This process involves you sending in a service ticket to the [Email Us](https://emailus.usps.com/s/web-tools-inquiry) page on the USPS Website. From there, you'll be make a request with the following details:

- Provide your username to USPS.com (this is your REGULAR username, not the API credential)
- Choose "Price Calculator APIs" and "Error Messages"
- The date, or close approximation, of when the error message was discovered.
- For "Additional information" provide them this:  
  ```
  * Your Name
  * Company Name
  * Contact Phone Number
  * Developer Portal Username
  * Developer Portal App Name
  * URL being called: apis.usps.com
  * Consumer Key/client_id
  * Customer Registration ID (CRID)
  * Mailer ID (MID)
  * Country
  * ZIP Code
  ```
  **Do not** include your Consumer Secret (client_secret).

They will follow up with you in a few days with some follow-up questions. Some of the follow-up questions may be:

> What APIs are you requesting access to/a quota increase for?  Domestic Prices, International Prices, Service Standards, and International Service Standards.  
> What is your legacy USPS Web Tools UserID (if you have one)?  
> What is your consumer key?  
> What is your CRID (if you have one)?  
> What is your estimated maximum daily API request volume at peak?  
> If you are not developing your own solution, what 3rd party software/plugin are you using to access our APIs?  
> Are you accessing the APIs on behalf of your own merchandise shipments? 
> How are you generating your shipping labels today?  
> How would access to the APIs enhance your shipping process today?  
> Please provide a list of at least 20 recent example tracking numbers for which you would like to use the API.  

Be honest with your answers. Estimate where you can and if you don't have tracking numbers (which you might not), don't worry about it. I have provided the first answer because the module does need those four API paths.