[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [adapter/TypeAdapter](../README.md) / uninstallExtension

# Function: uninstallExtension()

> **uninstallExtension**(`type`, `params`): `Promise`\<`void`\>

Uninstalls an extension of the specified type.

## Parameters

• **type**: `string`

{string} The type of the extension to uninstall.

• **params**: [`Extension`](../../../types/type-aliases/Extension.md)

{Extension} The extension to be uninstalled.

## Returns

`Promise`\<`void`\>

A Promise that resolves when the adapter specific information for the extension is deleted.

## Throws

Error if the adapter for the specified type is not found.

## Source

adapter/TypeAdapter.d.ts:38
