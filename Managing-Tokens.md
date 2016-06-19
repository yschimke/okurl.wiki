# Managing Tokens

## Display tokens

Shows you the tokens stored for you and validates the credentials against the site

`oksocial --show-credentials [sitename]`

    $ oksocial --show-credentials facebook
    Facebook API        	Yuri Schimke (9999999999999)	OkSocial (9999999999)
    	xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## Switch token sets

Allows you to switch between different sets of tokens e.g. work, personal tokens, iphone vs android.

`oksocial -s [name]`

    $ oksocial -s work --show-credentials facebook
    Facebook API        	Yuri Schimke (9999999999999)	MyWorkApp (88888888)
    	xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx