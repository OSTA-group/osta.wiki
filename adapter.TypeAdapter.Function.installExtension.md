[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / installExtension

# Function: installExtension()

> **installExtension**(`type`, `params`): `Promise`\<[`Extension`](../wiki/types#extension-1)\>

Installs an extension of the specified type.

## Parameters

• **type**: `string`

The type of the extension to install.

• **params**: [`MarketplaceExtension`](../wiki/types#marketplaceextension)

Parameters required for installing the adapter.

## Returns

`Promise`\<[`Extension`](../wiki/types#extension-1)\>

A Promise resolving to the extension object to be installed.

## Throws

Error if the adapter for the specified type is not found.

## Source

[adapter/TypeAdapter.d.ts:29](https://github.com/BauwenDR/osta/blob/8292a17fa2944e4a693d0de381f514d581bd82d6/src/adapter/TypeAdapter.d.ts#L29)
