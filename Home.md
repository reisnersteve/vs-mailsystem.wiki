# Command overview:

* /mail send [playername] [message] <br />
>Sends [message] to [playername], if they have been online at least once on the server. If they are online, they'll also receive a notification. If they are not online they'll receive a notification the next time they join.

* /mail list <br />
>Get a list of mails with ids. Can be used to see if you have unread mails and get ids of mails to delete or read them.

* /mail read [id] <br />
>Read a mail with id [id]. You can get a list of mails with ids with /mail list. The id is the first number in each line.


* /mail delete [id] <br />
>Delete a mail with id [id]. You can get a list of mails with ids with /mail list. The id is the first number in each line.

<br />

* /massmail [message] <br />
>Send a mail to every player. Requires the "announce" privilege.

<br />

If you wanna know technical details, check [this page](https://github.com/reisnersteve/vs-mailsystem/wiki/Technical-details) out.