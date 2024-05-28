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

[helpers/AdapterHelper.d.ts:16](https://github.com/BauwenDR/osta/blob/8292a17fa2944e4a693d0de381f514d581bd82d6/src/helpers/AdapterHelper.d.ts#L16)
