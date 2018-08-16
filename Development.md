### **Note**: 
* Development uses polling instead of the webhook because I don't want to expose localhost to receive the webhook requests.
* If you get this error ```Error: 409: Conflict: can't use getUpdates method while webhook is active```, run ```node ./scripts/deleteWebhook.js```as the bot can't poll while the webhook is active. Don't worry though, stockboy will setup his webhook on his own when he starts up in production.
* I personally have a test Telegram channel with stockboy so I can test him in isolation. I recommend you do the same.
* You'll have to restart the server after every change as nodemon + polling don't play well together.

1. Create a new branch for your feature.
2. Run ```yarn dev```
3. Make Changes.
4. Verify message responses in your test channel.
5. Push your branch and create a PR.

