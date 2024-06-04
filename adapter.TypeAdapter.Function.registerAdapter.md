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

[adapter/TypeAdapter.d.ts:20](https://github.com/BauwenDR/osta/blob/7ca375fb330095e9ba48a042ef26a3a161791fa2/src/adapter/TypeAdapter.d.ts#L20)
