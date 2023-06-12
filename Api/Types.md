# Api: Types

## [](#MessageType) MessageType

Message type

- **Type**

  ```ts
  enum MessageType {
    basic = "basic",
    rich = "rich",
    signal = "signal",
  }
  ```

## [](#AddressObject) AddressObject

- **Type**

  ```ts
  interface AddressObject {
    address: string;
  }
  ```

## [](#PublicKeyObject) PublicKeyObject

- **Type**

  ```ts
  interface PublicKeyObject {
    publicKey: string;
  }
  ```

## [](#UsernameObject) UsernameObject

- **Type**

  ```ts
  interface UsernameObject {
    username: string;
  }
  ```

## [](#AddressOrPublicKeyObject) AddressOrPublicKeyObject

Object that contains either `address` or `publicKey` field

- **Type**

  ```ts
  type AddressOrPublicKeyObject = PublicKeyObject | AddressObject;
  ```

- **References**

  [`AddressObject`](#AddressObject), [`PublicKeyObject`](#PublicKeyObject)

## [](#TransactionQuery) TransactionQuery

- **Type**

  ```ts
  type TransactionQuery = { and: T; or: T } & T;
  ```

## [](#UsernameOrPublicKeyObject) UsernameOrPublicKeyObject

- **Type**

  ```ts
  type UsernameOrPublicKeyObject = PublicKeyObject | UsernameObject;
  ```

- **References**

  [`UsernameObject`](#UsernameObject), [`PublicKeyObject`](#PublicKeyObject)
