# Location Support

OkSocial uses CoreLocationCLI on OSX to get the location.  Use this for writing scripts based around your current location.

## CoreLocation

```
$ okshell
jjs> var a = location();
jjs> print(a);
51.501364,-0.144084
jjs> a.latitude
51.501364
jjs> a.longitude
-0.144084
```

## Manual Overides

```
$ cat ~/.oksocial-location.json
{
  "latitude": 51.501364,
  "longitude": -0.144084
}
```