# Giveaway

Giveaway class that is created using `GiveawayManager.create()`

**Constructor**
| Parameter | Type | Description |
|-----------|------|-------------|
| manager   | [GiveawayManager](https://github.com/ImmortalSnake/klasa-giveaway/wiki/GiveawayManager) | The manager that manages all giveaways |
| data      | [GiveawayCreateData]() \| [GiveawayData]() | The giveaway data for the current giveaway |


## Properties

### Giveaway.manager *(Read Only)*
The giveaway manager that manages this giveaway instance\
**Type**: [GiveawayManager](https://github.com/ImmortalSnake/klasa-giveaway/wiki/GiveawayManager)

### Giveaway.endsAt
The time in milliseconds when the giveaway ends\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.startAt
The time in milliseconds when the giveaway started\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.lastRefresh
The time in milliseconds when the giveaway was last refreshed\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.winnerCount
Total number of winners to be chosen\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.title
The title given to the giveaway\
**Type**: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

### Giveaway.messageID
The giveway message ID\
**Type**: [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | null

### Giveaway.channelID
The channel ID of the giveway message\
**Type**: [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | null

### Giveaway.guildID
The guild ID of the giveway message\
**Type**: [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | null

### Giveaway.author
The ID of the author who created the giveaway\
**Type**: [Snowflake](https://discord.js.org/#/docs/main/master/typedef/Snowflake) | null

### Giveaway.message
The giveway message\
**Type**: [KlasaMessage](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaMessage) | null

### Giveaway.state
Current state of the giveaway\
**Type**: [GiveawayState]()

### Giveaway.reaction
The reaction emoji string which the giveaway will count\
**Type**: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)

### Giveaway.client *(Read Only)*
The Discord client\
**Type**: [KlasaClient](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaClient)

### Giveaway.options *(Read Only)*
The giveaway options provided\
**Type**: [GiveawayOptions]()

### Giveaway.refreshAt *(Read Only)*
Time in milliseconds for the next refresh\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.duration *(Read Only)*
Total duration in milliseconds of the giveaway\
**Type**: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Giveaway.data *(Read Only)*
The giveaway data (stored in database)\
**Type**: [GiveawayCreateData]()

---

## Methods

### Giveaway.renderMessage(lang)
Returns an embed or string after running the `GiveawayOptions.giveawayRunMessage` function

| Parameter | Type | Description |
|-----------|------|-------------|
| lang      | [Language](https://klasa.js.org/#/docs/klasa/v0.5.0/class/Language) | The language to use when rendering the message |

**Returns**: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [MessageEmbed](https://discord.js.org/#/docs/main/master/class/MessageEmbed) | undefined

---

### *(async)* Giveaway.finishMessage(winners, msg)
Returns an embed or string after running the `GiveawayOptions.giveawayFinishMessage` function

| Parameter | Type | Description |
|-----------|------|-------------|
| winners   | Array\<[GuildMember](https://discord.js.org/#/docs/main/master/class/GuildMember)\> | The giveaway winners |
| msg       | [KlasaMessage](https://klasa.js.org/#/docs/klasa/v0.5.0/class/KlasaMessage) | The giveaway message that can be edited |

**Returns**: Promise\<any\>

---

### *(async)* Giveaway.init()
Initializes the giveaway, used when initializing giveaways on restart 

**Returns**: Promise\<void\>

---

### *(async)* Giveaway.create(channel)
Creates the giveaway and sends the giveaway message

| Parameter | Type | Description |
|-----------|------|-------------|
| channel   | [TextChannel](https://discord.js.org/#/docs/main/master/class/TextChannel) | The channel to send the giveaway message |

**Returns**: Promise\<this\>

---

### *(async)* Giveaway.update()
Updates the giveaway and edits the giveaway message

**Returns**: Promise\<[Message](https://discord.js.org/#/docs/main/master/class/Message)\>

---

### *(async)* Giveaway.update()
Finishes the giveaway and sends the giveaway finish message

**Returns**: Promise\<any\>
