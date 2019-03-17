The GitLab configuration looks like this:

```json
{
  "sources": [
    {
      "name": "Personal GL",
      "canonical": "gitlab",
      "token": "token"
    }
  ]
}
```

The token is created at https://gitlab.com/profile/personal_access_tokens, with access only to the Scope `api`.