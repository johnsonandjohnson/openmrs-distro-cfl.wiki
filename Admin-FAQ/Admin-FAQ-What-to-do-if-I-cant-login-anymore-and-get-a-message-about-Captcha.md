# What to do if I can't login anymore and get a message about Captcha?

If the use of Captcha is enabled, also some extra Captcha global properties need to be set.
Read all about this [[here|Admin-Global-Properties.md#google-recaptcha-secret-key]].
Since you can't login anymore, you also can't add these properties anymore via the admin section.
You will have to login directly in the database and either add these 2 properties with the correct keys or disable the global property [cfl.captchaEnable](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflcaptchaEnable) and then login without Captcha and add the global properties via the interface.