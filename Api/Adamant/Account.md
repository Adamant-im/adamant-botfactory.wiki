# Adamant: Account

## [](#getAccountBalance) adamantApi.getAccountBalance()

Get account balance

- **Type**

  ```ts
  interface AdamantApi {
    getAccountBalance(address: string): Promise<GetAccountBalanceResponseDto>;
  }

  interface GetAccountBalanceResponseDto {
    balance: string;
    nodeTimestamp: number;
    success: boolean;
    unconfirmedBalance: string;
  }
  ```

## [](#getAccountInfo) adamantApi.getAccountInfo()

Get account information by ADAMANT address or Public Key

- **Type**

  ```ts
  interface AdamantApi {
    getAccountInfo(
      options: AddressOrPublicKeyObject
    ): Promise<GetAccountInfoResponseDto>;
  }

  interface GetAccountInfoResponseDto {
    account: AccountDto;
    nodeTimestamp: number;
    success: boolean;
  }

  interface AccountDto {
    address: string;
    balance: string;
    multisignatures: string[];
    publicKey: string;
    secondPublicKey: string;
    secondSignature: number;
    u_multisignatures: string[];
    unconfirmedBalance: string;
    unconfirmedSignature: number;
  }
  ```

- **References**

  [`AddressOrPublicKeyObject`](../Types.md#AddressOrPublicKeyObject)

## [](#getPublicKey) adamantApi.getPublicKey()

Get account Public Key

- **Type**

  ```ts
  interface AdamantApi {
    getPublicKey(address: string): Promise<GetAccountPublicKeyResponseDto>;
  }

  interface GetAccountPublicKeyResponseDto {
    nodeTimestamp: number;
    publicKey: string;
    success: boolean;
  }
  ```
