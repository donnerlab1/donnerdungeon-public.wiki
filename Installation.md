# Installation

***


1. Activate your alpha key on Steam [see here](https://support.steampowered.com/kb_article.php?ref=5414-tfbn-1352)
2. If you want to test the game in singleplayer you are good to go.
3. To play donnerdungeon as a streamer copy your tls.cert and admin.macaroon files to the game base folder 
4. Add your twitch username and oath token to donnerdungeon.conf located (get oauth token [here](https://twitchapps.com/tmi/))
5. Adjust the config file to point to your local lnd node:

Example File


`{`
    `"UseZap" : false,`
    `"Hostname":"localhost",`
    `"RpcPort":"10009",`
    `"TlsFile":"tls.cert",`
    `"MacaroonFile":"admin.macaroon",`
    `"ListenPort" : "9735",`
    `"GenericIRC" : false,`
    `"IRCChannel" :"",`
    `"IRCServer" : "irc.twitch.tv",`
    `"TwitchUsername" : "donnerlab",`
    `"TwitchOauth" : "",`
    `"SendWhispers" : true`
`}`





