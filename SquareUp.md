# SquareUp

## Aliases

**squareapi** -> https://connect.squareup.com{0}

# Authentication

Either use an existing granted token, or visit [Square Connect](https://connect.squareup.com/apps) and select an app. The Personal Access Token can be used to skip the authorisation flow.  Otherwise enter the Application ID and Secret.

```
$ oksocial --authorize squareup
Authorising SquareUp API
SquareUp Application Id [sqxxxx-XXXXXXXXXXXX]: 
SquareUp Application Secret: 
```

`$ oksocial --authorize squareup --token xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

# Bash Completion

```
$ squareapi /v2/location<tab>
/v2/locations                                                      /v2/locations/{location}/refunds
/v2/locations/9999999999999/refunds                                /v2/locations/{location}/transactions
/v2/locations/9999999999999/transactions                           /v2/locations/{location}/transactions/{transaction_id}
/v2/locations/9999999999999/transactions/{transaction_id}          /v2/locations/{location}/transactions/{transaction_id}/capture
/v2/locations/9999999999999/transactions/{transaction_id}/capture  /v2/locations/{location}/transactions/{transaction_id}/refund
/v2/locations/9999999999999/transactions/{transaction_id}/refund   /v2/locations/{location}/transactions/{transaction_id}/void
/v2/locations/9999999999999/transactions/{transaction_id}/void
```

# Queries

```
$ squareapi /v1/me/payments | jq -r '[.[] | .net_total_money.amount, .net_total_money.currency_code, .tender[0].receipt_url] | @csv'
97,"USD","https://squareup.com/receipt/preview/xxxxxxxxx"
```