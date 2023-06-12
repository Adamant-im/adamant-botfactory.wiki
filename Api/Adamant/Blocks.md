# Adamant: Blocks

## [](#getBlock) adamantApi.getBlock()

Get block information by ID

- **Type**

  ```ts
  interface AdamantApi {
    getBlock(id: string): Promise<GetBlockInfoResponseDto>;
  }

  interface GetBlockInfoResponseDto {
    block: BlockInfoDto;
    nodeTimestamp: number;
    success: boolean;
  }

  interface BlockInfoDto {
    blockSignature: string;
    confirmations: number;
    generatorId: string;
    height: number;
    id: string;
    numberOfTransactions: number;
    payloadHash: string;
    payloadLength: number;
    previousBlock: string;
    reward: number;
    timestamp: number;
    totalAmount: number;
    totalFee: number;
    totalForged: string;
    version: number;
  }
  ```

## [](#getBlocks) adamantApi.getBlocks()

Get list of blocks

- **Type**

  ```ts
  interface AdamantApi {
    getBlocks(options?: GetBlocksOptions): Promise<GetBlocksResponseDto>;
  }

  interface GetBlocksOptions {
    generatorPublicKey?: string;
    height?: number;
    limit?: number;
    offset?: number;
  }

  interface GetBlocksResponseDto {
    blocks: BlockInfoDto[];
    nodeTimestamp: number;
    success: boolean;
  }

  interface BlockInfoDto {
    blockSignature: string;
    confirmations: number;
    generatorId: string;
    height: number;
    id: string;
    numberOfTransactions: number;
    payloadHash: string;
    payloadLength: number;
    previousBlock: string;
    reward: number;
    timestamp: number;
    totalAmount: number;
    totalFee: number;
    totalForged: string;
    version: number;
  }
  ```
