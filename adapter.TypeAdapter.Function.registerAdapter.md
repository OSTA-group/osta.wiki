[osta](../wiki/modules) / [adapter/TypeAdapter](../wiki/adapter.TypeAdapter) / registerAdapter

# Function: registerAdapter()

> **registerAdapter**(`type`, `extensionDownload`, `extensionUninstall`, `landmarkDownload`): `void`

Registers an adapter with the specified methods.

## Parameters

• **type**: `string`

{string} The type of the adapter.

• **extensionDownload**

{(params: MarketplaceExtension) => Promise<Extension>} A function that downloads an extension from a marketplace.

• **extensionUninstall**

{(params: Extension) => Promise<void>} A function that uninstalls an extension.

• **landmarkDownload**

{(params: AdapterMethodParameters) => Promise<SourceLandmark[]>} A function that downloads landmarks associated with a source.

## Returns

`void`

## Source

[adapter/TypeAdapter.d.ts:20](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/adapter/TypeAdapter.d.ts#L20)
