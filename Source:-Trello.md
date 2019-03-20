On Trello we have to be aware that we only get notified if mentioned or added to a card/board (IIRC) to receive notifications of a hole Board you have to "Watch" the Board

The Trello configuration looks like this:

```json
{
  "sources": [
    {
      "name": "Personal TR",
      "canonical": "trello",
      "token": "token",
      "api_key": "api_key"
    }
  ]
}
```

The `api_key` is created at https://trello.com/app-key and for the `token` you have to manually generate one following the link on the page for the `api_key`.
