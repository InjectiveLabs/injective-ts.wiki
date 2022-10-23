Within these short series we are going to showcase how easy it is to build a DEX on top of Injective. There is an open-sourced [DEX](https://github.com/InjectiveLabs/injective-dex) which everyone can reference and use to build on top of Injective. For those who want to start from scratch, this is the right place to start. 

The series will include:
- Setting up the API clients and environment,
- Connecting to the Chain and the Indexer API, 
- Connect to a user wallet and get their address, 
- Fetching Spot and Derivative markets and their orderbooks, 
- Placing market orders on both spot and a derivative market, 
- View all trading accounts for an Injective address, 
- View all positions for an Injective address.

## Setup

To get started, we need to setup the API clients and the environment. To build our DEX we are going to [query](01Querying) data from both the Injective Chain and the Indexer API. In this example, we are going to use the existing **testnet** [environment](06Networks). 

To establish connection, we can use the following code snippet: 

```ts
// filename: Services.ts
import {
  ChainGrpcBankApi,
  IndexerGrpcDerivativesApi,
  IndexerGrpcSpotApi,
  IndexerGrpcAccountApi
} from '@injectivelabs/sdk-ts'
import { getEndpointsForNetwork, Network } from '@injectivelabs/networks'

// Getting the pre-defined endpoints for the Testnet environment
// (using TestnetK8s here because we want to use the Kubernetes infra)
export const endpoints = getEndpointsForNetwork(Network.TestnetK8s)

export const chainBankApi = new ChainGrpcBankApi(endpoints.sentryGrpcApi)
export const indexerDerivativesApi = new IndexerGrpcDerivativesApi(endpoints.indexerApi)
export const indexerSpotApi = new IndexerGrpcSpotApi(endpoints.indexerApi)
export const indexerAccountApi = new IndexerGrpcAccountApi(endpoints.indexerApi)
```

Then, we also need to setup a wallet connection to allow the user to connect to our DEX and start signing transactions. To make this happen we are going to use our `@injectivelabs/wallet-ts` package which allows users to connect with a various of different wallet providers and use them to sign transactions on Injective. 

```ts
// filename: Wallet.ts
import { WalletStrategy, Wallet } from '@injectivelabs/wallet-ts'
import { ChainId, EthereumChainId } from '@injectivelabs/ts-types'

const chainId = ChainId.Testnet // The Injective Chain chainId
const ethereumChainId = EthereumChainId.Goerli // The Ethereum Chain ID

export const getRpcUrlsForChainIds = (): Record<EthereumChainId, string> => {
  return {
    [EthereumChainId.Ganache]: 'http://localhost:8545',
    [EthereumChainId.HardHat]: 'http://localhost:8545',
    [EthereumChainId.Goerli]: `https://eth-goerli.alchemyapi.io/v2/${process.env.APP_ALCHEMY_GOERLI_KEY}`,
    [EthereumChainId.Kovan]: `https://eth-kovan.alchemyapi.io/v2/${process.env.APP_ALCHEMY_KOVAN_KEY}`,
    [EthereumChainId.Mainnet]: `https://eth-mainnet.alchemyapi.io/v2/${process.env.APP_ALCHEMY_KEY}`,
    [EthereumChainId.Injective]: '',
    [EthereumChainId.Rinkeby]: '',
    [EthereumChainId.Ropsten]: ''
  }
}

export const getRpcWsUrlsForChainIds = (): Record<EthereumChainId, string> => {
  return {
    [EthereumChainId.Ganache]: 'ws://localhost:1318',
    [EthereumChainId.HardHat]: 'ws://localhost:1318',
    [EthereumChainId.Goerli]: `wss://eth-goerli.ws.alchemyapi.io/v2/${process.env.APP_ALCHEMY_GOERLI_KEY}`,
    [EthereumChainId.Kovan]: `wss://eth-kovan.ws.alchemyapi.io/v2/${process.env.APP_ALCHEMY_KOVAN_KEY}`,
    [EthereumChainId.Mainnet]: `wss://eth-mainnet.ws.alchemyapi.io/v2/${process.env.APP_ALCHEMY_KEY}`,
    [EthereumChainId.Injective]: '',
    [EthereumChainId.Rinkeby]: '',
    [EthereumChainId.Ropsten]: ''
  }
}

// We need to connect to Web3 as well as we might broadcast transactions 
// on Ethereum as well, for example bridging assets over from Ethereum to Injective
const rpcUrls = getRpcUrlsForChainIds()
const wsRpcUrls = getRpcWsUrlsForChainIds()

export const walletStrategy = new WalletStrategy({
  chainId,
  ethereumChainId,
  options: {
    rpcUrls,
    wsRpcUrls,
    disabledWallets: [Wallet.WalletConnect] // A way to disable instantiating particular wallets
  }
})
```

If we don't want to use Ethereum native wallets, we can use `CosmosWalletStrategy` from the `@injectivelabs/wallet-ts` package and use Cosmos native wallets only. 

```ts
// filename: CosmosWallet.ts
import { ChainId } from '@injectivelabs/ts-types'
import { CosmosWalletStrategy, Wallet } from '@injectivelabs/wallet-ts'

export const cosmosWalletStrategy = new CosmosWalletStrategy({
  wallet: Wallet.Leap,
  chainId: ChainId.Testnet
})
```

We are going to use the Cosmos Wallet Strategy in our series moving forward. 

## Connect to the user's wallet

Since we are using the `WalletStrategy` to handle the connection with the user's wallet, we can use its methods to handle some use cases like getting the user's addresses, sign/broadcast a transaction, etc. To find out more about the wallet strategy, you can explore the [documentation](Wallet) interface and the method the `WalletStrategy` offers. 

Note: We can switch between the "active" wallet within the `WalletStrategy` using the `setWallet` method. 

```ts
// filename: WalletConnection.ts
import { WalletException, UnspecifiedErrorCode, ErrorType } from '@injectivelabs/exceptions'
import { Wallet } from '@injectivelabs/wallet-ts'
import { cosmosWalletStrategy } from './CosmosWallet.ts'

export const getAddresses = async (wallet: Wallet): Promise<string[]> => {
  cosmosWalletStrategy.setWallet(wallet)

  const addresses = await cosmosWalletStrategy.getAddresses()

  if (addresses.length === 0) {
    throw new WalletException(
      new Error('There are no addresses linked in this wallet.'),
      {
        code: UnspecifiedErrorCode,
        type: ErrorType.WalletError
      }
    )
  }

  if (!addresses.every((address) => !!address)) {
    throw new WalletException(
      new Error('There are no addresses linked in this wallet.'),
      {
        code: UnspecifiedErrorCode,
        type: ErrorType.WalletError
      }
    )
  }

  // If we are using Ethereum native wallets the 'addresses' are the hex addresses
  // If we are using Cosmos native wallets the 'addresses' are bech32 injective addresses,
  return addresses
}
```
