# Sheetsu

Visit [Your APIs](https://sheetsu.com/your-apis) to get your sheet id. For authentication, find the details under "Show all cool options".  HTTP Verbs are selected with -X, and data submitted with "-d '{...}'"  

https://sheetsu.com/docs/beta

## Aliases

**sheetsuapi** -> https://sheetsu.com/apis/v1.0/{0}

## Limitations

Currently only supports a single authenticated Sheetsu API. 

## API List

Access public APIs without Authentication

```
$ sheetsuapi 020b2c0f
[
  {
    "id": "1",
    "name": "Peter",
    "score": "43"
  },
  {
    "id": "2",
...
```

Authenticate to access a restricted API

```
$ oksocial --authorize sheetsu
Sheetsu API Key []: xxxxxxxx
Sheetsu API Password []:
```

Posting a new row to your API

```
$ sheetsuapi 8b82ef7ce3b8 | jq -r '.[] | [.Name, .Age] | @tsv'
Jim	25
Todd	32
Yuri	102

$ sheetsuapi 8b82ef7ce3b8/_keys
[
  "Name",
  "Age",
  "Comments",
  "older"
]

$ sheetsuapi -X POST -d '{ "Name": "Yuri3", "Age": "102" }' 8b82ef7ce3b8
{
  "Name": "Yuri3",
  "Age": "102"
}

$ sheetsuapi 8b82ef7ce3b8 | jq -r '.[] | [.Name, .Age] | @tsv'
Jim	25
Todd	32
Yuri	102
Yuri3	102 
```

Full URL Path

```
$ oksocial https://sheetsu.com/apis/v1.0/8b82ef7ce3b8
```