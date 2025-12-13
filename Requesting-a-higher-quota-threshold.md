As mentioned, the USPS defaults you to making no more than 60 requests per hour using the basic API credentials that you have created. If you noticed that you are getting `429 - Too many requests` errors, you must request a higher threshold to overcome this.

This process involves you sending in a service ticket to the [Email Us](https://emailus.usps.com/s/web-tools-inquiry) page on the USPS Website. From there, you'll be make a request with the following details:

- Provide your username to USPS.com (this is your REGULAR username, not the API credential)
- Choose "Price Calculator APIs" and "Error Messages"
- The date, or close approximation, of when the error message was discovered.
- For Additional Information provide them this:  
  ```
  > * Your Name
  > * Company Name
  > * Contact Phone Number
  > * Developer Portal Username
  > * Developer Portal App Name
  > * URL being called: apis.usps.com
  > * Consumer Key/client_id
  > * Customer Registration ID (CRID)
  > * Mailer ID (MID)
  > * Country
  > * ZIP Code
  ```
  **Do not** include your Consumer Secret (client_secret).

They will follow up with you in a few days with some follow up questions. Be honest with your answers. One of the following questions may be