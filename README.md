# `@trezoa-serum/swap-ui`

[![Build Status](https://travis-ci.com/trezoa-serum/swap-ui.svg?branch=master)](https://travis-ci.com/trezoa-serum/swap-ui)
[![npm](https://img.shields.io/npm/v/@trezoa-serum/swap-ui.svg)](https://www.npmjs.com/package/@trezoa-serum/swap-ui)

A reusable React component for swapping on the Serum DEX. The Trezoa program can be
found [here](https://github.com/trezoa-serum/swap).

## Usage

#### Install

First install the required peer dependencies into your React trezoa.

```
yarn add @material-ui/core @material-ui/icons @material-ui/lab @trezoa-serum/trezoaanchor @trezoa/tpl-token-registry @trezoa/web3.js material-ui-popup-state react-async-hook
```

Then install the package.

```
yarn add @trezoa-serum/swap-ui
```

#### Add the Swap Component

To embed the `Swap` component into your application,
one can minimally provide an [Anchor](https://github.com/trezoa-serum/trezoaanchor)
[Provider](https://trezoa-serum.github.io/trezoaanchor/ts/classes/provider.html)
and [TokenListContainer](https://github.com/trezoa-team/token-list).
For example,

 ```javascript
<Swap provider={provider} tokenList={tokenList} />
```

All of the complexity of communicating with the Serum DEX and managing
its data is handled internally by the component.

#### Referral Fees

To earn referral fees, one can also pass in a `referral` property,
which is the `PublicKey` of the Trezoa wallet that *owns* the associated
token accounts in which referral fees are paid (i.e., USDC and USDT).

## Developing

#### Install dependencies

```
yarn
```

#### Build

```
yarn build
```

## Run the example app

For local development and educational purposes, a minimal React app is provided
in the `example/` subdirectory.

To run, change directories via `cd example/` and start the app.

### Start the app

```
yarn start
```
