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

[services/ExtensionService.d.ts:23](https://github.com/BauwenDR/osta/blob/8292a17fa2944e4a693d0de381f514d581bd82d6/src/services/ExtensionService.d.ts#L23)
