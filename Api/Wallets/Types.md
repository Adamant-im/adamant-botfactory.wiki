# Wallets: Types

## [](#TransactionStatus) TransactionStatus

Transaction status

- **Type**

  ```ts
  enum TransactionStatus {
    confirmed = "CONFIRMED",
    registered = "REGISTERED",
  }
  ```

## [](#BaseWalletTransaction) BaseWalletTransaction

Base transaction

- **Type**

  ```ts
  interface BaseWalletTransaction {
    amount: number;
    direction: string;
    fee: number;
    hash: string;
    height?: number;
    id: string;
    recipientId: string;
    senderId: string;
    status: TransactionStatus;
  }
  ```

- **References**

  [`TransactionStatus`](#TransactionStatus)

## [](#SignedJsonTx) SignedJsonTx

Transaction hex (signed JSON tx object) and ID

- **Type**

  ```ts
  interface SignedJsonTx {
    hex: {
      asset: { amount: string; recipientAddress: string };
      fee: string;
      nonce: string;
      senderPublicKey: string;
      signatures: string[];
    };
    txid: string;
  }
  ```
