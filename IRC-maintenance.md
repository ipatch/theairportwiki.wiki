To formally register the channel, and set yourself as Founder.
```irc
/msg chanserv register #CHANNEL_NAME
```
To invite the freenode bot (ChanServ), who will preserve channel settings if everyone else leaves.
```irc
/msg chanserv set #CHANNEL_NAME guard on
```
These two will enable access to the group contacts and freenode staff, in case of problems whilst you're asleep/away.
```irc
/msg chanserv flags #CHANNEL_NAME wmfgc +Afiotvr
/msg chanserv flags #CHANNEL_NAME *!*@freenode/staff/* +Aiotvr
```
If a channel is having problems, and you are not an op there, do this to get a list of people to contact:
```irc
/msg chanserv access #CHANNEL_NAME list
```