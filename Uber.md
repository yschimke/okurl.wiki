# Uber

```
$ brew install yschimke/tap/uberalles
$ ubereta buckingham palace
```

![Uber ETA](images/ubereta.png)

## Aliases

**uberapi** -> https://api.uber.com{0}

## Limitations

Currently only supports manual token authentication, so authenticating with the server token will give limited access.

# Authentication

Either use an existing granted token, or visit the [Developer Dashboard](https://developer.uber.com/dashboard) and select an app.

![Uber Server Token](images/uberservertoken.png)

`$ oksocial --authorize uber --token xxxxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Queries

```
$ uberapi '/v1/products?latitude=37.8&longitude=-122.2' | jq .
{
  "products": [
    {
      "capacity": 4,
      "product_id": "04a497f5-380d-47f2-bf1b-ad4cfdcb51f2",
      "price_details": {
        "service_fees": [
          {
            "fee": 1.55,
            "name": "Booking fee"
          }
        ],
        "cost_per_minute": 0.15,
        "distance_unit": "mile",
        "minimum": 6.55,
        "cost_per_distance": 0.85,
        "base": 1.5,
        "cancellation_fee": 5,
        "currency_code": "USD"
      },
      "image": "http://d1a3f4spazzrp4.cloudfront.net/car-types/mono/mono-uberx.png",
      "shared": false,
      "short_description": "uberX",
      "display_name": "uberX",
      "description": "uberX"
    },
```

