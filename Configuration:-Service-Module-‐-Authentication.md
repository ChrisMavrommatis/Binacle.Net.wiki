
Binacle.Net utilizes stateless JWT tokens to bypass the rate limiter. These tokens are generated through the authentication endpoint and remain valid for a specified duration. To enable the **Service Module** to create these tokens, you must configure several secrets.

The JWT settings are defined in the ``JwtAuth.json`` file, structured as follows:

```json
﻿{
  "JwtAuth": {
    "Issuer": "https://localhost:7194",
    "Audience": "https://localhost:7194",
    "TokenSecret": "ThisIsAVerySecretKeyMeantToBeStoredSecurelyAndNotLikeThisSoPleaseChangeIt",
    "ExpirationInSeconds": 3600
  }
}
```

1. **Issuer**: The URL that represents the entity that issued the token. It’s recommended to use your application’s base URL.
2. **Audience**: The intended recipient of the token. This is usually the same URL as the issuer.
3. **TokenSecret**: A secret key used to sign the JWT. The secret should be long and complex to enhance security.
4. **ExpirationInSeconds**: The duration for which the token is valid, specified in seconds. Adjust this value based on your application's needs, a common setting is 3600 seconds (1 hour).

Alternatively, you can pass all the JWT settings as environment variables using the following.
```bash
JwtAuth__Issuer
JwtAuth__Audience
JwtAuth__ExpirationInSeconds
JwtAuth__TokenSecret
```

You can also just pass the secret as an environment variable and have everything else in the json. For instance:

```bash
JwtAuth__TokenSecret="ThisIsAVerySecretKeyMeantToBeStoredSecurelyAndNotLikeThisSoPleaseChangeIt"
```

> [!WARNING]
>
> Environment variables take precedence over configuration file settings.

By using environment variables, you can easily manage sensitive information without hardcoding it in your configuration files.
