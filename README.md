# VS Team Drone Flights player (Debris Management Demo)

A static page that plays an ArcGIS Video Server video next to a map with telemetry (frame outline, line of sight, sensor location and trail), runs an in-browser debris detector with human review, and sends confirmed debris to the Emergency Debris Management assessments layer. Built with ArcGIS Maps SDK for JavaScript 5.2 map components and shown in the **VS Team Debris Management Demo** Experience Builder app through the Embed widget.

- Page: https://ryanatesri.github.io/vsteam-debris-player/
- Video: portal item `abf509cadd8a4661baca586753ed634d` on https://devbg01878.esri.com/portal (resolved to its video layer after sign-in).
- Sign-in: built-in ArcGIS Enterprise username and password (no Entra / SAML). With `appId` empty and `builtinSignIn: true`, the page shows a "Sign in" button that opens the SDK sign-in dialog and calls the portal's `generateToken`.
- Settings: `config.js`. Every value can be overridden with a URL query parameter, e.g. `?videoLayerUrl=<item id or VideoServer/0 URL>`.

This is a separate copy of `ryanatesri/videoserver-exb-player` (which serves the original EDM Center app); changes here do not affect that app. Saved flights use their own browser storage key.
