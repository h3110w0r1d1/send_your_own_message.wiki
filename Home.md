# Welcome: Sending your own Webhook message!
Welcome, you can find everything(*) to know about this repository. We are not responsible for what is sent, just know that we will take action to block you if you attempt to Ddos or otherwise disrupt services using this repository. Feel feel free to use this rep with permission and credit.
## What is this?
A way to stylistically send messages using a webhook
## How to use

1) create a worker or something similar to execute the `worker.js` script when contacted(or otherwise)
2) use `index2.html` to reach that service. Replace `https://example.com` with a way to contact/run worker.js
3) be aware of rate limits and have fun(within reason).
### Notes about how to use
- `worker.js` uses an environment variable to get its webhook url
- `worker.js` uses a default username, which you may want to change to say a custom thing
> - in the fetch statement, change the username to change the name
- you will need your **own** webhook.

## Supported features
- sending messages
