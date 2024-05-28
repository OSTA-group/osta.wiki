[osta](../wiki/modules) / [repository/LandmarkRepository](../wiki/repository.LandmarkRepository) / getLandmarksByAreaAndName

# Function: getLandmarksByAreaAndName()

> **getLandmarksByAreaAndName**(`area`, `name`): `Promise`\<[`Landmark`](../wiki/types#landmark)[]\>

Retrieves landmarks based on the provided area and/or name.

## Parameters

• **area**: `string`

The area to filter landmarks by.

• **name**: `string`

The name or partial name of the landmark to filter by.

## Returns

`Promise`\<[`Landmark`](../wiki/types#landmark)[]\>

A Promise that resolves to an array of Landmark objects matching the specified criteria.

## Source

[repository/LandmarkRepository.d.ts:35](https://github.com/BauwenDR/osta/blob/8292a17fa2944e4a693d0de381f514d581bd82d6/src/repository/LandmarkRepository.d.ts#L35)
