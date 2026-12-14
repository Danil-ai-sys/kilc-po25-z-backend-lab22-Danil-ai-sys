# Report, lab 22

**Name: Sobar Danil**
**Group: PO 25-Z**

## Links

- My `settings` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab22-Danil-ai-sys/pull/2
- My `conflicts` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab22-Danil-ai-sys/pull/1

## Check

Why is `.env` in `.gitignore`, but `.env.example` is committed? One or two sentences.

`.env` holds real secrets (the signing key, passwords), so it must never get into git history, where anyone with access to the repository could read it. `.env.example` has only fake placeholder values and shows which variables the app needs, so a new developer can copy it to `.env` and fill in their own.

Pydantic already answers 422 to a bad value in a request. Give one case where only the CHECK rule in the database stops a bad row.

Pydantic checks only data that comes through the API. If a bid with a negative amount is written by something else, such as a script, a manual SQL query, another service, or a new endpoint where someone forgot the validation, Pydantic never sees it, and only the CHECK rule `amount > 0` in the database refuses the row.
