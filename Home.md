### Welcome to Simple Facebook Sign-In wiki!
The asset provides Facebook sign-in with OAuth 2.0 for Android, iOS, Windows, Mac, Universal Windows Platform (UWP) and WebGL apps made with Unity.

### Benefits
* Cross-platform user auth for cross-platform games and apps
* No plugins, no 3rd party libs, no dependencies
* No impact to build size
* More security for client-server apps (get an access token on a client, get all user data on a server to avoid tampering)

### Alternatives
* [Facebook SDK for Unity](https://developers.facebook.com/docs/unity/)

### Understanding how it works
* General workflow:
	- An app navigates a user to a server OAuth endpoint using a default web browser (embedded webviews are not allowed)
	- The user signs in with his login and password
	- The server OAuth endpoint redirects the user to `Redirect URI` (it's a deep link to the app when possible) and provides `code` to the app in URI parameters)
	- The app is activated, obtains `code` and exchanges it for `access token`
	- The app requests user data with `access token`

* For Android, iOS, Universal Windows Platform:
	- **The platforms support deep linking**
	- `Redirect URI` is a deep link which activates the app and provides URI parameters

* For Windows, Mac and Editor
	- **The platforms don't support deep linking**
	- `Redirect URI` is `http://localhost:port/` with a random port
	- The app listens to localhost with `HttpListener` to obtain `code`
	- Further workflow is the same (exchanging `code`, requesting user data)

* For WebGL
	- **The platform doesn't support deep linking, but also can't listen to localhost**
	- The app requests `access token` directly (the `code` exhange step is skipped)
	- `Redirect URI` is `Application.absoluteURL` which is the URL of the app on web hosting
	- The app is launched in a new browser tab and obtains `access token` from `Application.absoluteURL`
	- The app can now request user data with `access token`

### Terminology
* `URI` is a uniform resource identifier.
* `URL` is a uniform resource locator. URL is the subset of URI, it identifies the web address or location of a unique resource.
* `Custom URI scheme` is the first part of a URI before `:`, it's used to determine an app that should be activated. The second part of a URI is `path`, it can be used to pass additional parameters to the app. For example, `facebook.auth:/oauth2callback` has `facebook.auth` scheme and `/oauth2callback` path. It's the way how **deep linking** works when your app is activated by URI redirecting. Note that `path` should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URI scheme` for Android and iOS.

### Preconditions
* Pick your `Custom URI scheme` (or `Protocol`), in my example it is `facebook.auth`, but it can be `myapp.auth` (**note** that `Custom URI scheme` is not the same as your actual package name or bundle id)
* For Android, iOS, UWP: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below
* For Android: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URI scheme` inside, like `<data android:scheme="facebook.auth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO REPLACE** `facebook.auth` with your `Custom URI scheme`!
* For iOS: navigate to `Player Settings > Other > Configuration` and add your `Custom URI scheme` to `Supported URL schemes`, for example "facebook.auth"
* For Universal Windows Platform: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it **MUST** contain a period symbol, for example `facebook.auth`), then enable `InternetClient` in `Capabilities`

### Setup steps
1) Visit https://developers.facebook.com/apps
2) Create a new app if needed
3) Make sure that `Facebook Login` is added to `Products` (add if not)
4) Copy `App ID`

### Additional steps for Android, iOS and UWP
0) **This section is under development, it will be updated soon**, please watch for asset updates.
1) Open `Facebook Login` from `Products` and navigate to `Settings > Valid OAuth Redirect URIs`. The problem is that Facebook doesn't allow deep links for `Valid OAuth Redirect URIs` (it requires "https" in the URL). So we have to use the following **workaround** (I've registered a bug on this).
2) Visit https://tinyurl.com and create a short URL for your deep link `facebook.auth:/oauth2callback` (use your scheme).
3) Paste the obtained URL to `Valid OAuth Redirect URIs`. This makes possible to return to your app using deep links and passing data to it after users login.
4) Paste the obtained URL to `_redirectUri` variable inside `FacebookAuth.Auth` (line 94).
	
### Usage
1) Check our `Example` scene and C# code of `Example.cs`
2) Call `FacebookAuth.Auth`
	* For Android, iOS, UWP: pass `Client ID` and `Custom URI scheme` (or `Protocol`)
	* For Windows, Mac and WebGL: pass `Client ID`
3) Set `AuthCallback` as the last argument for `FacebookAuth.Auth`
4) Build and test

### Next steps (extend the asset by yourself):
* You can add more scopes (like `email`) from your Facebook app settings, then edit `UserInfoEndpoint` and `AccessScope` constants inside the `FacebookAuth` class
* You may want to save access tokens for further use, please refer to `TokenExchangeResponse` class and uncomment all properties
* Check `expires_in` and request a new access token with `refresh_token`
* If you have the backend (server-side), send access tokens and get user info on it (to avoid tapmering user data when sending from a client to your server)

### Notes
* Don't use the default `App ID` and `Custom URI scheme` that come with the asset in production, they are for test purposes only and can be disabled/blocked
* Don't forget to send your Facebook app for review to remove limitations
* Don't forget to leave a review on the Asset Store

### Support
* [FAQ & Troubleshooting](https://github.com/hippogamesunity/SimpleFacebookSignIn/wiki/FAQ-&-Troubleshooting)
* [Discord](https://discord.gg/4ht2AhW)

### Links
* [Meta for Developers](https://developers.facebook.com/apps)
* [OIDC Code Flow with PKCE for Manually Built Facebook Login Flows](https://developers.facebook.com/docs/facebook-login/guides/advanced/oidc-token)