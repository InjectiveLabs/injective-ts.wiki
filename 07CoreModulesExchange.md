The `exchange` module is the heart of the Injective Chain which enables fully decentralized spot and derivative exchange.
It is the sine qua non module of the chain and integrates tightly with the `auction`, `insurance`, `oracle`, and `peggy` modules.

The exchange protocol enables traders to create and trade on arbitrary spot and derivative markets. The entire process of orderbook management, trade execution, order matching and settlement occurs on chain through the logic codified by the exchange module.

## Messages

Let's explore (and provide examples) the Messages that the Exchange module exports and we can use to interact with the Injective chain. 

### MsgDeposit

This Message is used to send coins from the Bank module to a wallet's subaccount

```ts
import { MsgDeposit, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { BigNumberInBase } from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'

const amount = {
  denom: 'inj',
  amount: new BigNumberInBase(1).toWei()
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgDeposit.fromJSON({
  amount,
  subaccountId,
  injectiveAddress,
});

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```

### MsgWithdraw

This Message is used to send coins from the wallet's subaccount back to the users Bank funds

```ts
import { MsgWithdraw, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { BigNumberInBase } from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'

const amount = {
  denom: 'inj',
  amount: new BigNumberInBase(1).toWei()
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgWithdraw.fromJSON({
  amount,
  subaccountId,
  injectiveAddress,
});

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```

### MsgCreateSpotLimitOrder

This Message is used to create a spot limit order 

```ts
import { MsgCreateSpotLimitOrder, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { BigNumberInBase, spotPriceToChainPriceToFixed, spotQuantityToChainQuantityToFixed } from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'
const feeRecipient = 'inj1...'
const market = {
  marketId: '0x...',
  baseDecimals: 18,
  quoteDecimals; 6
}
const order = {
  price: 1,
  quantity: 1
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgCreateSpotLimitOrder.fromJSON({
  subaccountId,
  injectiveAddress,
  orderType: 1, /* Buy */
  price: spotPriceToChainPriceToFixed({
    value: order.price,
    baseDecimals: market.baseDecimals,
    quoteDecimals: market.quoteDecimals
  }),
  quantity: spotQuantityToChainQuantityToFixed({
    value: order.quantity,
    baseDecimals: market.baseDecimals
  }),
  marketId: market.marketId,
  feeRecipient: feeRecipient,
})

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```

### MsgCreateSpotMarketOrder

This Message is used to create a spot market order 

```ts
import { MsgCreateSpotMarketOrder, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { BigNumberInBase, spotPriceToChainPriceToFixed, spotQuantityToChainQuantityToFixed } from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'
const feeRecipient = 'inj1...'
const market = {
  marketId: '0x...',
  baseDecimals: 18,
  quoteDecimals; 6
}
const order = {
  price: 10,
  quantity: 1
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgCreateSpotMarketOrder.fromJSON({
  subaccountId,
  injectiveAddress,
  orderType: 1, /* Buy */
  price: spotPriceToChainPriceToFixed({
    value: order.price,
    baseDecimals: market.baseDecimals,
    quoteDecimals: market.quoteDecimals
  }),
  quantity: spotQuantityToChainQuantityToFixed({
    value: order.quantity,
    baseDecimals: market.baseDecimals
  }),
  marketId: market.marketId,
  feeRecipient: feeRecipient,
})

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```

### MsgCreateDerivativeLimitOrder

This Message is used to create a derivative limit order 

```ts
import { MsgCreateDerivativeLimitOrder, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { 
  BigNumberInBase, 
  derivativePriceToChainPriceToFixed, 
  derivativeQuantityToChainQuantityToFixed,
  derivativeMarginToChainMarginToFixed
} from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'
const feeRecipient = 'inj1...'
const market = {
  marketId: '0x...',
  baseDecimals: 18,
  quoteDecimals; 6
}
const order = {
  price: 10,
  quantity: 1,
  margin: 10
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgCreateDerivativeLimitOrder.fromJSON(
  orderType: 1 /* Buy */,
  triggerPrice: '0',
  injectiveAddress,
  price: derivativePriceToChainPriceToFixed({
    value: order.price,
    quoteDecimals: market.quoteDecimals
  }),
  quantity: derivativeQuantityToChainQuantityToFixed({ value: order.quantity }),
  margin: derivativeMarginToChainMarginToFixed({
    value: order.margin,
    quoteDecimals: market.quoteDecimals
  }),
  marketId: market.marketId,
  feeRecipient: feeRecipient,
  subaccountId: subaccountI
})

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```

### MsgCreateDerivativeMarketOrder

This Message is used to create a derivative market order 

```ts
import { MsgCreateDerivativeMarketOrder, MsgBroadcasterLocal } from '@injectivelabs/sdk-ts'
import { 
  BigNumberInBase, 
  derivativePriceToChainPriceToFixed, 
  derivativeQuantityToChainQuantityToFixed,
  derivativeMarginToChainMarginToFixed
} from '@injectivelabs/utils'
import { ChainId } from '@injectivelabs/ts-types'
import { Network, getEndpointsForNetwork } from '@injectivelabs/networks'

const privateKey = '0x...'
const injectiveAddress = 'inj1...'
const feeRecipient = 'inj1...'
const market = {
  marketId: '0x...',
  baseDecimals: 18,
  quoteDecimals; 6
}
const order = {
  price: 10,
  quantity: 1,
  margin: 10
}

const ethereumAddress = getAddressFromInjectiveAddress(injectiveAddress)
const subaccountIndex = 0
const suffix = '0'.repeat(23) + subaccountIndex
const subaccountId = ethereumAddress + suffix

const msg = MsgCreateDerivativeMarketOrder.fromJSON(
  orderType: 1 /* Buy */,
  triggerPrice: '0',
  injectiveAddress,
  price: derivativePriceToChainPriceToFixed({
    value: order.price,
    quoteDecimals: market.quoteDecimals
  }),
  quantity: derivativeQuantityToChainQuantityToFixed({ value: order.quantity }),
  margin: derivativeMarginToChainMarginToFixed({
    value: order.margin,
    quoteDecimals: market.quoteDecimals
  }),
  marketId: market.marketId,
  feeRecipient: feeRecipient,
  subaccountId: subaccountI
})

const txHash = await new MsgBroadcasterLocal({
  privateKey,
  chainId: ChainId.Testnet,
  endpoints: getEndpointsForNetwork(Network.Testnet)
}).broadcast({
  msgs: msg,
  injectiveAddress,
})

console.log(txHash)
```
