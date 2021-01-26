// Import the bot to listen to events, import auth to authenticate to RestAPI, import sendmsg to send simple msg to -
// provided channel and import gateway so we can login with a provided token
````
import { bot, auth, send, gateway} from 'https://raw.githubusercontent.com/spkier12/UBDLib/mod.ts'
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

    // Authenticate with the REstAPI choose a random discord text channel id where guild has the bot
    await auth('790181142711631872')

})
````
// On every message give us the messagedata we can listen to and content give us the msg in pure string
// Note: messagedata.content is the same as just content

````
bot.on('message', async(messagedata: any, content: string) => {

    // If message content author id is equal to the bot it then do nothing...
    if (messagedata.author.id === botid) return

    // Send a embeded message to a provided channel


    await send(messagedata.channel_id, "My Fancy Message i wanna send", embed)
})
````