# Dynamic variables

Dynamic variables give a new value every time they are used. Write them like normal variables, for example
`{{$guid}}` in a URL, header or body. The value is made when the request is sent.

| Variable | What it gives you | Example |
| --- | --- | --- |
| `{{$guid}}` | A random GUID | `3f2b8c1e-5a47-4d0b-9c36-7e1d2a9b4f10` |
| `{{$randomUUID}}` | A random GUID, same as `$guid` | `9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d` |
| `{{$timestamp}}` | Current time as Unix seconds (UTC) | `1761300000` |
| `{{$isoTimestamp}}` | Current time in ISO 8601 (UTC) | `2026-10-24T09:20:00.000Z` |
| `{{$randomInt}}` | A whole number from 0 to 1000 | `482` |
| `{{$randomBoolean}}` | `true` or `false` | `true` |
| `{{$randomEmail}}` | A fake email address | `maria.417@example.org` |
| `{{$randomFirstName}}` | A first name from a short built-in list | `Olena` |
| `{{$randomLastName}}` | A last name from a short built-in list | `Kovalenko` |
| `{{$randomAlphaNumeric}}` | One random character, a-z or 0-9 | `k` |
