# Lyft

# Queries

Export Lyft ride history
```
$ lyftapi '/v1/rides?start_time=2015-01-01T00:00:00&limit=50' | jq -r '.ride_history[] | [.price.amount / 100, .origin.address, .dropoff.address, .driver.first_name] | @tsv
4.73	from	to	Michael
2.55	from	to	Ruben
0	from	to	Iasmini
2.55	from	to	Derrick
1.55	from	to	Tony
48.94	from	to	Daniel
1.55	from	to	Channon
30.44	from	to	Chaofan
30.22	from	to	Luke
29.11	from	to	Christian
```

```
$ lyftapi '/v1/eta?lat=37.80&lng=-122.45'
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

