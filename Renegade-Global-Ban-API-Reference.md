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


# API Reference #

#### Base URL: `https://beta.renegadebot.tk/api`
---------------------------------------

### Method: `GET`
### URL: `/globalbans/{user.id}`
#### Checks if the user is on the ban list.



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

---------------------------------------

### Method: `POST`
### URL: `/globalbans/add/{user.id}`
#### Adds a user to the ban list.


Data:
| Name | Type | Description |
|------|------|-------------|
| username | string | The username and tag of the user |
| id | int | The snowflake of the user | 
| reason | string | The reason the user is being globally banned |
| proof | string | A link to proof

---------------------------------------

### Method: `DELETE`
### URL: `/globalbans/remove/{user.id}`
#### Removes a user from the ban list.


Data:
| Name | Type | Description |
|------|------|-------------|
| username | string | The username and tag of the user |
| id | int | The snowflake of the user | 
| reason | string | The reason the user is being unbanned |


