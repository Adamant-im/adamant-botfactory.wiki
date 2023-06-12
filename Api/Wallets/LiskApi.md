# Wallets: LiskApi

## [](#address) liskApi.address

The account's Lisk address

- **Type**

  ```ts
  interface LiskApi {
    address: string;
  }
  ```

## [](#addressHex) liskApi.addressHex

The account's addres in hex format

- **Type**

  ```ts
  interface LiskApi {
    addressHex: string;
  }
  ```

## [](#addressHexBinary) liskApi.addressHexBinary

The account's binary address in hex format

- **Type**

  ```ts
  interface LiskApi {
    addressHexBinary: Buffer;
  }
  ```

## [](#assetId) liskApi.assetId

The coin's asset id

- **Type**

  ```ts
  interface LiskApi {
    assetId: 0;
  }
  ```

## [](#assetSchema) liskApi.assetSchema

The coin's asset schema

- **Type**

  ```ts
  interface LiskApi {
    assetSchema: any;
  }
  ```

## [](#crypto) liskApi.crypto

Name of the wallet coin, should be 'lisk'

- **Type**

  ```ts
  interface LiskApi {
    crypto: "lisk";
  }
  ```

## [](#decimals) liskApi.decimals

Number of the coin's decimals

- **Type**

  ```ts
  interface LiskApi {
    decimals: 8;
  }
  ```

## [](#keyPair) liskApi.keyPair

The account's key pair

- **Type**

  ```ts
  interface LiskApi {
    keyPair: KeyPair;
  }

  interface KeyPair {
    publicKey: Buffer;
    secretKey: Buffer;
  }
  ```

## [](#moduleId) liskApi.moduleId

The coin's module id

- **Type**

  ```ts
  interface LiskApi {
    moduleId: 2;
  }
  ```

## [](#multiplier) liskApi.multiplier

The coin's multiplier

- **Type**

  ```ts
  interface LiskApi {
    multiplier: 100000000;
  }
  ```

## [](#network) liskApi.network

Lisk API network information

- **Type**

  ```ts
  interface LiskApi {
    network: LiskNetwork;
  }

  interface LiskNetwork {
    name: string;
    port: number;
    unit: string;
    wsPort: number;
  }
  ```

## [](#networkIdentifier) liskApi.networkIdentifier

The coin's network identifier

- **Type**

  ```ts
  interface LiskApi {
    networkIdentifier: Buffer;
  }
  ```

## [](#createTransaction) liskApi.createTransaction()

Creates a transfer transaction hex (signed JSON tx object) and ID
Signed JSON tx object is ready for broadcasting to blockchain network

- **Type**

  ```ts
  interface LiskApi {
    createTransaction(
      address: string,
      amount: string,
      fee: number,
      nonce: number,
      data?: string
    ): Promise<SignedJsonTx>;
  }
  ```

- **Details**

  The address should be in Base32 format, amount and fee should be in coins instead of satoshis

- **References**

  [`SignedJsonTx`](Types.md#SignedJsonTx)

## [](#getAccount) liskApi.getAccount()

Gets the account's info including balance

- **Type**

  ```ts
  interface LiskApi {
    getAccount(): Promise<LiskAccount>;
  }
  ```

- **References**

  [`LiskAccount`](LiskApi/Types.md#LiskAccount)

## [](#getHeight) liskApi.getHeight()

Gets Lisk height

- **Type**

  ```ts
  interface LiskApi {
    getHeight(): Promise<number>;
  }
  ```

## [](#getTransaction) liskApi.getTransaction()

Gets transaction by the specified id

- **Type**

  ```ts
  interface LiskApi {
    getTransaction(transactionId: string): LiskTransaction;
  }
  ```

- **References**

  [`LiskTransaction`](LiskApi/Types.md#LiskTransaction)

## [](#getTransactions) liskApi.getTransactions()

Gets list of transactions by specified filters

- **Type**

  ```ts
  interface LiskApi {
    getTransactions(options: any): LiskTransaction[];
  }
  ```

- **References**

  [`LiskTransaction`](LiskApi/Types.md#LiskTransaction)

## [](#sendTransaction) liskApi.sendTransaction()

Sends a signed transaction

- **Type**

  ```ts
  interface LiskApi {
    sendTransaction(signedTx: any): Promise<number>;
  }
  ```

- **Details**

  Returns transaction id
