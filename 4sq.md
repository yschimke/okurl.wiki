# 4sq

## Aliases

**4sqapi** -> https://api.foursquare.com{0}

**4sqsearch** term

# Authentication

Either use an existing granted token, or visit the [My Apps](https://foursquare.com/developers/apps) and select an app.

```
$ oksocial --authorize 4sq
Authorising FourSquare API
FourSquare Client Id: XXXXXXXXXXXXXXXXXXXXXXXXXXXX
FourSquare Client Secret:
```

`$ oksocial --authorize 4sq --token xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Queries

```
$ 4sqapi '/v2/users/self' 
{
  "meta": {
    "code": 200,
    "requestId": "57526e68498e3a1433a790b0"
  },
  "notifications": [
    {
      "type": "notificationTray",
      "item": {
        "unreadCount": 0
      }
    }
  ],
  "response": {
    "user": {
      "id": "xxxxx",
      "firstName": "Yuri",
      "lastName": "Schimke",
      "gender": "male",
...
```

Shell Script

```
#!/usr/bin/env okshell

load("classpath:oksocial.js");
var loc = location();

var a = query("https://api.foursquare.com/v2/venues/explore?ll=${loc.latitude},${loc.longitude}&radius=5000&query=${arguments[0]}&openNow=true")

a.response.groups[0].items.map(function(venue) {
   var name = venue.venue.name;
   name += "                    ".substring(0, Math.max(0, 20 - name.length()));
   name = name.substring(0, Math.min(20, name.length));
   print(name + "\t" + venue.venue.contact.phone + "\t" + venue.venue.rating + "\t" + (venue.venue.location.distance / 1000) + " km" + "\t" + venue.venue.location.formattedAddress);
});

```

Output 

```
$ 4sqsearch -- 'wine bar'
Adesso              	5104205700	8.3	0.977 km	4395 Piedmont Ave (at Pleasant Valley Ave),Oakland, CA 94611
Underwood           	5109956660	8.3	1.66 km	308 41st St (at Broadway),Oakland, CA 94609
District Oakland    	5102729110	8.4	4.242 km	827 Washington St (at 9th St),Oakland, CA 94607
Marc 49             	5106522100	6.7	2.468 km	4915 Telegraph Ave,Oakland, CA 94609
Cato's Ale House    	5106553349	8.4	1.472 km	3891 Piedmont Ave (at Montell Ave),Oakland, CA 94611
```