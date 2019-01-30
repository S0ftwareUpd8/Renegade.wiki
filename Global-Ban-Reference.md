# Welcome to the Renegade Global Ban Wiki. #
You can get users from the API and enforce our bans through your bot.
All requests require headers, which is authorization.
You can include this by doing
```js
({
  // some epic api request,
  headers: {
    authorization: 'rng YOURTOKENHERE' // replace YOURTOKENHERE with your token
  }
});
```

## Obtaining a token 
In order to obtain a token, please join our [official server](https://discord.gg/ZHwZhDE) and send a message in the #support channel.


# Reference #

Base URL: `https://beta.renegadebot.tk/api`

## Check if a user is globally banned ##
### Method: `GET`
### URL: `/globalbans/{user.id}`

| Name | Type | Description |
|------|------|-------------|
| username | string | The username and tag of the user |
| id | int | The snowflake of the user | 
| reason | string | The reason for the global ban |
| appealable | bool | Whether the ban can be appealed |

#### Example
```js
{ username: 'S0ftwareUpd8#9999',
  id: 425023068004548618,
  reason: 'Spam',
  appealable: true }
```