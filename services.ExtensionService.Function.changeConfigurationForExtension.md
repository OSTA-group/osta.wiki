[osta](../wiki/modules) / [services/ExtensionService](../wiki/services.ExtensionService) / changeConfigurationForExtension

# Function: changeConfigurationForExtension()

> **changeConfigurationForExtension**(`extension`, `configuration`): `Promise`\<`void`\>

Changes the configuration for a given extension.

## Parameters

• **extension**: [`Extension`](../wiki/types#extension-1)

The extension to change the configuration for.

• **configuration**

The new configuration key-value pairs.

## Returns

`Promise`\<`void`\>

A promise that resolves when the configuration has been updated.

## Throws

Error Will throw an error if there is an issue setting the configuration values or updating the extension repository.

## Source

[services/ExtensionService.d.ts:39](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/services/ExtensionService.d.ts#L39)
