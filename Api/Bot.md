# Bot

## [](#createBot) createBot()

Creates new bot instance within given pass phrase and options

- **Type**

  ```ts
  function createBot(passPhrase: string, options: botOptions): Bot;
  ```

- **References**

  [`botOptions`](#botOptions), [`Bot`](#Bot)

## [](#botOptions) botOptions

- **Type**

  ```ts
  interface botOptions {
    enableSSL?: boolean;
    logger?: any;
    nodes: string[];
  }
  ```

## [](#api) bot.api

- **Type**

  ```ts
  interface Bot {
    api: Api;
  }

  class Api {}
  ```

## [](#handleError) bot.handleError

Error handler set via Bot.catch()

- **Type**

  ```ts
  interface Bot {
    handleError: ErrorHandler;
  }
  ```

- **References**

  [`ErrorHandler`](BotFactoryError.md#ErrorHandler)

## [](#catch) bot.catch()

Sets the bot's error handler

- **Type**

  ```ts
  interface Bot {
    catch(handleError: ErrorHandler): void;
  }
  ```

- **References**

  [`ErrorHandler`](BotFactoryError.md#ErrorHandler)

## [](#command) bot.command()

Registers some middleware that will only be executed when the bot received a message that starts with the specifid command.

- **Type**

  ```ts
  interface Bot {
    command(name: string, ...handlers: Handler[]): void;
  }
  ```

- **Details**

  The commands must meet the following criteria:
  - The command must start with a forward slash character (/).
  - The command must be composed of one or more uppercase or lowercase letters.
  - The letters in the command may be separated by one underscore (_).
  - The command must end with a single letter.

- **Example**

  The following route will match  `/hello`  command

   ```js
  bot.command('hello', () => {})
  ```

- **References**

  [`Handler`](Router.md#Handler)

## [](#handle) bot.handle()

Decodes and processes a new transaction, could be used for testing or handling transactions from other sources

- **Type**

  ```ts
  interface Bot {
    handle(transaction: CryptedTransaction): void;
  }
  ```

## [](#hears) bot.hears()

Registers some middleware(s) that will only be executed when the message contains some text specified by `pattern`

- **Type**

  ```ts
  interface Bot {
    hears(pattern: Pattern, ...handlers: Handler[]): void;
  }
  ```

- **Example**

  This route will match butterfly and dragonfly, but not butterflyman, dragonflyman, and so on.

   ```js
  bot.hears(/.*fly$/, () => {})
  ```

- **References**

  [`Pattern`](Router.md#Pattern), [`Handler`](Router.md#Handler)

## [](#start) bot.start()

Starts the webhook client and listens for new messages

- **Type**

  ```ts
  interface Bot {
    start(): void;
  }
  ```

## [](#use) bot.use()

Registers some middleware

- **Type**

  ```ts
  interface Bot {
    use(...handlers: Handler[]): void;
  }
  ```

- **References**

  [`Handler`](Router.md#Handler)
