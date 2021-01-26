Example import 
````
import { bot, auth, sendmsg, gateway} from 'https://raw.githubusercontent.com/spkier12/UBDLib/main/mod.ts'
````

In order to use the library you need to import a few things
Here is a list of what you can import from this library and what they all do:

***

bot //Let's you listen to events 
example: 
````
bot.on('ready', async(botdata: any) => {})
````
example2: 
````
bot.on('message', async(messagedata: any, content: string) => {})
````
Messagedata is the variable that contains data for each message
while content only contains the message from the channel

***


auth //Authorizes you do the RestAPI of discord, this also get's channel id
example: 
````
await auth(channelid)
````


***

send let's you send either text message or embed or both
if you write null where it says embed it will only send what's inside "ctx"
````
    // Send a embeded message to a provided channel
    const embed = {
        "title": "This is a tittle",
        "description": "This is a description",
        "fields": [
            {"name": "name of field1", "value": "value of field 1", "inline": true},
            {"name": "name of field2", "value": "value of field 2", "inline": true}
        ]
    }


    await send(messagedata.channel_id, "ctx", embed)
````
***


gateway //This gives you direct access to the gateway to perform stuff however only exported option that is required aswell is example: 
````
gateway.login({
    "token": "mytokenhere",
    "debug": true
})
````
this is needed to login to discord gateway with a provided token for your bot
Enable debug if you wish to recive all logging regarding gateway etc..

***
