# Technical details <br />
This page will go into detail, explaining why I chose to do things the way I did. <br />

### Saving maildata <br />
I tried various methods to store mail data. The biggest issue I had in the beginning was that players had to be online at least once since the last server restart when using `ICoreServerApi.Server.Players`. I got around that by using `PlayerData`, in exchange for not being able to save mail data as binary. We'll see in the future if this may cause performance or file-size issues. <br /><br />

Also, the mail data is username dependent, meaning that if a player changes their name all mail data for their old name will not be accessible for them unless they change their name back. I thought about making it PlayerUID dependent, but that would eliminate the "mail" aspect, so I'll probably keep it that way. <br /><br />

All mail data is stored as json with no encryption, so admins could read all mails in playerdata.json if they need to. In the future I may add an admin readmail command, where an admin can read all mails sent from/to players. Why? This makes moderation so much easier should the need arise.