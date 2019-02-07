# What?
A proxy is a virtual discord user managed by the bot.

# How?
The bot monitors messages from known users, and matches each message against that user's list of proxies. If a message matches the form `<prefix> message <suffix>` then the bot will remove the user's message and replace it with one from the virtual user, with the prefix and/or suffix removed.

## Channel and Global Proxies 
**Channel proxies** are attached to one or more channels. They only work in the selected channels. An Admin must first allow the bot to **monitor** a channel before a proxy can be attached to it.

**Global proxies** are available in every channel that the bot can see. Users must have the appropriate permission set (currently Global or Admin) in order to be allowed to use these.

## Current Proxy
When a message is rewritten for a proxy, the **current proxy** is also set. Any subsequent message that doesn't match a proxy will be replaced with a message from the current proxy.

There are two **scopes** for the current proxy - channel and global. If the proxy is a channel proxy, it will set the current proxy for the channel scope for *just that channel*, even if the proxy is assigned to more than one channel. If the proxy is a global proxy, it sets the current proxy in the global scope, which affects every channel that the bot can see.

If the current proxy is set at both the channel and global scopes, the current proxy for the channel is used.

## Reset
So you want to be yourself again? Great! First we have to figure out what that actually means, and decide if there is even a you to go back to...

Existential quandries aside, you can clear the current proxy using the reset command. Type `!:` in a message on its own; the bot will remove the message.

If the current proxy is set at both the channel and global scopes, only the channel scope is cleared.
