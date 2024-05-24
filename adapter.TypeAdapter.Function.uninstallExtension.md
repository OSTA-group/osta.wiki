[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / uninstallExtension

# Function: uninstallExtension()

> **uninstallExtension**(`type`, `params`): `Promise`\<`void`\>

Uninstalls an extension of the specified type.

## Parameters

• **type**: `string`

The type of the extension to uninstall.

• **params**: [`Extension`](../wiki/types#extension-1)

The extension to be uninstalled.

## Returns

`Promise`\<`void`\>

A Promise that resolves when the adapter specific information for the extension is deleted.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:38](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/adapter/TypeAdapter.d.ts#L38)
