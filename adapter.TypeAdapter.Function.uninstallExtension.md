[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / uninstallExtension

# Function: uninstallExtension()

> **uninstallExtension**(`type`, `params`): `Promise`\<`void`\>

Uninstalls an extension of the specified type.

## Parameters

• **type**: `string`

{string} The type of the extension to uninstall.

• **params**: [`Extension`](../wiki/types.Type.Extension)

{Extension} The extension to be uninstalled.

## Returns

`Promise`\<`void`\>

A Promise that resolves when the adapter specific information for the extension is deleted.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:38](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/adapter/TypeAdapter.d.ts#L38)
