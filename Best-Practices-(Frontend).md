## About

The majority of work in the web wallet happens in [blockchain-wallet-v4-frontend](https://github.com/blockchain/blockchain-wallet-v4-frontend/tree/development/packages/blockchain-wallet-v4-frontend).

## Project structure

* `src`
  * [assets](#assets)
  * [components](#components)
  * [data](#data)
  * [layouts](#layouts)
  * [middleware](#middleware)
  * [modals](#modals)
  * [providers](#providers)
  * [scenes](#scenes)
  * [services](#services)
  * [store](#store)

### [assets](https://github.com/blockchain/blockchain-wallet-v4-frontend/tree/development/packages/blockchain-wallet-v4-frontend/src/assets) 

This  directory contains locale resources and images

* `images`
* `locales`

### [components](https://github.com/blockchain/blockchain-wallet-v4-frontend/tree/development/packages/blockchain-wallet-v4-frontend/src/components)

This directory contains shared/reusable components across the project. Don't be too eager to add components here, to qualify as a shared/reusable component you should be using it in at least 3 places.

* `Alerts`
* `Announcements`
* `Balances`
* ...

### [data](https://github.com/blockchain/blockchain-wallet-v4-frontend/tree/development/packages/blockchain-wallet-v4-frontend/src/data)

The **data** folder contains different redux modules specific to the front-end behavior.

It also encapsulates the redux modules available in the core.

* `alerts`
* `analytics`
* `auth`
* `balance`
* (components)[#components]
* ...

### [data/components](https://github.com/blockchain/blockchain-wallet-v4-frontend/tree/development/packages/blockchain-wallet-v4-frontend/src/data/components)

The data/components folder contains redux modules that correspond to scenes and modals in the frontend. Each folder should contain the following:

* `actions.ts` -> Collection of action creators. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/actions.ts)
* `actionTypes.ts` -> Collection of action types. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/actionTypes.ts)
* `reducers.ts` -> Slice of state for the component. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/reducers.ts)
* `sagaRegister.ts` -> Registering action types and sagas. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/sagaRegister.ts)
* `sagas.ts` -> Collection of action side effects. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/sagas.ts)
* `sagas.utils.ts` (optional) -> Collection of reusable utility functions. [Example] (https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/sagas.utils.ts)
* `selectors.ts` -> Collection of selector functions for accessing slices of state. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/selectors.ts)
* `types.ts` -> Collection of types for component. [Example](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/packages/blockchain-wallet-v4-frontend/src/data/components/borrow/types.ts)


