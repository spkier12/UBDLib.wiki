Example import `import { bot, auth, sendmsg, gateway} from 'https://raw.githubusercontent.com/spkier12/UBDLib/main/mod.ts'`

In order to use the library you need to import a few things
Here is a list of what you can import from this library and what they all do:

***

bot //Let's you listen to events 
example: `bot.on('ready', async(botdata: any) => {})`
example2: `bot.on('message', async(messagedata: any, content: string) => {})`
Messagedata is the variable that contains data for each message
while content only contains the message from the channel

***


auth //Authorizes you do the RestAPI of discord, this also get's channel id
example: `await auth(channelid)` where channelid is a string


***

sendmsg //You can send a normal message back to the desired discord channel
example: `await sendmsg("Hello World", MyChannelId)` where my channel id is a string

***


gateway //This gives you direct access to the gateway to perform stuff however only exported option that is required aswell is example: 
`gateway.login({
    "token": "mytokenhere",
    "debug": true
})`
this is needed to login to discord gateway with a provided token for your bot
Enable debug if you wish to recive all logging regarding gateway etc..

***
