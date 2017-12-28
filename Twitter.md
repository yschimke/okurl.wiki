# Twitter

## Authentication (OkSocial App)

```
$ oksocial --authorize twitter
Authorising Twitter API
Consumer Key [O2h47Hy8FNsz956UNmXJpXJNW]:
Consumer Secret [**************************************************]:
```

# Authentication (PIN - OOB)

This will launch a web browser and ask you to approve access for OkSocial or another client, then give you a pin to enter.

```
$ oksocial --authorize twitter --pin
Authorising Twitter API
Authorise by entering the PIN through a web browser
Enter PIN: 
```

![Twitter PIN](images/twitterpin.png)

## Queries

```
$ oksocial 'https://api.twitter.com/1.1/statuses/user_timeline.json?screen_name=realDonaldTrump' | jq .
[
  {
    "created_at": "Sun May 15 21:26:39 +0000 2016",
    "id": 731959001143988200,
    "id_str": "731959001143988229",
    "text": "Thank you Georgia! See you soon!\n#Trump2016 https://t.co/8yFd6qA4rD",
```

Images will be opened in Preview.app or inline in iTerm

```
$ oksocial https://pbs.twimg.com/media/Cihw0Z0XEAE58rf.jpg
```

Open images related to the twitter search term "euros"

```
$ ./commands/tweetsearch boris johnson
scotlandbest        : RT @angelneptustar: Now @Theresa_May has lost her guardians Hill &amp; Timothy, who decided everything for her, have Remainer civil servants #H…
scrapegroat         : Feels like it's been a little while since Boris Johnson has grossly humiliated himself and his country. Sweepstake on the date of his next hilarious* blunder*?
angelneptustar      : Now @Theresa_May has lost her guardians Hill &amp; Timothy, who decided everything for her, have Remainer civil servants #Heywood &amp; Robbins taken over?  #May needs to B told what to say....says @ShippersUnbound in FALLOUT. @Borisjohnson #boris johnson #borisjohnson #Brexit https://t.co/Vof7qqfXPe
```

```
#!/usr/bin/env okscript

import com.baulsupp.oksocial.kotlin.*
import com.baulsupp.oksocial.services.twitter.model.*
import kotlinx.coroutines.experimental.runBlocking
import java.net.URLEncoder

runBlocking {
    var argumentString = arguments.joinToString("+") { URLEncoder.encode(it, "UTF-8") };

    val a = client.query<SearchResults>("https://api.twitter.com/1.1/search/tweets.json?tweet_mode=extended&q=" + argumentString)

    a.statuses.forEach { tweet ->
      println("%-20s: %s".format(tweet.user.screen_name, tweet.full_text))

      tweet.entities?.media?.firstOrNull()?.media_url_https?.let {
        show(it + ":thumb")
        println()
      }
    }
}
```