The config file looks like ( could be in JSON, TOML, YAML, HCL, and Java properties config files):

```json
{
  "port": "8080",
  "sources": [
    {
      "name": "Work - GH",
      "canonical": "github",
      "token": "token"
    },
    {
      "name": "Personal - GL",
      "canonical": "gitlab",
      "token": "token"
    },
    {
      "name": "Work - TR",
      "canonical": "trello",
      "api_key": "api_key",
      "token": "token"
    },
    {
      "name": "Personal - TR",
      "canonical": "trello",
      "api_key": "api_key",
      "token": "token"
    },
    {
      "name": "Personal - ZP",
      "canonical": "zeplin",
      "token": "token"
    }
  ]
}
```

All the flags can be specified on the Config file too (ex: `port`)

Of course none of the sources is required, this is just an example of some sources.

The attributes of each source are:
* `name`: The display name it'll have on the left sidebar
* `canonical`: The canonical of the Source, this should be one of the supported Sources.
* Identifications: Some Sources use just a `token` some use `api_key` and `token` so depending on the Source you'll have to provide a valid configuration for it.

To know more on how to configure an specific Source check the documentation of each one.