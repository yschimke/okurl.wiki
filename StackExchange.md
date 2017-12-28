# Stack Exchange

## API Documentation

Most APIs don't require authentication e.g. reading questions.

https://api.stackexchange.com/docs

## Examples

```
$ oksocial 'https://api.stackexchange.com/2.2/questions?order=desc&sort=activity&tagged=okhttp&site=stackoverflow&pagesize=3' | jq .items[].title
"Handling third party logins with okhttp&#39;s Authenticator interface"
"NodeMCU server bad response, when sending GET request from Android app"
"How to properly parse JSON Array in Android"
```

# Authentication

Either use an existing granted token, or visit [stackapps](https://stackapps.com/apps/oauth) and register an app.

oksocial --authorize stackexchange

```
Authorising StackExchange API
StackExchange Client Id: 7186
StackExchange Client Secret: 
Scopes: read_inbox,no_expiry,write_access,private_info
```

# Scripted Example

https://github.com/yschimke/oksocial/blob/master/commands/sorecent

```
#!/usr/bin/env okscript

import com.baulsupp.oksocial.kotlin.*
import kotlinx.coroutines.experimental.runBlocking

data class Question(val tags: List<String>, val title: String, val answer_count: Int, val link: String, val creation_date: Long)

data class Questions(val items: List<Question>, val has_more: Boolean, val quota_max: Int, val quota_remaining: Int)

var questions = runBlocking {
  client.query<Questions>("https://api.stackexchange.com/2.2/questions/unanswered/my-tags?order=desc&sort=creation&site=stackoverflow");
}

val titleWidth = Math.max(50, terminalWidth - 80);
for (q in questions.items) {
  val time = epochSecondsToDate(q.creation_date)
  val url = q.link.replace("(.*)/.*".toRegex(), "$1");
  println("%${titleWidth}.${titleWidth}s %-18.18s %4.4s %-10s %s".format(q.title, q.tags.joinToString(), q.answer_count, time, url));
}
```

Shows recent stories matching your interested tags

```
$ sorecent
why spark executor has large amounts of 	scala,apache-sp	0	05:02:23	http://stackoverflow.com/questions/38449399/why-spark-executor-has-large-amounts-of-instances-of-akka-dispatch-abstractnodeq
Facebook API - Sort resutls of /taggable	facebook,facebo	0	05:01:29	http://stackoverflow.com/questions/38449395/facebook-api-sort-resutls-of-taggable-friends-endpoint
spark streaming append recoder to hdfs，b	scala,hdfs,spar	0	04:37:22	http://stackoverflow.com/questions/38449199/spark-streaming-append-recoder-to-hdfs-but-slower-slower
Scala Anorm select 2 values using column	scala,playframe	0	04:35:56	http://stackoverflow.com/questions/38449187/scala-anorm-select-2-values-using-column-resolution
CALCULUSMATHEMETICS                     	facebook-graph-	0	04:27:30	http://stackoverflow.com/questions/38449115/calculusmathemetics
Scala Syntax Partial                    	scala          	2	03:24:12	http://stackoverflow.com/questions/38448605/scala-syntax-partial
```