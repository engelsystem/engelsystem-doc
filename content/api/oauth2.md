---
title: "OAuth2 Server"
date: 2026-12-10T21:30:00+01:00
---

The Engelsystem can act as an OAuth2 authorization server so that other applications can log in users
with their Engelsystem account and read basic profile data.
It is disabled by default.

It supports the authorization code grant with refresh tokens.
OpenID Connect is not supported, the `openid` scope is rejected.

## Setup

Generate an RSA key pair and an encryption key:

```bash
openssl genrsa -out storage/oauth-private.key 2048
openssl rsa -in storage/oauth-private.key -pubout -out storage/oauth-public.key
chmod 600 storage/oauth-private.key storage/oauth-public.key
php -r 'echo bin2hex(random_bytes(32));'
```

The key files must be readable by the web server user.
Their permissions must be one of `400`, `440`, `600`, `640` or `660`, otherwise a notice is raised when they are loaded.

The options can only be set in the config file or by env vars, see [configuration]({{% ref "admin/configuration" %}}):

| Name                               | Env var                    | Default   | Description                                                                 |
|------------------------------------|----------------------------|-----------|-----------------------------------------------------------------------------|
| `oauth2_server.enabled`            | `OAUTH2_SERVER_ENABLED`    | `false`   | Enables the OAuth2 server, its admin page and the user settings page        |
| `oauth2_server.private_key`        | `OAUTH2_PRIVATE_KEY`       |           | Path to the private key, used to sign access tokens                         |
| `oauth2_server.public_key`         | `OAUTH2_PUBLIC_KEY`        |           | Path to the public key, used to verify access tokens                        |
| `oauth2_server.encryption_key`     | `OAUTH2_ENCRYPTION_KEY`    |           | Secret used to encrypt authorization codes and refresh tokens               |
| `oauth2_server.access_token_ttl`   | `OAUTH2_ACCESS_TOKEN_TTL`  | `3600`    | Access token lifetime in seconds (1 hour)                                   |
| `oauth2_server.refresh_token_ttl`  | `OAUTH2_REFRESH_TOKEN_TTL` | `2592000` | Refresh token lifetime in seconds (30 days)                                 |

Key paths are either absolute or relative to the Engelsystem directory.
Authorization codes are valid for 10 minutes, this is not configurable.

Example `config/config.php`:

```php
<?php
return [
    'oauth2_server' => [
        'enabled' => true,
        'private_key' => 'storage/oauth-private.key',
        'public_key' => 'storage/oauth-public.key',
        'encryption_key' => '<output of the php command above>',
    ],
];
```

## Managing clients

Clients are managed on the "OAuth2 clients" admin page (`/admin/oauth2-clients`).
It requires the `oauth2.clients.edit` permission, which is granted to the `Developer` group by default.

| Field                       | Description                                                                                         |
|-----------------------------|-----------------------------------------------------------------------------------------------------|
| Name                        | Shown to users on the consent screen and in their settings                                          |
| Client ID                   | Generated when the client is created, shown when editing it                                         |
| Redirect URIs               | One per line. The `redirect_uri` sent by the client must match one of them exactly. If the client does not send one, exactly one redirect URI must be registered |
| Confidential client         | Confidential clients (for example server side applications) authenticate with a client secret. Public clients (for example mobile or single page apps) have no secret and must use PKCE |
| Generate a new client secret | Replaces the secret of a confidential client, the old one stops working                            |
| Active                      | Inactive clients can not be used, existing tokens stop working                                      |
| Scopes                      | The scopes the client may receive, see [scopes](#scopes-and-user-data)                              |
| Grant types                 | `authorization_code` and `refresh_token`. The token endpoint only accepts the grant types enabled here |
| Angel types                 | Limits the client to members of the selected angel types. Leave empty to allow all users            |

For angel types that are not restricted, a membership is sufficient to use the client.
Restricted angel types require a confirmed membership.

A client secret is generated when a confidential client without a secret is saved, or when a new secret is requested.
It is only shown once on the following page and stored hashed.

The active state and the angel type restriction are checked on authorization and on every use of an access or refresh token,
so removing a user from an angel type or deactivating the client also ends existing access.

## Endpoints

All paths are relative to the Engelsystem URL.

| Endpoint           | Method      | Description                                           |
|--------------------|-------------|-------------------------------------------------------|
| `/oauth2/authorize` | `GET`       | Authorization endpoint, shows the consent screen     |
| `/oauth2/token`     | `POST`      | Token endpoint for the `authorization_code` and `refresh_token` grants |
| `/oauth2/userinfo`  | `GET`       | Returns user data, requires `Authorization: Bearer <access token>` |

When the server is disabled, all endpoints return a 404 error.

Clients authenticate at the token endpoint either with HTTP Basic authentication
or with `client_id` and `client_secret` in the POST body.
Public clients only send `client_id`.

PKCE is required for public clients and optional for confidential clients.
Only the `S256` method is accepted.
`code_challenge_method=S256` must be sent explicitly, as the method defaults to `plain`, which is rejected.

Each authorization code can only be used once.
Each use of a refresh token returns a new refresh token and invalidates the old one.

## Scopes and user data

Scopes are requested space separated in the `scope` parameter.
Unknown scopes are rejected with an `invalid_scope` error.
Known scopes that are not enabled for the client are removed from the request.
Without any scope, the userinfo response only contains `sub`.

| Scope        | Claims                                                                                   |
|--------------|------------------------------------------------------------------------------------------|
| (always)     | `sub`: User ID as string                                                                 |
| `profile`    | `name`: Display name<br>`preferred_username`: Nick name<br>`given_name`, `family_name`: First and last name, only if [display full name]({{% ref "admin/configuration#display-full-name" %}}) is enabled<br>`pronoun`: Only if [pronouns]({{% ref "admin/configuration#pronouns" %}}) are enabled |
| `email`      | `email`: E-mail address<br>`email_verified`: Whether the e-mail address is confirmed (boolean) |
| `angeltypes` | `angeltypes`: List of angel types with `id`, `name` and `supporter` (boolean). Restricted angel types are only included if the membership is confirmed |
| `groups`     | `groups`: List of permission group names                                                 |

Claims that are `null` or an empty string are omitted, empty lists are returned as `[]`.

Example response with all scopes:

```json
{
  "sub": "42",
  "name": "Jane Doe",
  "preferred_username": "jane",
  "given_name": "Jane",
  "family_name": "Doe",
  "pronoun": "she/her",
  "email": "jane@example.com",
  "email_verified": true,
  "angeltypes": [
    {"id": 3, "name": "Heralds", "supporter": false},
    {"id": 7, "name": "Infodesk", "supporter": true}
  ],
  "groups": ["Angel", "Shift Coordinator"]
}
```

## Example flow

The following example uses a confidential client with PKCE.
For a public client, leave out the client secret and send `client_id` in the POST body instead.

Create a PKCE code verifier and challenge:

```bash
verifier=$(openssl rand -hex 32)
challenge=$(printf '%s' "$verifier" | openssl dgst -sha256 -binary | openssl base64 -A | tr '+/' '-_' | tr -d '=')
```

Open the authorization URL in a browser (line breaks added for readability):

```
https://engelsystem.example.com/oauth2/authorize
  ?response_type=code
  &client_id=<client id>
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &scope=profile%20email
  &state=<random state>
  &code_challenge=<challenge>
  &code_challenge_method=S256
```

After the user approved the request, the browser is redirected to
`https://app.example.com/callback?code=<code>&state=<random state>`.
If the user denied it, the redirect contains `error=access_denied` instead.

Exchange the code for tokens:

```bash
curl -u '<client id>:<client secret>' \
  -d grant_type=authorization_code \
  -d code='<code>' \
  -d redirect_uri=https://app.example.com/callback \
  -d code_verifier="$verifier" \
  https://engelsystem.example.com/oauth2/token
```

```json
{
  "token_type": "Bearer",
  "expires_in": 3600,
  "access_token": "eyJ0eXAiOiJKV1Qi...",
  "refresh_token": "def50200..."
}
```

Request the user data:

```bash
curl -H 'Authorization: Bearer <access token>' https://engelsystem.example.com/oauth2/userinfo
```

Get a new access token once it expired:

```bash
curl -u '<client id>:<client secret>' \
  -d grant_type=refresh_token \
  -d refresh_token='<refresh token>' \
  https://engelsystem.example.com/oauth2/token
```

## Client configuration

Most applications with generic OAuth2 login support can be configured with these values:

| Setting           | Value                                               |
|-------------------|-----------------------------------------------------|
| Authorization URL | `https://engelsystem.example.com/oauth2/authorize`  |
| Token URL         | `https://engelsystem.example.com/oauth2/token`      |
| Userinfo URL      | `https://engelsystem.example.com/oauth2/userinfo`   |
| Scopes            | `profile email` (plus `angeltypes` or `groups` if needed) |
| User ID field     | `sub`                                               |
| Username field    | `preferred_username`                                |
| E-mail field      | `email`                                             |

## Users

When an application requests access, users who are not logged in are sent to the login page first.
They are then shown a consent screen with the application name and the requested data,
where they can approve or deny the request.

The "Applications" settings page (`/settings/oauth2-applications`) lists the applications that can currently access the account.
Revoking an application invalidates all its access and refresh tokens for that user.
The application has to request authorization again afterwards.
