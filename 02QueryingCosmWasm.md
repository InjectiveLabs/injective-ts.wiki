## Querying CosmWasm smart contracts

- get the query string payload for getting the allowance for a contract

```ts
import { QueryContractAllowance } from '@injectivelabs/sdk-ts'

const query = new QueryContractAllowance({}).toPayload()

console.log(query)
```

- get the query string payload for getting contract state from chain grpc wasm api

```ts
import { QueryContractConfig } from '@injectivelabs/sdk-ts'

const query = new QueryContractConfig({}).toPayload()

console.log(query)
```


- get the query string payload for getting contract marketing info

```ts
import { QueryContractMarketingInfo } from '@injectivelabs/sdk-ts'

const query = new QueryContractMarketingInfo({}).toPayload()

console.log(query)
```

- get the query string payload for getting locked lp funds

```ts
import { QueryLockedLpFunds } from '@injectivelabs/sdk-ts'

const query = new QueryLockedLpFunds({}).toPayload()

console.log(query)
```

- get the query string payload for getting registered contract vaults from the wasm rest client

```ts
import { QueryRegisteredVaults } from '@injectivelabs/sdk-ts'

const query = new QueryRegisteredVaults({}).toPayload()

console.log(query)
```

- get the query string payload for getting the vault market id

```ts
import { QueryVaultMarketId } from '@injectivelabs/sdk-ts'

const query = new QueryVaultMarketId({}).toPayload()

console.log(query)
```

- get the query string payload for getting the vault total LP supply

```ts
import { QueryVaultTotalLpSupply } from '@injectivelabs/sdk-ts'

const query = new QueryVaultTotalLpSupply({}).toPayload()

console.log(query)
```

