
## Querying the Bank Module

### Using gRPC

Example code snippets to query the bank module on the chain using the gRPC protocol.

- Fetching address's balances

```ts
import { ChainGrpcBankApi } from '@injectivelabs/sdk-ts'
import { getNetworkEndpoints, Network } from "@injectivelabs/networks";

const endpoints = getNetworkEndpoints(Network.TestnetK8s);
const injectiveAddress = 'inj14au322k9munkmx5wrchz9q30juf5wjgz2cfqku'
const chainGrpcBankApi = new ChainGrpcBankApi(endpoints.grpc)

const balances = await chainGrpcBankApi.fetchBalances(injectiveAddress)

console.log(balances)
```

### Using HTTP REST

Example code snippets to query the bank module on the chain using the REST protocol.

- Fetching address's balances

```ts
import { ChainRestBankApi } from '@injectivelabs/sdk-ts'
import { getNetworkEndpoints, Network } from "@injectivelabs/networks";

const endpoints = getNetworkEndpoints(Network.TestnetK8s);
const injectiveAddress = 'inj14au322k9munkmx5wrchz9q30juf5wjgz2cfqku'
const chainRestBankApi = new ChainRestBankApi(endpoints.rest)

const balances = await chainGrpcBankApi.fetchBalances(injectiveAddress)

console.log(balances)
```

---
