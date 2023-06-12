# BTC: DashApi

## [](#multiplier) dashApi.multiplier

Bitcoin base multiplier

- **Type**

  ```ts
  interface DashApi {
    multiplier: 100000000;
  }
  ```

## [](#createTransaction) dashApi.createTransaction()

Creates base bitcoin transaction

- **Type**

  ```ts
  interface DashApi {
    createTransaction(
      address: string,
      amount: number,
      fee: number
    ): Promise<SignedJsonTx>;
  }
  ```

- **References**

  [`SignedJsonTx`](../Types.md#SignedJsonTx)

## [](#getBalance) dashApi.getBalance()

Gets the account's balance

- **Type**

  ```ts
  interface DashApi {
    getBalance(): Promise<number>;
  }
  ```

## [](#getFee) dashApi.getFee()

Gets fee

- **Type**

  ```ts
  interface DashApi {
    getFee(): number;
  }
  ```

## [](#getTransaction) dashApi.getTransaction()

Gets transaction by the specified id

- **Type**

  ```ts
  interface DashApi {
    getTransaction(transactionId: string): DashTransaction;
  }

  type DashTransaction = {
    vin: { addr: string; value: number }[];
  } & BitcoinBaseTransaction;
  ```

- **References**

  [`BitcoinBaseTransaction`](Types.md#BitcoinBaseTransaction)

## [](#getTransactions) dashApi.getTransactions()

Gets list of transactions by specified filters

- **Type**

  ```ts
  interface DashApi {
    getTransactions(options?: {
      excludes: string[];
    }): { hasMore: boolean; items: DashTransaction[] };
  }

  type DashTransaction = {
    vin: { addr: string; value: number }[];
  } & BitcoinBaseTransaction;
  ```

- **References**

  [`BitcoinBaseTransaction`](Types.md#BitcoinBaseTransaction)

## [](#getUnspents) dashApi.getUnspents()

Gets unspents

- **Type**

  ```ts
  interface DashApi {
    getUnspents(address: string): Promise<DashUnspents>;
  }

  interface DashUnspents {
    amount: number;
    txid: string;
    vout: { address: string; value: number }[];
  }
  ```

## [](#sendTransaction) dashApi.sendTransaction()

Sends a signed transaction

- **Type**

  ```ts
  interface DashApi {
    sendTransaction(signedTx: any): Promise<any>;
  }
  ```
