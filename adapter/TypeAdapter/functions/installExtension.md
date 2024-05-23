[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [adapter/TypeAdapter](../README.md) / installExtension

# Function: installExtension()

> **installExtension**(`type`, `params`): `Promise`\<[`Extension`](../../../types/type-aliases/Extension.md)\>

Installs an extension of the specified type.

## Parameters

• **type**: `string`

{string} The type of the extension to install.

• **params**: [`MarketplaceExtension`](../../../types/type-aliases/MarketplaceExtension.md)

{MarketplaceExtension} Parameters required for installing the adapter.

## Returns

`Promise`\<[`Extension`](../../../types/type-aliases/Extension.md)\>

A Promise resolving to the extension object to be installed.

## Throws

Error if the adapter for the specified type is not found.

## Source

adapter/TypeAdapter.d.ts:29
