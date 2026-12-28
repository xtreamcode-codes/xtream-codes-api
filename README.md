# Xtream Codes API: OpenAPI spec and Postman collection

A machine-readable description of the player-facing Xtream Codes API, maintained by [xtreamcode.codes](https://xtreamcode.codes/).

This is independent documentation. It is not affiliated with the former Xtream Codes company, and it does not provide channels, playlists or subscriptions.

## Files

| File | What it is |
|---|---|
| [`xtream-api.openapi.json`](xtream-api.openapi.json) | OpenAPI 3.1 file, version 1.1.0: 9 paths and 17 schemas |
| [`xtream-api.postman_collection.json`](xtream-api.postman_collection.json) | Postman v2.1 collection: 18 requests in 5 folders |

They cover the `player_api.php` account call and its ten named actions, `get.php`, `xmltv.php` and the stream URL patterns.

## Quick start

**Postman:** import the collection, then set the `server`, `username` and `password` variables. Send the account request first, because it shows whether the server answers and the login is active.

**OpenAPI:** check the file with Redocly:

```sh
npx @redocly/cli lint xtream-api.openapi.json
```

Your username and password are sent in the request URL. Clear them before you share an exported collection, a log or a screenshot.

## How this was checked

- The ten actions, the account call, `xmltv.php` and the live, movie and series paths come from the vendor's archived Player API v2 notes.
- `get.php`, the timeshift path and the path form of the account call are not in those notes. They follow the conventions that panel implementations share.
- **No live panel was used to produce these files.** Panels differ, so test against your own server before relying on a field.

## Documentation

- [API reference and downloads](https://xtreamcode.codes/xtream-api-spec/)
- [Endpoint guide](https://xtreamcode.codes/guides/xtream-api-endpoints/)
- [How authentication works](https://xtreamcode.codes/guides/xtream-api-authentication/)
- [HTTP status codes](https://xtreamcode.codes/guides/xtream-http-status-codes/)
- [Changelog](https://xtreamcode.codes/changelog/)

## Corrections

If something is wrong, open an issue with the request, the response and what you expected. Remove your server address, username and password first.

## Licence

[MIT](LICENSE)
