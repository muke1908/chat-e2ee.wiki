How to setup captcha? 
 - We are using **google captcha v2** in this project. https://www.google.com/recaptcha/admin/create
 - Go to google captcha admin panel and generate site key and secret.
 - Edit `.env` in your project root and update `GOOGLE_RECAPTCHA_SECRET` with the secret key.
 - Edit  `./client/.env` and update `REACT_APP_CAPTCHA_KEY` with the site key.

---

Make sure you have added `localhost` as whitelisted domain in google captcha dashboard.