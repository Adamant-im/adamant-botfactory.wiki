# BTC: Types

## [](#BitcoinBaseTransaction) BitcoinBaseTransaction

- **Type**

  ```ts
  interface BitcoinBaseTransaction {
    amount: number;
    confirmations: any;
    direction: string;
    fee: number;
    hash: string;
    height: number;
    id: string;
    instantlock: any;
    instantlock_internal: any;
    instantsend: any;
    recipientId: string;
    recipients: string[];
    senderId: string;
    senders: string[];
    status: TransactionStatus;
    timestamp: number;
  }
  ```

- **References**

  [`TransactionStatus`](../Types.md#TransactionStatus)
