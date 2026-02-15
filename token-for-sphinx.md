After the regular QR auth flow for sphinx,


### Get JWT Token

```
POST https://{host}/api/auth/sphinx/token
Content-Type: application/json

{
  "token": "{signedToken}",
  "pubkey": "02abc...",
  "timestamp": 1234567890
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJkaXIi..."
}
```

Use this JWT as a Bearer token for subsequent API calls:
```
Authorization: Bearer eyJhbGciOiJkaXIi...
```


## Example API Call

List user's workspaces:

```bash
POST "https://hive.sphinx.chat/api/workspaces"
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJkaXIi...
```

**Response:**
```json
{
  "workspaces": [
    {
      "id": "abc123",
      "name": "My Workspace",
      "slug": "my-workspace",
      ...
    }
  ]
}
```
