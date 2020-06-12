# GiveawayManager

### Manages all giveaways running in your bot

Accessible using `client.giveawayManager`

**Constructor**
```js
new GiveawayManager(client)
```

| Parameter      | Type            | Description |
|----------------|-----------------|-------------|
| Client         | [KlasaClient](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaClient) | Your Discord Client |

## Properties

### GiveawayManager.client *(Read Only)*
The Discord Client\
**Type**: [KlasaClient](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaClient)

### GiveawayManager.running
An array of all running giveaways\
**Type**: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[Giveaway](https://github.com/ImmortalSnake/klasa-giveaway/wiki/Giveaway)\>

### GiveawayManager.provider *(Read Only)*
Gets the provider being used by the giveaway manager\
**Type**: [Provider](https://klasa.js.org/#/docs/klasa/v0.5.0/class/Provider)

---------------------------------------------------------------------

## Methods

### *(async)* GiveawayManager.init()
Initializes the GiveawayManager and restarts all giveaways

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<void\>

---------------------------------------------------------------------
### *(async)* GiveawayManager.create(channel, rawData)
Creates a giveaway in the given channel with the the given giveaway data 

| Parameter | Type | Description |
|-----------|------|-------------|
| channel   | [TextChannel](https://discord.js.org/#/docs/main/master/class/TextChannel) | TextChannel where the giveaway will run |
| rawData   | GiveawayCreateData | Data for the created giveaway |

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<null\>

**Example**
```js
client.giveawayManager.create(msg.channel, {
    endsAt: Date.now() + 1000 * 60 * 60, // 1 hour duration
    author: msg.author.id,
    title: 'FREE NITRO!!',
    winnerCount: 1
});
```
---------------------------------------------------------------------
### *(async)* GiveawayManager.delete(id)
Deletes a giveaway with the given message id (sent by the bot). This giveaway will no longer be run

| Parameter | Type | Description |
|-----------|------|-------------|
| id   | [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | ID of the giveaway to delete |

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<any\>

**Example**
```js
client.giveawayManager.delete('720919015068925974').catch(() => console.log());
```
---------------------------------------------------------------------
### *(async)* GiveawayManager.end(id)
Ends a giveaway with the given message id (sent by the bot). The giveaway gets finished and the winners are listed

| Parameter | Type | Description |
|-----------|------|-------------|
| id   | [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | ID of the giveaway to end |

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<any\>

**Example**
```js
client.giveawayManager.end('720919015068925974').catch(() => console.log());
```

---------------------------------------------------------------------
### *(async)* GiveawayManager.reroll(msg, data)
Rerolls a finished giveaway with the given message and Reroll Data and returns an array of winners

| Parameter | Type | Description |
|-----------|------|-------------|
| msg  | [KlasaMessage](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaMessage) | Giveaway Message to reroll |
| data | GiveawayRerollData | Giveaway reroll options |

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[GuildMember](https://discord.js.org/#/docs/main/master/class/GuildMember)\>\>

**Example**
```js
const winners = await client.giveawayManager.reroll(msg)
msg.send(`🎉 **New winner(s) are**: ${winners.map(w => w.toString()).join(', ')}`)
```
---------------------------------------------------------------------

