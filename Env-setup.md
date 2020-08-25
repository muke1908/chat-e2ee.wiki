### Dev environment setup

**Keys required at server side:** [.env.sample](https://github.com/muke1908/chat-e2ee/blob/master/.env.sample)

* GOOGLE_RECAPTCHA_SECRET - [Read more](https://github.com/muke1908/chat-e2ee/wiki/Captcha)

Create mongodb instance at [mongodb.com](https://www.mongodb.com/) if not set up locally.
* MONGO_URI
* MONGO_DB_NAME

* CHAT_LINK_DOMAIN - this is usually https://localhost:3000  

Create pubnub keys from [pubnub.com](pubnub.com)
* PUBNUB_SUB_KEY
* PUBNUB_PUB_KEY