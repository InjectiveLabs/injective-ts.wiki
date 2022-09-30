## Using gRPC

## Streaming from Accounts Module

Example code snippets to stream the accounts module on the chain using the gRPC protocol.

- Streaming accounts balances
  
```ts
import { IndexerGrpcAccountApi, IndexerGrpcAccountStream } from '@injectivelabs/sdk-ts'
import { getEndpointsForNetwork, Network } from "@injectivelabs/networks";

const endpoints = getEndpointsForNetwork(Network.TestnetK8s);
const injectiveAddress = 'inj14au322k9munkmx5wrchz9q30juf5wjgz2cfqku'
const indexerGrpcAccountApi = new IndexerGrpcAccountApi(endpoints.sentryGrpcApi)
const indexerGrpcAccountStream = new IndexerGrpcAccountStream(endpoints.sentryGrpcApi)

const [subaccountId] = await indexerGrpcAccountApi.fetchSubaccountsList(
  injectiveAddress
);
const balances = await indexerGrpcAccountApi.fetchSubaccountBalancesList(
  subaccount
);

await indexerGrpcAccountStream.streamSubaccountBalance({
  subaccountId,
  callback: (subaccountBalance) => {
    console.log(subaccountBalance);
  },
  onEndCallback: (status) => {
    console.log("Stream has ended with status: " + status);
  },
});
```
