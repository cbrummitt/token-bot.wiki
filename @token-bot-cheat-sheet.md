# How to use the `@token` bot

## Basic commands

In the commands below, replace `@user` by the user name of someone, such as `@Barack.Obama`.

| Command            | What the bot does           | 
| :---------------- |:-------------| 
| `/give @user`      | **gives** one of your tokens to `@user` | 
| `/revoke @user`      | **revokes** one token from `@user`      | 
| `/status` | shows the **status of your tokens** (given and received) | 
| `/status @user` | shows the **status of someone else's tokens** (given and received) | 
| `/leaderboard` | lists the **10 people who hold the most tokens** from other people | 
| `/who has tokens to give` | list **users with tokens available** to give to others | 

### Where do I give the bot commands?

Enter each command either
* in any **public channel**
* or in a **direct message** to the bot `@token`.

A channel in Rocket.Chat is **public** if its name in the list of `CHANNELS` looks like `#channel-name`:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/public-private-channels-marked.png" alt="Example of public and private channels" width="500" >

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/direct-message-marked.png" alt="Example of direct message with the token bot" width="390" >

### Where does the bot respond to my command? 
* In the **same channel** for the commands `/give @user` and `/revoke @user`; and
* In a **direct message** for the commands `/status`, `/leaderboard`, and `/who has tokens to give`. (Because these commands contain many mentions of other users, the bot responds privately so that other users are not overwhelmed with notifications.)

### How do I write a command? 

All commands begin with a forward slash `/`. The `/` tells the bot _listen up!_

**Pro tip:** If you write the command in a direct message to `/@token` rather than in a public channel, then the bot is already listening, so the `/` is optional. For example, in a direct message you can write `status` or `/status`; in a public channel you must write `/status`.

### If I give or revoke a token, does the recipient get notified?

Only if you do the command in a public channel.

## Advanced commands

### Giving and revoking multiple tokens at a time

| Advanced command            | What the bot does           | 
| :---------------- |:-------------| 
| `/give 2 @user` | gives two tokens to `@user` |
| `/revoke five @user` | revokes five tokens from `@user` |
| `/give all @user` | gives all your remaining tokens to `@user` |
| `/revoke all @user` | revokes all of your tokens that `@user` currently holds |

### Change the size of the leaderboard 

The `/leaderboard` command shows the 10 users with the most tokens given by other people. You can change the size of the leaderboard using the command `/show top n list` where `n` is a number:

| Advanced command            | What the bot does           | 
| :---------------- |:-------------| 
| `/show top 20 list` | shows the top 20 users with the most tokens given by others |

(You can write any number instead of 20.)

## Examples

### Giving tokens

#### Give one token

Write `/give` followed by a space ` ` followed by someone's user name such as `@Barack.Obama`. Rocket.Chat can automatically complete someone's user name as you type it.

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:give%20%40user.png" alt="Example of giving one token" width="800" >

#### Give multiple tokens

Write a number between `/give` and `@user_name`. The number of tokens can be a number such as `3` or `three` or the keyword `all`, which gives all your remaining tokens.

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:give%203%20%40user.png" alt="Example of giving multiple tokens" width="800">

#### Trying to `/give` but you don't have any tokens left

If you don't have any more tokens to give, then the bot will respond with an error message:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/give%20-%20error%20for%20do%20not%20have%20any%20tokens%20left.png" alt="Error message for giving tokens when you do not have any tokens to give" width="800">

### Revoking tokens

The `/revoke` command has the same syntax as the `/give` command. Just replace `/give` by `/revoke`.

#### Revoke one token

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:revoke%20%40user.png" alt="Example of revoking one token" width="800">

#### Revoke multiple tokens

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:revoke%20all%20%40user.png" alt="Example of revoking multiple tokens" width="800">

#### Trying to `/revoke` from someone who does not have any tokens from you

If you try to revoke tokens from someone who does not currently hold any tokens given by you, then the bot responds with an error message:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/revoke%20-%20error%20message%20for%20none%20given.png" alt="Error message for revoking tokens when that person does not currently hold any tokens given by you" width="800">

### Status

Get the status of yourself using `/status`:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:status.png" alt="Status of oneself" width="800">

Get the status of someone else using `/status @user`:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:status%20%40user.png" alt="Status of someone else" width="800">

### Leaderboard

Show the leaderboard of the top 10 people who currently hold the most tokens given by others:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:leaderboard.png" alt="Leaderboard example" width="500">

#### Control the size of the leaderboard

Want to show a larger or smaller leaderboard? Enter a command like the following:

<img src="https://github.com/cbrummitt/token-bot/blob/master/examples-screenshots/:show%20top%203%20list.png" alt="Example of show top n list" width="500">