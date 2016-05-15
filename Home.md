# OkHttp Social Client

A curl like client based on OkHttp

## Features

- Login (token generation) support and automatic authentication for
    - [Twitter](Twitter)
    - [Facebook](Facebook)
    - [Uber](Uber)
- [Javascript scripting support](Scripting)
- [Aliases](Aliases) "./twitterapi /1.1/statuses/user_timeline.json"
- HTTP/2 Support
- Mac OSX Support (opens images automatically)

# Installation

`$ brew install yschimke/tap/oksocial` (out of date currently)

# Development

```
$ git clone https://github.com/yschimke/oksocial
$ cd https://github.com/yschimke/oksocial
$ oksocial https://api.twitter.com/robots.txt
```

# Dependencies

- [OkHttp](http://square.github.io/okhttp/)
- [Ok2Curl](https://github.com/mrmike/Ok2Curl)