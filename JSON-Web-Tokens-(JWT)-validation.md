Facebook returns `id_token` as a part of token response. You can use `JWT` class from my asset to parse JWT and validate its' signature. If you have ASP.NET backend, move this class to it.

### Nonce
If you need to send custom `nonce` with a token request, edit the authorization request inside `Auth` method. By default, a random GUID is used.
>A randomly generated string to further verify the Authentication Token.

### Links
* JWT validation: https://developers.facebook.com/docs/facebook-login/limited-login/token/validating
* Public keys for signature validation: https://www.facebook.com/.well-known/oauth/openid/jwks/
* JWT debugger: https://jwt.io/