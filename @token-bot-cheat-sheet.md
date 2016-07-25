# How to use the `@token` bot

## The basic commands

| Command            | What the bot does           | 
| :---------------- |:-------------| 
| `/give @user`      | gives one of your tokens to `@user` |
| `/revoke @user`      | revokes one token from `@user`      | 
| `/status` | shows the status of your tokens |   
| `/status @user` | shows the status of someone else's tokens |
| `/leaderboard` | shows a list of who currently holds the most tokens from other people |
| `/who has tokens to give` | shows a list of who has tokens available to give to others |

### Where do I give the bot commands?

Enter each command either
* in any **public channel** (listed under `CHANNELS` in Rocket.Chat)
* or in a **direct message** to the bot `@token`.

The bot will respond 
* in the same channel for `/give` and `/revoke` commands
* in a direct message for `/status`, `/leaderboard`, and `/who has tokens to give` commands (because these contain many mentions of other users).

### How do I write a command? 

All commands begin with a forward slash `/`. The `/` tells the bot _listen up, I'm about to tell you to do something_.

(**Pro tip**: If you write the command in a direct message to `/@token`, then the bot is already listening, so the `/` is optional!)

## Examples

TODO: Add screenshots of examples

## More advanced commands

### Giving and revoking multiple tokens at a time

* `/give 2 @user` _gives two tokens to `@user`_
* `/revoke five @user` _revokes five tokens from `@user`_
* `/give all @user` _gives all your remaining tokens to `@user`_
* `/revoke all @user` _revokes all of your tokens that `@user` currently holds_

### Change the size of the leaderboard 

The leaderboard shows the 10 users with the most tokens given by other people. To show the top 20 users, write

    /show top 20 list

or use any other number (e.g., `/show top 5 list`).