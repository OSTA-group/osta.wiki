[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [services/ExtensionService](../README.md) / changeConfigurationForExtension

# Function: changeConfigurationForExtension()

> **changeConfigurationForExtension**(`extension`, `configuration`): `Promise`\<`void`\>

Changes the configuration for a given extension.

## Parameters

• **extension**: [`Extension`](../../../types/type-aliases/Extension.md)

The extension to change the configuration for.

• **configuration**

The new configuration key-value pairs.

## Returns

`Promise`\<`void`\>

A promise that resolves when the configuration has been updated.

## Throws

Error Will throw an error if there is an issue setting the configuration values or updating the extension repository.

## Source

services/ExtensionService.d.ts:39
