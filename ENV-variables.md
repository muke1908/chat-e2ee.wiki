### ENV variables for Dev

create `.env` file at `root` dir for server and at `./client/` for client.

**Keys required at server side:** [.env.sample](https://github.com/muke1908/chat-e2ee/blob/master/.env.sample)

* GOOGLE_RECAPTCHA_SECRET - [Read more](https://github.com/muke1908/chat-e2ee/wiki/Captcha)
***
Create mongodb instance at [mongodb.com](https://www.mongodb.com/) or [clever-cloud](https://www.clever-cloud.com/en/) for free.
* MONGO_URI
* MONGO_DB_NAME
***
* CHAT_LINK_DOMAIN  
Server uses this variable to generate link ([generateLink](https://github.com/muke1908/chat-e2ee/blob/master/backend/api/chatLink/utils/link.js)), in local dev env this is the url where `webpack-dev-server` runs the client. Which is usually https://localhost:3000  


***

* IMAGE_BB_API_KEY  - Get key from https://api.imgbb.com, this is used to upload images.

---

**Keys required at client side:** [.env.sample](https://github.com/muke1908/chat-e2ee/blob/master/client/.env.sample)  
- REACT_APP_CAPTCHA_KEY - SITE KEY - [Read more](https://github.com/muke1908/chat-e2ee/wiki/Captcha)