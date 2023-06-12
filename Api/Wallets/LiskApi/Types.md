# LiskApi: Types

## [](#LiskAccount) LiskAccount

- **Type**

  ```ts
  interface LiskAccount {
    balance: number;
    nonce: number;
  }
  ```

## [](#LiskTransaction) LiskTransaction

- **Type**

  ```ts
  interface LiskTransaction {
    amount: number;
    assetId: string;
    assetName: string;
    confirmations: number;
    data: any;
    direction: string;
    fee: number;
    hash: string;
    height?: number;
    id: string;
    moduleId: string;
    moduleName: string;
    nonce: string;
    recipientId: string;
    senderId: string;
    status: TransactionStatus;
    timestamp: number;
  }
  ```

- **References**

  [`TransactionStatus`](../Types.md#TransactionStatus)
