# OkHttp Social Client

A curl like client based on [OkHttp](http://square.github.io/okhttp/) with tight integration for Mac OSX

```
$ uberprices buckingham palace
```

![Uber ETA](images/ubereta.png)

```
  show(staticMap(loc, dest, route?.routes?.firstOrNull()?.geometry))

  val prices = query<UberPriceEstimates>("https://api.uber.com/v1.2/estimates/price?start_latitude=${loc.latitude}&start_longitude=${loc.longitude}&end_latitude=${dest.latitude}&end_longitude=${dest.longitude}")
  val times = query<UberTimeEstimates>("https://api.uber.com/v1.2/estimates/time?start_latitude=${loc.latitude}&start_longitude=${loc.longitude}&end_latitude=${dest.latitude}&end_longitude=${dest.longitude}")

  for (price in prices.prices) {
    val time = times.times.find { it.productId == price.productId }

    val timeEstimate = time?.estimate?.let { "${it / 60} min" } ?: "Unknown"
    println(price.localizedDisplayName.padEnd(15) + "\t" + timeEstimate.padEnd(15) + "\t" + price.estimate);
  }
```

## Features

- Bash completion of URLs
- Mac OSX Support
  - Displays images in iTerm2
  - Opens other media in Preview
  - Saves oauth tokens in OSX Keychain
- Login (token generation) support and automatic authentication for
    - [Twitter](Twitter)
    - [Facebook](Facebook)
    - [Uber](Uber)
    - [Lyft](Lyft)
    - [Stack Exchange](StackExchange)
    - [Square](SquareUp)
    - [Github](Github)
    - [4sq](4sq)
    - [Sheetsu](Sheetsu)
    - [Twilio](Twilio)
    - [Slack](Slack)
- [OpenSC & Government ID Cards](OpenSC)
- [Managing Tokens](Managing-Tokens)
- [Javascript scripting support](Scripting)
- [Aliases](Aliases) "twitterapi /1.1/statuses/user_timeline.json"
- [Location](Location) support
- HTTP/2 Support
- Websocket support
- Sharing [Site Secrets](SiteSecrets) (Client Ids etc) 

# Installation

```
$ brew install yschimke/tap/oksocial
$ oksocial --authorize twitter
$ oksocial https://api.twitter.com/1.1/statuses/home_timeline.json
$ twitterapi /1.1/statuses/home_timeline.json
``` 

Optional Dependencies

```
$ brew install corelocationcli
$ brew install jq
```

Requires Java 8 and Mac OSX

```
$ brew cask install java
```

See [Running](Running) for command options

# Development

```
$ brew install jq
$ git clone https://github.com/yschimke/oksocial
$ cd https://github.com/yschimke/oksocial
$ . use_dev.sh
$ oksocial --authorize twitter
$ oksocial https://api.twitter.com/1.1/statuses/user_timeline.json
```

# Dependencies

- [OkHttp](http://square.github.io/okhttp/)
- [Ok2Curl](https://github.com/mrmike/Ok2Curl)
- [OpenSC](https://github.com/OpenSC/OpenSC/wiki)