# Querying the API 

## Using gRPC

### Querying the Accounts Module

Example code snippets to query the accounts module on the API using the gRPC protocol.

- Fetching address trading accounts

```ts
import { IndexerGrpcAccountApi } from '@injectivelabs/sdk-ts'
import { getEndpointsForNetwork, Network } from "@injectivelabs/networks";

const endpoints = getEndpointsForNetwork(Network.TestnetK8s);
const injectiveAddress = 'inj14au322k9munkmx5wrchz9q30juf5wjgz2cfqku'
const indexerGrpcAccountApi = new IndexerGrpcAccountApi(endpoints.sentryGrpcApi)

const subaccountLists = await indexerGrpcAccountApi.fetchSubaccountsList(
  injectiveAddress
);

console.log(subaccountLists);
```

- Fetching trading account balances

```ts
import { IndexerGrpcAccountApi } from '@injectivelabs/sdk-ts'
import { getEndpointsForNetwork, Network } from "@injectivelabs/networks";

const endpoints = getEndpointsForNetwork(Network.TestnetK8s);
const injectiveAddress = 'inj14au322k9munkmx5wrchz9q30juf5wjgz2cfqku'
const indexerGrpcAccountApi = new IndexerGrpcAccountApi(endpoints.sentryGrpcApi)

const [subaccountId] = await indexerGrpcAccountApi.fetchSubaccountsList(
  injectiveAddress
);
const balances = await indexerGrpcAccountApi.fetchSubaccountBalancesList(
  subaccount
);

console.log(balances);
```


## Using HTTP REST
