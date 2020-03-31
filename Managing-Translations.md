## About

Translations are mostly managed automatically through the release process and [https://lokalise.com/](https://lokalise.com/).

Our release process will extract `defaultMessage`s from our jsx and tsx files and add them to [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json)

[https://lokalise.com/](https://lokalise.com/) watches [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json) for changes and automatically pulls when a change occurs. A product manager is then in charge of ordering translations for the rest of our [supported languages](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/services/LocalesService/index.js/#L7-L27). You should not worry about changing [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json) yourself, the release process will do it for you.

When the translations have been finished by [https://lokalise.com/](https://lokalise.com/):

1. [Go to download](https://app.lokalise.com/download/545719385b969986085373.23301158/)

2. Fill out the form:

```
Format             => Select "JSON (.json)"
File structure     => Select "All keys to single file per language" and set example field to be `packages/blockchain-wallet-v4-frontend/src/assets/locales/%LANG_ISO%.%FORMAT%`
Empty translations => Select "Export as empty strings"
Order keys by      => Select "First added"
Plural format      => Select "Array"
Placeholder format => Select "Printf"
Indentation        => Select "2 spaces"
Options            => Unescape forward slashes
Data to export     => All
Trigger            => GitHub
```

3. Click build only

A PR will be created for you by lokalise.