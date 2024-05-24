[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / installExtension

# Function: installExtension()

> **installExtension**(`type`, `params`): `Promise`\<[`Extension`](../wiki/types.Type.Extension)\>

Installs an extension of the specified type.

## Parameters

• **type**: `string`

{string} The type of the extension to install.

• **params**: [`MarketplaceExtension`](../wiki/types.Type.MarketplaceExtension)

{MarketplaceExtension} Parameters required for installing the adapter.

## Returns

`Promise`\<[`Extension`](../wiki/types.Type.Extension)\>

A Promise resolving to the extension object to be installed.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:29](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/adapter/TypeAdapter.d.ts#L29)
