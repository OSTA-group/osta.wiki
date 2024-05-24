[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / registerAdapter

# Function: registerAdapter()

> **registerAdapter**(`type`, `extensionDownload`, `extensionUninstall`, `landmarkDownload`): `void`

Registers an adapter with the specified methods.

## Parameters

• **type**: `string`

The type of the adapter.

• **extensionDownload**

A function that downloads an extension from a marketplace.

• **extensionUninstall**

A function that uninstalls an extension.

• **landmarkDownload**

A function that downloads landmarks associated with a source.

## Returns

`void`

## Source

[adapter/TypeAdapter.d.ts:20](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/adapter/TypeAdapter.d.ts#L20)
