// Import the bot to listen to events, import auth to authenticate to RestAPI, import sendmsg to send simple msg to -
// provided channel and import gateway so we can login with a provided token
````
import { bot, call, gateway} from 'https://raw.githubusercontent.com/spkier12/UBDLib/mod.ts'
````

Login to the gateway using a provided settings that is available
````
gateway.login({
    "token": "mytokenhere",
    "debug": false
})
````

Once the bot is ready let us know
````
bot.on('ready', async(botdata: any) => {
    console.log(`Bot: ${botdata.username} is now online`)
})
````
On every message give us the messagedata we can listen to and get content

````
bot.on('message', async(msg: any) => {

    // Send a msg to a channel
    await call.send(msg.channel_id, msg.content)
})
````