Dolphin includes built-in support for reCAPTCHA to help keep bots and spammers at bay. While it won't keep all spam out, it can greatly reduce the number of registrations, and make site management easier.

reCAPTCHA is enabled by default on new installs, but it won't work until it's setup - this means creating and adding an API key from Google. Until then, users can't join or use the contact form (see: [Disabling reCAPTCHA](#) - not recommended!).

First, we'll need to create an API key. This requires a Google account, as reCAPTCHA is a Google service. You can create an API key by logging onto: [https://www.google.com/recaptcha/intro/index.html](https://www.google.com/recaptcha/intro/index.html)

Look for the blue "Get reCAPTCHA" button in the header and click it:

![Screen Shot 2016-02-09 at 10.26.36 PM.png](http://i.imgur.com/G0Bms9M.jpg)

If you're not all ready logged in, you'll be asked to login or to create a new Google account. You may be brought back to the reCAPTCHA homepage after logging in - don't worry, just reclick the "Get reCAPTCHA" button.

You should see a form to "Register a new site":

![Screen Shot 2016-02-09 at 10.30.37 PM.png](http://i.imgur.com/hxAxtLP.png)

Fill in the form with a Label (e.g., "My Community") and the Domains that will be using the key. You should only enter the FQDN (fully qualified domain name), without the www prefix or any subdomains - the domain itself is enough:

![Screen Shot 2016-02-09 at 10.33.30 PM.png](http://i.imgur.com/xjvxzWU.png)

You should leave "Send alert to owners" checked to be notified about any issues with the key or unusual site traffic.

Next, click the blue "Register" button.

You now have a shiny new reCAPTCH API key! Scroll down the page until you see the "Adding reCAPTCHA to your site" section. Look for the "Site key" and "Secret key"... keys:

![Screen Shot 2016-02-09 at 10.37.12 PM.png](http://i.imgur.com/lVaPDSU.png)

Now switch over to Dolphin and open the Administration Panel => Settings => Advanced Settings => Security. Dolphin all ready includes all the necessary code for reCAPTCHA integrated, so all that's needed is to add the keys:

![Screen Shot 2016-02-09 at 10.39.14 PM.png](http://i.imgur.com/dDTOAka.png)

Enter in the two reCAPTCHA fields:

* ReCAPTCHA Public Key: Your Site key
* reCAPTCHA Private Key: Your Secret key

Like so:

![Screen Shot 2016-02-09 at 10.40.48 PM.png](http://i.imgur.com/S8F0X0h.png)

Now scroll down and click the blue "Save" button. That's it! reCAPTCHA is now setup on the site.