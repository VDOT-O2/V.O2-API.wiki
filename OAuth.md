# OAuth 2.0 - API Authentication and Authorization

* [Client Authentication](#client-authentication)
* [Scopes](#scopes)
* [Authorization code](#authorization-code)
* [Refreshing an Access Token](#refreshing-an-access-token)
* [Calling the API](#calling-the-api)
* [Token errors](#token-errors)

## Client Authentication
Clients must authenticate with client credentials (client ID and secret) when issuing requests to the `/oauth/token` endpoint. Send them as `client_id` and `client_secret` form fields in the `application/x-www-form-urlencoded` request body (HTTP Basic authentication is not supported).

Please contact us by sending email to: info@vdoto2.com if you would like to be our API consumer.

## Scopes

> | scope              | grants access to                                                                                   |
> |--------------------|----------------------------------------------------------------------------------------------------|
> | `read:workouts`    | [GET workout by event id](Workout-By-Event-Id), [GET workouts by date range](Workouts-By-Date-Range) |
> | `write:upload-gps` | [Upload GPS data](UploadGps), [Upload GPS data for event](UploadGpsForEvent)                       |

Request multiple scopes by separating them with a space (`%20` in the URL).

## Grant Types

### Authorization code
The authorization code grant type is used to obtain both access tokens and refresh tokens and is optimized for confidential clients. Since this is a redirection-based flow, the client must be capable of interacting with the resource owner's user-agent (typically a web browser) and capable of receiving incoming requests (via redirection) from the authorization server.

The client initiates the flow by directing the resource owner's user-agent to the authorization endpoint. The client includes its client identifier, requested scope, local state, and a redirection URI to which the authorization server will send the user-agent back once access is granted (or denied).

`https://app.vdoto2.com/oauth/authorize?client_id=your_client_id&redirect_uri=https%3A%2F%2Fyourdomain.com&response_type=code&scope=read:workouts%20write:upload-gps&state=xyz`

> | parameter       | description                                                  |
> |-----------------|--------------------------------------------------------------|
> | `client_id`     | Your client ID                                               |
> | `redirect_uri`  | URL the user is redirected back to (URL-encoded)             |
> | `response_type` | Always `code`                                                |
> | `scope`         | Space-separated list of [scopes](#scopes)                    |
> | `state`         | Opaque value of your choice                                  |

The user signs in to V.O2 (if needed) and approves the access. The user is then redirected to `redirect_uri?code=<authorization_code>`.
If the user denies the access, the redirect contains an empty `code` and your `state`: `redirect_uri?code=&state=xyz`.

## Sandbox and Production environments

Please use following host names to obtain authorization code and tokens:
> - Sandbox: https://app.sandbox.vdoto2.com
> - Production: https://app.vdoto2.com


The client requests an access token from the authorization server's token endpoint by including the authorization code received in the previous step. When making the request, the client authenticates with the authorization server. The client includes the redirection URI used to obtain the authorization code for verification.

```bash
curl -X POST https://app.vdoto2.com/oauth/token \
	-d "client_id=your_client_id" \
	-d "client_secret=your_client_secret" \
	-d "grant_type=authorization_code" \
	-d "code=your_authorization_code" \
	--data-urlencode "redirect_uri=https://yourdomain.com"
```

The authorization server authenticates the client, validates the authorization code, and ensures that the redirection URI received matches the URI used to redirect the client before. If valid, the authorization server responds back with an access token and a refresh token.

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 604800,
  "tokenType": "Bearer",
  "refreshToken": "q2B7c0Jb3w0m9W1S4yQ7...Xh5bA=="
}
```

> | field          | description                                                                     |
> |----------------|---------------------------------------------------------------------------------|
> | `accessToken`  | JWT to send in the `Authorization: Bearer` header                               |
> | `expiresIn`    | Access token lifetime in seconds (7 days)                                       |
> | `tokenType`    | Always `Bearer`                                                                 |
> | `refreshToken` | Opaque Base64 string used to get a new access token. Store it securely          |

### Refreshing an Access Token

The client can make a refresh request to the token endpoint in order to refresh the access token.
Both the refresh token and the last issued access token are required (the access token may already be expired).

```bash
curl -X POST https://app.vdoto2.com/oauth/token \
	-d "client_id=your_client_id" \
	-d "client_secret=your_client_secret" \
	-d "grant_type=refresh_token" \
	-d "token=your_last_access_token" \
	--data-urlencode "refresh_token=your_refresh_token"
```

The response has the same format as above. Please note:
> - The refresh token is Base64 and can contain `+`, `/` and `=` characters, so it must be URL-encoded in the request body (`--data-urlencode` in curl).
> - The refresh token is rotated: every refresh returns a new refresh token and the previous one can no longer be used. Always store the new one.
> - An access token obtained by refreshing is valid for 90 days (`expiresIn`: `7776000`).

## Calling the API

Send the access token in the `Authorization` header of every [API request](List-Of-API-Endpoints):

```bash
curl https://api.vdoto2.com/v1/vdot-workouts/2024-01-01/2024-01-31 \
	-H "Authorization: Bearer your_access_token"
```

## Token errors

The token endpoint responds with HTTP `400 Bad Request` when the request cannot be processed:

```json
{
  "status": "NOK",
  "error": "invalid_client",
  "errorId": "",
  "errorCode": "",
  "requiresUserDismiss": false
}
```

> | error                   | description                                                                  |
> |-------------------------|------------------------------------------------------------------------------|
> | `invalid_payload`       | Missing required parameters or unsupported `grant_type`                      |
> | `invalid_code`          | Authorization code is unknown or expired                                     |
> | `invalid_client`        | Unknown `client_id` or wrong `client_secret`                                 |
> | `invalid_token`         | `token` (last access token) is not valid                                     |
> | `invalid_refresh_token` | Refresh token is unknown, expired, already used or issued for another user   |
