[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / executeAdapter

# Function: executeAdapter()

> **executeAdapter**(`type`, `params`): `Promise`\<[`SourceLandmark`](../wiki/types.Type.SourceLandmark)[]\>

Executes the extension type adapter for the specifed adapter type and extension.

## Parameters

• **type**: `string`

{string} The type of the adapter to execute.

• **params**: [`AdapterMethodParameters`](../wiki/types.Type.AdapterMethodParameters)

{Extension} The extension to be executed.

## Returns

`Promise`\<[`SourceLandmark`](../wiki/types.Type.SourceLandmark)[]\>

A Promise resolving to an array of landmarks associated with the source.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:47](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/adapter/TypeAdapter.d.ts#L47)
