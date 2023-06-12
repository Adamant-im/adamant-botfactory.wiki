# BotFactoryError

## [](#error) botFactoryError.error

- **Type**

  ```ts
  interface BotFactoryError {
    error: Error;
  }
  ```

## [](#name) botFactoryError.name

- **Type**

  ```ts
  interface BotFactoryError {
    name: "BotFactoryError";
  }
  ```

## [](#transaction) botFactoryError.transaction

- **Type**

  ```ts
  interface BotFactoryError {
    transaction: Transaction;
  }
  ```

## [](#ErrorHandler) ErrorHandler

- **Type**

  ```ts
  type ErrorHandler = (err: BotFactoryError) => void;
  ```

- **References**

  [`BotFactoryError`](#BotFactoryError)
