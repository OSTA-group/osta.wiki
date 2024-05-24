[osta](../wiki/modules) / [repository/LandmarkRepository](../wiki/repository.LandmarkRepository) / saveLandmark

# Function: saveLandmark()

> **saveLandmark**(`landmark`): `Promise`\<`void`\>

Adds a landmark to the database. Before adding the landmark it will calculate and set its ID.

## Parameters

• **landmark**: [`Landmark`](../wiki/types.Type.Landmark)

The landmark object to be added.

## Returns

`Promise`\<`void`\>

A Promise that resolves when the operation is completed.

## Source

[repository/LandmarkRepository.d.ts:13](https://github.com/BauwenDR/osta/blob/49f4a2ee793b6f4a548981791ab98d18b3c758fe/src/repository/LandmarkRepository.d.ts#L13)
