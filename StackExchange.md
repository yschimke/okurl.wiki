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

# Scripted Example

```
$ cat sorecent
#!/usr/bin/env okshell

var a = query("https://api.stackexchange.com/2.2/questions/unanswered/my-tags?order=desc&sort=creation&site=stackoverflow");

var pad = function(s, l) {
   s += "                                         ".substring(0, Math.max(0, l - s.length()));
   s = s.substring(0, Math.min(l, s.length));
   return s;
}

a.items.forEach(function(question) {
   var title = question.title;
   print("${pad(title, 40)}\t${pad(question.tags.join(','),15)}\t${question.answer_count}\t${new Date(question.creation_date * 1000).toLocaleTimeString()}\t${question.link}");
});
```

Shows recent stories matching your interested tags

```
$ ./sorecent
why spark executor has large amounts of 	scala,apache-sp	0	05:02:23	http://stackoverflow.com/questions/38449399/why-spark-executor-has-large-amounts-of-instances-of-akka-dispatch-abstractnodeq
Facebook API - Sort resutls of /taggable	facebook,facebo	0	05:01:29	http://stackoverflow.com/questions/38449395/facebook-api-sort-resutls-of-taggable-friends-endpoint
spark streaming append recoder to hdfs，b	scala,hdfs,spar	0	04:37:22	http://stackoverflow.com/questions/38449199/spark-streaming-append-recoder-to-hdfs-but-slower-slower
Scala Anorm select 2 values using column	scala,playframe	0	04:35:56	http://stackoverflow.com/questions/38449187/scala-anorm-select-2-values-using-column-resolution
CALCULUSMATHEMETICS                     	facebook-graph-	0	04:27:30	http://stackoverflow.com/questions/38449115/calculusmathemetics
Scala Syntax Partial                    	scala          	2	03:24:12	http://stackoverflow.com/questions/38448605/scala-syntax-partial
```