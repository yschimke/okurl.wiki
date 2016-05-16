# Facebook 

## Limitations

Currently only supports manual token authentication, or using developer credentials.

# Authentication (developer)

Visit https://developers.facebook.com/apps/ and select the app you wish to use. Enter the Id, secret and [scopes](https://developers.facebook.com/docs/facebook-login/permissions) you need.

![Facebook Developer App Secrets](images/facebooksecrets.png)

```
$ ./oksocial --authorize facebook
Authorising Facebook API
Facebook Client Id: 999999999999
Facebook Client Secret: 
Scopes: 
```

This should launch a web browser and after signing in and approving it should automatically call back and store the token.

# Authentication (manual)

`$ ./oksocial --authorize facebook --token xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Queries

```
$ ./oksocial https://graph.facebook.com/me
{"name":"Bobby Bonson","id":"1234567890"}
```