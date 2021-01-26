Ready event is called once the bot is online and fully connected
````
> bot.on('ready', async(botdata: any) => {
>     console.log(`${botdata.useranme} logged inn`)
> })
````

***

Message event is called whenever someone writes anything meaningful in discord
````
> bot.on('message', async(messagedata: any, content: string) => {
>     console.log(`${messagedata.author.useranme} wrote ${content}`)
> })
````
***
