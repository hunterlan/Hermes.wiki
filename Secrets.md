# Secrets

Hermes keeps secrets in your operating system's keychain instead of the JSON files in the data folder.

## What is stored in the keychain

- Variables with the secret type (both the initial and the current value)
- Credentials typed directly into an auth field: Basic password, Bearer token, API key value, OAuth client secret,
  OAuth password and the access and refresh tokens
- Unsaved drafts of open tabs, so credentials you typed survive a restart

## Where it is stored

| System | Storage |
| --- | --- |
| macOS | Keychain |
| Linux | The keyring, through libsecret (for example GNOME Keyring or KWallet) |
| Windows | A file encrypted with DPAPI |

Each data folder gets its own entry. All secrets of a folder are saved together, so macOS asks for access once.

## What stays in the JSON files

Everything else, including auth fields that use a `{{variable}}`. The reference is saved as written, and the value
comes from the variable. That is why the data folder is safe to commit.

## Where secrets are hidden

- Saved responses show credentials in the sent request as masked values
- History does not keep literal auth credentials
- Postman exports ask every time whether to include secrets (off by default)

## No keychain available

If the system has no usable keychain (for example Linux without a keyring), Hermes saves secrets as plain text in
the JSON files and shows a warning in the status bar.
