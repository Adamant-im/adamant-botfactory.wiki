# Wallets: Erc20Api

## [](#address) erc20Api.address

The account's address

- **Type**

  ```ts
  interface Erc20Api {
    address: string;
  }
  ```

## [](#contractAddress) erc20Api.contractAddress

The coin's contract address

- **Type**

  ```ts
  interface Erc20Api {
    contractAddress: string;
  }
  ```

## [](#crypto) erc20Api.crypto

The coin's name

- **Type**

  ```ts
  interface Erc20Api {
    crypto: string;
  }
  ```

## [](#decimals) erc20Api.decimals

Number of decimals

- **Type**

  ```ts
  interface Erc20Api {
    decimals: number;
  }
  ```

## [](#privateKey) erc20Api.privateKey

The account's private key

- **Type**

  ```ts
  interface Erc20Api {
    privateKey: Buffer;
  }
  ```

## [](#url) erc20Api.url

Url of the wallet's server

- **Type**

  ```ts
  interface Erc20Api {
    url: string;
  }
  ```

## [](#getBalance) erc20Api.getBalance()

Gets the account's balance

- **Type**

  ```ts
  interface Erc20Api {
    getBalance(): Promise<number>;
  }
  ```

## [](#getTransaction) erc20Api.getTransaction()

Gets transaction by the specified id

- **Type**

  ```ts
  interface Erc20Api {
    getTransaction(transactionId: string): BaseWalletTransaction;
  }
  ```

- **References**

  [`BaseWalletTransaction`](Types.md#BaseWalletTransaction)

## [](#getTransactions) erc20Api.getTransactions()

Gets list of transactions by specified filters

- **Type**

  ```ts
  interface Erc20Api {
    getTransactions(
      options: GetTransactionsFilters
    ): { items: Erc20Transaction[]; total: number };
  }

  interface GetTransactionsFilters {
    address?: string;
    contract?: string;
    decimals?: number;
    from?: number;
    limit?: number;
    to?: number;
  }
  ```

- **References**

  [`Erc20Transaction`](Erc20Api/Types.md#Erc20Transaction)

## [](#initTransaction) erc20Api.initTransaction()

Creates a transfer transaction

- **Type**

  ```ts
  interface Erc20Api {
    initTransaction(
      to: string,
      amount: number,
      increaseFee?: boolean
    ): Promise<InitTransaction>;
  }

  interface InitTransaction {
    data?: any;
    from: string;
    gas: number;
    to: string;
    value: string;
  }
  ```

## [](#sendTransaction) erc20Api.sendTransaction()

Signs and sends transaction

- **Type**

  ```ts
  interface Erc20Api {
    sendTransaction(options: SendTransactionOptions): Promise<SentTransaction>;
  }

  interface SendTransactionOptions {
    address: string;
    amount: number;
    increaseFee?: boolean;
  }

  interface SentTransaction {
    amount: number;
    fee: string;
    gasPrice: number;
    hash: string;
    recipientId: string;
    senderId: string;
    status: TransactionStatus;
    timestamp: number;
  }
  ```

- **Details**

  Returns sent transaction info

- **References**

  [`TransactionStatus`](Types.md#TransactionStatus)
