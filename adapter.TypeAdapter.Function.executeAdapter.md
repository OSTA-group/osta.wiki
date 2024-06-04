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

[adapter/TypeAdapter.d.ts:47](https://github.com/BauwenDR/osta/blob/7ca375fb330095e9ba48a042ef26a3a161791fa2/src/adapter/TypeAdapter.d.ts#L47)
