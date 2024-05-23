[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [adapter/TypeAdapter](../README.md) / executeAdapter

# Function: executeAdapter()

> **executeAdapter**(`type`, `params`): `Promise`\<[`SourceLandmark`](../../../types/type-aliases/SourceLandmark.md)[]\>

Executes the extension type adapter for the specifed adapter type and extension.

## Parameters

• **type**: `string`

{string} The type of the adapter to execute.

• **params**: [`AdapterMethodParameters`](../../../types/type-aliases/AdapterMethodParameters.md)

{Extension} The extension to be executed.

## Returns

`Promise`\<[`SourceLandmark`](../../../types/type-aliases/SourceLandmark.md)[]\>

A Promise resolving to an array of landmarks associated with the source.

## Throws

Error if the adapter for the specified type is not found.

## Source

adapter/TypeAdapter.d.ts:47
