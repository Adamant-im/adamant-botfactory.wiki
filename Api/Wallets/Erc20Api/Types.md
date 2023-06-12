# Erc20Api: Types

## [](#Erc20Transaction) Erc20Transaction

- **Type**

  ```ts
  interface Erc20Transaction {
    amount: number;
    blockNumber: number;
    direction: string;
    fee: number;
    hash: string;
    height?: number;
    id: string;
    recipientId: string;
    senderId: string;
    status: TransactionStatus;
    time: number;
    timestamp: number;
  }
  ```

- **References**

  [`TransactionStatus`](../Types.md#TransactionStatus)
