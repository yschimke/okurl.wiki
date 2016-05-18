# Uber

## Limitations

Currently only supports public (non user) authentication or manual token authentication.

# Authentication

Either use an existing granted token, or visit the [Developer Dashboard](https://www.lyft.com/developers/manage) and select an app.

```
$ ./oksocial --authorize lyft
Authorising Lyft API
Lyft Client Id: DrXXXXXXX-xxx
Lyft Client Secret:
```

`$ ./oksocial --authorize lyft --token xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Queries

```
$ ./commands/lyftapi '/v1/eta?lat=37.80&lng=-122.45' | jq .
{
  "eta_estimates": [
    {
      "display_name": "Lyft Line",
      "ride_type": "lyft_line",
      "eta_seconds": 120
    },
    {
      "display_name": "Lyft",
      "ride_type": "lyft",
      "eta_seconds": 120
    },
    {
      "display_name": "Lyft Plus",
      "ride_type": "lyft_plus",
      "eta_seconds": 480
    }
  ]
}
```

