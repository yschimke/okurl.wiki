# Twitter

## Aliases

**twitterapi** -> https://api.twitter.com{0}

**tweetsearch** a OR b -> twitter search for any string

# Authentication (OkSocial App)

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

Images will be opened in Preview.app

```
$ oksocial https://pbs.twimg.com/media/Cihw0Z0XEAE58rf.jpg
```

Open images related to the twitter search term "euros"

```
$ tweetsearch euros filter:media
```