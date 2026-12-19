# @ondex/xrpl-connect

Connect an XRPL dApp to the [Ondex](https://ondex.money) extension or mobile wallet through XRPL Connect. The adapter uses `window.ondex` when available. Supply a Reown project ID for WalletConnect v2 on iOS and Android.

```sh
npm install @ondex/xrpl-connect xrpl-connect@^1.1.0 xrpl@^5
```

## Show Ondex in the wallet selector

```html
<button id="connect">Connect</button>
<xrpl-wallet-connector></xrpl-wallet-connector>
```

```js
import { WalletManager } from 'xrpl-connect';
import { OndexAdapter } from '@ondex/xrpl-connect';

const ondex = new OndexAdapter({ projectId: 'YOUR_REOWN_PROJECT_ID' });
const manager = new WalletManager({ adapters: [ondex], network: 'testnet' });
const connector = document.querySelector('xrpl-wallet-connector');
connector.setWalletManager(manager);
document.querySelector('#connect').onclick = () => connector.open();
```

Register the web component in the browser. Restrict the Reown project to your dApp origins. Select the same network in Ondex. Mainnet, testnet and devnet use `xrpl:0`, `xrpl:1` and `xrpl:2` respectively.

## Use your own UI

Import `WalletManager` from `xrpl-connect/core` and pass `onQRCode` to the adapter. Call `await manager.connect('ondex')` after a click. Render the raw URI locally. For same-device pairing, use `ondex.getDeepLinkURI(uri)` on an explicit link or the HTTPS link supplied by `ondex.onAuthPrompt`. Clear the QR and link when the prompt becomes null. Never log pairing URIs or send them to a QR service.

- `transport: 'extension'` requires the injected provider and needs no project ID.
- `transport: 'mobile'` always uses WalletConnect. Provide a project ID or an existing SignClient as `client` with metadata matching the page origin.
- `transport: 'auto'` is the default. Rejection in the extension ends the attempt.
- `await manager.reconnect()` checks existing permissions or a unique unexpired mobile session for the same origin, account and network. A lost grant or a different selection requires a new connection. Use `await manager.disconnect()` to end the connection.

## Review and sign

```ts
import type { SubmittableTransaction } from 'xrpl-connect/core';

async function reviewPayment(destination: string) {
  if (!manager.account) throw new Error('Connect first');
  const payment: SubmittableTransaction = {
    TransactionType: 'Payment',
    Account: manager.account.address,
    Destination: destination,
    Amount: '1000000',
  };
  return manager.sign(payment);
}
```

`sign()` returns a signed transaction the dApp can submit later. Choose `signAndSubmit()` instead when the wallet should submit. Omit Fee, Sequence and LastLedgerSequence for wallet autofill. Supplied fields must match exactly. Verify the validated ledger result before treating a payment as settled. If a submission response fails verification, reconcile `error.transactionHash` when available before retrying.

Only unsigned single-signer requests supported by the wallet can be reviewed. The adapter checks the account, network, requested fields, signature, blob and reported hashes. It accepts both the original top-level hash and the additional matching hash in WalletConnect responses.

## Authenticate

```ts
const proof = await ondex.signIn({ nonce, issuedAt, expiresAt });
```

Use a fresh server challenge with ISO timestamps. The adapter binds the challenge to the connected address and page hostname. Verify the proof again on your server, match the domain, address, expiry and expected challenge, and consume the nonce once. Arbitrary message signing and multisigning are unsupported.

For low-level links, payloads, server proof verification and x402, see [@ondex/dapp-client](https://github.com/ondexlabs/ondex-dapp-client) and the [Ondex integration guide](https://ondex.money/en/developers/walletconnect).

## Development

Run `pnpm install --frozen-lockfile` and `pnpm test`. The tests use synthetic wallets and simulated transports with the published XRPL Connect SDK. They do not broadcast transactions.
