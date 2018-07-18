# Managing Tokens

## Display tokens

Shows you the tokens stored for you and validates the credentials against the site

`okurl --show-credentials [sitename]`

    $ okurl --show-credentials facebook
    Facebook API        	Yuri Schimke (9999999999999)	OkUrl (9999999999)
    	xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

## Switch token sets

Allows you to switch between different sets of tokens e.g. work, personal tokens, iphone vs android.

`okurl -s [name]`

    $ okurl -s work --show-credentials facebook
    Facebook API        	Yuri Schimke (9999999999999)	MyWorkApp (88888888)
    	xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx