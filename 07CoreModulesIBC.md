### MsgTransfer

This message is used to send coins from the sender's Bank module on Injective to the receiver's Bank module on another Cosmos chain through IBC, which is Cosmos's Inter-Blockchain Communication Protocol. Note that Injective only supports mainnet transfers across IBC for most networks.

Application to application communication in IBC is conducted over channels, which route between an application module on one chain, and the corresponding application module on another one. More info on IBC channels can be found at https://tutorials.cosmos.network/academy/3-ibc/3-channels.html.
A list of canonical channel Ids for mainnet transfers to and from Injective can be found [here](https://github.com/InjectiveLabs/injective-ts/blob/master/packages/token-metadata/src/ibc/canonicalChannelsToChainMap.ts). Also noteworthy is that the application module on each chain has a portId to designate the type of module on each end. For example, `transfer` is the portId designating the transfer of ICS-20 tokens between bank modules.

In this example, we will transfer ATOM from Injective to CosmosHub

```ts
import {
  makeTimeoutTimestampInNs,
  MsgTransfer,
  ChainRestTendermintApi,
} from "@injectivelabs/sdk-ts";
import { createTransactionAndCosmosSignDocForAddressAndMsg } from "@injectivelabs/sdk-ts/dist/core/transaction";
import {
  cosmosNativeDenomsFromChainId,
  getGasPriceForChainId,
} from "@injectivelabs/sdk-ui-ts";
import {
  getEndpointsFromChainId,
  MsgBroadcaster,
} from "@injectivelabs/wallet-ts";
import { BigNumberInBase } from "@injectivelabs/utils";
import { CosmosChainId } from "@injectivelabs/ts-types";
import { getEndpointsForNetwork, Network } from "@injectivelabs/networks";

const destinationChainId = CosmosChainId["Cosmoshub"];
const injectiveChainId = CosmosChainId["Injective"];

const denom = cosmosNativeDenomsFromChainId[destinationChainId];
const amount = {
  denom,
  amount: new BigNumberInBase(1).toWei(),
};
const injectiveAddress = "inj1...";
const destinationAddress = "cosmo...";
const port = "transfer";
const channelId = "channel-1";
const timeoutTimestamp = makeTimeoutTimestampInNs();

/* get the latestBlock from the origin chain */
const endpoints = getEndpointsFromChainId(injectiveChainId);
const tendermintRestApi = new ChainRestTendermintApi(endpoints.rest);

/* Block details from the origin chain */
const latestBlock = await tendermintRestApi.fetchLatestBlock();

/* create message in proto format */
const msg = MsgTransfer.fromJSON({
  port,
  sender: injectiveAddress,
  receiver: destinationAddress,
  channelId,
  timeout: timeoutTimestamp,
  height: {
    revisionHeight: timeoutHeight.toNumber(),
    revisionNumber: parseInt(latestBlock.header.version.block, 10),
  },
  amount,
});

const privateKey = "0x...";

// todo: determine if can use MsgBroadcasterLocal for cosmos transfers. seems like you would need to be connected to a wallet and use wallet strategy
const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: injectiveChainId,
  endpoints: getEndpointsForNetwork(Network.Mainnet),
}).broadcast({
  msgs: msg,
  injectiveAddress,
});

console.log(txHash);
```

In this example, we will transfer ATOM from CosmosHub to Injective

```ts
import {
  makeTimeoutTimestampInNs,
  MsgTransfer,
  ChainRestTendermintApi,
} from "@injectivelabs/sdk-ts";
import { createTransactionAndCosmosSignDocForAddressAndMsg } from "@injectivelabs/sdk-ts/dist/core/transaction";
import {
  cosmosNativeDenomsFromChainId,
  getGasPriceForChainId,
} from "@injectivelabs/sdk-ui-ts";
import {
  getEndpointsFromChainId,
  MsgBroadcaster,
} from "@injectivelabs/wallet-ts";
import { BigNumberInBase } from "@injectivelabs/utils";
import { CosmosChainId } from "@injectivelabs/ts-types";
import { getEndpointsForNetwork, Network } from "@injectivelabs/networks";

const destinationChainId = CosmosChainId["Injective"];
const cosmosHubChainId = CosmosChainId["CosmosHub"];
const denom = cosmosNativeDenomsFromChainId[destinationChainId];
const amount = {
  denom,
  amount: new BigNumberInBase(1).toWei(),
};
const destinationAddress = "inj...";
const originAddress = "cosmo...";\
const port = "transfer";
const channelId = "channel-220";
const timeoutTimestamp = makeTimeoutTimestampInNs();
const endpoints = getEndpointsFromChainId(cosmosHubChainId);

// todo: determine if there is difference between rest and grpc tendermintApis responses
const tendermintRestApi = new ChainRestTendermintApi(endpoints.rest);

/* Block details from the origin chain */
const latestBlock = await tendermintRestApi.fetchLatestBlock();

/* create message in proto format */
const msg = MsgTransfer.fromJSON({
  port,
  sender: cosmosHubAddress,
  receiver: destinationAddress,
  channelId,
  timeout: timeoutTimestamp,
  height: {
    revisionHeight: timeoutHeight.toNumber(),
    revisionNumber: parseInt(latestBlock.header.version.block, 10),
  },
  amount,
});

const privateKey = "0x...";

// todo: determine if MsgBroadcasterLocal works for IBC transfers, since seems like you would need to be connected to a wallet and use walletStrategy
const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: injectiveChainId,
  endpoints: getEndpointsForNetwork(Network.Mainnet), // todo: determine if this should be endpoints for CosmosHubAddress. if so, find how to get them
}).broadcast({
  msgs: msg,
  injectiveAddress, // todo: determine if this should be injectiveAddress or cosmosHubAddress
});

console.log(txHash);
```
