[osta](../wiki/modules) / [repository/LandmarkRepository](../wiki/repository.LandmarkRepository) / getLandmarksByAreaAndName

# Function: getLandmarksByAreaAndName()

> **getLandmarksByAreaAndName**(`area`, `name`): `Promise`\<[`Landmark`](../wiki/types.Type.Landmark)[]\>

Retrieves landmarks based on the provided area and/or name.

## Parameters

• **area**: `string`

The area to filter landmarks by.

• **name**: `string`

The name or partial name of the landmark to filter by.

## Returns

`Promise`\<[`Landmark`](../wiki/types.Type.Landmark)[]\>

A Promise that resolves to an array of Landmark objects matching the specified criteria.

## Source

[repository/LandmarkRepository.d.ts:35](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/repository/LandmarkRepository.d.ts#L35)
