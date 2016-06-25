# Twitter

## Aliases

**twitterapi** -> https://api.twitter.com{0}

**tweetsearch** a OR b -> twitter search for any string

## Limitations

Currently only supports manual token authentication or PIN Authentication

# Authentication (OkSocial App)

This will launch a web browser and ask you to approve access for OkSocial.

```
$ oksocial --authorize twitter
Authorising Twitter API
Consumer Key [O2h47Hy8FNsz956UNmXJpXJNW]:
Consumer Secret [**************************************************]:
```

This mechanism relies on having http://localhost:3000/callback as an approved callback, or not locking the callback.  However a callback url must be entered into the Twitter app page in either case.

# Authentication (PIN - OOB)

This will launch a web browser and ask you to approve access for OkSocial or another client, then give you a pin to enter.

```
$ oksocial --authorize twitter --pin
Authorising Twitter API
Authorise by entering the PIN through a web browser
Enter PIN: 
```

![Twitter PIN](images/twitterpin.png)

## Authentication (other apps)

`$ oksocial --authorize twitter --token screenname,consumerKey,consumerSecret,token,secret`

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

Open images from your last 20 tweets

```
$ twitterapi '/1.1/statuses/user_timeline.json?count=20' | jq -r '.[].entities?.media[]?.media_url_https' | xargs oksocial
https://pbs.twimg.com/media/CjnpCiMWUAAGAWv.jpg
https://pbs.twimg.com/media/Cjo0LYBUgAA3lUT.jpg
https://pbs.twimg.com/media/CjmaqoKVAAAq8le.jpg
https://pbs.twimg.com/media/CjkYk01WgAEMJh4.jpg
https://pbs.twimg.com/media/CjehKkmVEAQVSRG.jpg
https://pbs.twimg.com/media/CjZ6mqOWkAIIFj0.jpg
```