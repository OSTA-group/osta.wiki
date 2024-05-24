[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / executeAdapter

# Function: executeAdapter()

> **executeAdapter**(`type`, `params`): `Promise`\<[`SourceLandmark`](../wiki/types#sourcelandmark)[]\>

Executes the extension type adapter for the specifed adapter type and extension.

## Parameters

• **type**: `string`

The type of the adapter to execute.

• **params**: [`AdapterMethodParameters`](../wiki/types#adaptermethodparameters)

The extension to be executed.

## Returns

`Promise`\<[`SourceLandmark`](../wiki/types#sourcelandmark)[]\>

A Promise resolving to an array of landmarks associated with the source.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:47](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/adapter/TypeAdapter.d.ts#L47)
