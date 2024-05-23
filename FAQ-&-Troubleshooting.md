### URL Blocked
If you run inside the Editor, then the callback to "localhost" is being used. It's allowed only for apps that have `App Mode: Development`. The demo scene will not work inside the Editor is your app is set to `App Mode: Life`.
If you still get the error, please check the asset with default settings, it should work both inside the Editor and for builds for any platform.