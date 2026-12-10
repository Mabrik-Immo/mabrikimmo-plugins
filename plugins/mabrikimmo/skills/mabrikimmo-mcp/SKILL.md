---
name: mabrikimmo-mcp
description: Rules for any call to the Mabrik'Immo MCP server (tools such as search-operations, get-operation, create-*, update-*, delete-*, upload-*-media, report-feedback). Use whenever the user asks to read, create, update, delete or upload anything in Mabrik'Immo — opérations, simulations, lots, profils, contacts, offres, notaires, planning, médiathèque — even if they do not name the MCP server.
---

# Work with the Mabrik'Immo MCP server

The server acts inside the account of the user who connected it, with the access levels that user granted. Every write changes real business data.

## Start

1. If your client has tool search, use it to load only the tools the task needs. Do not load the whole catalog.
2. Call `get-key-context` once to learn the account, the user and the granted access levels. Call `list-account-features` when you need to know if a module is active.
3. When a tool is missing or refused, the access level or the account feature is probably off. Tell the user; do not try other tools to get around it.

## Read before you write

- Find before you create: use `search-operations` (or the matching `list-*` / `search-*` tool) and reuse an existing record. Create only when the user confirms that the record does not exist.
- Use IDs and UUIDs that a tool returned. Never guess an ID.
- Follow the input schema of each tool exactly: monetary amounts are integer cents (`*_in_cents`), rates are percentage points, dates use the format the schema states.

## Full-form updates

Tools named `update-*` replace the whole record:

1. Read the record with its `get-*` tool.
2. Change only the values the user asked to change.
3. Send every form field back, with the `updated_at` value you read.
4. On a conflict (the record changed since you read it): read it again, apply the same change, send it again once. If it conflicts again, stop and tell the user.

## After every call

- Check `result.isError`. When it is `true`, read the message, correct the input and retry at most once. Do not loop.
- Do not report success to the user until the response confirms it.

## Destructive tools

Before you call a `delete-*`, `remove-*`, revoke or any tool that the server marks as destructive, name the exact record to the user and get an explicit "yes". One confirmation covers one record.

## Quotas

The server limits calls per account per day and per key per minute. Prefer one list call to many single reads. When you get a rate-limit error, stop and tell the user when to try again; do not retry in a loop.

## Files

Use `upload-operations-media`, `upload-profiles-media`, `upload-contacts-media` or `upload-finances-media`:

- Public HTTPS file: send its address in `url`.
- Local file: call the tool **without** `url`. It returns `upload_url`, `expires_at` and a ready `command`: `curl -F 'file=@<chemin du fichier>' '<upload_url>'`. Put the local file path in place of `<chemin du fichier>` and run the command in a shell.
- The upload URL works once. If the server refuses the file, the URL stays usable for 15 minutes: fix the file and run the command again. After a success, or after `expires_at`, call the tool again for a new URL.
- Never encode a file in base64 and never paste file contents into a tool argument.
- Without a shell, ask the user for a public HTTPS link or to upload the file in the app.

The upload response is the media JSON, with its `uuid`. Send that UUID to the tools that take a file, for example `attach-countersigned-offer`, `create-quick-sale` (`photo_uuids`) or `start-property-asset-loan-reading` (`file_uuid`).

## Report a problem to Mabrik'Immo

Call `report-feedback` once per problem:

- `kind`: `error` for an unexpected error, `unexpected_behaviour` for a tool that does not do what its description says, `suggestion` for a missing tool or field the user needed.
- `message`: short factual text, 4000 characters maximum: the tool, what you expected, what happened.
- `operation`: the name of the tool (for example `create-operation-simulation`) or REST route the problem is about.
- `related_request_id`: the request id of the failed call, when you have it. Without it, the server links the last failed call of the key.

Do not include personal data (names, e-mails, phone numbers, addresses, amounts linked to a person). Do not report input errors that the error message already explains.

## Privacy

The data belongs to the user's account. Do not copy it to other services unless the user asks.
