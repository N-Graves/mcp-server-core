# Changelog

Notable changes, newest first, taken from the commit history.

## 0.1.0 (2026-09-07)
- Move the npm scope to @nasdigitaluk and pin public publishing
- Carry OAuth scopes through the catalogue, and response headers through the client
- Add TokenStore and dynamic headers, for credentials that expire
- Resolve $ref parameters, and take path params from the route template
- Share the catalogue generator and the dispatcher
- Drop the one-off zod url diagnostic; the finding lives in the test now
- Shared spine for the MCP servers
