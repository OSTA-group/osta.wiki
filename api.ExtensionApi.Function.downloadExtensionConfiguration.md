[osta](../wiki/modules) / [api/ExtensionApi](../wiki/api.ExtensionApi) / downloadExtensionConfiguration

# Function: downloadExtensionConfiguration()

> **downloadExtensionConfiguration**(`extension`): `Promise`\<[`ExtensionConfigurationVariable`](../wiki/types#extensionconfigurationvariable)[]\>

Downloads the configuration for a given marketplace extension.

## Parameters

• **extension**: [`MarketplaceExtension`](../wiki/types#marketplaceextension)

The extension from the marketplace for which the configuration needs to be downloaded.

## Returns

`Promise`\<[`ExtensionConfigurationVariable`](../wiki/types#extensionconfigurationvariable)[]\>

A promise that resolves to an array of extension configuration variables.

## Source

[api/ExtensionApi.d.ts:13](https://github.com/BauwenDR/osta/blob/7ca375fb330095e9ba48a042ef26a3a161791fa2/src/api/ExtensionApi.d.ts#L13)
