## About

Translations are mostly managed automatically through the release process and [https://lokalise.com/](https://lokalise.com/).

Our release process will extract `defaultMessage`s from our jsx and tsx files and add them to [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json)

[https://lokalise.com/](https://lokalise.com/) watch [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json) for changes and automatically pulls when a change occurs. A product manager is then in charge of ordering translations for the rest of our [supported languages](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/services/LocalesService/index.js/#L7-L27). You should not worry about changing [locales/en.json](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/assets/locales/en.json) yourself, the release process will do it for you.

When the translations have been finished by [https://lokalise.com/](https://lokalise.com/) they will create a PR similar to https://github.com/blockchain/blockchain-wallet-v4-frontend/pull/2182
