# Wallets: DogeApi

## [](#multiplier) dogeApi.multiplier

Bitcoin base multiplier

- **Type**

  ```ts
  interface DogeApi {
    multiplier: 100000000;
  }
  ```

## [](#createTransaction) dogeApi.createTransaction()

Creates base bitcoin transaction

- **Type**

  ```ts
  interface DogeApi {
    createTransaction(
      address: string,
      amount: number,
      fee: number
    ): Promise<SignedJsonTx>;
  }
  ```

- **References**

  [`SignedJsonTx`](Types.md#SignedJsonTx)

## [](#getBalance) dogeApi.getBalance()

Gets the account's balance

- **Type**

  ```ts
  interface DogeApi {
    getBalance(): Promise<number>;
  }
  ```

## [](#getFee) dogeApi.getFee()

Gets fee

- **Type**

  ```ts
  interface DogeApi {
    getFee(): number;
  }
  ```

## [](#getTransaction) dogeApi.getTransaction()

Gets transaction by the specified id

- **Type**

  ```ts
  interface DogeApi {
    getTransaction(transactionId: string): BitcoinBaseTransaction;
  }
  ```

- **References**

  [`BitcoinBaseTransaction`](BTC/Types.md#BitcoinBaseTransaction)

## [](#getTransactions) dogeApi.getTransactions()

Gets list of transactions by specified filters

- **Type**

  ```ts
  interface DogeApi {
    getTransactions(options: {
      address: string;
      from: number;
    }): { hasMore: boolean; items: BitcoinBaseTransaction[] };
  }
  ```

- **References**

  [`BitcoinBaseTransaction`](BTC/Types.md#BitcoinBaseTransaction)

## [](#getUnspents) dogeApi.getUnspents()

Gets unspents

- **Type**

  ```ts
  interface DogeApi {
    getUnspents(address: string): Promise<DogeUnspents>;
  }

  interface DogeUnspents {
    amount: number;
    txid: string;
    vout: { address: string; value: number }[];
  }
  ```

## [](#sendTransaction) dogeApi.sendTransaction()

Sends a signed transaction

- **Type**

  ```ts
  interface DogeApi {
    sendTransaction(signedTx: any): Promise<any>;
  }
  ```
