Example import 
````
import { bot, auth, send, gateway} from 'https://raw.githubusercontent.com/spkier12/UBDLib/main/mod.ts'
````
***

bot  - Let's you listen to events such as 'ready' and 'message'
example: 
````
bot.on('ready', async(botdata: any) => {})
````
***


auth - Authorizes you do the RestAPI of discord, this is needed to be able todo anything but can be placed inside 'ready' 
event and fired off one time and that's it.
this also get's channel id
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

***
