[osta](../wiki/modules) / [services/ExtensionService](../wiki/services.ExtensionService) / deleteExtension

# Function: deleteExtension()

> **deleteExtension**(`extensionName`): `Promise`\<`void`\>

Deletes an installed extension by its name.

## Parameters

• **extensionName**: `string`

The name of the extension to be deleted.

## Returns

`Promise`\<`void`\>

A promise that resolves when the extension has been deleted.

## Throws

Error Will throw an error if the extension cannot be found or there is an issue with the uninstallation or removal process.

## Source

[services/ExtensionService.d.ts:23](https://github.com/BauwenDR/osta/blob/70335d4274a7f46e9fbefe35b0f1028eba45ee98/src/services/ExtensionService.d.ts#L23)
