In order to use the library you need to import a few things
Here is a list of what you can import from this library and what they all do:

bot //Let's you listen to events 
`example: bot.on('ready', async(botdata) => {})`

auth //Authorizes you do the RestAPI of discord, this also get's channel id
`example: await auth(channelid) where channelid is a string`

sendmsg //You can send a normal message back to the desired discord channel
`example: await sendmsg("Hello World", MyChannelId) where my channel id is a string`

gateway //This gives you direct access to the gateway to perform stuff however only exported option that is required aswell is example: 
`gateway.login("MyTokenHere")`
this is needed to login to discord gateway with a provided token for your bot