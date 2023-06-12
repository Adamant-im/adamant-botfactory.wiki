# BTC: BitcoinApi

## [](#multiplier) bitcoinApi.multiplier

Bitcoin base multiplier

- **Type**

  ```ts
  interface BitcoinApi {
    multiplier: 100000000;
  }
  ```

## [](#createTransaction) bitcoinApi.createTransaction()

Creates base bitcoin transaction

- **Type**

  ```ts
  interface BitcoinApi {
    createTransaction(
      address: string,
      amount: number,
      fee: number
    ): Promise<SignedJsonTx>;
  }
  ```

- **References**

  [`SignedJsonTx`](../Types.md#SignedJsonTx)

## [](#getBalance) bitcoinApi.getBalance()

Gets the account's balance

- **Type**

  ```ts
  interface BitcoinApi {
    getBalance(): Promise<number>;
  }
  ```

## [](#getFee) bitcoinApi.getFee()

Gets fee

- **Type**

  ```ts
  interface BitcoinApi {
    getFee(): number;
  }
  ```

## [](#getFeeRate) bitcoinApi.getFeeRate()

Gets fee rate

- **Type**

  ```ts
  interface BitcoinApi {
    getFeeRate(): Promise<number>;
  }
  ```

## [](#getHeight) bitcoinApi.getHeight()

Gets bitcoin height

- **Type**

  ```ts
  interface BitcoinApi {
    getHeight(): Promise<number>;
  }
  ```

## [](#getTransaction) bitcoinApi.getTransaction()

Gets transaction by the specified id

- **Type**

  ```ts
  interface BitcoinApi {
    getTransaction(transactionId: string): BitcoinBaseTransaction;
  }
  ```

- **References**

  [`BitcoinBaseTransaction`](Types.md#BitcoinBaseTransaction)

## [](#getTransactions) bitcoinApi.getTransactions()

Gets list of transactions by specified filters

- **Type**

  ```ts
  interface BitcoinApi {
    getTransactions(options: any): BitcoinBaseTransaction[];
  }
  ```

- **References**

  [`BitcoinBaseTransaction`](Types.md#BitcoinBaseTransaction)

## [](#getUnspents) bitcoinApi.getUnspents()

Gets unspents

- **Type**

  ```ts
  interface BitcoinApi {
    getUnspents(address: string): Promise<BitcoinUnspents>;
  }

  interface BitcoinUnspents {
    amount: number;
    txid: string;
    vout: { address: string; value: number }[];
  }
  ```

## [](#sendTransaction) bitcoinApi.sendTransaction()

Sends a signed transaction

- **Type**

  ```ts
  interface BitcoinApi {
    sendTransaction(signedTx: any): Promise<any>;
  }
  ```
