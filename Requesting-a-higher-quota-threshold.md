The USPS API defaults you to making no more than ~~60 requests per hour~~ 10,000 requests per day using the basic API credentials ("Public Support I" or "Public Support") that you have created. If you noticed that you are getting `429 - Too many requests` errors, you must request a higher threshold to overcome this.

> ### Update about API quotas
> The USPS has upgraded all API authorizations to have a cap of at least 10,000 requests per day. If you are still receiving `429 - Too Many Requests` errors after this, you're definitely going to have to explain why is that so and explain why. This guide is still relevant as to how to requisition more API requests. If you were pointed here from the module, it is safe to ignore that warning for now. (It will be removed in the next version.)

This process involves you sending in a service ticket to the [Email Us](https://emailus.usps.com/s/usps-APIs) page on the USPS Website. From there, make a request with the following details:

- Provide your username to USPS.com (this is your REGULAR username, not the API credential)
- Choose the following options:
    - "Can you tell us more about your API issue?" Choose "API Issue/Error"
    - "Please provide some additional details" Choose "429 - Quota"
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
  **Do not** include your Consumer Secret (`client_secret`).
- Continue on to the next page and provide your contact information (preferably matching the details of the USPS account). 
- Review and confirm your submission in the following steps.

They will follow up with you in a few days with some follow-up questions.

----

Here is what that message looks like:

> The different API products are Public Access and Shipping Suite.  
>   
> Public Access includes OAuth, Address, Service Standards, Domestic Prices, International Prices, Shipping Options, >   Locations, Tracking  
> Shipping Suite includes Public Access, + Labels, +Payments, +Carrier Pickup, +SCAN Form, +Containers  
>   
> The entire API Catalog & Documentation can be found on the Developers Portal here: https://developers.usps.com/apis  
>   
> Please provide the following information along with the API Product you would like.  
>   
>   
> Your Name:  
> Company Name:  
> Company Address:  
> Company Contact Phone #:  
> API Product Requested: **Public Support**   
> USPS.com Business (or BCG) Username:  
> Legacy or WebTools UserId (if unknown put n/a)  
> Developers Portal App Name:  
> Consumer Key (Client ID):  
> What product is listed in your App?  
> Approximate API calls per day?  
> Customer Registration ID (CRID):  
> Mailer ID (MID):  
> What is your USPS Contract number if you have one (otherwise N/A)?  
> (Required for Shipping Suite) Enterprise Payment Account (EPS) #:  
> What software or plugin are you using to access the APIs (or a homegrown solution)? ZenCart USPS Shipping (RESTful) (<https://www.zen-cart.com/downloads.php?do=file&id=2395>)  

When replying, be honest with your answers. Estimate where you can and as needed. If you happen to have your old WebTools UserID, GREAT. If not put n/a. I have provided the answer to the question about API Product because the module does only this API product (it does not need Shipping Suite) as well as what software or plugin you're using.