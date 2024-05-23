[**osta**](../../../README.md) • **Docs**

***

[osta](../../../modules.md) / [helpers/AdapterHelper](../README.md) / getValueForVariable

# Function: getValueForVariable()

> **getValueForVariable**(`extension`, `variableName`): `Promise`\<`unknown`\>

Retrieves the value for a variable for a specified extension.

## Parameters

• **extension**: [`Extension`](../../../types/type-aliases/Extension.md)

The extension for which to retrieve the variable.

• **variableName**: `unknown`

The name of the variable to retrieve.

## Returns

`Promise`\<`unknown`\>

A Promise that resolves to the value of the variable.

## Throws

Error the variable is not found for the specified source.

## Source

helpers/AdapterHelper.d.ts:16
