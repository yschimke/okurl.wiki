# Twilio

Visit [Twilio Console](https://www.twilio.com/console/sms/dashboard) to get your credentials.   

![Twilio Console](images/twilio.png)

Visit https://www.twilio.com/user/account/messaging/getting-started to register a number to send SMS from.

## Aliases

**twilioapi** -> https://api.twilio.com/2010-04-01/{0}

## API List

https://www.twilio.com/docs/api/rest/account

Authenticate to access a restricted API

```
$ ./oksocial --authorize twilio
Twilio Account SID []: xxxxxxxxxxxxx
Twilio Auth Token []:
```

See Accounts

```
$ ./commands/twilioapi /Accounts.json
{
  "first_page_uri": "/2010-04-01/Accounts.json?Page=0&PageSize=50",
  "end": 0,
  "previous_page_uri": null,
  "uri": "/2010-04-01/Accounts.json",
  "page_size": 50,
  "start": 0,
  "accounts": [
    {
...
```


Full URL Path

```
$ oksocial https://api.twilio.com/2010-04-01/Accounts.json
```