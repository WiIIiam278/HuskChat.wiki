This page contains the HuskChat commands and the permissions for them.

## Commands & Permissions table
Command | Usage | Description | Permission
------------ | ------------ | ------------- | -------------
/huskchat | `/huskchat <about/reload>` | View information about HuskChat | `huskchat.command.huskchat`
/channel | `/channel <channel>` | Switch the chat channel you're talking in | `huskchat.command.channel`
/msg | `/msg <player> <message>` | Privately message a player | `huskchat.command.msg`
/r | `/r <message>` | Quickly reply to a private message | `huskchat.command.msg.reply`

## Channel send and receive permissions
Channels also have their own permission to send and receive to.

You can configure these in the channel config file, but by default they are `huskchat.channel.<channel>.receive`. Channels without permissions set do not require the permission node to talk in.