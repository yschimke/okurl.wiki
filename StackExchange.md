# Stack Exchange

## API Documentation

Most APIs don't require authentication e.g. reading questions.

https://api.stackexchange.com/docs

## Aliases

stackexchangeapi -> https://api.stackexchange.com{0}

## Examples

```
$ stackexchangeapi '/2.2/questions?order=desc&sort=activity&tagged=okhttp&site=stackoverflow&pagesize=3' | jq .items[].title
"Handling third party logins with okhttp&#39;s Authenticator interface"
"NodeMCU server bad response, when sending GET request from Android app"
"How to properly parse JSON Array in Android"
```

# Authentication

Either use an existing granted token, or visit [stackapps](https://stackapps.com/apps/oauth) and register an app.

```
Authorising StackExchange API
StackExchange Client Id: 7186
StackExchange Client Secret: 
Scopes: read_inbox,no_expiry,write_access,private_info
```