# Slack

## Aliases

**slackapi** -> https://slack.com/api{0}

# Authentication

Visit [Your Apps](https://api.slack.com/apps) and select an app. Ensure you configure http://localhost:3000/callback as a callback. Enter the Client ID and Client Secret when authorizing.

Otherwise a [Test Token](https://api.slack.com/docs/oauth-test-tokens) can be used to skip the auth flow.  

```
$ oksocial -s test --authorize slack
Authorising Slack API
Slack Client Id [999999.99999999]:
Slack Client Secret [********************************]:
Scopes [channels:history,channels:read,channels:write,chat:write:bot,chat:write:user,dnd:read,dnd:write,emoji:read,files:read,files:write:user,groups:history,groups:read,groups:write,im:history,im:read,im:write,mpim:history,mpim:read,mpim:write,pins:read,pins:write,reactions:read,reactions:write,reminders:read,reminders:write,search:read,stars:read,stars:write,team:read,usergroups:read,usergroups:write,users.profile:read,users.profile:write,users:read,users:write]:
```

`$ oksocial --authorize slack --token xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Bash Completion

```
$ $ slackapi -s test /users.profile.get
{
  "ok": true,
  "profile": {
    "avatar_hash": "g9999999",
    "real_name": "",
    "real_name_normalized": "",
    "email": "bob@bonson.com",
...
```

# RTM (Websocket) 

Requires scopes: client,rtm:stream

```
$ cat `which slackrtm`
#!/usr/bin/env okshell

var WebSocketCall = Java.type('okhttp3.ws.WebSocketCall');
var WebSocketPrinter = Java.type('com.baulsupp.oksocial.ws.WebSocketPrinter');
var TimeUnit = Java.type('java.util.concurrent.TimeUnit');

client = client.newBuilder().readTimeout(0, TimeUnit.MINUTES).build();

var start = query("https://slack.com/api/rtm.start");

var request = requestBuilder.url(start.url).build();

var printer = new WebSocketPrinter();
var call = WebSocketCall.create(client, request);

call.enqueue(printer);

printer.waitForExit();
```

```
$ oksocial --authorize slack
Authorising Slack API
Slack Client Id [999999.99999999]:
Slack Client Secret [********************************]:
Scopes [...]: client,rtm:stream

$ slackrtm | jq '. | select(.type == "presence_change")'
{
  "type": "presence_change",
  "presence": "active",
  "user": "999999999"
}
```