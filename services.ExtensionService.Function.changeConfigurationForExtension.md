[osta](../wiki/modules) / [services/ExtensionService](../wiki/services.ExtensionService) / changeConfigurationForExtension

# Function: changeConfigurationForExtension()

> **changeConfigurationForExtension**(`extension`, `configuration`): `Promise`\<`void`\>

Changes the configuration for a given extension.

## Parameters

• **extension**: [`Extension`](../wiki/types.Type.Extension)

The extension to change the configuration for.

• **configuration**

The new configuration key-value pairs.

## Returns

`Promise`\<`void`\>

A promise that resolves when the configuration has been updated.

## Throws

Error Will throw an error if there is an issue setting the configuration values or updating the extension repository.

## Source

[services/ExtensionService.d.ts:39](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/services/ExtensionService.d.ts#L39)
