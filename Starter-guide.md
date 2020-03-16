## Contents

1. [Installation](###installation)
2. [Pre-commit testing](###pre-commit-testing)

### Installation
Installation and local launch process process is described in [README.md](https://github.com/blockchain/blockchain-wallet-v4-frontend/blob/development/README.md#local-development)

### Pre-commit testing
To add automatic pre-commit tests and lint check run the following script in the project root

```sh
echo $'#!/bin/sh\n\nyarn vet' > ./.git/hooks/pre-commit && chmod +x ./.git/hooks/pre-commit
```