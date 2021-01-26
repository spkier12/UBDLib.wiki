To only send a text message write: 
```` 
 await send(ChannelIdHere, "My message here", null)

````

For embeds Make a new variable that holds following:

***
````
const embed = {
        "title": "This is a tittle",
        "description": "This is a description",
        "fields": [
            {"name": "name of field1", "value": "value of field 1", "inline": true},
            {"name": "name of field2", "value": "value of field 2", "inline": true}
        ]
    }
````

***

To send a embed only write:
````
 await send(ChannelIdHere, "Write nothing here if you don't wanna send msg aswell", embed)
````
***
