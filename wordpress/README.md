# WordPress integration (planned)

The first release is a standalone React application. A production WordPress integration is deliberately not represented as complete yet.

Recommended integration path:
1. Package the app as a static build.
2. Build a WordPress plugin with a shortcode and block that loads the app assets.
3. Add WordPress REST API endpoints with capability checks and nonce validation for server-side persistence.
4. Add uninstall/data-retention controls and integration tests.

Do not deploy an iframe pointing at an untrusted origin. Do not store customer financial data in public or unauthenticated endpoints.
