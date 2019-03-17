The Zeplin configuration looks like this:

```json
{
  "sources": [
    {
      "name": "Personal ZP",
      "canonical": "zeplin",
      "token": "token"
    }
  ]
}
```

This is more of a hack, Zeplin do not provide any public API, but they use one. This implementation is WIP but works, basically what you need to do is:

* Login to [Zeplin](https://app.zeplin.io/login)
* Open the Browser Console and go to Network
* Then filter by XHR
* Search for any request on the Domain `api.zeplin.io` and on the `Headers` go to the Request headers and look for one named `zeplin-token`.
* Copy the value and that's the `token` for the config

For now I did not find a way to know which Notifications did you already viewed so for now it's a list of all the notifications.
