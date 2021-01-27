Ready event is called once the bot is online and fully connected
````
> bot.on('ready', async(botdata: any) => {
>     console.log(`${botdata.useranme} logged inn`)
> })
````

***

Message event is called whenever someone writes anything meaningful in discord
````
> bot.on('message', async(msg: any) => {
>     console.log(`${msg.author.useranme} wrote ${msg.content}`)
> })
````
***
