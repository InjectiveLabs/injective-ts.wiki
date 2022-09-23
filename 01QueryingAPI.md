# Querying the API 

## Using gRPC

### Querying the Accounts Module

Example code snippets to query the bank module on the chain using the gRPC protocol.

- Fetching accounts balances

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


## Using HTTP REST
