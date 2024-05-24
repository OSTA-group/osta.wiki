[osta](../wiki/modules) / [helpers/AdapterHelper](../wiki/helpers.AdapterHelper) / getValueForVariable

# Function: getValueForVariable()

> **getValueForVariable**(`extension`, `variableName`): `Promise`\<`unknown`\>

Retrieves the value for a variable for a specified extension.

## Parameters

• **extension**: [`Extension`](../wiki/types#extension-1)

The extension for which to retrieve the variable.

• **variableName**: `unknown`

The name of the variable to retrieve.

## Returns

`Promise`\<`unknown`\>

A Promise that resolves to the value of the variable.

## Throws

Error the variable is not found for the specified source.

## Source

[helpers/AdapterHelper.d.ts:16](https://github.com/BauwenDR/osta/blob/40e018431d9e715e2c4037cd1e2326d33f485c3d/src/helpers/AdapterHelper.d.ts#L16)
